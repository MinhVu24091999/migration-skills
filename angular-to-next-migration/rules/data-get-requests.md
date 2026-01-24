---
title: http.get() to fetch in React Server Components
impact: HIGH
impactDescription: Server-side data fetching transformation
tags: data-fetching, get, rsc, server-components
---

## http.get() to fetch in React Server Components

Angular's `http.get()` returns an Observable that must be subscribed to. In Next.js Server Components, you can directly `await` fetch calls, making data fetching simpler and more intuitive. Server Components fetch data on the server, reducing client-side JavaScript.

**Angular http.get() (before):**

```typescript
// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  getUserById(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  getUserWithParams(filters: UserFilters): Observable<User[]> {
    const params = new HttpParams()
      .set('status', filters.status)
      .set('role', filters.role)
      .set('limit', filters.limit.toString());

    return this.http.get<User[]>('/api/users', { params });
  }
}

// user-list.component.ts
@Component({
  selector: 'app-user-list',
  template: `
    <div *ngIf="loading">Loading...</div>
    <div *ngIf="error">{{ error }}</div>
    <ul *ngIf="users">
      <li *ngFor="let user of users">{{ user.name }}</li>
    </ul>
  `
})
export class UserListComponent implements OnInit, OnDestroy {
  users: User[] = [];
  loading = true;
  error: string | null = null;
  private subscription = new Subscription();

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.subscription.add(
      this.userService.getUsers().subscribe({
        next: (users) => {
          this.users = users;
          this.loading = false;
        },
        error: (err) => {
          this.error = err.message;
          this.loading = false;
        }
      })
    );
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}

// user-detail.component.ts
@Component({
  selector: 'app-user-detail',
  template: `
    <div *ngIf="user">
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
    </div>
  `
})
export class UserDetailComponent implements OnInit {
  user: User | null = null;

  constructor(
    private route: ActivatedRoute,
    private userService: UserService
  ) {}

  ngOnInit(): void {
    this.route.params.pipe(
      switchMap(params => this.userService.getUserById(params['id']))
    ).subscribe(user => this.user = user);
  }
}
```

**Next.js fetch in RSC (after):**

```typescript
// lib/users.ts
export async function getUsers(): Promise<User[]> {
  const response = await fetch(`${process.env.API_URL}/api/users`, {
    // Cache for 60 seconds (ISR behavior)
    next: { revalidate: 60 },
  });

  if (!response.ok) {
    throw new Error('Failed to fetch users');
  }

  return response.json();
}

export async function getUserById(id: string): Promise<User> {
  const response = await fetch(`${process.env.API_URL}/api/users/${id}`, {
    // Cache until manually revalidated
    next: { tags: ['user', `user-${id}`] },
  });

  if (!response.ok) {
    throw new Error('Failed to fetch user');
  }

  return response.json();
}

export async function getUserWithParams(filters: UserFilters): Promise<User[]> {
  const params = new URLSearchParams({
    status: filters.status,
    role: filters.role,
    limit: filters.limit.toString(),
  });

  const response = await fetch(
    `${process.env.API_URL}/api/users?${params}`,
    { next: { revalidate: 60 } }
  );

  if (!response.ok) {
    throw new Error('Failed to fetch users');
  }

  return response.json();
}
```

```tsx
// app/users/page.tsx (Server Component - default)
import { getUsers } from '@/lib/users';
import { Suspense } from 'react';

// No 'use client' directive - this is a Server Component
export default async function UsersPage() {
  // Direct await - no subscription needed
  const users = await getUsers();

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

// With loading state using Suspense
export default async function UsersPageWithLoading() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <UserList />
    </Suspense>
  );
}

async function UserList() {
  const users = await getUsers();
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

```tsx
// app/users/[id]/page.tsx (Dynamic route Server Component)
import { getUserById } from '@/lib/users';
import { notFound } from 'next/navigation';

interface Props {
  params: Promise<{ id: string }>;
}

export default async function UserDetailPage({ params }: Props) {
  const { id } = await params;

  try {
    const user = await getUserById(id);

    return (
      <div>
        <h1>{user.name}</h1>
        <p>{user.email}</p>
      </div>
    );
  } catch (error) {
    notFound();
  }
}

// Generate static params for static generation
export async function generateStaticParams() {
  const users = await getUsers();
  return users.map(user => ({ id: user.id }));
}
```

**Parallel data fetching in Server Components:**

```tsx
// app/dashboard/page.tsx
import { getUsers, getStats, getRecentActivity } from '@/lib/api';

export default async function DashboardPage() {
  // Parallel fetch - all requests start simultaneously
  const [users, stats, activity] = await Promise.all([
    getUsers(),
    getStats(),
    getRecentActivity(),
  ]);

  return (
    <div>
      <StatsCard stats={stats} />
      <UserList users={users} />
      <ActivityFeed activity={activity} />
    </div>
  );
}
```

**Streaming with multiple Suspense boundaries:**

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <div>
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>

      <Suspense fallback={<UsersSkeleton />}>
        <UsersSection />
      </Suspense>

      <Suspense fallback={<ActivitySkeleton />}>
        <ActivitySection />
      </Suspense>
    </div>
  );
}

async function StatsSection() {
  const stats = await getStats();
  return <StatsCard stats={stats} />;
}

async function UsersSection() {
  const users = await getUsers();
  return <UserList users={users} />;
}

async function ActivitySection() {
  const activity = await getRecentActivity();
  return <ActivityFeed activity={activity} />;
}
```

**Mapping:**

| Angular http.get() | Next.js fetch in RSC |
|-------------------|---------------------|
| `http.get<T>(url)` | `await fetch(url)` |
| `.subscribe()` | Direct `await` |
| `Observable<T>` | `Promise<T>` |
| `ngOnInit` subscription | Top-level await in component |
| `ngOnDestroy` unsubscribe | Not needed (no subscriptions) |
| `*ngIf="loading"` | `<Suspense fallback={...}>` |
| `switchMap` with route params | `params` prop in page component |
| Service injection | Import functions directly |
| Client-side data fetching | Server-side by default |
