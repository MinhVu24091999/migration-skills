---
title: NgRx Effects to Server Actions and Hooks
impact: HIGH
impactDescription: Side effect handling paradigm change
tags: state, ngrx, effects, server-actions, hooks
---

## NgRx Effects to Server Actions and Hooks

NgRx Effects handle side effects using RxJS observables. In Next.js, use Server Actions for mutations and custom hooks for data fetching.

**Angular NgRx Effects (before):**

```typescript
// store/products/products.effects.ts
import { Injectable } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { of } from 'rxjs';
import { map, mergeMap, catchError, switchMap, withLatestFrom, debounceTime } from 'rxjs/operators';
import { Store } from '@ngrx/store';
import * as ProductActions from './products.actions';
import { ProductService } from '../../services/product.service';
import { selectCurrentPage } from './products.selectors';

@Injectable()
export class ProductEffects {
  loadProducts$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.loadProducts),
      switchMap(({ page, filters }) =>
        this.productService.getProducts(page, filters).pipe(
          map((response) =>
            ProductActions.loadProductsSuccess({
              products: response.data,
              total: response.total,
            })
          ),
          catchError((error) =>
            of(ProductActions.loadProductsFailure({ error: error.message }))
          )
        )
      )
    )
  );

  loadProductDetails$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.loadProductDetails),
      mergeMap(({ id }) =>
        this.productService.getProduct(id).pipe(
          map((product) => ProductActions.loadProductDetailsSuccess({ product })),
          catchError((error) =>
            of(ProductActions.loadProductDetailsFailure({ error: error.message }))
          )
        )
      )
    )
  );

  createProduct$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.createProduct),
      mergeMap(({ product }) =>
        this.productService.createProduct(product).pipe(
          map((newProduct) => ProductActions.createProductSuccess({ product: newProduct })),
          catchError((error) =>
            of(ProductActions.createProductFailure({ error: error.message }))
          )
        )
      )
    )
  );

  // Effect with store state access
  refreshAfterCreate$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.createProductSuccess),
      withLatestFrom(this.store.select(selectCurrentPage)),
      map(([_, page]) => ProductActions.loadProducts({ page, filters: {} }))
    )
  );

  // Debounced search effect
  searchProducts$ = createEffect(() =>
    this.actions$.pipe(
      ofType(ProductActions.searchProducts),
      debounceTime(300),
      switchMap(({ query }) =>
        this.productService.searchProducts(query).pipe(
          map((products) => ProductActions.searchProductsSuccess({ products })),
          catchError((error) =>
            of(ProductActions.searchProductsFailure({ error: error.message }))
          )
        )
      )
    )
  );

  constructor(
    private actions$: Actions,
    private productService: ProductService,
    private store: Store
  ) {}
}
```

**Next.js Server Actions and Hooks (after):**

```typescript
// actions/products.ts
'use server'

import { revalidatePath } from 'next/cache'
import { db } from '@/lib/db'

export async function createProduct(formData: FormData) {
  const name = formData.get('name') as string
  const price = parseFloat(formData.get('price') as string)
  const description = formData.get('description') as string

  try {
    const product = await db.product.create({
      data: { name, price, description },
    })

    revalidatePath('/products')
    return { success: true, product }
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Failed to create product',
    }
  }
}

export async function updateProduct(id: string, formData: FormData) {
  const name = formData.get('name') as string
  const price = parseFloat(formData.get('price') as string)

  try {
    const product = await db.product.update({
      where: { id },
      data: { name, price },
    })

    revalidatePath('/products')
    revalidatePath(`/products/${id}`)
    return { success: true, product }
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Failed to update product',
    }
  }
}

export async function deleteProduct(id: string) {
  try {
    await db.product.delete({ where: { id } })
    revalidatePath('/products')
    return { success: true }
  } catch (error) {
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Failed to delete product',
    }
  }
}
```

```typescript
// hooks/use-products.ts
'use client'

import { useState, useEffect, useCallback } from 'react'
import { useDebounce } from './use-debounce'

interface Product {
  id: string
  name: string
  price: number
}

interface UseProductsOptions {
  page?: number
  filters?: Record<string, string>
}

export function useProducts({ page = 1, filters = {} }: UseProductsOptions = {}) {
  const [products, setProducts] = useState<Product[]>([])
  const [total, setTotal] = useState(0)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)

  const fetchProducts = useCallback(async () => {
    setLoading(true)
    setError(null)

    try {
      const params = new URLSearchParams({
        page: page.toString(),
        ...filters,
      })
      const response = await fetch(`/api/products?${params}`)
      if (!response.ok) throw new Error('Failed to fetch products')

      const data = await response.json()
      setProducts(data.products)
      setTotal(data.total)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
    } finally {
      setLoading(false)
    }
  }, [page, filters])

  useEffect(() => {
    fetchProducts()
  }, [fetchProducts])

  return { products, total, loading, error, refetch: fetchProducts }
}

// Debounced search hook (equivalent to debounced effect)
export function useProductSearch(query: string) {
  const [results, setResults] = useState<Product[]>([])
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  const debouncedQuery = useDebounce(query, 300)

  useEffect(() => {
    if (!debouncedQuery) {
      setResults([])
      return
    }

    const searchProducts = async () => {
      setLoading(true)
      setError(null)

      try {
        const response = await fetch(
          `/api/products/search?q=${encodeURIComponent(debouncedQuery)}`
        )
        if (!response.ok) throw new Error('Search failed')

        const data = await response.json()
        setResults(data.products)
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Search error')
      } finally {
        setLoading(false)
      }
    }

    searchProducts()
  }, [debouncedQuery])

  return { results, loading, error }
}
```

```tsx
// components/ProductList.tsx
'use client'

import { useProducts } from '@/hooks/use-products'
import { createProduct, deleteProduct } from '@/actions/products'
import { useTransition } from 'react'

export default function ProductList() {
  const [isPending, startTransition] = useTransition()
  const { products, loading, error, refetch } = useProducts({ page: 1 })

  const handleCreate = async (formData: FormData) => {
    startTransition(async () => {
      const result = await createProduct(formData)
      if (result.success) {
        refetch() // Refresh list after create
      }
    })
  }

  const handleDelete = async (id: string) => {
    startTransition(async () => {
      await deleteProduct(id)
      refetch()
    })
  }

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>

  return (
    <div>
      <form action={handleCreate}>
        <input name="name" placeholder="Product name" required />
        <input name="price" type="number" placeholder="Price" required />
        <button type="submit" disabled={isPending}>
          {isPending ? 'Creating...' : 'Add Product'}
        </button>
      </form>

      <ul>
        {products.map((product) => (
          <li key={product.id}>
            {product.name} - ${product.price}
            <button
              onClick={() => handleDelete(product.id)}
              disabled={isPending}
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

**Mapping:**

| NgRx Effects Pattern | Next.js Equivalent |
|---------------------|-------------------|
| `createEffect()` | Server Action or custom hook |
| `ofType(action)` | Function call triggers effect |
| `switchMap()` | `async/await` with state |
| `mergeMap()` | Multiple `async/await` calls |
| `catchError()` | `try/catch` block |
| `withLatestFrom(store)` | Access Zustand `get()` or hook state |
| `debounceTime()` | `useDebounce` hook |
| `tap()` for side effects | Code after `await` |
| Effect dispatching action | Call another action or `revalidatePath` |
| `concatMap()` (sequential) | Sequential `await` calls |
