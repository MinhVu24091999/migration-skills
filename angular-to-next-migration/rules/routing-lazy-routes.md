---
title: loadChildren to Dynamic Imports/Folders
impact: HIGH
impactDescription: Lazy loading route modules
tags: routing, lazy-loading, code-splitting
---

## loadChildren to Dynamic Imports/Folders

Angular uses `loadChildren` for lazy-loaded route modules. Next.js automatically code-splits at the page level.

**Angular Lazy Routes (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: '', component: HomeComponent },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module')
      .then(m => m.AdminModule)
  },
  {
    path: 'reports',
    loadChildren: () => import('./reports/reports.module')
      .then(m => m.ReportsModule)
  }
];

// admin/admin-routing.module.ts
const adminRoutes: Routes = [
  { path: '', component: AdminDashboardComponent },
  { path: 'users', component: AdminUsersComponent },
  { path: 'settings', component: AdminSettingsComponent }
];

@NgModule({
  imports: [RouterModule.forChild(adminRoutes)],
  exports: [RouterModule]
})
export class AdminRoutingModule { }

// admin/admin.module.ts
@NgModule({
  declarations: [
    AdminDashboardComponent,
    AdminUsersComponent,
    AdminSettingsComponent
  ],
  imports: [
    CommonModule,
    AdminRoutingModule
  ]
})
export class AdminModule { }
```

**Next.js (after):**

```
app/
├── page.tsx                    # Home (/)
├── admin/
│   ├── page.tsx               # /admin (auto code-split)
│   ├── users/
│   │   └── page.tsx           # /admin/users (auto code-split)
│   └── settings/
│       └── page.tsx           # /admin/settings (auto code-split)
└── reports/
    ├── page.tsx               # /reports (auto code-split)
    └── ...
```

Each `page.tsx` is automatically code-split. No configuration needed.

```tsx
// app/admin/page.tsx
// This page and its dependencies are only loaded
// when the user navigates to /admin
export default function AdminDashboard() {
  return <h1>Admin Dashboard</h1>
}
```

**For heavy components within a page, use dynamic imports:**

```tsx
// app/admin/page.tsx
import dynamic from 'next/dynamic'

// Lazy load a heavy component
const HeavyChart = dynamic(() => import('@/components/HeavyChart'), {
  loading: () => <p>Loading chart...</p>,
  ssr: false // Only load on client
})

export default function AdminDashboard() {
  return (
    <div>
      <h1>Admin Dashboard</h1>
      <HeavyChart />
    </div>
  )
}
```

**Preloading routes:**

```tsx
// Angular: Preload strategies
// RouterModule.forRoot(routes, { preloadingStrategy: PreloadAllModules })

// Next.js: Link prefetching (automatic)
import Link from 'next/link'

// Prefetches /admin when link is in viewport
<Link href="/admin">Admin</Link>

// Disable prefetch
<Link href="/admin" prefetch={false}>Admin</Link>
```

**Comparison:**

| Angular | Next.js |
|---------|---------|
| `loadChildren` | Automatic per-page |
| Lazy module with routing | Folder structure |
| `PreloadAllModules` | `<Link>` auto-prefetch |
| `NoPreloading` | `prefetch={false}` |
| Custom preload strategy | Not needed |
| Module-level split | Page-level split |

**Note:** Next.js code-splits more granularly than Angular modules. Each page is its own chunk, and shared code is automatically extracted into common chunks.
