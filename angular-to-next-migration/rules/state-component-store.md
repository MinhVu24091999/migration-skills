---
title: ComponentStore to Local State
impact: MEDIUM
impactDescription: Component-level state management change
tags: state, component-store, local-state, hooks
---

## ComponentStore to Local State

NgRx ComponentStore provides reactive state for individual components. In React, use `useState`, `useReducer`, or custom hooks for local component state.

**Angular ComponentStore (before):**

```typescript
// components/product-list/product-list.store.ts
import { Injectable } from '@angular/core';
import { ComponentStore } from '@ngrx/component-store';
import { Observable, switchMap, tap, catchError, EMPTY } from 'rxjs';

interface ProductListState {
  products: Product[];
  selectedId: string | null;
  loading: boolean;
  error: string | null;
  filters: {
    category: string;
    minPrice: number;
    maxPrice: number;
  };
}

const initialState: ProductListState = {
  products: [],
  selectedId: null,
  loading: false,
  error: null,
  filters: {
    category: '',
    minPrice: 0,
    maxPrice: Infinity,
  },
};

@Injectable()
export class ProductListStore extends ComponentStore<ProductListState> {
  constructor(private productService: ProductService) {
    super(initialState);
  }

  // Selectors
  readonly products$ = this.select((state) => state.products);
  readonly selectedId$ = this.select((state) => state.selectedId);
  readonly loading$ = this.select((state) => state.loading);
  readonly error$ = this.select((state) => state.error);
  readonly filters$ = this.select((state) => state.filters);

  // Derived selector
  readonly filteredProducts$ = this.select(
    this.products$,
    this.filters$,
    (products, filters) =>
      products.filter(
        (p) =>
          (!filters.category || p.category === filters.category) &&
          p.price >= filters.minPrice &&
          p.price <= filters.maxPrice
      )
  );

  readonly selectedProduct$ = this.select(
    this.products$,
    this.selectedId$,
    (products, id) => products.find((p) => p.id === id) ?? null
  );

  // Updaters
  readonly setLoading = this.updater((state, loading: boolean) => ({
    ...state,
    loading,
  }));

  readonly setError = this.updater((state, error: string | null) => ({
    ...state,
    error,
  }));

  readonly setProducts = this.updater((state, products: Product[]) => ({
    ...state,
    products,
    loading: false,
  }));

  readonly selectProduct = this.updater((state, id: string | null) => ({
    ...state,
    selectedId: id,
  }));

  readonly updateFilters = this.updater(
    (state, filters: Partial<ProductListState['filters']>) => ({
      ...state,
      filters: { ...state.filters, ...filters },
    })
  );

  // Effects
  readonly loadProducts = this.effect((trigger$: Observable<void>) =>
    trigger$.pipe(
      tap(() => this.setLoading(true)),
      switchMap(() =>
        this.productService.getProducts().pipe(
          tap((products) => this.setProducts(products)),
          catchError((error) => {
            this.setError(error.message);
            return EMPTY;
          })
        )
      )
    )
  );
}
```

```typescript
// components/product-list/product-list.component.ts
@Component({
  selector: 'app-product-list',
  templateUrl: './product-list.component.html',
  providers: [ProductListStore], // Component-scoped
})
export class ProductListComponent implements OnInit {
  filteredProducts$ = this.store.filteredProducts$;
  selectedProduct$ = this.store.selectedProduct$;
  loading$ = this.store.loading$;

  constructor(private store: ProductListStore) {}

  ngOnInit() {
    this.store.loadProducts();
  }

  onSelectProduct(id: string) {
    this.store.selectProduct(id);
  }

  onFilterChange(filters: Partial<Filters>) {
    this.store.updateFilters(filters);
  }
}
```

**Next.js Local State with Custom Hook (after):**

```typescript
// hooks/use-product-list.ts
'use client'

import { useState, useEffect, useMemo, useCallback } from 'react'

interface Product {
  id: string
  name: string
  price: number
  category: string
}

interface Filters {
  category: string
  minPrice: number
  maxPrice: number
}

interface UseProductListReturn {
  products: Product[]
  filteredProducts: Product[]
  selectedProduct: Product | null
  loading: boolean
  error: string | null
  filters: Filters
  selectProduct: (id: string | null) => void
  updateFilters: (filters: Partial<Filters>) => void
  refetch: () => void
}

const defaultFilters: Filters = {
  category: '',
  minPrice: 0,
  maxPrice: Infinity,
}

export function useProductList(): UseProductListReturn {
  // State
  const [products, setProducts] = useState<Product[]>([])
  const [selectedId, setSelectedId] = useState<string | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)
  const [filters, setFilters] = useState<Filters>(defaultFilters)

  // Fetch products
  const loadProducts = useCallback(async () => {
    setLoading(true)
    setError(null)

    try {
      const response = await fetch('/api/products')
      if (!response.ok) throw new Error('Failed to fetch products')
      const data = await response.json()
      setProducts(data)
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Unknown error')
    } finally {
      setLoading(false)
    }
  }, [])

  // Load on mount
  useEffect(() => {
    loadProducts()
  }, [loadProducts])

  // Derived state (equivalent to selectors)
  const filteredProducts = useMemo(() => {
    return products.filter(
      (p) =>
        (!filters.category || p.category === filters.category) &&
        p.price >= filters.minPrice &&
        p.price <= filters.maxPrice
    )
  }, [products, filters])

  const selectedProduct = useMemo(() => {
    return products.find((p) => p.id === selectedId) ?? null
  }, [products, selectedId])

  // Actions (equivalent to updaters)
  const selectProduct = useCallback((id: string | null) => {
    setSelectedId(id)
  }, [])

  const updateFilters = useCallback((newFilters: Partial<Filters>) => {
    setFilters((prev) => ({ ...prev, ...newFilters }))
  }, [])

  return {
    products,
    filteredProducts,
    selectedProduct,
    loading,
    error,
    filters,
    selectProduct,
    updateFilters,
    refetch: loadProducts,
  }
}
```

