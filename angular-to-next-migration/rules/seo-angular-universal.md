---
title: Migrate Angular Universal to Next.js SSR
impact: HIGH
impactDescription: Built-in server-side rendering
tags: seo, ssr, universal, server-rendering
---

## Migrate Angular Universal to Next.js SSR

Replace Angular Universal setup with Next.js's built-in server-side rendering.

**Angular Universal Setup (before):**

```typescript
// server.ts
import 'zone.js/node';
import { ngExpressEngine } from '@nguniversal/express-engine';
import * as express from 'express';
import { join } from 'path';
import { AppServerModule } from './src/main.server';
import { APP_BASE_HREF } from '@angular/common';
import { existsSync } from 'fs';

export function app(): express.Express {
  const server = express();
  const distFolder = join(process.cwd(), 'dist/my-app/browser');
  const indexHtml = existsSync(join(distFolder, 'index.original.html'))
    ? 'index.original.html' : 'index';

  server.engine('html', ngExpressEngine({
    bootstrap: AppServerModule,
  }));

  server.set('view engine', 'html');
  server.set('views', distFolder);

  server.get('*.*', express.static(distFolder, {
    maxAge: '1y'
  }));

  server.get('*', (req, res) => {
    res.render(indexHtml, {
      req,
      providers: [{ provide: APP_BASE_HREF, useValue: req.baseUrl }]
    });
  });

  return server;
}
```

```typescript
// app.server.module.ts
import { NgModule } from '@angular/core';
import { ServerModule, ServerTransferStateModule } from '@angular/platform-server';
import { AppModule } from './app.module';
import { AppComponent } from './app.component';

@NgModule({
  imports: [
    AppModule,
    ServerModule,
    ServerTransferStateModule,
  ],
  bootstrap: [AppComponent],
})
export class AppServerModule {}
```

```typescript
// main.server.ts
export { AppServerModule } from './app/app.server.module';
```

**Next.js Pattern (after) - Built-in SSR:**

```tsx
// app/page.tsx - Server Component (SSR by default)
import { getProducts } from '@/lib/products'

export default async function HomePage() {
  // This runs on the server
  const products = await getProducts()

  return (
    <main>
      <h1>Our Products</h1>
      <ul>
        {products.map(product => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </main>
  )
}
```

```tsx
// app/products/[id]/page.tsx
import { getProduct } from '@/lib/products'
import { notFound } from 'next/navigation'

interface Props {
  params: Promise<{ id: string }>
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
    </main>
  )
}

// Generate static params for SSG
export async function generateStaticParams() {
  const products = await getAllProducts()

  return products.map(product => ({
    id: product.id,
  }))
}
```

**Data fetching patterns:**

```typescript
// Angular Universal - using TransferState
@Component({...})
export class ProductsComponent implements OnInit {
  products: Product[];

  constructor(
    private http: HttpClient,
    private transferState: TransferState,
    @Inject(PLATFORM_ID) private platformId: Object
  ) {}

  ngOnInit() {
    const key = makeStateKey<Product[]>('products');

    if (this.transferState.hasKey(key)) {
      this.products = this.transferState.get(key, []);
      this.transferState.remove(key);
    } else {
      this.http.get<Product[]>('/api/products').subscribe(data => {
        this.products = data;
        if (isPlatformServer(this.platformId)) {
          this.transferState.set(key, data);
        }
      });
    }
  }
}
```

```tsx
// Next.js - Server Component (automatic)
// app/products/page.tsx
async function getProducts() {
  const res = await fetch('https://api.example.com/products', {
    next: { revalidate: 60 } // Revalidate every 60 seconds
  })
  return res.json()
}

export default async function ProductsPage() {
  const products = await getProducts()

  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  )
}
```

**Migration mapping:**

| Angular Universal | Next.js |
|-------------------|---------|
| `@nguniversal/express-engine` | Built-in (no setup needed) |
| `AppServerModule` | App Router (automatic) |
| `ServerTransferStateModule` | RSC (automatic hydration) |
| `isPlatformServer()` | Server Components |
| `isPlatformBrowser()` | Client Components (`'use client'`) |
| `server.ts` express setup | `next.config.js` |

**Platform detection:**

```typescript
// Angular
import { isPlatformBrowser, isPlatformServer } from '@angular/common';

@Component({...})
export class MyComponent {
  constructor(@Inject(PLATFORM_ID) private platformId: Object) {}

  ngOnInit() {
    if (isPlatformBrowser(this.platformId)) {
      // Browser-only code
      window.localStorage.setItem('key', 'value');
    }
  }
}
```

```tsx
// Next.js - Server vs Client Components

// Server Component (default) - runs on server
// app/page.tsx
export default async function Page() {
  // Server-only code
  const data = await db.query('SELECT * FROM products')
  return <ProductList products={data} />
}

// Client Component - runs on browser
// components/Counter.tsx
'use client'

import { useState, useEffect } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)

  useEffect(() => {
    // Browser-only code
    localStorage.setItem('count', count.toString())
  }, [count])

  return <button onClick={() => setCount(c => c + 1)}>{count}</button>
}
```

**Configuration:**

```js
// next.config.js (minimal setup required)
module.exports = {
  // SSR is enabled by default
  // No additional configuration needed for basic SSR
}
```

**Benefits of Next.js SSR:**
- No additional packages or setup
- Automatic code splitting
- Built-in streaming support
- React Server Components
- Automatic static optimization
- Edge runtime support
