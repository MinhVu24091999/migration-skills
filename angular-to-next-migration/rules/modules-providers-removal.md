---
title: Remove providers Array Pattern
impact: CRITICAL
impactDescription: Dependency injection removal
tags: modules, providers, dependency-injection, migration
---

## Remove providers Array Pattern

Angular's `providers` array registers services for dependency injection. React doesn't have DI - use direct imports or Context instead.

**Angular Providers (before):**

```typescript
// app.module.ts
@NgModule({
  providers: [
    UserService,
    AuthService,
    { provide: API_URL, useValue: 'https://api.example.com' },
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: LoggerService, useClass: ConsoleLoggerService },
    { provide: ConfigService, useFactory: configFactory, deps: [HttpClient] }
  ]
})
export class AppModule { }

// user.component.ts
@Component({ ... })
export class UserComponent {
  constructor(
    private userService: UserService,
    private authService: AuthService,
    @Inject(API_URL) private apiUrl: string
  ) {}
}
```

**Next.js Patterns (after):**

**Pattern 1: Direct imports for stateless services**

```typescript
// lib/user-service.ts
const API_URL = process.env.NEXT_PUBLIC_API_URL

export async function getUsers() {
  const response = await fetch(`${API_URL}/users`)
  return response.json()
}

export async function getUser(id: string) {
  const response = await fetch(`${API_URL}/users/${id}`)
  return response.json()
}
```

```tsx
// app/users/page.tsx
import { getUsers } from '@/lib/user-service'

export default async function UsersPage() {
  const users = await getUsers()
  return <UserList users={users} />
}
```

**Pattern 2: Context for stateful/shared services**

```tsx
// contexts/AuthContext.tsx
'use client'

import { createContext, useContext, useState, ReactNode } from 'react'

interface AuthContextType {
  user: User | null
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

const AuthContext = createContext<AuthContextType | null>(null)

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null)

  const login = async (credentials: Credentials) => {
    const user = await authenticate(credentials)
    setUser(user)
  }

  const logout = () => setUser(null)

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const context = useContext(AuthContext)
  if (!context) throw new Error('useAuth must be used within AuthProvider')
  return context
}
```

**Provider types mapping:**

| Angular Provider | Next.js Equivalent |
|-----------------|-------------------|
| Class provider | Direct import or Context |
| Value provider | Environment variable or constant |
| Factory provider | Factory function |
| `multi: true` | Compose functions/middleware |
