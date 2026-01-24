---
title: Lazy Modules to Dynamic Imports
impact: HIGH
impactDescription: Code splitting patterns
tags: modules, lazy-loading, dynamic-import, code-splitting
---

## Lazy Modules to Dynamic Imports

Angular uses `loadChildren` for lazy-loaded modules. Next.js App Router handles code splitting automatically, with `next/dynamic` for client components.

**Angular Lazy Loading (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module')
      .then(m => m.AdminModule)
  },
  {
    path: 'dashboard',
    loadChildren: () => import('./dashboard/dashboard.module')
      .then(m => m.DashboardModule),
    canLoad: [AuthGuard]
  }
];

// admin/admin.module.ts
@NgModule({
  declarations: [AdminComponent, UsersComponent, SettingsComponent],
  imports: [
    CommonModule,
    AdminRoutingModule
  ]
})
export class AdminModule { }
```

**Next.js Patterns (after):**

**Pattern 1: Automatic code splitting (App Router)**

```
app/
├── admin/
│   ├── page.tsx      # Automatically code-split
│   ├── users/
│   │   └── page.tsx  # Automatically code-split
│   └── settings/
│       └── page.tsx  # Automatically code-split
└── dashboard/
    └── page.tsx      # Automatically code-split
```

Each `page.tsx` is automatically code-split. No configuration needed.

**Pattern 2: Dynamic imports for heavy client components**

```tsx
// app/admin/page.tsx
import dynamic from 'next/dynamic'

// Lazy load a heavy client component
const AdminDashboard = dynamic(
  () => import('@/components/AdminDashboard'),
  {
    loading: () => <p>Loading dashboard...</p>,
    ssr: false // Client-only component
  }
)

export default function AdminPage() {
  return <AdminDashboard />
}
```

**Pattern 3: Conditional loading**

```tsx
'use client'

import dynamic from 'next/dynamic'
import { useState } from 'react'

const HeavyEditor = dynamic(() => import('@/components/HeavyEditor'))

export default function DocumentPage() {
  const [showEditor, setShowEditor] = useState(false)

  return (
    <div>
      <button onClick={() => setShowEditor(true)}>
        Open Editor
      </button>
      {showEditor && <HeavyEditor />}
    </div>
  )
}
```

**Comparison:**

| Angular | Next.js |
|---------|---------|
| `loadChildren` in routes | Automatic per-page splitting |
| Lazy module with many components | Each page auto-split |
| `canLoad` guard | `proxy.ts` middleware |
| Manual chunk naming | Automatic optimization |
| Preload strategies | `<Link prefetch>` |

**Note:** Next.js App Router automatically code-splits at the page/layout level. Use `next/dynamic` only for heavy components within a page.
