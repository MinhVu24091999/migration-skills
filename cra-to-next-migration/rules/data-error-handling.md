---
title: Create error.tsx for Error Boundaries
impact: HIGH
impactDescription: Automatic error recovery
tags: data-fetching, errors, error-boundary
---

## Create error.tsx for Error Boundaries

Replace manual try/catch and error states with Next.js's file-based error handling.

**CRA Pattern (before):**

```tsx
// src/pages/Products.tsx
import { useState, useEffect } from 'react'

export default function Products() {
  const [products, setProducts] = useState([])
  const [error, setError] = useState(null)

  useEffect(() => {
    fetch('/api/products')
      .then(res => {
        if (!res.ok) throw new Error('Failed to fetch')
        return res.json()
      })
      .then(setProducts)
      .catch(setError)
  }, [])

  if (error) {
    return (
      <div className="error">
        <h2>Something went wrong</h2>
        <p>{error.message}</p>
        <button onClick={() => window.location.reload()}>
          Try again
        </button>
      </div>
    )
  }

  return <ProductGrid products={products} />
}
```

**Next.js App Router (after):**

```tsx
// app/products/error.tsx
'use client' // Must be a Client Component

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div className="error">
      <h2>Something went wrong</h2>
      <p>{error.message}</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  )
}

// app/products/page.tsx
export default async function Products() {
  const res = await fetch('https://api.example.com/products')

  if (!res.ok) {
    throw new Error('Failed to fetch products')
  }

  const products = await res.json()
  return <ProductGrid products={products} />
}
```

**Error boundaries scope:**

```
app/
├── error.tsx             # Catches errors from all routes
├── products/
│   ├── error.tsx         # Catches only products errors
│   └── page.tsx
└── orders/
    └── page.tsx          # Falls back to root error.tsx
```

**Logging errors:**

```tsx
// app/products/error.tsx
'use client'

import { useEffect } from 'react'

export default function Error({ error, reset }) {
  useEffect(() => {
    // Log to error reporting service
    console.error(error)
  }, [error])

  return (
    <div>
      <h2>Something went wrong</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```
