---
title: Migrate Cache Interceptor to Fetch Cache
impact: MEDIUM
impactDescription: HTTP response caching strategy
tags: http, interceptors, cache, performance
---

## Migrate Cache Interceptor to Fetch Cache

Convert Angular's cache interceptor to Next.js fetch caching with native options and custom implementations.

**Angular Pattern (before):**

```typescript
// cache.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpInterceptor,
  HttpRequest,
  HttpHandler,
  HttpEvent,
  HttpResponse
} from '@angular/common/http';
import { Observable, of } from 'rxjs';
import { tap, shareReplay } from 'rxjs/operators';

@Injectable()
export class CacheInterceptor implements HttpInterceptor {
  private cache = new Map<string, { response: HttpResponse<any>; expiry: number }>();
  private inFlightRequests = new Map<string, Observable<HttpEvent<any>>>();

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    // Only cache GET requests
    if (req.method !== 'GET') {
      return next.handle(req);
    }

    // Check for cache bypass header
    if (req.headers.has('X-No-Cache')) {
      return next.handle(req);
    }

    const cacheKey = this.getCacheKey(req);
    const cached = this.cache.get(cacheKey);

    // Return cached response if valid
    if (cached && Date.now() < cached.expiry) {
      return of(cached.response.clone());
    }

    // Deduplicate in-flight requests
    if (this.inFlightRequests.has(cacheKey)) {
      return this.inFlightRequests.get(cacheKey)!;
    }

    const request$ = next.handle(req).pipe(
      tap(event => {
        if (event instanceof HttpResponse) {
          const ttl = this.getTTL(req);
          this.cache.set(cacheKey, {
            response: event.clone(),
            expiry: Date.now() + ttl,
          });
          this.inFlightRequests.delete(cacheKey);
        }
      }),
      shareReplay(1)
    );

    this.inFlightRequests.set(cacheKey, request$);
    return request$;
  }

  private getCacheKey(req: HttpRequest<any>): string {
    return `${req.method}:${req.urlWithParams}`;
  }

  private getTTL(req: HttpRequest<any>): number {
    const ttl = req.headers.get('X-Cache-TTL');
    return ttl ? parseInt(ttl, 10) * 1000 : 5 * 60 * 1000; // Default 5 minutes
  }

  clearCache(pattern?: string) {
    if (pattern) {
      for (const key of this.cache.keys()) {
        if (key.includes(pattern)) {
          this.cache.delete(key);
        }
      }
    } else {
      this.cache.clear();
    }
  }
}
```

**Next.js Pattern (after) - Native Fetch Cache:**

```typescript
// Server Components - Built-in fetch caching
// app/users/page.tsx
async function UsersPage() {
  // Cached by default (force-cache)
  const users = await fetch('https://api.example.com/users', {
    cache: 'force-cache',
  }).then(r => r.json());

  // No cache - always fresh
  const realtime = await fetch('https://api.example.com/live', {
    cache: 'no-store',
  }).then(r => r.json());

  // Time-based revalidation
  const posts = await fetch('https://api.example.com/posts', {
    next: { revalidate: 3600 }, // Cache for 1 hour
  }).then(r => r.json());

  // Tag-based caching for on-demand revalidation
  const products = await fetch('https://api.example.com/products', {
    next: { tags: ['products'] },
  }).then(r => r.json());

  return <div>...</div>;
}
```

**Custom cache implementation for client-side:**

