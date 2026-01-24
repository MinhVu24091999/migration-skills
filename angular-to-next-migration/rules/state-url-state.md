---
title: Router State to URL Params
impact: MEDIUM
impactDescription: URL-based state management approach
tags: state, router, url-params, searchParams
---

## Router State to URL Params

Angular manages URL state through Router and ActivatedRoute. Next.js uses `useSearchParams`, `useParams`, and `useRouter` hooks for URL state.

**Angular Router State (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'products',
    component: ProductListComponent,
    // Query params handled in component
  },
  {
    path: 'products/:id',
    component: ProductDetailComponent,
    data: { title: 'Product Details' },
  },
];
```

```typescript
// components/product-list.component.ts
@Component({...})
export class ProductListComponent implements OnInit, OnDestroy {
  products$!: Observable<Product[]>;

  // Current filter state from URL
  currentFilters: Filters = {
    category: '',
    minPrice: 0,
    maxPrice: 1000,
    sort: 'name',
    page: 1,
  };

  private destroy$ = new Subject<void>();

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private productService: ProductService
  ) {}

  ngOnInit() {
    // Subscribe to query param changes
    this.route.queryParams
      .pipe(takeUntil(this.destroy$))
      .subscribe((params) => {
        this.currentFilters = {
          category: params['category'] || '',
          minPrice: params['minPrice'] ? +params['minPrice'] : 0,
          maxPrice: params['maxPrice'] ? +params['maxPrice'] : 1000,
          sort: params['sort'] || 'name',
          page: params['page'] ? +params['page'] : 1,
        };
        this.loadProducts();
      });
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }

  loadProducts() {
    this.products$ = this.productService.getProducts(this.currentFilters);
  }

  onFilterChange(filters: Partial<Filters>) {
    // Update URL with new filters (triggers reload via subscription)
    this.router.navigate([], {
      relativeTo: this.route,
      queryParams: { ...this.currentFilters, ...filters, page: 1 },
      queryParamsHandling: 'merge',
    });
  }

  onPageChange(page: number) {
    this.router.navigate([], {
      relativeTo: this.route,
      queryParams: { page },
      queryParamsHandling: 'merge',
    });
  }

  onSortChange(sort: string) {
    this.router.navigate([], {
      relativeTo: this.route,
      queryParams: { sort },
      queryParamsHandling: 'merge',
    });
  }
}
```

```typescript
// components/product-detail.component.ts
@Component({...})
export class ProductDetailComponent implements OnInit {
  product$!: Observable<Product>;
  routeData$!: Observable<Data>;

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private productService: ProductService
  ) {}

  ngOnInit() {
    // Get route params
    this.product$ = this.route.params.pipe(
      switchMap((params) => this.productService.getProduct(params['id']))
    );

    // Get route data
    this.routeData$ = this.route.data;
  }

  goBack() {
    this.router.navigate(['/products'], {
      queryParamsHandling: 'preserve',
    });
  }
}
```

**Next.js URL State (after):**

```tsx
// app/products/page.tsx
import { Suspense } from 'react'
import ProductList from '@/components/ProductList'
import ProductFilters from '@/components/ProductFilters'

interface ProductsPageProps {
  searchParams: Promise<{
    category?: string
    minPrice?: string
    maxPrice?: string
    sort?: string
    page?: string
  }>
}

export default async function ProductsPage({ searchParams }: ProductsPageProps) {
  const params = await searchParams

  // Parse search params with defaults
  const filters = {
    category: params.category || '',
    minPrice: params.minPrice ? parseInt(params.minPrice) : 0,
    maxPrice: params.maxPrice ? parseInt(params.maxPrice) : 1000,
    sort: params.sort || 'name',
    page: params.page ? parseInt(params.page) : 1,
  }

  return (
    <div>
      <h1>Products</h1>
      <Suspense fallback={<div>Loading filters...</div>}>
        <ProductFilters currentFilters={filters} />
      </Suspense>
      <Suspense fallback={<div>Loading products...</div>}>
        <ProductList filters={filters} />
      </Suspense>
    </div>
  )
}
```

```tsx
// components/ProductFilters.tsx
'use client'

import { useRouter, useSearchParams, usePathname } from 'next/navigation'
import { useCallback } from 'react'

interface Filters {
  category: string
  minPrice: number
  maxPrice: number
  sort: string
  page: number
}

interface ProductFiltersProps {
  currentFilters: Filters
}

