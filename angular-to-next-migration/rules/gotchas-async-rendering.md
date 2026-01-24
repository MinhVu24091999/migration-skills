---
title: Async Components in Next.js
impact: HIGH
impactDescription: Next.js Server Components can be async functions
tags: gotchas, async, server-components, rendering
---

## Async Components in Next.js

Angular components cannot be async. Next.js Server Components can be async functions that await data before rendering.

**Angular - Cannot have async components:**

```typescript
// Angular - Components MUST be synchronous
// Data fetching happens in lifecycle hooks or services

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
export class UserListComponent implements OnInit {
  users: User[] | null = null;
  loading = true;
  error: string | null = null;

  constructor(private userService: UserService) {}

  ngOnInit() {
    this.userService.getUsers().subscribe({
      next: (users) => {
        this.users = users;
        this.loading = false;
      },
      error: (err) => {
        this.error = err.message;
        this.loading = false;
      }
    });
  }
}

// With resolver (route-level data fetching)
@Injectable({ providedIn: 'root' })
export class UsersResolver implements Resolve<User[]> {
  constructor(private userService: UserService) {}

  resolve(): Observable<User[]> {
    return this.userService.getUsers();
  }
}

// Route config
{
  path: 'users',
  component: UserListComponent,
  resolve: { users: UsersResolver }
}
```

**Next.js - Async Server Components:**

```tsx
// Next.js Server Component - Can be async!
// app/users/page.tsx

async function getUsers() {
  const res = await fetch('https://api.example.com/users', {
    cache: 'no-store' // or 'force-cache' for static
  });
  if (!res.ok) throw new Error('Failed to fetch users');
  return res.json();
}

// The component itself is async
export default async function UsersPage() {
  const users = await getUsers(); // Await directly in component!

  return (
    <ul>
      {users.map((user: User) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

// No loading state needed in component - Next.js handles it
// Loading UI in app/users/loading.tsx
export default function Loading() {
  return <div>Loading...</div>;
}

// Error handling in app/users/error.tsx
'use client'
export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

**Multiple async operations:**

```tsx
// Parallel data fetching
async function getUser(id: string) {
  const res = await fetch(`https://api.example.com/users/${id}`);
  return res.json();
}

async function getUserPosts(userId: string) {
  const res = await fetch(`https://api.example.com/users/${userId}/posts`);
  return res.json();
}

export default async function UserPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;

  // Parallel fetching - much faster than sequential
  const [user, posts] = await Promise.all([
    getUser(id),
    getUserPosts(id)
  ]);

  return (
    <div>
      <h1>{user.name}</h1>
      <ul>
        {posts.map((post: Post) => (
          <li key={post.id}>{post.title}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Streaming with Suspense:**

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';

// Fast data - renders immediately
async function getQuickStats() {
  const res = await fetch('/api/quick-stats');
  return res.json();
}

// Slow data - streamed in later
async function getAnalytics() {
  const res = await fetch('/api/analytics');
  return res.json();
}

export default async function Dashboard() {
  const quickStats = await getQuickStats();

  return (
    <div>
      {/* Renders immediately */}
      <QuickStats data={quickStats} />

      {/* Streamed in when ready */}
      <Suspense fallback={<AnalyticsSkeleton />}>
        <Analytics />
      </Suspense>
    </div>
  );
}

async function Analytics() {
  const data = await getAnalytics();
  return <AnalyticsChart data={data} />;
}
```

**Client Components - Still synchronous:**

```tsx
// Client components cannot be async
// They use hooks for data fetching
'use client'

import { useState, useEffect } from 'react';

export function ClientUserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch('/api/users')
      .then(res => res.json())
      .then(data => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <div>Loading...</div>;

  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

**Key differences:**

| Aspect | Angular | Next.js Server Components |
|--------|---------|--------------------------|
| Async components | Not supported | Native support |
| Data fetching | Lifecycle hooks, resolvers | Direct await |
| Loading state | Manual (ngIf) | loading.tsx file |
| Error handling | Manual (ngIf, ErrorHandler) | error.tsx file |
| Streaming | Not built-in | Suspense boundaries |
| Parallel fetching | forkJoin, combineLatest | Promise.all |
| Caching | HttpClient interceptors | fetch cache options |

**When to use which approach:**

| Scenario | Use Server Component (async) | Use Client Component |
|----------|------------------------------|---------------------|
| Initial page data | Yes | No |
| SEO-critical data | Yes | No |
| User interactions | No | Yes |
| Real-time updates | No | Yes |
| Form handling | No | Yes |
| Browser APIs | No | Yes |
