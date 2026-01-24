---
title: Migrate Error Interceptor to Error Handling
impact: HIGH
impactDescription: Global error handling for HTTP requests
tags: http, interceptors, error-handling, fetch
---

## Migrate Error Interceptor to Error Handling

Convert Angular's error interceptor to Next.js error handling patterns with proper error boundaries and toast notifications.

**Angular Pattern (before):**

```typescript
// error.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpInterceptor,
  HttpRequest,
  HttpHandler,
  HttpEvent,
  HttpErrorResponse
} from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError } from 'rxjs/operators';
import { ToastrService } from 'ngx-toastr';
import { Router } from '@angular/router';

@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  constructor(
    private toastr: ToastrService,
    private router: Router
  ) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        let errorMessage = 'An error occurred';

        if (error.error instanceof ErrorEvent) {
          // Client-side error
          errorMessage = error.error.message;
        } else {
          // Server-side error
          switch (error.status) {
            case 400:
              errorMessage = error.error?.message || 'Bad request';
              break;
            case 401:
              errorMessage = 'Session expired. Please login again.';
              this.router.navigate(['/login']);
              break;
            case 403:
              errorMessage = 'Access denied';
              this.router.navigate(['/forbidden']);
              break;
            case 404:
              errorMessage = 'Resource not found';
              break;
            case 422:
              errorMessage = this.formatValidationErrors(error.error);
              break;
            case 500:
              errorMessage = 'Server error. Please try again later.';
              break;
            default:
              errorMessage = `Error: ${error.message}`;
          }
        }

        this.toastr.error(errorMessage, 'Error');
        return throwError(() => error);
      })
    );
  }

  private formatValidationErrors(errors: any): string {
    if (errors?.errors) {
      return Object.values(errors.errors).flat().join(', ');
    }
    return 'Validation failed';
  }
}
```

**Next.js Pattern (after):**

```typescript
// lib/fetch/interceptors/error.ts
import { toast } from 'sonner'; // or your preferred toast library

export class ApiError extends Error {
  constructor(
    message: string,
    public status: number,
    public data?: any
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

export const errorInterceptor = {
  response: async (response: Response): Promise<Response> => {
    if (!response.ok) {
      const error = await parseErrorResponse(response);
      throw error;
    }
    return response;
  },

  error: async (error: Error) => {
    handleError(error);
    throw error;
  },
};

async function parseErrorResponse(response: Response): Promise<ApiError> {
  let data: any;
  let message = 'An error occurred';

  try {
    data = await response.json();
    message = data.message || data.error || message;
  } catch {
    // Response body is not JSON
  }

  return new ApiError(message, response.status, data);
}

function handleError(error: Error): void {
  // Only show toast on client side
  if (typeof window === 'undefined') return;

  if (error instanceof ApiError) {
    switch (error.status) {
      case 400:
        toast.error(error.message || 'Bad request');
        break;
      case 401:
        toast.error('Session expired. Please login again.');
        // Redirect handled by auth interceptor
        break;
      case 403:
        toast.error('Access denied');
        window.location.href = '/forbidden';
        break;
      case 404:
        toast.error('Resource not found');
        break;
      case 422:
        const validationMessage = formatValidationErrors(error.data);
        toast.error(validationMessage);
        break;
      case 429:
        toast.error('Too many requests. Please wait.');
        break;
      case 500:
        toast.error('Server error. Please try again later.');
        break;
      default:
        toast.error(error.message);
    }
  } else {
    // Network or other errors
    toast.error('Network error. Check your connection.');
  }
}

function formatValidationErrors(data: any): string {
  if (data?.errors) {
    const errors = Object.values(data.errors).flat() as string[];
    return errors.slice(0, 3).join(', ');
  }
  return data?.message || 'Validation failed';
}
```

**Error boundary for component-level handling:**

```typescript
// components/ErrorBoundary.tsx
'use client';

import { Component, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
    // Send to error tracking service
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-container">
          <h2>Something went wrong</h2>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

**Next.js App Router error handling:**

```typescript
// app/error.tsx
'use client';

import { useEffect } from 'react';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Log error to reporting service
    console.error(error);
  }, [error]);

  return (
    <div className="flex flex-col items-center justify-center min-h-screen">
      <h2 className="text-2xl font-bold mb-4">Something went wrong!</h2>
      <p className="text-gray-600 mb-4">{error.message}</p>
      <button
        onClick={reset}
        className="px-4 py-2 bg-blue-500 text-white rounded"
      >
        Try again
      </button>
    </div>
  );
}

// app/global-error.tsx (for root layout errors)
'use client';

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <html>
      <body>
        <h2>Something went wrong!</h2>
        <button onClick={reset}>Try again</button>
      </body>
    </html>
  );
}
```

**React Query error handling:**

```typescript
// lib/queryClient.ts
'use client';

import { QueryClient, QueryCache, MutationCache } from '@tanstack/react-query';
import { toast } from 'sonner';
import { ApiError } from './fetch/interceptors/error';

export const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error) => {
      if (error instanceof ApiError) {
        // Already handled by interceptor
        return;
      }
      toast.error('Failed to fetch data');
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      if (error instanceof ApiError && error.status === 422) {
        // Validation errors shown by interceptor
        return;
      }
      toast.error('Operation failed');
    },
  }),
});
```

| Angular | Next.js |
|---------|---------|
| `ErrorInterceptor` class | `errorInterceptor` object |
| `catchError` operator | try/catch with custom `ApiError` |
| `HttpErrorResponse` | Custom `ApiError` class |
| `ToastrService` injection | Direct toast library import |
| `Router.navigate()` | `window.location.href` or `useRouter` |
| Module provider | Function composition |
| Global error handling | `error.tsx` + Error Boundaries |
