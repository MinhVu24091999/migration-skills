---
title: Migrate AsyncPipe to Hooks/Suspense
impact: HIGH
impactDescription: Observable/Promise subscription in templates
tags: pipes, async, observables, suspense, hooks
---

## Migrate AsyncPipe to Hooks/Suspense

Convert Angular's AsyncPipe that subscribes to Observables/Promises in templates to React hooks and Suspense patterns.

**Angular Pattern (before):**

```typescript
// user.component.ts
@Component({
  template: `
    <!-- Single async value -->
    <div *ngIf="user$ | async as user">
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
    </div>

    <!-- Loading state -->
    <div *ngIf="(user$ | async) === null">Loading...</div>

    <!-- Async in list -->
    <ul>
      <li *ngFor="let item of items$ | async">
        {{ item.name }}
      </li>
    </ul>

    <!-- Multiple async values -->
    <div *ngIf="{ user: user$ | async, posts: posts$ | async } as data">
      <h1>{{ data.user?.name }}</h1>
      <ul>
        <li *ngFor="let post of data.posts">{{ post.title }}</li>
      </ul>
    </div>

    <!-- Async with pipe chain -->
    <p>{{ (price$ | async) | currency }}</p>

    <!-- Observable from service -->
    <p>Count: {{ counter$ | async }}</p>
  `
})
export class UserComponent implements OnInit {
  user$!: Observable<User>;
  items$!: Observable<Item[]>;
  posts$!: Observable<Post[]>;
  price$!: Observable<number>;
  counter$ = this.counterService.count$;

  constructor(
    private userService: UserService,
    private counterService: CounterService
  ) {}

  ngOnInit() {
    this.user$ = this.userService.getUser();
    this.items$ = this.itemService.getItems();
    this.posts$ = this.postService.getPosts();
    this.price$ = this.priceService.getPrice();
  }
}
```

**Next.js Pattern (after) - Server Components (RSC):**

```typescript
// app/user/page.tsx
// Server components can directly await async data
async function UserPage() {
  const user = await getUser();
  const posts = await getPosts();

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <ul>
        {posts.map((post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}

export default UserPage;
```

**With Suspense for loading states:**

```typescript
// app/user/page.tsx
import { Suspense } from 'react';

export default function UserPage() {
  return (
    <div>
      <Suspense fallback={<UserSkeleton />}>
        <UserProfile />
      </Suspense>

      <Suspense fallback={<PostsSkeleton />}>
        <UserPosts />
      </Suspense>
    </div>
  );
}

// components/UserProfile.tsx
async function UserProfile() {
  const user = await getUser();

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}

// components/UserPosts.tsx
async function UserPosts() {
  const posts = await getPosts();

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
```

**Client Components with hooks:**

```typescript
// hooks/useAsync.ts
'use client';

import { useState, useEffect } from 'react';

interface AsyncState<T> {
  data: T | null;
  loading: boolean;
  error: Error | null;
}

export function useAsync<T>(
  asyncFn: () => Promise<T>,
  deps: any[] = []
): AsyncState<T> {
  const [state, setState] = useState<AsyncState<T>>({
    data: null,
    loading: true,
    error: null,
  });

  useEffect(() => {
    let mounted = true;

    setState((prev) => ({ ...prev, loading: true }));

    asyncFn()
      .then((data) => {
        if (mounted) {
          setState({ data, loading: false, error: null });
        }
      })
      .catch((error) => {
        if (mounted) {
          setState({ data: null, loading: false, error });
        }
      });

    return () => {
      mounted = false;
    };
  }, deps);

  return state;
}

// Usage
'use client';

function UserProfile({ userId }: { userId: string }) {
  const { data: user, loading, error } = useAsync(
    () => fetchUser(userId),
    [userId]
  );

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!user) return null;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

**Using React Query (recommended for client-side):**

```typescript
// hooks/useUser.ts
'use client';

import { useQuery } from '@tanstack/react-query';

export function useUser(userId: string) {
  return useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });
}

export function usePosts(userId: string) {
  return useQuery({
    queryKey: ['posts', userId],
    queryFn: () => fetchPosts(userId),
  });
}

// components/UserProfile.tsx
'use client';

import { useUser, usePosts } from '@/hooks/useUser';

