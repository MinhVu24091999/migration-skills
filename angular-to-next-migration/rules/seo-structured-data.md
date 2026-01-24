---
title: Migrate JSON-LD Structured Data to Next.js
impact: MEDIUM
impactDescription: SEO structured data implementation
tags: seo, json-ld, structured-data, schema
---

## Migrate JSON-LD Structured Data to Next.js

Replace Angular's JSON-LD implementation with Next.js patterns for structured data.

**Angular JSON-LD (before):**

```typescript
// json-ld.service.ts
import { Injectable, Inject } from '@angular/core';
import { DOCUMENT } from '@angular/common';

@Injectable({ providedIn: 'root' })
export class JsonLdService {
  constructor(@Inject(DOCUMENT) private document: Document) {}

  insertSchema(schema: object, className = 'structured-data') {
    // Remove existing
    const existing = this.document.head.querySelector(`script.${className}`);
    if (existing) {
      existing.remove();
    }

    // Add new
    const script = this.document.createElement('script');
    script.type = 'application/ld+json';
    script.className = className;
    script.text = JSON.stringify(schema);
    this.document.head.appendChild(script);
  }

  removeSchema(className = 'structured-data') {
    const existing = this.document.head.querySelector(`script.${className}`);
    if (existing) {
      existing.remove();
    }
  }
}
```

```typescript
// product.component.ts
@Component({...})
export class ProductComponent implements OnInit, OnDestroy {
  constructor(
    private jsonLdService: JsonLdService,
    private productService: ProductService
  ) {}

  ngOnInit() {
    this.productService.getProduct(this.id).subscribe(product => {
      this.jsonLdService.insertSchema({
        '@context': 'https://schema.org',
        '@type': 'Product',
        name: product.name,
        description: product.description,
        image: product.imageUrl,
        offers: {
          '@type': 'Offer',
          price: product.price,
          priceCurrency: 'USD',
          availability: 'https://schema.org/InStock'
        }
      });
    });
  }

  ngOnDestroy() {
    this.jsonLdService.removeSchema();
  }
}
```

**Next.js Pattern (after) - Script Component:**

```tsx
// app/products/[id]/page.tsx
import Script from 'next/script'
import { getProduct } from '@/lib/products'

interface Props {
  params: Promise<{ id: string }>
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id)

  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: product.name,
    description: product.description,
    image: product.imageUrl,
    offers: {
      '@type': 'Offer',
      price: product.price,
      priceCurrency: 'USD',
      availability: 'https://schema.org/InStock',
    },
  }

  return (
    <>
      <Script
        id="product-jsonld"
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
      />
      <main>
        <h1>{product.name}</h1>
        <p>{product.description}</p>
      </main>
    </>
  )
}
```

**Reusable JSON-LD component:**

```tsx
// components/JsonLd.tsx
interface JsonLdProps {
  data: object
}

export function JsonLd({ data }: JsonLdProps) {
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data) }}
    />
  )
}

// Usage
import { JsonLd } from '@/components/JsonLd'

export default function ProductPage({ product }) {
  return (
    <>
      <JsonLd data={{
        '@context': 'https://schema.org',
        '@type': 'Product',
        name: product.name,
        // ...
      }} />
      <main>{/* content */}</main>
    </>
  )
}
```

**Common schema types:**

```tsx
// lib/structured-data.ts
export function generateProductSchema(product: Product) {
  return {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: product.name,
    description: product.description,
    image: product.images,
    sku: product.sku,
    brand: {
      '@type': 'Brand',
      name: product.brand,
    },
    offers: {
      '@type': 'Offer',
      url: `https://example.com/products/${product.id}`,
      price: product.price,
      priceCurrency: 'USD',
      availability: product.inStock
        ? 'https://schema.org/InStock'
        : 'https://schema.org/OutOfStock',
    },
    aggregateRating: product.rating ? {
      '@type': 'AggregateRating',
      ratingValue: product.rating,
      reviewCount: product.reviewCount,
    } : undefined,
  }
}

export function generateArticleSchema(article: Article) {
  return {
    '@context': 'https://schema.org',
    '@type': 'Article',
    headline: article.title,
    description: article.excerpt,
    image: article.coverImage,
    datePublished: article.publishedAt,
    dateModified: article.updatedAt,
    author: {
      '@type': 'Person',
      name: article.author.name,
      url: article.author.profileUrl,
    },
    publisher: {
      '@type': 'Organization',
      name: 'My Website',
      logo: {
        '@type': 'ImageObject',
        url: 'https://example.com/logo.png',
      },
    },
  }
}

export function generateBreadcrumbSchema(items: { name: string; url: string }[]) {
  return {
    '@context': 'https://schema.org',
    '@type': 'BreadcrumbList',
    itemListElement: items.map((item, index) => ({
      '@type': 'ListItem',
      position: index + 1,
      name: item.name,
      item: item.url,
    })),
  }
}

export function generateOrganizationSchema() {
  return {
    '@context': 'https://schema.org',
    '@type': 'Organization',
    name: 'My Company',
    url: 'https://example.com',
    logo: 'https://example.com/logo.png',
    sameAs: [
      'https://twitter.com/mycompany',
      'https://facebook.com/mycompany',
      'https://linkedin.com/company/mycompany',
    ],
    contactPoint: {
      '@type': 'ContactPoint',
      telephone: '+1-800-555-1234',
      contactType: 'customer service',
    },
  }
}
```

**Multiple schemas on a page:**

```tsx
// app/products/[id]/page.tsx
import { JsonLd } from '@/components/JsonLd'
import {
  generateProductSchema,
  generateBreadcrumbSchema,
  generateOrganizationSchema
} from '@/lib/structured-data'

export default async function ProductPage({ params }) {
  const { id } = await params
  const product = await getProduct(id)

  const breadcrumbs = [
    { name: 'Home', url: 'https://example.com' },
    { name: 'Products', url: 'https://example.com/products' },
    { name: product.name, url: `https://example.com/products/${id}` },
  ]

  return (
    <>
      <JsonLd data={generateProductSchema(product)} />
      <JsonLd data={generateBreadcrumbSchema(breadcrumbs)} />
      <JsonLd data={generateOrganizationSchema()} />
      <main>
        {/* content */}
      </main>
    </>
  )
}
```

**Layout-level schema:**

```tsx
// app/layout.tsx
import { JsonLd } from '@/components/JsonLd'
import { generateOrganizationSchema } from '@/lib/structured-data'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <JsonLd data={generateOrganizationSchema()} />
        {children}
      </body>
    </html>
  )
}
```

**Migration mapping:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| Service injection | Utility functions |
| `document.createElement` | `<script>` JSX element |
| `ngOnInit` insertion | Component render |
| `ngOnDestroy` cleanup | Automatic (component unmount) |
| DOM manipulation | Declarative JSX |
