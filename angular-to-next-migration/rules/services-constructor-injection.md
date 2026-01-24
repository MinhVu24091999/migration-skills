---
title: Constructor Injection to Imports
impact: CRITICAL
impactDescription: Dependency access pattern change
tags: services, constructor, injection, imports
---

## Constructor Injection to Imports

Angular uses constructor injection for dependencies. React/Next.js uses direct imports.

**Angular Constructor Injection (before):**

```typescript
// user.component.ts
@Component({ ... })
export class UserComponent implements OnInit {
  users: User[] = [];
  currentUser: User | null = null;

  constructor(
    private userService: UserService,
    private authService: AuthService,
    private router: Router,
    private route: ActivatedRoute,
    private http: HttpClient,
    private fb: FormBuilder,
    @Inject(API_URL) private apiUrl: string,
    @Optional() private analytics?: AnalyticsService
  ) {}

  ngOnInit(): void {
    this.currentUser = this.authService.getCurrentUser();
    this.loadUsers();
  }

  private loadUsers(): void {
    this.userService.getUsers().subscribe(
      users => this.users = users
    );
  }

  navigateToUser(id: string): void {
    this.router.navigate(['/users', id]);
  }
}
```

**Next.js Direct Imports (after):**

```tsx
// app/users/page.tsx
// Import what you need directly - no injection!
import { getUsers } from '@/lib/user-service'
import { getCurrentUser } from '@/lib/auth'
import UserList from '@/components/UserList'

// Server Component - no 'use client' needed
export default async function UsersPage() {
  const [users, currentUser] = await Promise.all([
    getUsers(),
    getCurrentUser(),
  ])

  return (
    <div>
      <h1>Welcome, {currentUser?.name}</h1>
      <UserList users={users} />
    </div>
  )
}
```

**Client component version:**

```tsx
// components/UserManager.tsx
'use client'

import { useEffect, useState } from 'react'
import { useRouter, useParams } from 'next/navigation'
import { getUsers, User } from '@/lib/user-service'
import { useAuth } from '@/contexts/AuthContext'
import { analytics } from '@/lib/analytics' // Optional dependency

export default function UserManager() {
  const [users, setUsers] = useState<User[]>([])
  const router = useRouter()
  const params = useParams()
  const { currentUser } = useAuth()

  useEffect(() => {
    getUsers().then(setUsers)
  }, [])

  const navigateToUser = (id: string) => {
    router.push(`/users/${id}`)
  }

  const trackEvent = (event: string) => {
    analytics?.track(event) // Optional chaining for optional deps
  }

  return (
    <div>
      <h1>Welcome, {currentUser?.name}</h1>
      {users.map(user => (
        <button key={user.id} onClick={() => navigateToUser(user.id)}>
          {user.name}
        </button>
      ))}
    </div>
  )
}
```

**Dependency types and their replacements:**

```typescript
// Angular                           // Next.js

// HTTP Client
constructor(private http: HttpClient)
// → import fetch or custom client
import { apiClient } from '@/lib/api-client'

// Router
constructor(private router: Router)
// → import useRouter hook
import { useRouter } from 'next/navigation'

// Activated Route
constructor(private route: ActivatedRoute)
// → import useParams/useSearchParams
import { useParams, useSearchParams } from 'next/navigation'

// Form Builder
constructor(private fb: FormBuilder)
// → import react-hook-form
import { useForm } from 'react-hook-form'

// Injection Token
@Inject(API_URL) private apiUrl: string
// → import from environment or config
const apiUrl = process.env.NEXT_PUBLIC_API_URL

// Optional dependency
@Optional() private analytics?: AnalyticsService
// → optional chaining
analytics?.track(event)
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `constructor(private x: X)` | `import { x } from '...'` |
| `@Inject(TOKEN)` | `process.env.X` or config |
| `@Optional()` | Optional chaining `?.` |
| Service injection | Direct import or hook |
| Router injection | `useRouter()` |
| HttpClient injection | `fetch` or API client |
| ActivatedRoute | `useParams()`, `useSearchParams()` |
