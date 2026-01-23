---
title: Create loading.tsx for Loading States
impact: HIGH
impactDescription: Automatic loading UI
tags: data-fetching, loading, suspense, ui
---

## Create loading.tsx for Loading States

Replace manual loading state management with Next.js's file-based loading UI.

**CRA Pattern (before):**

```tsx
// src/pages/Products.tsx
import { useState, useEffect } from 'react'
import Skeleton from './Skeleton'

export default function Products() {
  const [products, setProducts] = useState([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch('/api/products')
      .then(res => res.json())
      .then(setProducts)
      .finally(() => setLoading(false))
  }, [])

  if (loading) {
    return (
      <div className="grid">
        {[1,2,3,4].map(i => <Skeleton key={i} />)}
      </div>
    )
  }

  return <ProductGrid products={products} />
}
```

**Next.js App Router (after):**

```tsx
// app/products/loading.tsx
export default function Loading() {
  return (
    <div className="grid">
      {[1,2,3,4].map(i => <ProductSkeleton key={i} />)}
    </div>
  )
}

// app/products/page.tsx
export default async function Products() {
  const products = await fetchProducts()
  return <ProductGrid products={products} />
}
```

**Nested loading states:**

```
app/
├── loading.tsx           # Global loading
├── products/
│   ├── loading.tsx       # Products section loading
│   └── page.tsx
└── orders/
    ├── loading.tsx       # Orders section loading
    └── page.tsx
```

**Shared skeleton component:**

```tsx
// components/skeletons.tsx
export function ProductSkeleton() {
  return (
    <div className="animate-pulse">
      <div className="bg-gray-200 h-48 rounded" />
      <div className="bg-gray-200 h-4 mt-2 rounded w-3/4" />
      <div className="bg-gray-200 h-4 mt-1 rounded w-1/2" />
    </div>
  )
}

// app/products/loading.tsx
import { ProductSkeleton } from '@/components/skeletons'

export default function Loading() {
  return (
    <div className="grid grid-cols-4 gap-4">
      {Array.from({ length: 8 }).map((_, i) => (
        <ProductSkeleton key={i} />
      ))}
    </div>
  )
}
```