export default function ProductFilters({ currentFilters }: ProductFiltersProps) {
  const router = useRouter()
  const pathname = usePathname()
  const searchParams = useSearchParams()

  // Create query string helper
  const createQueryString = useCallback(
    (updates: Record<string, string | number | null>) => {
      const params = new URLSearchParams(searchParams.toString())

      Object.entries(updates).forEach(([key, value]) => {
        if (value === null || value === '') {
          params.delete(key)
        } else {
          params.set(key, value.toString())
        }
      })

      return params.toString()
    },
    [searchParams]
  )

  const updateFilters = (updates: Partial<Filters>) => {
    // Reset page when filters change
    const queryString = createQueryString({ ...updates, page: 1 })
    router.push(`${pathname}?${queryString}`)
  }

  const updatePage = (page: number) => {
    const queryString = createQueryString({ page })
    router.push(`${pathname}?${queryString}`)
  }

  const updateSort = (sort: string) => {
    const queryString = createQueryString({ sort })
    router.push(`${pathname}?${queryString}`)
  }

  return (
    <div className="filters">
      <select
        value={currentFilters.category}
        onChange={(e) => updateFilters({ category: e.target.value })}
      >
        <option value="">All Categories</option>
        <option value="electronics">Electronics</option>
        <option value="clothing">Clothing</option>
      </select>

      <input
        type="number"
        placeholder="Min Price"
        value={currentFilters.minPrice || ''}
        onChange={(e) =>
          updateFilters({ minPrice: parseInt(e.target.value) || 0 })
        }
      />

      <input
        type="number"
        placeholder="Max Price"
        value={currentFilters.maxPrice}
        onChange={(e) =>
          updateFilters({ maxPrice: parseInt(e.target.value) || 1000 })
        }
      />

      <select
        value={currentFilters.sort}
        onChange={(e) => updateSort(e.target.value)}
      >
        <option value="name">Name</option>
        <option value="price">Price</option>
        <option value="date">Date</option>
      </select>

      {/* Pagination */}
      <div className="pagination">
        <button
          onClick={() => updatePage(currentFilters.page - 1)}
          disabled={currentFilters.page <= 1}
        >
          Previous
        </button>
        <span>Page {currentFilters.page}</span>
        <button onClick={() => updatePage(currentFilters.page + 1)}>
          Next
        </button>
      </div>
    </div>
  )
}
```

```tsx
// app/products/[id]/page.tsx
import { notFound } from 'next/navigation'
import { getProduct } from '@/lib/products'
import BackButton from '@/components/BackButton'

interface ProductDetailPageProps {
  params: Promise<{ id: string }>
}

// Static metadata (equivalent to route data)
export const metadata = {
  title: 'Product Details',
}

// Or dynamic metadata
export async function generateMetadata({ params }: ProductDetailPageProps) {
  const { id } = await params
  const product = await getProduct(id)
  return { title: product?.name || 'Product Details' }
}

export default async function ProductDetailPage({ params }: ProductDetailPageProps) {
  const { id } = await params
  const product = await getProduct(id)

  if (!product) {
    notFound()
  }

  return (
    <div>
      <BackButton />
      <h1>{product.name}</h1>
      <p>${product.price}</p>
      <p>{product.description}</p>
    </div>
  )
}
```

```tsx
// components/BackButton.tsx
'use client'

import { useRouter, useSearchParams } from 'next/navigation'

export default function BackButton() {
  const router = useRouter()
  const searchParams = useSearchParams()

  const goBack = () => {
    // Preserve query params when going back
    const params = searchParams.toString()
    router.push(`/products${params ? `?${params}` : ''}`)
  }

  return <button onClick={goBack}>Back to Products</button>
}
```

**Custom Hook for URL State:**

```tsx
// hooks/use-query-state.ts
'use client'

import { useRouter, useSearchParams, usePathname } from 'next/navigation'
import { useCallback } from 'react'

export function useQueryState<T extends Record<string, string | number | null>>(
  defaultValues: T
) {
  const router = useRouter()
  const pathname = usePathname()
  const searchParams = useSearchParams()

  // Get current values from URL with defaults
  const values = Object.keys(defaultValues).reduce((acc, key) => {
    const urlValue = searchParams.get(key)
    const defaultValue = defaultValues[key]

    if (urlValue === null) {
      acc[key] = defaultValue
    } else if (typeof defaultValue === 'number') {
      acc[key] = parseInt(urlValue) || defaultValue
    } else {
      acc[key] = urlValue
    }
    return acc
  }, {} as Record<string, string | number | null>) as T

  // Update URL with new values
  const setValues = useCallback(
    (updates: Partial<T>) => {
      const params = new URLSearchParams(searchParams.toString())

      Object.entries(updates).forEach(([key, value]) => {
        if (value === null || value === '' || value === defaultValues[key]) {
          params.delete(key)
        } else {
          params.set(key, value.toString())
        }
      })

      const queryString = params.toString()
      router.push(`${pathname}${queryString ? `?${queryString}` : ''}`)
    },
    [router, pathname, searchParams, defaultValues]
  )

  return [values, setValues] as const
}
```

**Mapping:**

| Angular Router State | Next.js URL State |
|---------------------|-------------------|
| `ActivatedRoute.queryParams` | `useSearchParams()` hook |
| `ActivatedRoute.params` | `params` prop or `useParams()` |
| `ActivatedRoute.data` | `metadata` export or props |
| `Router.navigate()` | `router.push()` |
| `queryParamsHandling: 'merge'` | Manual URLSearchParams merge |
| `queryParamsHandling: 'preserve'` | Pass searchParams to new route |
| `Router.navigate([], { relativeTo })` | `router.push(pathname + query)` |
| Subscribe to param changes | Component re-renders with new props |
| `paramMap.get('id')` | `params.id` or `searchParams.get('id')` |
| Route resolver | Server Component data fetching |
