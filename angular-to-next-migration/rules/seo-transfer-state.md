---
title: Migrate TransferState to RSC Hydration
impact: HIGH
impactDescription: Automatic state transfer
tags: seo, transfer-state, hydration, rsc
---

## Migrate TransferState to RSC Hydration

Replace Angular's TransferState with React Server Components' automatic data passing.

**Angular TransferState (before):**

```typescript
// product.service.ts
import { Injectable, Inject, PLATFORM_ID } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { TransferState, makeStateKey } from '@angular/platform-browser';
import { isPlatformServer } from '@angular/common';
import { Observable, of } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable({ providedIn: 'root' })
export class ProductService {
  constructor(
    private http: HttpClient,
    private transferState: TransferState,
    @Inject(PLATFORM_ID) private platformId: Object
  ) {}

  getProduct(id: string): Observable<Product> {
    const key = makeStateKey<Product>(`product-${id}`);

    // Check if data exists from server render
    if (this.transferState.hasKey(key)) {
      const product = this.transferState.get(key, null);
      this.transferState.remove(key);
      return of(product!);
    }

    // Fetch data
    return this.http.get<Product>(`/api/products/${id}`).pipe(
      tap(product => {
        // Store for transfer to browser
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(key, product);
        }
      })
    );
  }

  getProducts(): Observable<Product[]> {
    const key = makeStateKey<Product[]>('products');

    if (this.transferState.hasKey(key)) {
      const products = this.transferState.get(key, []);
      this.transferState.remove(key);
      return of(products);
    }

    return this.http.get<Product[]>('/api/products').pipe(
      tap(products => {
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(key, products);
        }
      })
    );
  }
}
```

```typescript
// product.component.ts
@Component({
  selector: 'app-product',
  template: `
    <div *ngIf="product">
      <h1>{{ product.name }}</h1>
      <p>{{ product.description }}</p>
    </div>
    <div *ngIf="!product">Loading...</div>
  `
})
export class ProductComponent implements OnInit {
  product: Product | null = null;

  constructor(
    private productService: ProductService,
    private route: ActivatedRoute
  ) {}

  ngOnInit() {
    const id = this.route.snapshot.params['id'];
    this.productService.getProduct(id).subscribe(product => {
      this.product = product;
    });
  }
}
```

**Next.js Pattern (after) - Server Components:**

```tsx
// app/products/[id]/page.tsx
// Server Component - data flows automatically to client
import { getProduct } from '@/lib/products'
import { notFound } from 'next/navigation'
import { ProductDetails } from '@/components/ProductDetails'

interface Props {
  params: Promise<{ id: string }>
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id)

  if (!product) {
    notFound()
  }

  // Data is automatically serialized and passed to client
  return <ProductDetails product={product} />
}
```

```tsx
// components/ProductDetails.tsx
// Can be Server or Client Component

// As Server Component (default)
interface ProductDetailsProps {
  product: Product
}

export function ProductDetails({ product }: ProductDetailsProps) {
  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </div>
  )
}

// As Client Component (when interactivity needed)
'use client'

import { useState } from 'react'

export function ProductDetails({ product }: ProductDetailsProps) {
  const [quantity, setQuantity] = useState(1)

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <input
        type="number"
        value={quantity}
        onChange={(e) => setQuantity(Number(e.target.value))}
      />
    </div>
  )
}
```

**Data fetching with caching:**

```tsx
// lib/products.ts
import { cache } from 'react'

// Automatic request deduplication with React cache
export const getProduct = cache(async (id: string): Promise<Product | null> => {
  const res = await fetch(`https://api.example.com/products/${id}`, {
    next: { revalidate: 60 } // Cache for 60 seconds
  })

  if (!res.ok) return null
  return res.json()
})

export const getProducts = cache(async (): Promise<Product[]> => {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 60 }
  })
  return res.json()
})
```

**Passing data to Client Components:**

```tsx
// app/products/page.tsx (Server Component)
import { getProducts } from '@/lib/products'
import { ProductList } from '@/components/ProductList'

export default async function ProductsPage() {
  const products = await getProducts()

  // Data automatically serialized when passed to Client Component
  return <ProductList products={products} />
}
```

```tsx
// components/ProductList.tsx (Client Component)
'use client'

import { useState } from 'react'

interface ProductListProps {
  products: Product[] // Received from Server Component
}

export function ProductList({ products }: ProductListProps) {
  const [sortBy, setSortBy] = useState<'name' | 'price'>('name')

  const sorted = [...products].sort((a, b) =>
    sortBy === 'name'
      ? a.name.localeCompare(b.name)
      : a.price - b.price
  )

  return (
    <div>
      <select value={sortBy} onChange={(e) => setSortBy(e.target.value as any)}>
        <option value="name">Name</option>
        <option value="price">Price</option>
      </select>
      <ul>
        {sorted.map(product => (
          <li key={product.id}>{product.name} - ${product.price}</li>
        ))}
      </ul>
    </div>
  )
}
```

**Migration mapping:**

| Angular TransferState | Next.js RSC |
|----------------------|-------------|
| `makeStateKey()` | Not needed |
| `transferState.set()` | Automatic (pass as props) |
| `transferState.get()` | Props from Server Component |
| `transferState.hasKey()` | Not needed |
| `isPlatformServer()` | Server Component (default) |
| Manual hydration logic | Automatic |

**Complex state patterns:**

```tsx
// Server Component with multiple data sources
// app/dashboard/page.tsx
import { getUser } from '@/lib/auth'
import { getStats, getRecentActivity } from '@/lib/dashboard'
import { DashboardClient } from '@/components/DashboardClient'

export default async function DashboardPage() {
  // Parallel data fetching
  const [user, stats, activity] = await Promise.all([
    getUser(),
    getStats(),
    getRecentActivity()
  ])

  // All data passed to client at once
  return (
    <DashboardClient
      user={user}
      stats={stats}
      activity={activity}
    />
  )
}
```

**Benefits:**
- No manual state key management
- Automatic serialization
- No hydration mismatches
- Type-safe data passing
- Request deduplication built-in