```typescript
// lib/fetch/cache.ts
interface CacheEntry<T> {
  data: T;
  expiry: number;
  etag?: string;
}

class FetchCache {
  private cache = new Map<string, CacheEntry<any>>();
  private inFlight = new Map<string, Promise<any>>();
  private defaultTTL = 5 * 60 * 1000; // 5 minutes

  async fetch<T>(
    url: string,
    options: RequestInit & { ttl?: number; noCache?: boolean } = {}
  ): Promise<T> {
    const { ttl = this.defaultTTL, noCache = false, ...fetchOptions } = options;

    // Only cache GET requests
    if (fetchOptions.method && fetchOptions.method !== 'GET') {
      return this.doFetch(url, fetchOptions);
    }

    if (noCache) {
      return this.doFetch(url, fetchOptions);
    }

    const cacheKey = this.getCacheKey(url, fetchOptions);
    const cached = this.cache.get(cacheKey);

    // Return valid cached data
    if (cached && Date.now() < cached.expiry) {
      return cached.data;
    }

    // Deduplicate concurrent requests
    if (this.inFlight.has(cacheKey)) {
      return this.inFlight.get(cacheKey)!;
    }

    const fetchPromise = this.doFetch<T>(url, fetchOptions, cached?.etag)
      .then(data => {
        this.cache.set(cacheKey, {
          data,
          expiry: Date.now() + ttl,
        });
        this.inFlight.delete(cacheKey);
        return data;
      })
      .catch(error => {
        this.inFlight.delete(cacheKey);
        throw error;
      });

    this.inFlight.set(cacheKey, fetchPromise);
    return fetchPromise;
  }

  private async doFetch<T>(
    url: string,
    options: RequestInit,
    etag?: string
  ): Promise<T> {
    const headers: HeadersInit = { ...options.headers };

    if (etag) {
      (headers as Record<string, string>)['If-None-Match'] = etag;
    }

    const response = await fetch(url, { ...options, headers });

    if (response.status === 304 && etag) {
      // Not modified - return cached data
      const cached = Array.from(this.cache.values())
        .find(entry => entry.etag === etag);
      if (cached) return cached.data;
    }

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}`);
    }

    return response.json();
  }

  private getCacheKey(url: string, options: RequestInit): string {
    return `${options.method || 'GET'}:${url}`;
  }

  invalidate(pattern?: string): void {
    if (pattern) {
      for (const key of this.cache.keys()) {
        if (key.includes(pattern)) {
          this.cache.delete(key);
        }
      }
    } else {
      this.cache.clear();
    }
  }

  // Optimistic update
  setCache<T>(url: string, data: T, ttl: number = this.defaultTTL): void {
    const cacheKey = `GET:${url}`;
    this.cache.set(cacheKey, {
      data,
      expiry: Date.now() + ttl,
    });
  }
}

export const fetchCache = new FetchCache();
```

**Using with React Query (built-in caching):**

```typescript
// lib/queryClient.ts
'use client';

import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // Data considered fresh for 5 minutes
      gcTime: 10 * 60 * 1000, // Cache kept for 10 minutes (formerly cacheTime)
      refetchOnWindowFocus: false,
      refetchOnReconnect: true,
    },
  },
});

// Usage with custom cache time per query
function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(r => r.json()),
    staleTime: 10 * 60 * 1000, // Fresh for 10 minutes
    gcTime: 30 * 60 * 1000, // Keep in cache for 30 minutes
  });
}

// Prefetching for instant navigation
async function prefetchUsers() {
  await queryClient.prefetchQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(r => r.json()),
  });
}
```

**Next.js revalidation API:**

```typescript
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from 'next/cache';
import { NextRequest } from 'next/server';

export async function POST(request: NextRequest) {
  const { path, tag, secret } = await request.json();

  // Verify secret
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: 'Invalid secret' }, { status: 401 });
  }

  if (tag) {
    revalidateTag(tag);
    return Response.json({ revalidated: true, tag });
  }

  if (path) {
    revalidatePath(path);
    return Response.json({ revalidated: true, path });
  }

  return Response.json({ error: 'Path or tag required' }, { status: 400 });
}

// Invalidating cache after mutation
// app/api/products/route.ts
import { revalidateTag } from 'next/cache';

export async function POST(request: Request) {
  const product = await request.json();
  await saveProduct(product);

  revalidateTag('products');

  return Response.json({ success: true });
}
```

**SWR caching:**

```typescript
// lib/swr.ts
import useSWR, { SWRConfiguration } from 'swr';

const defaultConfig: SWRConfiguration = {
  revalidateOnFocus: false,
  revalidateOnReconnect: true,
  dedupingInterval: 2000, // Dedupe requests within 2 seconds
};

export function useCachedData<T>(
  key: string,
  fetcher: () => Promise<T>,
  options?: SWRConfiguration
) {
  return useSWR<T>(key, fetcher, {
    ...defaultConfig,
    ...options,
  });
}

// Cache with SWR's cache API
import { useSWRConfig } from 'swr';

function useInvalidateCache() {
  const { mutate, cache } = useSWRConfig();

  const invalidate = (pattern?: string) => {
    if (pattern) {
      // Clear matching keys
      const keys = Array.from((cache as Map<string, any>).keys());
      keys.filter(k => k.includes(pattern)).forEach(k => mutate(k));
    } else {
      // Clear all
      mutate(() => true, undefined, { revalidate: false });
    }
  };

  return invalidate;
}
```

| Angular | Next.js |
|---------|---------|
| `CacheInterceptor` class | `FetchCache` class or React Query |
| `Map` cache storage | Map / React Query cache |
| `X-No-Cache` header | `noCache` option / `cache: 'no-store'` |
| `X-Cache-TTL` header | `ttl` option / `next: { revalidate }` |
| `shareReplay(1)` | Request deduplication map |
| `clearCache()` method | `invalidate()` / `revalidateTag()` |
| In-flight deduplication | Promise map / React Query |
| ETag support | `If-None-Match` header handling |
