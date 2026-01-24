---
title: HTTP caching to fetch cache options
impact: HIGH
impactDescription: Request caching strategy transformation
tags: data-fetching, caching, revalidation, isr
---

## HTTP caching to fetch cache options

Angular relies on HTTP cache headers and custom caching services. Next.js extends the native `fetch` API with powerful caching options including time-based revalidation (ISR), on-demand revalidation, and cache tags for fine-grained control.

**Angular HTTP caching (before):**

```typescript
// cache.interceptor.ts
@Injectable()
export class CacheInterceptor implements HttpInterceptor {
  private cache = new Map<string, HttpResponse<any>>();
  private cacheTimestamps = new Map<string, number>();
  private cacheDuration = 60000; // 1 minute

  intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    // Only cache GET requests
    if (request.method !== 'GET') {
      return next.handle(request);
    }

    const cacheKey = request.urlWithParams;
    const cached = this.cache.get(cacheKey);
    const timestamp = this.cacheTimestamps.get(cacheKey);

    // Return cached response if valid
    if (cached && timestamp && Date.now() - timestamp < this.cacheDuration) {
      return of(cached.clone());
    }

    return next.handle(request).pipe(
      tap(event => {
        if (event instanceof HttpResponse) {
          this.cache.set(cacheKey, event.clone());
          this.cacheTimestamps.set(cacheKey, Date.now());
        }
      })
    );
  }

  invalidateCache(urlPattern?: string): void {
    if (urlPattern) {
      for (const key of this.cache.keys()) {
        if (key.includes(urlPattern)) {
          this.cache.delete(key);
          this.cacheTimestamps.delete(key);
        }
      }
    } else {
      this.cache.clear();
      this.cacheTimestamps.clear();
    }
  }
}

// data.service.ts
@Injectable({ providedIn: 'root' })
export class DataService {
  constructor(private http: HttpClient) {}

  // No caching (always fresh)
  getRealtimeData(): Observable<Data> {
    return this.http.get<Data>('/api/realtime', {
      headers: { 'Cache-Control': 'no-cache' }
    });
  }

  // With cache headers
  getCachedData(): Observable<Data> {
    return this.http.get<Data>('/api/data');
  }

  // Manual cache-busting
  getData(skipCache = false): Observable<Data> {
    const url = skipCache
      ? `/api/data?_=${Date.now()}`
      : '/api/data';
    return this.http.get<Data>(url);
  }
}

// products.service.ts - Custom caching with shareReplay
@Injectable({ providedIn: 'root' })
export class ProductsService {
  private productsCache$: Observable<Product[]> | null = null;
  private cacheExpiry: number | null = null;
  private readonly CACHE_DURATION = 5 * 60 * 1000; // 5 minutes

  constructor(private http: HttpClient) {}

  getProducts(): Observable<Product[]> {
    const now = Date.now();

    if (this.productsCache$ && this.cacheExpiry && now < this.cacheExpiry) {
      return this.productsCache$;
    }

    this.cacheExpiry = now + this.CACHE_DURATION;
    this.productsCache$ = this.http.get<Product[]>('/api/products').pipe(
      shareReplay(1)
    );

    return this.productsCache$;
  }

  invalidateCache(): void {
    this.productsCache$ = null;
    this.cacheExpiry = null;
  }
}
```

**Next.js fetch cache options (after):**

```typescript
// lib/data.ts

// Default: Cached indefinitely until revalidated
export async function getData(): Promise<Data> {
  const response = await fetch(`${process.env.API_URL}/api/data`);
  return response.json();
}

// No caching (always fresh) - equivalent to no-cache
export async function getRealtimeData(): Promise<Data> {
  const response = await fetch(`${process.env.API_URL}/api/realtime`, {
    cache: 'no-store',
  });
  return response.json();
}

// Time-based revalidation (ISR) - revalidate every 60 seconds
export async function getProducts(): Promise<Product[]> {
  const response = await fetch(`${process.env.API_URL}/api/products`, {
    next: { revalidate: 60 },
  });
  return response.json();
}

// Cache with tags for on-demand revalidation
export async function getProduct(id: string): Promise<Product> {
  const response = await fetch(`${process.env.API_URL}/api/products/${id}`, {
    next: { tags: ['products', `product-${id}`] },
  });
  return response.json();
}

// Force cache (useful in dynamic routes)
export async function getStaticContent(): Promise<Content> {
  const response = await fetch(`${process.env.API_URL}/api/content`, {
    cache: 'force-cache',
  });
  return response.json();
}
```

