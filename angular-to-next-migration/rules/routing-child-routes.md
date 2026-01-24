---
title: Children Array to Nested Folders
impact: CRITICAL
impactDescription: Nested route structure
tags: routing, nested-routes, children, layout
---

## Children Array to Nested Folders

Angular uses a `children` array for nested routes. Next.js uses nested folders with layout files.

**Angular Child Routes (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardLayoutComponent,
    children: [
      { path: '', component: DashboardHomeComponent },
      { path: 'analytics', component: AnalyticsComponent },
      { path: 'settings', component: SettingsComponent },
      {
        path: 'users',
        component: UsersLayoutComponent,
        children: [
          { path: '', component: UsersListComponent },
          { path: ':id', component: UserDetailComponent },
          { path: ':id/edit', component: UserEditComponent }
        ]
      }
    ]
  }
];

// dashboard-layout.component.html
// <div class="dashboard">
//   <aside class="sidebar">Dashboard Menu</aside>
//   <main>
//     <router-outlet></router-outlet>
//   </main>
// </div>
```

**Next.js Nested Folders (after):**

```
app/
└── dashboard/
    ├── layout.tsx              # Dashboard layout
    ├── page.tsx                # /dashboard
    ├── analytics/
    │   └── page.tsx            # /dashboard/analytics
    ├── settings/
    │   └── page.tsx            # /dashboard/settings
    └── users/
        ├── layout.tsx          # Users sub-layout
        ├── page.tsx            # /dashboard/users
        └── [id]/
            ├── page.tsx        # /dashboard/users/:id
            └── edit/
                └── page.tsx    # /dashboard/users/:id/edit
```

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <div className="dashboard">
      <aside className="sidebar">Dashboard Menu</aside>
      <main>{children}</main>
    </div>
  )
}
```

```tsx
// app/dashboard/page.tsx
export default function DashboardHome() {
  return <h1>Dashboard Home</h1>
}

// app/dashboard/analytics/page.tsx
export default function Analytics() {
  return <h1>Analytics</h1>
}

// app/dashboard/users/layout.tsx
export default function UsersLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <div className="users-section">
      <h2>Users Management</h2>
      {children}
    </div>
  )
}

// app/dashboard/users/page.tsx
export default function UsersList() {
  return <div>Users List</div>
}

// app/dashboard/users/[id]/page.tsx
export default async function UserDetail({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  return <div>User {id}</div>
}
```

**Route hierarchy mapping:**

| Angular | Next.js |
|---------|---------|
| `children: [...]` | Nested folders |
| Parent component with `<router-outlet>` | `layout.tsx` with `{children}` |
| `{ path: '' }` child | `page.tsx` in same folder |
| Deep nesting | Deep folder nesting |
| Route config array | File system structure |

**Layouts nest automatically:**

```
/dashboard/users/123/edit renders:
├── app/layout.tsx (root)
│   └── app/dashboard/layout.tsx
│       └── app/dashboard/users/layout.tsx
│           └── app/dashboard/users/[id]/edit/page.tsx
```

Each layout wraps its children, creating nested UI without explicit configuration.
