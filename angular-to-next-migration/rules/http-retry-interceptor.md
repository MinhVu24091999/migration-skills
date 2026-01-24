---
title: Migrate Retry Interceptor to fetch-retry
impact: MEDIUM
impactDescription: Automatic request retry logic
tags: http, interceptors, retry, resilience
---

## Migrate Retry Interceptor to fetch-retry

Convert Angular's retry interceptor to fetch-based retry patterns using native implementation or libraries like fetch-retry.

**Angular Pattern (before):**

```typescript
// retry.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpInterceptor,
  HttpRequest,
  HttpHandler,
  HttpEvent,
  HttpErrorResponse
} from '@angular/common/http';
import { Observable, throwError, timer } from 'rxjs';
import { retry, catchError, retryWhen, delayWhen, scan } from 'rxjs/operators';

@Injectable()
export class RetryInterceptor implements HttpInterceptor {
  private maxRetries = 3;
  private retryDelay = 1000;

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    // Skip retry for POST/PUT/DELETE
    if (req.method !== 'GET') {
      return next.handle(req);
    }

    // Skip if explicitly disabled
    if (req.headers.has('X-No-Retry')) {
      return next.handle(req);
    }

    return next.handle(req).pipe(
      retryWhen(errors =>
        errors.pipe(
          scan((retryCount, error) => {
            if (retryCount >= this.maxRetries || !this.shouldRetry(error)) {
              throw error;
            }
            console.log(`Retry attempt ${retryCount + 1}`);
            return retryCount + 1;
          }, 0),
          delayWhen(retryCount =>
            timer(this.retryDelay * Math.pow(2, retryCount)) // Exponential backoff
          )
        )
      )
    );
  }

  private shouldRetry(error: HttpErrorResponse): boolean {
    // Retry on network errors or 5xx server errors
    return error.status === 0 || (error.status >= 500 && error.status < 600);
  }
}
```

**Next.js Pattern (after) - Custom Implementation:**

```typescript
// lib/fetch/fetchWithRetry.ts
interface RetryConfig {
  retries?: number;
  retryDelay?: number;
  retryOn?: number[];
  onRetry?: (attempt: number, error: Error) => void;
}

const defaultConfig: Required<RetryConfig> = {
  retries: 3,
  retryDelay: 1000,
  retryOn: [408, 429, 500, 502, 503, 504],
  onRetry: () => {},
};

export async function fetchWithRetry<T>(
  url: string,
  options: RequestInit = {},
  config: RetryConfig = {}
): Promise<T> {
  const { retries, retryDelay, retryOn, onRetry } = {
    ...defaultConfig,
    ...config,
  };

  let lastError: Error | null = null;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(url, options);

      if (!response.ok) {
        if (retryOn.includes(response.status) && attempt < retries) {
          const delay = retryDelay * Math.pow(2, attempt);
          onRetry(attempt + 1, new Error(`HTTP ${response.status}`));
          await sleep(delay);
          continue;
        }
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      return response.json();
    } catch (error) {
      lastError = error as Error;

      // Network error - retry
      if (attempt < retries && isNetworkError(error)) {
        const delay = retryDelay * Math.pow(2, attempt);
        onRetry(attempt + 1, lastError);
        await sleep(delay);
        continue;
      }

      throw error;
    }
  }

  throw lastError;
}

function sleep(ms: number): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, ms));
}

function isNetworkError(error: unknown): boolean {
  return error instanceof TypeError && error.message === 'Failed to fetch';
}
```

**Using fetch-retry library:**