```tsx
// components/ProductList.tsx
'use client'

import { useProductList } from '@/hooks/use-product-list'

export default function ProductList() {
  const {
    filteredProducts,
    selectedProduct,
    loading,
    error,
    filters,
    selectProduct,
    updateFilters,
  } = useProductList()

  if (loading) return <div>Loading products...</div>
  if (error) return <div>Error: {error}</div>

  return (
    <div className="flex gap-4">
      {/* Filters */}
      <aside>
        <h3>Filters</h3>
        <select
          value={filters.category}
          onChange={(e) => updateFilters({ category: e.target.value })}
        >
          <option value="">All Categories</option>
          <option value="electronics">Electronics</option>
          <option value="clothing">Clothing</option>
        </select>

        <input
          type="number"
          placeholder="Min Price"
          value={filters.minPrice || ''}
          onChange={(e) =>
            updateFilters({ minPrice: Number(e.target.value) || 0 })
          }
        />

        <input
          type="number"
          placeholder="Max Price"
          value={filters.maxPrice === Infinity ? '' : filters.maxPrice}
          onChange={(e) =>
            updateFilters({
              maxPrice: Number(e.target.value) || Infinity,
            })
          }
        />
      </aside>

      {/* Product Grid */}
      <main>
        <div className="grid grid-cols-3 gap-4">
          {filteredProducts.map((product) => (
            <div
              key={product.id}
              onClick={() => selectProduct(product.id)}
              className={selectedProduct?.id === product.id ? 'selected' : ''}
            >
              <h4>{product.name}</h4>
              <p>${product.price}</p>
            </div>
          ))}
        </div>
      </main>

      {/* Selected Product Detail */}
      {selectedProduct && (
        <aside>
          <h3>Selected: {selectedProduct.name}</h3>
          <p>Price: ${selectedProduct.price}</p>
          <p>Category: {selectedProduct.category}</p>
          <button onClick={() => selectProduct(null)}>Close</button>
        </aside>
      )}
    </div>
  )
}
```

**Alternative: useReducer for Complex State:**

```typescript
// hooks/use-product-list-reducer.ts
import { useReducer, useEffect, useMemo, useCallback } from 'react'

type Action =
  | { type: 'SET_LOADING'; payload: boolean }
  | { type: 'SET_ERROR'; payload: string | null }
  | { type: 'SET_PRODUCTS'; payload: Product[] }
  | { type: 'SELECT_PRODUCT'; payload: string | null }
  | { type: 'UPDATE_FILTERS'; payload: Partial<Filters> }

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'SET_LOADING':
      return { ...state, loading: action.payload }
    case 'SET_ERROR':
      return { ...state, error: action.payload, loading: false }
    case 'SET_PRODUCTS':
      return { ...state, products: action.payload, loading: false }
    case 'SELECT_PRODUCT':
      return { ...state, selectedId: action.payload }
    case 'UPDATE_FILTERS':
      return { ...state, filters: { ...state.filters, ...action.payload } }
    default:
      return state
  }
}

export function useProductListReducer() {
  const [state, dispatch] = useReducer(reducer, initialState)

  const loadProducts = useCallback(async () => {
    dispatch({ type: 'SET_LOADING', payload: true })
    try {
      const response = await fetch('/api/products')
      const data = await response.json()
      dispatch({ type: 'SET_PRODUCTS', payload: data })
    } catch (err) {
      dispatch({ type: 'SET_ERROR', payload: 'Failed to load' })
    }
  }, [])

  useEffect(() => {
    loadProducts()
  }, [loadProducts])

  // ... rest of the hook
}
```

**Mapping:**

| ComponentStore | React Local State |
|----------------|-------------------|
| `ComponentStore<State>` | Custom hook with `useState`/`useReducer` |
| `this.select()` | `useMemo` for derived state |
| `this.updater()` | `setState` or dispatch function |
| `this.effect()` | `useEffect` + async function |
| `providers: [Store]` | Hook instance per component |
| `this.state$` | Direct state access |
| `patchState()` | Spread update `{ ...prev, ...patch }` |
| `setState()` | `setState` with full state |
| Selector composition | Multiple `useMemo` hooks |
| `tapResponse()` | try/catch in async function |
