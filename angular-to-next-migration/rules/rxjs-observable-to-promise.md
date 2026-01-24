---
title: Observable to Promise/async-await
impact: HIGH
impactDescription: Core async pattern change
tags: rxjs, observable, promise, async
---

## Observable to Promise/async-await

Angular uses RxJS Observables extensively. Next.js/React typically uses Promises and async/await.

**Angular Observable (before):**

```typescript
// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  createUser(user: Partial<User>): Observable<User> {
    return this.http.post<User>('/api/users', user);
  }
}

// Component usage
@Component({ ... })
export class UserListComponent implements OnInit, OnDestroy {
  users: User[] = [];
  loading = true;
  private subscription?: Subscription;

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.subscription = this.userService.getUsers().subscribe({
      next: (users) => {
        this.users = users;
        this.loading = false;
      },
      error: (err) => {
        console.error(err);
        this.loading = false;
      }
    });
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }
}
```

**Next.js Promise/async-await (after):**

```typescript
// lib/user-service.ts
export async function getUsers(): Promise<User[]> {
  const response = await fetch('/api/users')
  if (!response.ok) throw new Error('Failed to fetch users')
  return response.json()
}

export async function getUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`)
  if (!response.ok) throw new Error('Failed to fetch user')
  return response.json()
}

export async function createUser(user: Partial<User>): Promise<User> {
  const response = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user),
  })
  if (!response.ok) throw new Error('Failed to create user')
  return response.json()
}
```

**Server Component usage:**

```tsx
// app/users/page.tsx
import { getUsers } from '@/lib/user-service'

export default async function UsersPage() {
  const users = await getUsers()

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

**Client Component usage:**

```tsx
// components/UserList.tsx
'use client'

import { useState, useEffect } from 'react'
import { getUsers, User } from '@/lib/user-service'

export default function UserList() {
  const [users, setUsers] = useState<User[]>([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    let cancelled = false

    async function fetchUsers() {
      try {
        const data = await getUsers()
        if (!cancelled) {
          setUsers(data)
        }
      } catch (err) {
        if (!cancelled) {
          setError(err as Error)
        }
      } finally {
        if (!cancelled) {
          setLoading(false)
        }
      }
    }

    fetchUsers()

    // Cleanup (like unsubscribe)
    return () => {
      cancelled = true
    }
  }, [])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

**Converting Observable to Promise:**

```typescript
// If you need to convert existing Observable code:

// Angular (Observable)
this.http.get<User[]>('/api/users').subscribe(...)

// Convert using firstValueFrom (for single values)
import { firstValueFrom } from 'rxjs'
const users = await firstValueFrom(this.http.get<User[]>('/api/users'))

// In Next.js, just use fetch directly
const users = await fetch('/api/users').then(r => r.json())
```

**Mapping:**

| RxJS Observable | JavaScript Promise |
|-----------------|-------------------|
| `Observable<T>` | `Promise<T>` |
| `.subscribe()` | `.then()` or `await` |
| `unsubscribe()` | Cancel flag in useEffect |
| `catchError()` | `try/catch` |
| `finalize()` | `finally` |
| `next`, `error`, `complete` | resolve, reject, implicit completion |