export function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading: userLoading } = useUser(userId);
  const { data: posts, isLoading: postsLoading } = usePosts(userId);

  if (userLoading) return <UserSkeleton />;

  return (
    <div>
      <h1>{user?.name}</h1>
      <p>{user?.email}</p>

      {postsLoading ? (
        <PostsSkeleton />
      ) : (
        <ul>
          {posts?.map((post) => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

**Observable-like state with Zustand:**

```typescript
// stores/counterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
}));

// Usage - similar to async pipe with observable
'use client';

function Counter() {
  // Auto-subscribes and re-renders on change (like async pipe)
  const count = useCounterStore((state) => state.count);
  const increment = useCounterStore((state) => state.increment);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
    </div>
  );
}
```

**SWR for data fetching:**

```typescript
// hooks/useSWRData.ts
'use client';

import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then((r) => r.json());

export function useUserSWR(userId: string) {
  const { data, error, isLoading, mutate } = useSWR(
    `/api/users/${userId}`,
    fetcher
  );

  return {
    user: data,
    isLoading,
    isError: error,
    refresh: mutate,
  };
}

// Usage
'use client';

function UserCard({ userId }: { userId: string }) {
  const { user, isLoading, isError } = useUserSWR(userId);

  if (isLoading) return <Skeleton />;
  if (isError) return <Error />;

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

**Multiple async values pattern:**

```typescript
// Angular: *ngIf="{ user: user$ | async, posts: posts$ | async } as data"
// React equivalent with parallel queries

'use client';

import { useQueries } from '@tanstack/react-query';

function Dashboard({ userId }: { userId: string }) {
  const results = useQueries({
    queries: [
      { queryKey: ['user', userId], queryFn: () => fetchUser(userId) },
      { queryKey: ['posts', userId], queryFn: () => fetchPosts(userId) },
      { queryKey: ['stats', userId], queryFn: () => fetchStats(userId) },
    ],
  });

  const [userQuery, postsQuery, statsQuery] = results;
  const isLoading = results.some((r) => r.isLoading);

  if (isLoading) return <DashboardSkeleton />;

  return (
    <div>
      <h1>{userQuery.data?.name}</h1>
      <PostList posts={postsQuery.data} />
      <StatsCard stats={statsQuery.data} />
    </div>
  );
}

// Or with Promise.all in server component
async function Dashboard({ userId }: { userId: string }) {
  const [user, posts, stats] = await Promise.all([
    fetchUser(userId),
    fetchPosts(userId),
    fetchStats(userId),
  ]);

  return (
    <div>
      <h1>{user.name}</h1>
      <PostList posts={posts} />
      <StatsCard stats={stats} />
    </div>
  );
}
```

**Async pipe with transformation:**

```typescript
// Angular: {{ (price$ | async) | currency }}

// React with useMemo for derived values
'use client';

import { useMemo } from 'react';
import { useQuery } from '@tanstack/react-query';
import { formatCurrency } from '@/lib/utils/currency';

function PriceDisplay() {
  const { data: price, isLoading } = useQuery({
    queryKey: ['price'],
    queryFn: fetchPrice,
  });

  const formattedPrice = useMemo(
    () => (price ? formatCurrency(price) : null),
    [price]
  );

  if (isLoading) return <span>Loading...</span>;

  return <span>{formattedPrice}</span>;
}
```

**Real-time subscriptions (like Observable streams):**

```typescript
// hooks/useRealtimeData.ts
'use client';

import { useEffect, useState } from 'react';

export function useRealtimeData<T>(
  subscribe: (callback: (data: T) => void) => () => void,
  initialValue: T
) {
  const [data, setData] = useState<T>(initialValue);

  useEffect(() => {
    const unsubscribe = subscribe(setData);
    return unsubscribe;
  }, [subscribe]);

  return data;
}

// Usage with WebSocket
'use client';

function LivePriceDisplay() {
  const price = useRealtimeData(
    (callback) => {
      const ws = new WebSocket('wss://api.example.com/prices');
      ws.onmessage = (e) => callback(JSON.parse(e.data).price);
      return () => ws.close();
    },
    0
  );

  return <span>{formatCurrency(price)}</span>;
}
```

| Angular AsyncPipe | Next.js Equivalent |
|------------------|-------------------|
| `value$ \| async` | Server: `await fetch()`, Client: `useQuery()` |
| `*ngIf="data$ \| async as data"` | `const { data } = useQuery()` or `await` |
| `*ngFor="let item of items$ \| async"` | `.map()` on fetched data |
| Loading state | `isLoading` from hooks or `<Suspense>` |
| Auto-subscription | React hooks / Suspense auto-handle |
| Auto-unsubscription | useEffect cleanup / Query cleanup |
| Observable chain | `useMemo` for derived values |
| Multiple observables | `useQueries` or `Promise.all` |
