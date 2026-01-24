---
title: Minimize Client State with RSC
impact: HIGH
impactDescription: Server-first state paradigm shift
tags: state, server-components, rsc, data-fetching
---

## Minimize Client State with RSC

Angular applications typically fetch data on the client. Next.js Server Components enable server-side data fetching, reducing client state complexity.

**Angular Client-Side Data Fetching (before):**

```typescript
// services/product.service.ts
@Injectable({ providedIn: 'root' })
export class ProductService {
  constructor(private http: HttpClient) {}

  getProducts(): Observable<Product[]> {
    return this.http.get<Product[]>('/api/products');
  }

  getProduct(id: string): Observable<Product> {
    return this.http.get<Product>(`/api/products/${id}`);
  }

  getCategories(): Observable<Category[]> {
    return this.http.get<Category[]>('/api/categories');
  }
}
```

```typescript
// components/product-page.component.ts
@Component({
  selector: 'app-product-page',
  template: `
    <div *ngIf="loading" class="loading">Loading...</div>
    <div *ngIf="error" class="error">{{ error }}</div>

    <div *ngIf="!loading && !error">
      <app-categories [categories]="categories$ | async"></app-categories>

      <div class="products">
        <app-product-card
          *ngFor="let product of products$ | async"
          [product]="product">
        </app-product-card>
      </div>

      <app-product-detail
        *ngIf="selectedProduct$ | async as product"
        [product]="product">
      </app-product-detail>
    </div>
  `,
})
export class ProductPageComponent implements OnInit {
  products$!: Observable<Product[]>;
  categories$!: Observable<Category[]>;
  selectedProduct$!: Observable<Product | null>;

  loading = true;
  error: string | null = null;

  constructor(
    private productService: ProductService,
    private route: ActivatedRoute
  ) {}

  ngOnInit() {
    // Multiple client-side requests
    this.categories$ = this.productService.getCategories();
    this.products$ = this.productService.getProducts();

    // Handle selected product from route
    this.selectedProduct$ = this.route.params.pipe(
      switchMap(params =>
        params['id']
          ? this.productService.getProduct(params['id'])
          : of(null)
      )
    );

    // Track loading state
    forkJoin([
      this.productService.getCategories(),
      this.productService.getProducts()
    ]).subscribe({
      next: () => this.loading = false,
      error: (err) => {
        this.loading = false;
        this.error = err.message;
      }
    });
  }
}
```

**Next.js Server Components (after):**

```typescript
// lib/data.ts
// Server-side data fetching functions
import { db } from './db'
import { cache } from 'react'

// Cached data fetching (deduped within request)
export const getProducts = cache(async () => {
  const products = await db.product.findMany({
    orderBy: { createdAt: 'desc' },
  })
  return products
})

export const getProduct = cache(async (id: string) => {
  const product = await db.product.findUnique({
    where: { id },
    include: { category: true, reviews: true },
  })
  return product
})

export const getCategories = cache(async () => {
  const categories = await db.category.findMany({
    orderBy: { name: 'asc' },
  })
  return categories
})

// Parallel data fetching
export async function getProductPageData() {
  const [products, categories] = await Promise.all([
    getProducts(),
    getCategories(),
  ])
  return { products, categories }
}
```

```tsx
// app/products/page.tsx
// Server Component - NO client state needed!
import { getProductPageData } from '@/lib/data'
import Categories from '@/components/Categories'
import ProductCard from '@/components/ProductCard'

export default async function ProductsPage() {
  // Data fetched on server - no loading states needed
  const { products, categories } = await getProductPageData()

  return (
    <div>
      <Categories categories={categories} />

      <div className="grid grid-cols-3 gap-4">
        {products.map((product) => (
          <ProductCard key={product.id} product={product} />
        ))}
      </div>
    </div>
  )
}
```

```tsx
// app/products/[id]/page.tsx
import { getProduct, getCategories } from '@/lib/data'
import { notFound } from 'next/navigation'
import ProductDetail from '@/components/ProductDetail'

interface Props {
  params: Promise<{ id: string }>
}

export default async function ProductDetailPage({ params }: Props) {
  const { id } = await params

  // Parallel fetch
  const [product, categories] = await Promise.all([
    getProduct(id),
    getCategories(),
  ])

  if (!product) {
    notFound()
  }

  return <ProductDetail product={product} categories={categories} />
}
```

