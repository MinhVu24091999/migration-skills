---
title: Migrate Auth Token Interceptor to Fetch Wrapper
impact: HIGH
impactDescription: Authentication header injection pattern
tags: http, interceptors, auth, token, fetch
---

## Migrate Auth Token Interceptor to Fetch Wrapper

Convert Angular's auth interceptor that adds authorization headers to a reusable fetch wrapper.

**Angular Pattern (before):**

```typescript
// auth.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpInterceptor,
  HttpRequest,
  HttpHandler,
  HttpEvent,
  HttpErrorResponse
} from '@angular/common/http';
import { Observable, throwError, BehaviorSubject } from 'rxjs';
import { catchError, filter, take, switchMap } from 'rxjs/operators';
import { AuthService } from './auth.service';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  private isRefreshing = false;
  private refreshTokenSubject = new BehaviorSubject<string | null>(null);

  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getAccessToken();

    if (token) {
      req = this.addToken(req, token);
    }

    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          return this.handle401Error(req, next);
        }
        return throwError(() => error);
      })
    );
  }

  private addToken(req: HttpRequest<any>, token: string) {
    return req.clone({
      setHeaders: {
        Authorization: `Bearer ${token}`
      }
    });
  }

  private handle401Error(req: HttpRequest<any>, next: HttpHandler) {
    if (!this.isRefreshing) {
      this.isRefreshing = true;
      this.refreshTokenSubject.next(null);

      return this.authService.refreshToken().pipe(
        switchMap((token: string) => {
          this.isRefreshing = false;
          this.refreshTokenSubject.next(token);
          return next.handle(this.addToken(req, token));
        })
      );
    }

    return this.refreshTokenSubject.pipe(
      filter(token => token !== null),
      take(1),
      switchMap(token => next.handle(this.addToken(req, token!)))
    );
  }
}
```

**Next.js Pattern (after):**

```typescript
// lib/fetch/interceptors/auth.ts
import { getSession, signOut } from 'next-auth/react';
import { cookies } from 'next/headers';

type FetchConfig = RequestInit & {
  skipAuth?: boolean;
};

// For Client Components
export const authInterceptor = {
  request: async (config: FetchConfig): Promise<FetchConfig> => {
    if (config.skipAuth) {
      return config;
    }

    // Client-side: use next-auth session
    if (typeof window !== 'undefined') {
      const session = await getSession();
      if (session?.accessToken) {
        return {
          ...config,
          headers: {
            ...config.headers,
            Authorization: `Bearer ${session.accessToken}`,
          },
        };
      }
    }

    return config;
  },

  error: async (error: Error & { status?: number }) => {
    if (error.status === 401 && typeof window !== 'undefined') {
      // Token expired, trigger sign out
      await signOut({ redirect: true, callbackUrl: '/login' });
    }
    throw error;
  },
};

// For Server Components
export async function serverFetch<T>(
  url: string,
  options: RequestInit = {}
): Promise<T> {
  const cookieStore = await cookies();
  const token = cookieStore.get('auth-token')?.value;

  const response = await fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      ...(token && { Authorization: `Bearer ${token}` }),
    },
  });

  if (!response.ok) {
    if (response.status === 401) {
      // Handle server-side auth failure
      throw new Error('Unauthorized');
    }
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

**With token refresh support:**

```typescript
// lib/fetch/authFetch.ts
let isRefreshing = false;
let refreshPromise: Promise<string> | null = null;

async function refreshToken(): Promise<string> {
  const response = await fetch('/api/auth/refresh', {
    method: 'POST',
    credentials: 'include',
  });

  if (!response.ok) {
    throw new Error('Token refresh failed');
  }

  const { accessToken } = await response.json();
  return accessToken;
}

export async function authFetch<T>(
  url: string,
  options: RequestInit = {}
): Promise<T> {
  const makeRequest = async (token: string) => {
    return fetch(url, {
      ...options,
      headers: {
        ...options.headers,
        Authorization: `Bearer ${token}`,
      },
    });
  };

  let token = localStorage.getItem('accessToken');

  if (!token) {
    throw new Error('No access token');
  }

  let response = await makeRequest(token);

  if (response.status === 401) {
    // Handle token refresh with request queuing
    if (!isRefreshing) {
      isRefreshing = true;
      refreshPromise = refreshToken()
        .finally(() => {
          isRefreshing = false;
          refreshPromise = null;
        });
    }

    try {
      const newToken = await refreshPromise!;
      localStorage.setItem('accessToken', newToken);
      response = await makeRequest(newToken);
    } catch {
      localStorage.removeItem('accessToken');
      window.location.href = '/login';
      throw new Error('Session expired');
    }
  }

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

**Using with React Query:**

```typescript
// lib/queryClient.ts
'use client';

import { QueryClient } from '@tanstack/react-query';
import { authFetch } from './fetch/authFetch';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      queryFn: async ({ queryKey }) => {
        const [url] = queryKey as [string];
        return authFetch(url);
      },
      retry: (failureCount, error) => {
        // Don't retry on auth errors
        if ((error as any)?.status === 401) return false;
        return failureCount < 3;
      },
    },
  },
});
```

| Angular | Next.js |
|---------|---------|
| `AuthInterceptor` class | `authInterceptor` object or function |
| `req.clone({ setHeaders })` | Spread headers in config |
| `BehaviorSubject` for refresh queue | Promise with closure state |
| `catchError` operator | try/catch with status check |
| Injectable service | Module-level functions |
| `HTTP_INTERCEPTORS` provider | Fetch wrapper composition |
