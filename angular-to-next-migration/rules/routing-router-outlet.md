---
title: router-outlet to {children} Prop
impact: CRITICAL
impactDescription: Content rendering location
tags: routing, router-outlet, layout, children
---

## router-outlet to {children} Prop

Angular uses `<router-outlet>` to render routed components. Next.js layouts receive children as a prop.

**Angular router-outlet (before):**

```typescript
// app.component.ts
@Component({
  selector: 'app-root',
  template: `
    <header>
      <nav>
        <a routerLink="/">Home</a>
        <a routerLink="/about">About</a>
      </nav>
    </header>

    <main>
      <router-outlet></router-outlet>
    </main>

    <footer>
      <p>© 2024 My App</p>
    </footer>
  `
})
export class AppComponent { }

// dashboard-layout.component.ts
@Component({
  selector: 'app-dashboard-layout',
  template: `
    <div class="dashboard">
      <aside>
        <nav>
          <a routerLink="./analytics">Analytics</a>
          <a routerLink="./settings">Settings</a>
        </nav>
      </aside>
      <section class="content">
        <router-outlet></router-outlet>
      </section>
    </div>
  `
})
export class DashboardLayoutComponent { }
```

**Next.js {children} (after):**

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
        <header>
          <nav>
            <Link href="/">Home</Link>
            <Link href="/about">About</Link>
          </nav>
        </header>

        <main>{children}</main>

        <footer>
          <p>© 2024 My App</p>
        </footer>
      </body>
    </html>
  )
}
```

```tsx
// app/dashboard/layout.tsx
import Link from 'next/link'

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <div className="dashboard">
      <aside>
        <nav>
          <Link href="/dashboard/analytics">Analytics</Link>
          <Link href="/dashboard/settings">Settings</Link>
        </nav>
      </aside>
      <section className="content">
        {children}
      </section>
    </div>
  )
}
```

**Multiple outlets vs parallel routes:**

Angular supports named outlets. Next.js uses parallel routes with slots:

```typescript
// Angular named outlets
// <router-outlet name="sidebar"></router-outlet>
// <router-outlet></router-outlet>

// Route config
// { path: 'dashboard', component: X, outlet: 'sidebar' }
```

```
// Next.js parallel routes
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── @sidebar/        # Slot for sidebar
    │   └── page.tsx
    └── @main/           # Slot for main content
        └── page.tsx
```

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
  sidebar,
  main,
}: {
  children: React.ReactNode
  sidebar: React.ReactNode
  main: React.ReactNode
}) {
  return (
    <div className="dashboard">
      <aside>{sidebar}</aside>
      <section>{main}</section>
      {children}
    </div>
  )
}
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `<router-outlet>` | `{children}` |
| Named outlet `<router-outlet name="x">` | Parallel route `@x` folder |
| Auxiliary routes | Parallel routes |
| `outlet: 'name'` in route | `@name/page.tsx` |