```tsx
// components/ProductDetail.tsx
// Server Component - receives data as props
interface ProductDetailProps {
  product: Product
  categories: Category[]
}

export default function ProductDetail({ product, categories }: ProductDetailProps) {
  return (
    <div>
      <h1>{product.name}</h1>
      <p>${product.price}</p>
      <p>Category: {product.category.name}</p>

      <section>
        <h2>Reviews ({product.reviews.length})</h2>
        {product.reviews.map((review) => (
          <div key={review.id}>
            <strong>{review.author}</strong>
            <p>{review.content}</p>
          </div>
        ))}
      </section>

      {/* Only interactive parts need client state */}
      <AddToCartButton productId={product.id} />
    </div>
  )
}
```

```tsx
// components/AddToCartButton.tsx
'use client'

// Small client component for interactivity
import { useCartStore } from '@/stores/cart-store'
import { useTransition } from 'react'

interface AddToCartButtonProps {
  productId: string
}

export default function AddToCartButton({ productId }: AddToCartButtonProps) {
  const [isPending, startTransition] = useTransition()
  const addItem = useCartStore((state) => state.addItem)

  const handleClick = () => {
    startTransition(() => {
      addItem(productId)
    })
  }

  return (
    <button onClick={handleClick} disabled={isPending}>
      {isPending ? 'Adding...' : 'Add to Cart'}
    </button>
  )
}
```

**Streaming with Suspense:**

```tsx
// app/products/page.tsx
import { Suspense } from 'react'
import Categories from '@/components/Categories'
import ProductGrid from '@/components/ProductGrid'
import RecommendedProducts from '@/components/RecommendedProducts'

export default function ProductsPage() {
  return (
    <div>
      {/* Fast data - renders immediately */}
      <Suspense fallback={<CategoriesSkeleton />}>
        <Categories />
      </Suspense>

      {/* Main content - streams in */}
      <Suspense fallback={<ProductGridSkeleton />}>
        <ProductGrid />
      </Suspense>

      {/* Slower data - streams last */}
      <Suspense fallback={<RecommendedSkeleton />}>
        <RecommendedProducts />
      </Suspense>
    </div>
  )
}
```

```tsx
// components/ProductGrid.tsx
// Async Server Component
import { getProducts } from '@/lib/data'

export default async function ProductGrid() {
  const products = await getProducts()

  return (
    <div className="grid grid-cols-3 gap-4">
      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  )
}
```

**Hybrid Pattern - Server Data with Client Interactivity:**

```tsx
// app/products/page.tsx
import { getProducts } from '@/lib/data'
import ProductListClient from '@/components/ProductListClient'

export default async function ProductsPage() {
  // Fetch on server
  const initialProducts = await getProducts()

  // Pass to client component for filtering/sorting
  return <ProductListClient initialProducts={initialProducts} />
}
```

```tsx
// components/ProductListClient.tsx
'use client'

import { useState, useMemo } from 'react'

interface ProductListClientProps {
  initialProducts: Product[]
}

export default function ProductListClient({
  initialProducts,
}: ProductListClientProps) {
  // Client state only for UI interactions
  const [sortBy, setSortBy] = useState<'name' | 'price'>('name')
  const [filterCategory, setFilterCategory] = useState('')

  // Derived state from server data
  const filteredProducts = useMemo(() => {
    let result = initialProducts

    if (filterCategory) {
      result = result.filter((p) => p.category === filterCategory)
    }

    result.sort((a, b) => {
      if (sortBy === 'price') return a.price - b.price
      return a.name.localeCompare(b.name)
    })

    return result
  }, [initialProducts, sortBy, filterCategory])

  return (
    <div>
      <div className="controls">
        <select
          value={sortBy}
          onChange={(e) => setSortBy(e.target.value as 'name' | 'price')}
        >
          <option value="name">Sort by Name</option>
          <option value="price">Sort by Price</option>
        </select>
      </div>

      <div className="grid">
        {filteredProducts.map((product) => (
          <ProductCard key={product.id} product={product} />
        ))}
      </div>
    </div>
  )
}
```

**Mapping:**

| Angular Client State | Next.js Server-First |
|---------------------|---------------------|
| Service with HttpClient | Server function with fetch/db |
| BehaviorSubject for cache | `cache()` from React |
| Loading state (`loading = true`) | Suspense fallback |
| Error state | `error.tsx` boundary |
| `forkJoin` for parallel | `Promise.all()` |
| `async` pipe in template | Await in Server Component |
| All components are client | Most components are server |
| NgRx Store for server data | Props from Server Components |
| Client-side caching | Request deduplication + revalidation |
| Route resolvers | Data fetching in page component |
