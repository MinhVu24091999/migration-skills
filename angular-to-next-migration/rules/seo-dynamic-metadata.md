---
title: Migrate Dynamic Titles to generateMetadata
impact: HIGH
impactDescription: Async metadata generation
tags: seo, metadata, dynamic, generateMetadata
---

## Migrate Dynamic Titles to generateMetadata

Replace Angular's dynamic title/meta updates with Next.js's `generateMetadata` function.

**Angular Dynamic Metadata (before):**

```typescript
// product.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { Title, Meta } from '@angular/platform-browser';
import { Subject } from 'rxjs';
import { takeUntil, switchMap } from 'rxjs/operators';

@Component({
  selector: 'app-product',
  templateUrl: './product.component.html'
})
export class ProductComponent implements OnInit, OnDestroy {
  product: Product;
  private destroy$ = new Subject<void>();

  constructor(
    private route: ActivatedRoute,
    private titleService: Title,
    private metaService: Meta,
    private productService: ProductService
  ) {}

  ngOnInit() {
    this.route.params.pipe(
      takeUntil(this.destroy$),
      switchMap(params => this.productService.getProduct(params['id']))
    ).subscribe(product => {
      this.product = product;
      this.updateMeta(product);
    });
  }

  private updateMeta(product: Product) {
    this.titleService.setTitle(`${product.name} | My Store`);
    this.metaService.updateTag({
      name: 'description',
      content: product.description
    });
    this.metaService.updateTag({
      property: 'og:title',
      content: product.name
    });
    this.metaService.updateTag({
      property: 'og:image',
      content: product.imageUrl
    });
    this.metaService.updateTag({
      property: 'og:type',
      content: 'product'
    });
    this.metaService.updateTag({
      property: 'product:price:amount',
      content: product.price.toString()
    });
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

**Next.js Pattern (after) - generateMetadata:**

```tsx
// app/products/[id]/page.tsx
import { Metadata } from 'next'
import { notFound } from 'next/navigation'
import { getProduct } from '@/lib/products'

interface Props {
  params: Promise<{ id: string }>
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params
  const product = await getProduct(id)

  if (!product) {
    return {
      title: 'Product Not Found',
    }
  }

  return {
    title: product.name,
    description: product.description,
    openGraph: {
      title: product.name,
      description: product.description,
      images: [
        {
          url: product.imageUrl,
          width: 800,
          height: 600,
          alt: product.name,
        },
      ],
      type: 'website',
    },
    other: {
      'product:price:amount': product.price.toString(),
      'product:price:currency': 'USD',
    },
  }
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id)

  if (!product) {
    notFound()
  }

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <p>${product.price}</p>
    </main>
  )
}
```

**With search params:**

```typescript
// Angular - dynamic from query params
@Component({...})
export class SearchComponent implements OnInit {
  constructor(
    private route: ActivatedRoute,
    private titleService: Title
  ) {}

  ngOnInit() {
    this.route.queryParams.subscribe(params => {
      const query = params['q'] || '';
      this.titleService.setTitle(`Search: ${query} | My Store`);
    });
  }
}
```

```tsx
// Next.js - app/search/page.tsx
import { Metadata } from 'next'

interface Props {
  searchParams: Promise<{ q?: string }>
}

export async function generateMetadata({
  searchParams
}: Props): Promise<Metadata> {
  const { q } = await searchParams
  const query = q || ''

  return {
    title: query ? `Search: ${query}` : 'Search',
    description: query
      ? `Search results for "${query}"`
      : 'Search our products',
    robots: {
      index: false, // Don't index search pages
      follow: true,
    },
  }
}

export default async function SearchPage({ searchParams }: Props) {
  const { q } = await searchParams
  // ... search implementation
}
```

**Blog post with full metadata:**

```tsx
// app/blog/[slug]/page.tsx
import { Metadata } from 'next'
import { getPost, getAuthor } from '@/lib/blog'

interface Props {
  params: Promise<{ slug: string }>
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params
  const post = await getPost(slug)

  if (!post) {
    return { title: 'Post Not Found' }
  }

  const author = await getAuthor(post.authorId)

  return {
    title: post.title,
    description: post.excerpt,
    authors: [{ name: author.name, url: author.profileUrl }],
    openGraph: {
      title: post.title,
      description: post.excerpt,
      type: 'article',
      publishedTime: post.publishedAt,
      modifiedTime: post.updatedAt,
      authors: [author.name],
      images: [
        {
          url: post.coverImage,
          width: 1200,
          height: 630,
          alt: post.title,
        },
      ],
      tags: post.tags,
    },
    twitter: {
      card: 'summary_large_image',
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
      creator: author.twitterHandle,
    },
    alternates: {
      canonical: `https://example.com/blog/${slug}`,
    },
  }
}
```

**Request deduplication:**

```tsx
// Data fetched in generateMetadata is automatically cached
// and reused in the page component

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params
  const product = await getProduct(id) // Cached
  return { title: product.name }
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id) // Reuses cached data
  return <ProductDisplay product={product} />
}
```

**Migration patterns:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| `ngOnInit` + service call | `generateMetadata` async function |
| Route params subscription | `params` argument |
| Query params subscription | `searchParams` argument |
| `switchMap` for data fetch | Direct `await` |
| Component lifecycle | Function export |