```typescript
// lib/fetch/retryClient.ts
import fetchRetry from 'fetch-retry';

const fetchWithRetry = fetchRetry(fetch);

export async function apiRequest<T>(
  url: string,
  options: RequestInit = {}
): Promise<T> {
  const response = await fetchWithRetry(url, {
    ...options,
    retries: 3,
    retryDelay: (attempt, error, response) => {
      // Exponential backoff: 1s, 2s, 4s
      return Math.pow(2, attempt) * 1000;
    },
    retryOn: (attempt, error, response) => {
      // Retry on network errors
      if (error !== null) {
        console.log(`Attempt ${attempt + 1}: Network error, retrying...`);
        return true;
      }

      // Retry on specific status codes
      if (response && [429, 500, 502, 503, 504].includes(response.status)) {
        console.log(`Attempt ${attempt + 1}: ${response.status}, retrying...`);
        return true;
      }

      return false;
    },
  });

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }

  return response.json();
}
```

**Interceptor-style retry:**

```typescript
// lib/fetch/interceptors/retry.ts
type FetchConfig = RequestInit & {
  retries?: number;
  retryDelay?: number;
  noRetry?: boolean;
};

export const retryInterceptor = {
  fetch: async <T>(
    url: string,
    config: FetchConfig
  ): Promise<T> => {
    // Skip retry for non-GET or if disabled
    if (config.method && config.method !== 'GET') {
      const response = await fetch(url, config);
      return response.json();
    }

    if (config.noRetry) {
      const response = await fetch(url, config);
      return response.json();
    }

    const retries = config.retries ?? 3;
    const baseDelay = config.retryDelay ?? 1000;

    let lastError: Error | null = null;

    for (let attempt = 0; attempt <= retries; attempt++) {
      try {
        const response = await fetch(url, config);

        if (!response.ok && shouldRetry(response.status) && attempt < retries) {
          await exponentialBackoff(attempt, baseDelay);
          continue;
        }

        if (!response.ok) {
          throw new Error(`HTTP ${response.status}`);
        }

        return response.json();
      } catch (error) {
        lastError = error as Error;

        if (attempt < retries) {
          await exponentialBackoff(attempt, baseDelay);
          continue;
        }
      }
    }

    throw lastError;
  },
};

function shouldRetry(status: number): boolean {
  return [408, 429, 500, 502, 503, 504].includes(status);
}

async function exponentialBackoff(attempt: number, baseDelay: number): Promise<void> {
  const delay = baseDelay * Math.pow(2, attempt);
  const jitter = Math.random() * 100; // Add jitter to prevent thundering herd
  await new Promise(resolve => setTimeout(resolve, delay + jitter));
}
```

**React Query with built-in retry:**

```typescript
// lib/queryClient.ts
'use client';

import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error) => {
        // Don't retry on 4xx errors (except 408, 429)
        if (error instanceof Error) {
          const status = (error as any).status;
          if (status >= 400 && status < 500 && status !== 408 && status !== 429) {
            return false;
          }
        }
        return failureCount < 3;
      },
      retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
    },
    mutations: {
      retry: false, // Don't retry mutations by default
    },
  },
});

// Usage with specific retry config
function useUserData(userId: string) {
  return useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
    retry: 5,
    retryDelay: 1000,
  });
}
```

**SWR with retry:**

```typescript
// lib/swr.ts
import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then(r => {
  if (!r.ok) throw new Error(`HTTP ${r.status}`);
  return r.json();
});

export function useDataWithRetry<T>(url: string) {
  return useSWR<T>(url, fetcher, {
    errorRetryCount: 3,
    errorRetryInterval: 1000,
    onErrorRetry: (error, key, config, revalidate, { retryCount }) => {
      // Don't retry on 404
      if ((error as any).status === 404) return;

      // Only retry up to 3 times
      if (retryCount >= 3) return;

      // Exponential backoff
      setTimeout(() => revalidate({ retryCount }), 1000 * Math.pow(2, retryCount));
    },
  });
}
```

| Angular | Next.js |
|---------|---------|
| `RetryInterceptor` class | `fetchWithRetry` function |
| `retryWhen` operator | for loop with attempts |
| `timer` for delay | `setTimeout` / `sleep` |
| `scan` for counting | Loop counter variable |
| `delayWhen` | Exponential backoff function |
| `HttpErrorResponse.status` | `response.status` check |
| `X-No-Retry` header | `noRetry` config option |
| Dependency injection | Module imports |
