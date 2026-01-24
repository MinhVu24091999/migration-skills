---
title: Migrate Title Service to Metadata API
impact: HIGH
impactDescription: Server-rendered page titles
tags: seo, title, metadata, head
---

## Migrate Title Service to Metadata API

Replace Angular's Title service with Next.js's Metadata API for server-rendered page titles.

**Angular Title Service (before):**

```typescript
// app.component.ts
import { Component, OnInit } from '@angular/core';
import { Title } from '@angular/platform-browser';
import { Router, NavigationEnd } from '@angular/router';
import { filter } from 'rxjs/operators';

@Component({
  selector: 'app-root',
  template: '<router-outlet></router-outlet>'
})
export class AppComponent implements OnInit {
  constructor(
    private titleService: Title,
    private router: Router
  ) {}

  ngOnInit() {
    this.router.events.pipe(
      filter(event => event instanceof NavigationEnd)
    ).subscribe(() => {
      // Title set by route data or component
    });
  }
}
```

```typescript
// home.component.ts
import { Component, OnInit } from '@angular/core';
import { Title } from '@angular/platform-browser';

@Component({
  selector: 'app-home',
  template: '<h1>Welcome Home</h1>'
})
export class HomeComponent implements OnInit {
  constructor(private titleService: Title) {}

  ngOnInit() {
    this.titleService.setTitle('Home | My App');
  }
}
```

```typescript
// Using route data
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'about',
    component: AboutComponent,
    data: { title: 'About Us | My App' }
  }
];

// title-strategy.service.ts
@Injectable()
export class CustomTitleStrategy extends TitleStrategy {
  constructor(private title: Title) {
    super();
  }

  updateTitle(snapshot: RouterStateSnapshot) {
    const title = this.buildTitle(snapshot);
    if (title) {
      this.title.setTitle(title);
    }
  }
}
```

**Next.js Pattern (after) - Static Metadata:**

```tsx
// app/page.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Home | My App',
}

export default function HomePage() {
  return <h1>Welcome Home</h1>
}
```

```tsx
// app/about/page.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'About Us | My App',
}

export default function AboutPage() {
  return <h1>About Us</h1>
}
```

**Template-based titles:**

```tsx
// app/layout.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: {
    default: 'My App',
    template: '%s | My App', // %s replaced by page title
  },
}

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

```tsx
// app/about/page.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'About Us', // Becomes "About Us | My App"
}

export default function AboutPage() {
  return <h1>About Us</h1>
}
```

**Dynamic titles:**

```typescript
// Angular
@Component({...})
export class ProductComponent implements OnInit {
  product: Product;

  constructor(
    private titleService: Title,
    private route: ActivatedRoute,
    private productService: ProductService
  ) {}

  ngOnInit() {
    const id = this.route.snapshot.params['id'];
    this.productService.getProduct(id).subscribe(product => {
      this.product = product;
      this.titleService.setTitle(`${product.name} | My App`);
    });
  }
}
```

```tsx
// Next.js - app/products/[id]/page.tsx
import { Metadata } from 'next'
import { getProduct } from '@/lib/products'

interface Props {
  params: Promise<{ id: string }>
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params
  const product = await getProduct(id)

  return {
    title: product.name, // Uses template from layout
  }
}

export default async function ProductPage({ params }: Props) {
  const { id } = await params
  const product = await getProduct(id)

  return <h1>{product.name}</h1>
}
```

**Migration mapping:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| `Title.setTitle()` | `export const metadata` |
| Route data title | Page-level metadata export |
| `TitleStrategy` | `title.template` in layout |
| Dynamic titles | `generateMetadata()` function |
| `ngOnInit` title set | Static or `generateMetadata` |

**Nested layouts with titles:**

```tsx
// app/blog/layout.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: {
    default: 'Blog',
    template: '%s | Blog | My App',
  },
}

// app/blog/[slug]/page.tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug)
  return {
    title: post.title, // "Post Title | Blog | My App"
  }
}
```

**Benefits:**
- Server-rendered titles (SEO-friendly)
- Type-safe with TypeScript
- Template inheritance through layouts
- No client-side JavaScript needed
- Automatic deduplication
