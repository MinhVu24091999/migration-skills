---
title: Migrate Meta Service to Metadata API
impact: HIGH
impactDescription: Server-rendered meta tags
tags: seo, meta, metadata, opengraph
---

## Migrate Meta Service to Metadata API

Replace Angular's Meta service with Next.js's comprehensive Metadata API.

**Angular Meta Service (before):**

```typescript
// seo.service.ts
import { Injectable } from '@angular/core';
import { Meta, Title } from '@angular/platform-browser';

@Injectable({ providedIn: 'root' })
export class SeoService {
  constructor(
    private meta: Meta,
    private title: Title
  ) {}

  updateMetaTags(config: {
    title: string;
    description: string;
    image?: string;
    url?: string;
  }) {
    this.title.setTitle(config.title);

    this.meta.updateTag({ name: 'description', content: config.description });
    this.meta.updateTag({ property: 'og:title', content: config.title });
    this.meta.updateTag({ property: 'og:description', content: config.description });
    this.meta.updateTag({ property: 'og:url', content: config.url || '' });

    if (config.image) {
      this.meta.updateTag({ property: 'og:image', content: config.image });
    }

    // Twitter cards
    this.meta.updateTag({ name: 'twitter:card', content: 'summary_large_image' });
    this.meta.updateTag({ name: 'twitter:title', content: config.title });
    this.meta.updateTag({ name: 'twitter:description', content: config.description });
  }

  addCanonicalUrl(url: string) {
    const link = document.createElement('link');
    link.setAttribute('rel', 'canonical');
    link.setAttribute('href', url);
    document.head.appendChild(link);
  }
}
```

```typescript
// product.component.ts
@Component({...})
export class ProductComponent implements OnInit {
  constructor(private seoService: SeoService) {}

  ngOnInit() {
    this.seoService.updateMetaTags({
      title: 'Product Name | My Store',
      description: 'Amazing product description',
      image: 'https://example.com/product.jpg',
      url: 'https://example.com/products/123'
    });
  }
}
```

**Next.js Pattern (after) - Metadata API:**

```tsx
// app/page.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Home | My Store',
  description: 'Welcome to our store',
  openGraph: {
    title: 'Home | My Store',
    description: 'Welcome to our store',
    url: 'https://example.com',
    siteName: 'My Store',
    images: [
      {
        url: 'https://example.com/og-image.jpg',
        width: 1200,
        height: 630,
        alt: 'My Store',
      },
    ],
    locale: 'en_US',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'Home | My Store',
    description: 'Welcome to our store',
    images: ['https://example.com/twitter-image.jpg'],
  },
  alternates: {
    canonical: 'https://example.com',
  },
}

export default function HomePage() {
  return <main>Welcome</main>
}
```

**Dynamic metadata for products:**

```tsx
// app/products/[id]/page.tsx
import { Metadata } from 'next'
import { getProduct } from '@/lib/products'

interface Props {
  params: Promise<{ id: string }>
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params
  const product = await getProduct(id)

  return {
    title: product.name,
    description: product.description,
    openGraph: {
      title: product.name,
      description: product.description,
      url: `https://example.com/products/${id}`,
      images: [
        {
          url: product.imageUrl,
          width: 800,
          height: 600,
          alt: product.name,
        },
      ],
      type: 'product',
    },
    twitter: {
      card: 'summary_large_image',
      title: product.name,
      description: product.description,
      images: [product.imageUrl],
    },
    alternates: {
      canonical: `https://example.com/products/${id}`,
    },
  }
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id)

  return (
    <main>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </main>
  )
}
```

**Base metadata in layout:**

```tsx
// app/layout.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  metadataBase: new URL('https://example.com'),
  title: {
    default: 'My Store',
    template: '%s | My Store',
  },
  description: 'The best online store',
  keywords: ['shopping', 'store', 'products'],
  authors: [{ name: 'My Store' }],
  creator: 'My Store',
  publisher: 'My Store',
  robots: {
    index: true,
    follow: true,
  },
  openGraph: {
    siteName: 'My Store',
    locale: 'en_US',
    type: 'website',
  },
}
```

**Migration mapping:**

| Angular Meta Service | Next.js Metadata API |
|---------------------|---------------------|
| `meta.updateTag({ name: 'description' })` | `description: '...'` |
| `meta.updateTag({ property: 'og:*' })` | `openGraph: { ... }` |
| `meta.updateTag({ name: 'twitter:*' })` | `twitter: { ... }` |
| `link[rel="canonical"]` | `alternates: { canonical: '...' }` |
| `meta.addTag()` | Object properties |
| `meta.removeTag()` | Automatic (not in metadata = removed) |

**Common metadata fields:**

```tsx
export const metadata: Metadata = {
  // Basic
  title: 'Page Title',
  description: 'Page description',
  keywords: ['keyword1', 'keyword2'],

  // Robots
  robots: {
    index: true,
    follow: true,
    nocache: false,
  },

  // Icons
  icons: {
    icon: '/favicon.ico',
    apple: '/apple-touch-icon.png',
  },

  // Verification
  verification: {
    google: 'google-verification-code',
    yandex: 'yandex-verification-code',
  },

  // Alternate languages
  alternates: {
    canonical: 'https://example.com/page',
    languages: {
      'en-US': 'https://example.com/en/page',
      'es-ES': 'https://example.com/es/page',
    },
  },
}
```
