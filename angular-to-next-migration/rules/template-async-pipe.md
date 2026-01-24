---
title: "| async to useEffect/Suspense"
impact: HIGH
impactDescription: Observable unwrapping patterns
tags: template, async-pipe, hooks, suspense
---

## | async to useEffect/Suspense

Angular's async pipe automatically subscribes/unsubscribes to Observables. React uses hooks, Server Components, or Suspense.

**Angular Async Pipe (before):**

```html
<!-- Basic async pipe -->
<div *ngIf="user$ | async as user">
  <h1>{{ user.name }}</h1>
</div>

<!-- With loading state -->
<div *ngIf="data$ | async as data; else loading">
  {{ data | json }}
</div>
<ng-template #loading>Loading...</ng-template>

<!-- In property binding -->
<img [src]="avatarUrl$ | async">

<!-- Multiple observables -->
<div *ngIf="{ user: user$ | async, posts: posts$ | async } as vm">
  <h1>{{ vm.user?.name }}</h1>
  <div *ngFor="let post of vm.posts">{{ post.title }}</div>
</div>

<!-- With error handling -->
<ng-container *ngIf="data$ | async as data; else errorOrLoading">
  {{ data }}
</ng-container>
<ng-template #errorOrLoading>
  <div *ngIf="error$ | async as error; else loading">
    Error: {{ error.message }}
  </div>
  <ng-template #loading>Loading...</ng-template>
</ng-template>
```

**Next.js Patterns (after):**

**Pattern 1: Server Component (recommended for data fetching)**

```tsx
// app/users/[id]/page.tsx
// No async pipe needed - just await!
async function UserPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const user = await getUser(id)

  return <h1>{user.name}</h1>
}
```

**Pattern 2: Client Component with useState/useEffect**

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    let cancelled = false

    async function fetchUser() {
      try {
        setLoading(true)
        const data = await getUser(userId)
        if (!cancelled) setUser(data)
      } catch (e) {
        if (!cancelled) setError(e as Error)
      } finally {
        if (!cancelled) setLoading(false)
      }
    }

    fetchUser()

    return () => { cancelled = true }
  }, [userId])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>
  if (!user) return null

  return <h1>{user.name}</h1>
}
```

**Pattern 3: React Query / TanStack Query**

```tsx
'use client'

import { useQuery } from '@tanstack/react-query'

export default function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading, error } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => getUser(userId),
  })

  if (isLoading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return <h1>{user.name}</h1>
}
```

**Pattern 4: Suspense with Server Components**

```tsx
// app/users/[id]/page.tsx
import { Suspense } from 'react'

export default function UserPage({ params }) {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <UserDetails params={params} />
    </Suspense>
  )
}

async function UserDetails({ params }) {
  const { id } = await params
  const user = await getUser(id)
  return <h1>{user.name}</h1>
}
```

**Pattern 5: Multiple async values**

```tsx
// Server Component - parallel fetch
async function Dashboard() {
  const [user, posts] = await Promise.all([
    getUser(),
    getPosts(),
  ])

  return (
    <div>
      <h1>{user.name}</h1>
      {posts.map(post => (
        <div key={post.id}>{post.title}</div>
      ))}
    </div>
  )
}
```

**Mapping:**

| Angular | React/Next.js |
|---------|---------------|
| `data$ \| async` | Server Component `await` |
| `*ngIf="x$ \| async as x"` | `useState` + `useEffect` |
| Auto-unsubscribe | `useEffect` cleanup |
| `combineLatest` + async | `Promise.all` |
| Loading with async | Suspense + `fallback` |
| Error handling | try-catch or error boundaries |
