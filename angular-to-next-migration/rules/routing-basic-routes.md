---
title: RouterModule.forRoot to File-Based Routes
impact: CRITICAL
impactDescription: Fundamental routing architecture change
tags: routing, file-based, app-router, migration
---

## RouterModule.forRoot to File-Based Routes

Angular defines routes in a routing module. Next.js uses file-system based routing where folders define routes.

**Angular Routing Module (before):**

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

import { HomeComponent } from './home/home.component';
import { AboutComponent } from './about/about.component';
import { UsersComponent } from './users/users.component';
import { ContactComponent } from './contact/contact.component';

const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'users', component: UsersComponent },
  { path: 'contact', component: ContactComponent },
  { path: '**', redirectTo: '' }  // Catch-all
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }

// app.component.html
// <nav>
//   <a routerLink="/">Home</a>
//   <a routerLink="/about">About</a>
//   <a routerLink="/users">Users</a>
//   <a routerLink="/contact">Contact</a>
// </nav>
// <router-outlet></router-outlet>
```

**Next.js File-Based Routes (after):**

```
app/
├── layout.tsx          # Root layout with navigation
├── page.tsx            # Home page (/)
├── about/
│   └── page.tsx        # About page (/about)
├── users/
│   └── page.tsx        # Users page (/users)
├── contact/
│   └── page.tsx        # Contact page (/contact)
└── not-found.tsx       # 404 page (catch-all)
```

```tsx
// app/layout.tsx
import Link from 'next/link'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link>
          <Link href="/about">About</Link>
          <Link href="/users">Users</Link>
          <Link href="/contact">Contact</Link>
        </nav>
        {children}
      </body>
    </html>
  )
}
```

```tsx
// app/page.tsx
export default function HomePage() {
  return <h1>Welcome Home</h1>
}

// app/about/page.tsx
export default function AboutPage() {
  return <h1>About Us</h1>
}

// app/users/page.tsx
export default function UsersPage() {
  return <h1>Users</h1>
}

// app/not-found.tsx
export default function NotFound() {
  return <h1>404 - Page Not Found</h1>
}
```

**Route configuration mapping:**

| Angular Route Config | Next.js App Router |
|---------------------|-------------------|
| `{ path: '', component: Home }` | `app/page.tsx` |
| `{ path: 'about', component: About }` | `app/about/page.tsx` |
| `{ path: '**', redirectTo: '' }` | `app/not-found.tsx` |
| `RouterModule.forRoot()` | Not needed (automatic) |
| `RouterModule.forChild()` | Not needed (nested folders) |
| `<router-outlet>` | `{children}` in layout |
| Route array order | File system structure |

**Key differences:**

1. No route configuration file needed
2. Routes are defined by folder structure
3. Each route needs a `page.tsx` file
4. Layouts are defined by `layout.tsx` files
5. 404 is handled by `not-found.tsx`
