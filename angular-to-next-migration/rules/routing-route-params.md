---
title: ParamMap to params Prop
impact: HIGH
impactDescription: Route parameter access
tags: routing, params, parammap
---

## ParamMap to params Prop

Angular uses `ParamMap` interface for route parameters. Next.js passes params directly to page components.

**Angular ParamMap (before):**

```typescript
// user.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ActivatedRoute, ParamMap } from '@angular/router';
import { Subscription, switchMap } from 'rxjs';

@Component({
  selector: 'app-user',
  template: `
    <h1>User: {{ userId }}</h1>
    <h2>Post: {{ postId }}</h2>
  `
})
export class UserComponent implements OnInit, OnDestroy {
  userId: string = '';
  postId: string | null = null;
  private subscription?: Subscription;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    // Snapshot (one-time)
    this.userId = this.route.snapshot.paramMap.get('userId') || '';

    // Check if param exists
    if (this.route.snapshot.paramMap.has('postId')) {
      this.postId = this.route.snapshot.paramMap.get('postId');
    }

    // Get all params
    const allParams = this.route.snapshot.paramMap.keys;

    // Reactive subscription
    this.subscription = this.route.paramMap.subscribe((params: ParamMap) => {
      this.userId = params.get('userId') || '';
      this.postId = params.get('postId');
    });

    // With data fetching
    this.subscription = this.route.paramMap.pipe(
      switchMap(params => {
        const id = params.get('userId')!;
        return this.userService.getUser(id);
      })
    ).subscribe(user => this.user = user);
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }
}
```

**Next.js params Prop (after):**

**Server Component:**

```tsx
// app/users/[userId]/page.tsx
interface Props {
  params: Promise<{ userId: string }>
}

export default async function UserPage({ params }: Props) {
  const { userId } = await params

  // Fetch data directly
  const user = await getUser(userId)

  return <h1>User: {userId}</h1>
}
```

**Multiple params:**

```tsx
// app/users/[userId]/posts/[postId]/page.tsx
interface Props {
  params: Promise<{
    userId: string
    postId: string
  }>
}

export default async function PostPage({ params }: Props) {
  const { userId, postId } = await params

  return (
    <div>
      <h1>User: {userId}</h1>
      <h2>Post: {postId}</h2>
    </div>
  )
}
```

**Client Component:**

```tsx
// components/UserProfile.tsx
'use client'

import { useParams } from 'next/navigation'
import { useEffect, useState } from 'react'

export default function UserProfile() {
  const params = useParams<{ userId: string; postId?: string }>()

  // Check if param exists
  const hasPostId = params.postId !== undefined

  // Get all param keys
  const allParamKeys = Object.keys(params)

  // Reactive to param changes
  useEffect(() => {
    console.log('User ID changed:', params.userId)
  }, [params.userId])

  return (
    <div>
      <h1>User: {params.userId}</h1>
      {hasPostId && <h2>Post: {params.postId}</h2>}
    </div>
  )
}
```

**With data fetching (client):**

```tsx
'use client'

import { useParams } from 'next/navigation'
import { useEffect, useState } from 'react'
import { getUser } from '@/lib/user-service'

export default function UserProfile() {
  const { userId } = useParams<{ userId: string }>()
  const [user, setUser] = useState<User | null>(null)

  useEffect(() => {
    getUser(userId).then(setUser)
  }, [userId])

  if (!user) return <div>Loading...</div>

  return <h1>{user.name}</h1>
}
```

**Mapping:**

| Angular ParamMap | Next.js |
|-----------------|---------|
| `paramMap.get('id')` | `params.id` (await in server) |
| `paramMap.has('id')` | `params.id !== undefined` |
| `paramMap.keys` | `Object.keys(params)` |
| `paramMap.getAll('id')` | Catch-all: `params.slug` (array) |
| `route.paramMap.subscribe()` | `useParams()` + `useEffect` |
| `switchMap` pattern | `useEffect` with dependency |
