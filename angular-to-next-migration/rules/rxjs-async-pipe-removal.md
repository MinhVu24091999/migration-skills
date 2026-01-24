---
title: Remove Async Pipe, Use Hooks
impact: HIGH
impactDescription: Template async handling
tags: rxjs, async-pipe, hooks, state
---

## Remove Async Pipe, Use Hooks

Angular's `| async` pipe automatically subscribes/unsubscribes in templates. React uses hooks or Server Components.

**Angular Async Pipe (before):**

```html
<!-- Simple async pipe -->
<div *ngIf="user$ | async as user">
  <h1>{{ user.name }}</h1>
  <p>{{ user.email }}</p>
</div>

<!-- With loading state -->
<ng-container *ngIf="data$ | async as data; else loading">
  <app-data-display [data]="data"></app-data-display>
</ng-container>
<ng-template #loading>
  <app-spinner></app-spinner>
</ng-template>

<!-- Multiple async pipes -->
<div *ngIf="{
  user: user$ | async,
  orders: orders$ | async,
  settings: settings$ | async
} as vm">
  <h1>{{ vm.user?.name }}</h1>
  <span>Orders: {{ vm.orders?.length }}</span>
</div>

<!-- In property binding -->
<img [src]="avatarUrl$ | async">
<button [disabled]="loading$ | async">Submit</button>

<!-- With pipe chaining -->
<p>{{ amount$ | async | currency }}</p>
<p>{{ date$ | async | date:'short' }}</p>
```

**Next.js Patterns (after):**

**Pattern 1: Server Component (best for data fetching)**

```tsx
// app/user/page.tsx
// No async pipe needed - just await!
import { getUser } from '@/lib/user-service'

export default async function UserPage() {
  const user = await getUser()

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Pattern 2: Client Component with hooks**

```tsx
// components/UserProfile.tsx
'use client'

import { useState, useEffect } from 'react'
import { getUser, User } from '@/lib/user-service'

export default function UserProfile() {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    getUser()
      .then(setUser)
      .finally(() => setLoading(false))
  }, [])

  if (loading) return <Spinner />
  if (!user) return null

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Pattern 3: Multiple data sources**

```tsx
// Server Component with parallel fetch
async function DashboardPage() {
  const [user, orders, settings] = await Promise.all([
    getUser(),
    getOrders(),
    getSettings(),
  ])

  return (
    <div>
      <h1>{user.name}</h1>
      <span>Orders: {orders.length}</span>
    </div>
  )
}
```

```tsx
// Client Component with multiple states
'use client'

export default function Dashboard() {
  const [user, setUser] = useState<User | null>(null)
  const [orders, setOrders] = useState<Order[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    Promise.all([getUser(), getOrders()])
      .then(([userData, ordersData]) => {
        setUser(userData)
        setOrders(ordersData)
      })
      .finally(() => setLoading(false))
  }, [])

  if (loading) return <Spinner />

  return (
    <div>
      <h1>{user?.name}</h1>
      <span>Orders: {orders.length}</span>
    </div>
  )
}
```

**Pattern 4: Custom hook for common patterns**

```tsx
// hooks/useAsync.ts
export function useAsync<T>(
  asyncFn: () => Promise<T>,
  deps: any[] = []
) {
  const [data, setData] = useState<T | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    let cancelled = false
    setLoading(true)

    asyncFn()
      .then(result => {
        if (!cancelled) setData(result)
      })
      .catch(err => {
        if (!cancelled) setError(err)
      })
      .finally(() => {
        if (!cancelled) setLoading(false)
      })

    return () => { cancelled = true }
  }, deps)

  return { data, loading, error }
}

// Usage
function UserProfile() {
  const { data: user, loading } = useAsync(() => getUser(), [])

  if (loading) return <Spinner />
  return <div>{user?.name}</div>
}
```

**Pattern 5: Dynamic values (like property binding)**

```tsx
// components/Avatar.tsx
'use client'

export default function Avatar({ userId }: { userId: string }) {
  const [avatarUrl, setAvatarUrl] = useState<string>('')

  useEffect(() => {
    getAvatarUrl(userId).then(setAvatarUrl)
  }, [userId])

  return <img src={avatarUrl || '/default-avatar.png'} />
}
```

**Mapping:**

| Angular Async Pipe | React |
|-------------------|-------|
| `data$ \| async` | `useState` + `useEffect` |
| `*ngIf="x$ \| async as x"` | Conditional render on state |
| Multiple `\| async` | Multiple states or Promise.all |
| `\| async \| pipe` | Transform in effect or render |
| Auto-subscribe | `useEffect` |
| Auto-unsubscribe | Effect cleanup |
