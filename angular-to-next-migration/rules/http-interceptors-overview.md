---
title: Migrate HTTP Interceptors to Fetch Wrappers
impact: HIGH
impactDescription: Core pattern for HTTP request/response handling
tags: http, interceptors, fetch, api
---

## Migrate HTTP Interceptors to Fetch Wrappers

Angular's HTTP interceptors provide a way to intercept and transform requests/responses globally. In Next.js, create fetch wrapper functions that provide similar functionality.

**Angular Pattern (before):**

```typescript
// auth.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpInterceptor,
  HttpRequest,
  HttpHandler,
  HttpEvent
} from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = localStorage.getItem('token');

    if (token) {
      req = req.clone({
        setHeaders: { Authorization: `Bearer ${token}` }
      });
    }

    return next.handle(req);
  }
}

// app.module.ts
@NgModule({
  providers: [
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: LoadingInterceptor, multi: true },
  ]
})
export class AppModule {}
```

**Next.js Pattern (after):**

```typescript
// lib/fetch/fetchClient.ts
type FetchConfig = RequestInit & {
  baseUrl?: string;
  timeout?: number;
};

type Interceptor = {
  request?: (config: FetchConfig) => FetchConfig | Promise<FetchConfig>;
  response?: (response: Response) => Response | Promise<Response>;
  error?: (error: Error) => Error | Promise<never>;
};

class FetchClient {
  private interceptors: Interceptor[] = [];
  private baseUrl: string;

  constructor(baseUrl = '') {
    this.baseUrl = baseUrl;
  }

  use(interceptor: Interceptor) {
    this.interceptors.push(interceptor);
    return this;
  }

  async fetch<T>(url: string, config: FetchConfig = {}): Promise<T> {
    let finalConfig: FetchConfig = { ...config };

    // Apply request interceptors
    for (const interceptor of this.interceptors) {
      if (interceptor.request) {
        finalConfig = await interceptor.request(finalConfig);
      }
    }

    const fullUrl = `${this.baseUrl}${url}`;

    try {
      let response = await fetch(fullUrl, finalConfig);

      // Apply response interceptors
      for (const interceptor of this.interceptors) {
        if (interceptor.response) {
          response = await interceptor.response(response);
        }
      }

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      return response.json();
    } catch (error) {
      // Apply error interceptors
      for (const interceptor of this.interceptors) {
        if (interceptor.error) {
          await interceptor.error(error as Error);
        }
      }
      throw error;
    }
  }
}

export const apiClient = new FetchClient(process.env.NEXT_PUBLIC_API_URL);
```

**Registering interceptors:**

```typescript
// lib/fetch/interceptors/index.ts
import { apiClient } from '../fetchClient';
import { authInterceptor } from './auth';
import { errorInterceptor } from './error';
import { loadingInterceptor } from './loading';

// Register interceptors in order
apiClient
  .use(authInterceptor)
  .use(loadingInterceptor)
  .use(errorInterceptor);

export { apiClient };
```

**Usage in components:**

```typescript
// Using the configured client
import { apiClient } from '@/lib/fetch/interceptors';

// In a Server Component
async function getUsers() {
  return apiClient.fetch<User[]>('/users');
}

// In a Client Component
'use client';

import { useEffect, useState } from 'react';
import { apiClient } from '@/lib/fetch/interceptors';

export function UserList() {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    apiClient.fetch<User[]>('/users').then(setUsers);
  }, []);

  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

| Angular | Next.js |
|---------|---------|
| `HTTP_INTERCEPTORS` provider | Fetch wrapper class with `use()` |
| `HttpInterceptor` interface | Interceptor object with hooks |
| `intercept()` method | `request`/`response`/`error` callbacks |
| `req.clone()` | Spread operator on config |
| `next.handle()` | Chain to next interceptor |
| Module-based registration | Function composition |
