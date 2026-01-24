---
title: ActivatedRoute to useParams/useSearchParams
impact: CRITICAL
impactDescription: Accessing route information
tags: routing, activated-route, params, searchparams
---

## ActivatedRoute to useParams/useSearchParams

Angular injects `ActivatedRoute` to access route data. Next.js uses hooks or page props.

**Angular ActivatedRoute (before):**

```typescript
// user-detail.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ActivatedRoute, ParamMap } from '@angular/router';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-user-detail',
  template: `
    <h1>User: {{ userId }}</h1>
    <p>Tab: {{ tab }}</p>
    <p>Page: {{ page }}</p>
  `
})
export class UserDetailComponent implements OnInit, OnDestroy {
  userId: string = '';
  tab: string = '';
  page: number = 1;
  private subscriptions: Subscription[] = [];

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    // Snapshot (one-time read)
    this.userId = this.route.snapshot.paramMap.get('userId') || '';

    // Reactive params subscription
    this.subscriptions.push(
      this.route.paramMap.subscribe((params: ParamMap) => {
        this.userId = params.get('userId') || '';
      })
    );

    // Query params
    this.subscriptions.push(
      this.route.queryParamMap.subscribe(params => {
        this.tab = params.get('tab') || 'info';
        this.page = parseInt(params.get('page') || '1', 10);
      })
    );

    // Route data
    const resolvedData = this.route.snapshot.data['user'];

    // Fragment
    this.route.fragment.subscribe(fragment => {
      console.log('Fragment:', fragment);
    });
  }

  ngOnDestroy(): void {
    this.subscriptions.forEach(s => s.unsubscribe());
  }
}
```

**Next.js Server Component (after):**

```tsx
// app/users/[userId]/page.tsx
interface Props {
  params: Promise<{ userId: string }>
  searchParams: Promise<{ tab?: string; page?: string }>
}

export default async function UserDetailPage({
  params,
  searchParams,
}: Props) {
  const { userId } = await params
  const { tab = 'info', page = '1' } = await searchParams

  return (
    <div>
      <h1>User: {userId}</h1>
      <p>Tab: {tab}</p>
      <p>Page: {page}</p>
    </div>
  )
}
```

**Next.js Client Component (after):**

```tsx
// components/UserDetail.tsx
'use client'

import { useParams, useSearchParams } from 'next/navigation'

export default function UserDetail() {
  // Path params
  const params = useParams<{ userId: string }>()
  const userId = params.userId

  // Query params
  const searchParams = useSearchParams()
  const tab = searchParams.get('tab') || 'info'
  const page = parseInt(searchParams.get('page') || '1', 10)

  return (
    <div>
      <h1>User: {userId}</h1>
      <p>Tab: {tab}</p>
      <p>Page: {page}</p>
    </div>
  )
}
```

**Accessing all route data:**

```tsx
'use client'

import {
  useParams,
  useSearchParams,
  usePathname,
  useRouter,
} from 'next/navigation'

export default function RouteInfo() {
  const params = useParams()           // { userId: '123' }
  const searchParams = useSearchParams() // URLSearchParams
  const pathname = usePathname()        // '/users/123'
  const router = useRouter()            // Navigation methods

  return (
    <div>
      <p>Path: {pathname}</p>
      <p>Params: {JSON.stringify(params)}</p>
      <p>Search: {searchParams.toString()}</p>
    </div>
  )
}
```

**Mapping:**

| Angular ActivatedRoute | Next.js |
|-----------------------|---------|
| `route.snapshot.paramMap` | `params` prop (server) |
| `route.paramMap.subscribe()` | `useParams()` (client) |
| `route.queryParamMap` | `searchParams` prop (server) |
| `route.queryParamMap.subscribe()` | `useSearchParams()` (client) |
| `route.snapshot.data` | Server Component data fetch |
| `route.fragment` | `window.location.hash` (client) |
| `route.url` | `usePathname()` |