**On-demand revalidation with Server Actions:**

```typescript
// app/actions/revalidate-actions.ts
'use server'

import { revalidatePath, revalidateTag } from 'next/cache';

// Revalidate specific path
export async function revalidateProductsPage() {
  revalidatePath('/products');
}

// Revalidate by tag
export async function revalidateProduct(id: string) {
  revalidateTag(`product-${id}`);
}

// Revalidate all products
export async function revalidateAllProducts() {
  revalidateTag('products');
}

// After mutation, revalidate related data
export async function updateProduct(id: string, data: Partial<Product>) {
  const response = await fetch(`${process.env.API_URL}/api/products/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data),
  });

  if (!response.ok) {
    throw new Error('Failed to update product');
  }

  // Revalidate the specific product and list
  revalidateTag(`product-${id}`);
  revalidatePath('/products');

  return response.json();
}
```

**Route segment configuration for caching:**

```tsx
// app/products/page.tsx

// Force dynamic rendering (no caching)
export const dynamic = 'force-dynamic';

// Or force static rendering
export const dynamic = 'force-static';

// Set revalidation time for entire route
export const revalidate = 60; // seconds

// Or disable revalidation (static forever)
export const revalidate = false;

export default async function ProductsPage() {
  const products = await getProducts();
  return <ProductList products={products} />;
}
```

```tsx
// app/dashboard/page.tsx - Dynamic with no caching
export const dynamic = 'force-dynamic';
export const revalidate = 0;

export default async function DashboardPage() {
  // Always fresh data
  const stats = await getStats();
  return <Dashboard stats={stats} />;
}
```

**API Route caching:**

```typescript
// app/api/products/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  const products = await fetchProducts();

  return NextResponse.json(products, {
    headers: {
      'Cache-Control': 'public, s-maxage=60, stale-while-revalidate=300',
    },
  });
}
```

**On-demand revalidation via API route:**

```typescript
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from 'next/cache';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const { secret, path, tag } = await request.json();

  // Validate secret
  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: 'Invalid secret' }, { status: 401 });
  }

  try {
    if (path) {
      revalidatePath(path);
    }
    if (tag) {
      revalidateTag(tag);
    }

    return NextResponse.json({ revalidated: true, now: Date.now() });
  } catch (error) {
    return NextResponse.json({ error: 'Revalidation failed' }, { status: 500 });
  }
}
```

**Client-side caching with SWR or React Query:**

```tsx
// components/ProductList.tsx
'use client'

import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then(res => res.json());

export function ProductList() {
  const { data, error, isLoading, mutate } = useSWR<Product[]>(
    '/api/products',
    fetcher,
    {
      revalidateOnFocus: true,
      revalidateOnReconnect: true,
      refreshInterval: 60000, // Refresh every minute
    }
  );

  const handleRefresh = () => {
    mutate(); // Manually revalidate
  };

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error loading products</div>;

  return (
    <div>
      <button onClick={handleRefresh}>Refresh</button>
      <ul>
        {data?.map(product => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Mapping:**

| Angular Caching | Next.js Caching |
|-----------------|-----------------|
| Cache interceptor | Extended `fetch` with options |
| `shareReplay(1)` | `cache: 'force-cache'` or default |
| `Cache-Control: no-cache` | `cache: 'no-store'` |
| Custom cache duration | `next: { revalidate: seconds }` |
| Manual cache invalidation | `revalidatePath()` / `revalidateTag()` |
| Cache key by URL | Automatic deduplication |
| Cache with timestamp | `next: { revalidate }` |
| Service-level cache | Fetch-level or route-level config |
| `invalidateCache(pattern)` | `revalidateTag(tag)` |
| HTTP cache headers | `Cache-Control` in Response |
