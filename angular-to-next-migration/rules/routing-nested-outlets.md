---
title: Named Outlets to Parallel Routes
impact: MEDIUM
impactDescription: Multiple simultaneous views
tags: routing, outlets, parallel-routes, layout
---

## Named Outlets to Parallel Routes

Angular uses named outlets for multiple views. Next.js uses parallel routes with `@folder` convention.

**Angular Named Outlets (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardComponent,
    children: [
      { path: '', component: MainContentComponent },
      { path: '', component: SidebarComponent, outlet: 'sidebar' },
      { path: '', component: ModalComponent, outlet: 'modal' }
    ]
  },
  {
    path: 'users',
    component: UsersComponent,
    outlet: 'sidebar'
  }
];

// dashboard.component.html
// <div class="dashboard">
//   <aside>
//     <router-outlet name="sidebar"></router-outlet>
//   </aside>
//   <main>
//     <router-outlet></router-outlet>
//   </main>
//   <router-outlet name="modal"></router-outlet>
// </div>

// Navigation to named outlet
// this.router.navigate([{ outlets: { sidebar: ['users'] } }]);

// URL: /dashboard(sidebar:users)
```

**Next.js Parallel Routes (after):**

```
app/
└── dashboard/
    ├── layout.tsx           # Receives all slots
    ├── page.tsx            # Main content
    ├── @sidebar/           # Sidebar slot
    │   ├── page.tsx        # Default sidebar
    │   └── users/
    │       └── page.tsx    # /dashboard with users sidebar
    ├── @modal/             # Modal slot
    │   ├── default.tsx     # No modal by default
    │   └── settings/
    │       └── page.tsx    # Settings modal
    └── default.tsx         # Fallback for unmatched
```

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
  sidebar,
  modal,
}: {
  children: React.ReactNode
  sidebar: React.ReactNode
  modal: React.ReactNode
}) {
  return (
    <div className="dashboard">
      <aside>{sidebar}</aside>
      <main>{children}</main>
      {modal}
    </div>
  )
}
```

```tsx
// app/dashboard/page.tsx
export default function DashboardMain() {
  return <h1>Dashboard Content</h1>
}

// app/dashboard/@sidebar/page.tsx
export default function Sidebar() {
  return <nav>Sidebar Navigation</nav>
}

// app/dashboard/@sidebar/users/page.tsx
export default function UsersSidebar() {
  return <nav>Users List in Sidebar</nav>
}

// app/dashboard/@modal/default.tsx
export default function ModalDefault() {
  return null // No modal by default
}

// app/dashboard/@modal/settings/page.tsx
export default function SettingsModal() {
  return (
    <div className="modal-overlay">
      <div className="modal">
        <h2>Settings</h2>
      </div>
    </div>
  )
}
```

**Navigating to show modal:**

```tsx
// Link to show settings modal
import Link from 'next/link'

<Link href="/dashboard/settings">Open Settings</Link>

// Programmatic
router.push('/dashboard/settings')
```

**Intercepting routes for modals:**

```
app/
└── dashboard/
    ├── @modal/
    │   └── (..)settings/    # Intercept /settings
    │       └── page.tsx     # Show as modal
    └── settings/
        └── page.tsx         # Full page when accessed directly
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `<router-outlet name="x">` | `@x` folder slot |
| `outlet: 'sidebar'` | `@sidebar/page.tsx` |
| Primary outlet | `children` prop |
| `navigate([{ outlets: {...} }])` | Regular navigation |
| `(sidebar:users)` URL syntax | Clean URLs |
| Auxiliary route component | Slot page component |

**Note:** Next.js parallel routes use cleaner URLs than Angular's outlet syntax. The `(..)` syntax enables intercepting routes for modal-like patterns.
