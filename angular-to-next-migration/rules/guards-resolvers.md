---
title: Migrate Resolvers to RSC Data Fetching
impact: HIGH
impactDescription: Pre-fetch data before route activation
tags: guards, resolvers, data-fetching, rsc
---

## Migrate Resolvers to RSC Data Fetching

Convert Angular's route resolvers to React Server Components for data fetching before render.

**Angular Pattern (before):**

```typescript
// user.resolver.ts
import { Injectable } from '@angular/core';
import {
  Resolve,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router
} from '@angular/router';
import { Observable, EMPTY } from 'rxjs';
import { catchError } from 'rxjs/operators';
import { UserService } from './user.service';
import { User } from './user.model';

@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(
    private userService: UserService,
    private router: Router
  ) {}

  resolve(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<User> {
    const userId = route.paramMap.get('id')!;

    return this.userService.getUser(userId).pipe(
      catchError(error => {
        console.error('Error loading user', error);
        this.router.navigate(['/not-found']);
        return EMPTY;
      })
    );
  }
}

// Multiple resolvers
@Injectable({ providedIn: 'root' })
export class DashboardResolver implements Resolve<DashboardData> {
  constructor(
    private userService: UserService,
    private statsService: StatsService
  ) {}

  resolve(): Observable<DashboardData> {
    return forkJoin({
      user: this.userService.getCurrentUser(),
      stats: this.statsService.getStats(),
      notifications: this.userService.getNotifications()
    });
  }
}

// app-routing.module.ts
{
  path: 'user/:id',
  component: UserDetailComponent,
  resolve: { user: UserResolver }
}

// user-detail.component.ts
@Component({ ... })
export class UserDetailComponent implements OnInit {
  user!: User;

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    this.user = this.route.snapshot.data['user'];
    // Or reactive
    this.route.data.subscribe(data => {
      this.user = data['user'];
    });
  }
}
```

**Next.js Pattern (after) - Server Components:**

```typescript
// app/user/[id]/page.tsx
import { notFound } from 'next/navigation';
import { getUser } from '@/lib/api/users';
import { UserDetail } from '@/components/UserDetail';

interface Props {
  params: Promise<{ id: string }>;
}

export default async function UserPage({ params }: Props) {
  const { id } = await params;
  const user = await getUser(id);

  if (!user) {
    notFound();
  }

  return <UserDetail user={user} />;
}

// lib/api/users.ts
export async function getUser(id: string) {
  try {
    const response = await fetch(`${process.env.API_URL}/users/${id}`, {
      next: { revalidate: 60 },
    });

    if (!response.ok) {
      if (response.status === 404) {
        return null;
      }
      throw new Error(`Failed to fetch user: ${response.status}`);
    }

    return response.json();
  } catch (error) {
    console.error('Error loading user:', error);
    return null;
  }
}
```

**Parallel data fetching (like forkJoin):**

```typescript
// app/dashboard/page.tsx
import { Suspense } from 'react';
import { getCurrentUser, getNotifications } from '@/lib/api/users';
import { getStats } from '@/lib/api/stats';

export default async function DashboardPage() {
  // Parallel fetch - similar to forkJoin
  const [user, stats, notifications] = await Promise.all([
    getCurrentUser(),
    getStats(),
    getNotifications(),
  ]);

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <StatsSection stats={stats} />
      <NotificationList notifications={notifications} />
    </div>
  );
}

// With streaming - load critical data first
export default async function DashboardPage() {
  // Critical data - blocks render
  const user = await getCurrentUser();

  return (
    <div>
      <h1>Welcome, {user.name}</h1>

      {/* Non-critical data - streams in */}
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>

      <Suspense fallback={<NotificationSkeleton />}>
        <NotificationList />
      </Suspense>
    </div>
  );
}

// components/StatsSection.tsx
async function StatsSection() {
  const stats = await getStats();
  return <div>{/* render stats */}</div>;
}
```

**Loading state with loading.tsx:**

```typescript
// app/user/[id]/loading.tsx
export default function Loading() {
  return (
    <div className="animate-pulse">
      <div className="h-8 bg-gray-200 rounded w-48 mb-4" />
      <div className="h-4 bg-gray-200 rounded w-full mb-2" />
      <div className="h-4 bg-gray-200 rounded w-3/4" />
    </div>
  );
}
```

**Error handling with error.tsx:**

```typescript
// app/user/[id]/error.tsx
'use client';

import { useEffect } from 'react';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    console.error('User page error:', error);
  }, [error]);

  return (
    <div className="text-center py-10">
      <h2 className="text-xl font-bold">Failed to load user</h2>
      <p className="text-gray-600 mt-2">{error.message}</p>
      <button
        onClick={reset}
        className="mt-4 px-4 py-2 bg-blue-500 text-white rounded"
      >
        Try again
      </button>
    </div>
  );
}
```

**Client-side data fetching with hooks:**

```typescript
// For cases where you need client-side resolver-like behavior
// hooks/useResolvedData.ts
'use client';

import { useEffect, useState } from 'react';
import { useRouter } from 'next/navigation';

interface UseResolvedDataOptions<T> {
  fetcher: () => Promise<T>;
  onError?: (error: Error) => void;
  redirectOnError?: string;
}

export function useResolvedData<T>({
  fetcher,
  onError,
  redirectOnError,
}: UseResolvedDataOptions<T>) {
  const router = useRouter();
  const [data, setData] = useState<T | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    fetcher()
      .then(setData)
      .catch((err) => {
        setError(err);
        onError?.(err);
        if (redirectOnError) {
          router.push(redirectOnError);
        }
      })
      .finally(() => setIsLoading(false));
  }, [fetcher, onError, redirectOnError, router]);

  return { data, isLoading, error };
}

// Usage
'use client';

export function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading } = useResolvedData({
    fetcher: () => fetchUser(userId),
    redirectOnError: '/not-found',
  });

  if (isLoading) return <LoadingSpinner />;

  return <div>{user?.name}</div>;
}
```

**Using React Query for resolver-like behavior:**

```typescript
// hooks/useUser.ts
'use client';

import { useQuery } from '@tanstack/react-query';
import { useRouter } from 'next/navigation';
import { useEffect } from 'react';
import { getUser } from '@/lib/api/users';

export function useUser(userId: string) {
  const router = useRouter();

  const query = useQuery({
    queryKey: ['user', userId],
    queryFn: () => getUser(userId),
  });

  useEffect(() => {
    if (query.error) {
      router.push('/not-found');
    }
  }, [query.error, router]);

  return query;
}

// Prefetching like Angular resolver (runs before navigation completes)
// This can be done in a parent component or layout
export async function prefetchUser(queryClient: QueryClient, userId: string) {
  await queryClient.prefetchQuery({
    queryKey: ['user', userId],
    queryFn: () => getUser(userId),
  });
}
```

**generateStaticParams for static generation:**

```typescript
// app/user/[id]/page.tsx
import { getUsers, getUser } from '@/lib/api/users';

// Pre-generate pages at build time (like resolver for SSG)
export async function generateStaticParams() {
  const users = await getUsers();
  return users.map((user) => ({ id: user.id }));
}

export default async function UserPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const user = await getUser(id);
  return <UserDetail user={user} />;
}
```

| Angular | Next.js |
|---------|---------|
| `Resolver` interface | Server Component async function |
| `resolve()` method | Direct data fetching in page |
| `route.paramMap.get()` | `params` prop |
| `route.snapshot.data` | Props from parent component |
| `forkJoin` for parallel | `Promise.all()` |
| `EMPTY` on error | `notFound()` or `redirect()` |
| Loading state | `loading.tsx` or Suspense |
| Error handling | `error.tsx` or try/catch |
| `catchError` operator | try/catch with redirect |
| Route data subscription | Server component re-render |
