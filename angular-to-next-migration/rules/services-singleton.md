---
title: "providedIn: 'root' to Module Singleton"
impact: HIGH
impactDescription: Singleton service patterns
tags: services, singleton, providedIn, state
---

## providedIn: 'root' to Module Singleton

Angular's `providedIn: 'root'` creates singleton services. In JavaScript, module-level variables are natural singletons.

**Angular Singleton Service (before):**

```typescript
// auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private currentUser: User | null = null;
  private token: string | null = null;

  login(credentials: Credentials): Observable<User> {
    return this.http.post<AuthResponse>('/api/login', credentials).pipe(
      tap(response => {
        this.currentUser = response.user;
        this.token = response.token;
        localStorage.setItem('token', response.token);
      }),
      map(response => response.user)
    );
  }

  logout(): void {
    this.currentUser = null;
    this.token = null;
    localStorage.removeItem('token');
  }

  getCurrentUser(): User | null {
    return this.currentUser;
  }

  getToken(): string | null {
    return this.token;
  }

  isAuthenticated(): boolean {
    return !!this.token;
  }
}

// cache.service.ts
@Injectable({ providedIn: 'root' })
export class CacheService {
  private cache = new Map<string, { data: any; expiry: number }>();

  get<T>(key: string): T | null {
    const item = this.cache.get(key);
    if (!item) return null;
    if (Date.now() > item.expiry) {
      this.cache.delete(key);
      return null;
    }
    return item.data as T;
  }

  set<T>(key: string, data: T, ttlMs: number): void {
    this.cache.set(key, { data, expiry: Date.now() + ttlMs });
  }
}
```

**Next.js Module Singleton (after):**

```typescript
// lib/auth.ts
// Module-level state = singleton

let currentUser: User | null = null
let token: string | null = null

export async function login(credentials: Credentials): Promise<User> {
  const response = await fetch('/api/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(credentials),
  })

  if (!response.ok) throw new Error('Login failed')

  const data: AuthResponse = await response.json()
  currentUser = data.user
  token = data.token

  if (typeof window !== 'undefined') {
    localStorage.setItem('token', data.token)
  }

  return data.user
}

export function logout(): void {
  currentUser = null
  token = null
  if (typeof window !== 'undefined') {
    localStorage.removeItem('token')
  }
}

export function getCurrentUser(): User | null {
  return currentUser
}

export function getToken(): string | null {
  return token
}

export function isAuthenticated(): boolean {
  return !!token
}
```

```typescript
// lib/cache.ts
const cache = new Map<string, { data: unknown; expiry: number }>()

export function getCached<T>(key: string): T | null {
  const item = cache.get(key)
  if (!item) return null
  if (Date.now() > item.expiry) {
    cache.delete(key)
    return null
  }
  return item.data as T
}

export function setCache<T>(key: string, data: T, ttlMs: number): void {
  cache.set(key, { data, expiry: Date.now() + ttlMs })
}

export function clearCache(): void {
  cache.clear()
}
```

**Class-based singleton (alternative):**

```typescript
// lib/services/api-client.ts
class ApiClient {
  private static instance: ApiClient
  private baseUrl: string

  private constructor() {
    this.baseUrl = process.env.NEXT_PUBLIC_API_URL || ''
  }

  static getInstance(): ApiClient {
    if (!ApiClient.instance) {
      ApiClient.instance = new ApiClient()
    }
    return ApiClient.instance
  }

  async get<T>(path: string): Promise<T> {
    const response = await fetch(`${this.baseUrl}${path}`)
    return response.json()
  }
}

export const apiClient = ApiClient.getInstance()
```

**For React state, use Zustand:**

```typescript
// stores/auth-store.ts
import { create } from 'zustand'

interface AuthState {
  user: User | null
  token: string | null
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  token: null,

  login: async (credentials) => {
    const response = await fetch('/api/login', {
      method: 'POST',
      body: JSON.stringify(credentials),
    })
    const data = await response.json()
    set({ user: data.user, token: data.token })
  },

  logout: () => {
    set({ user: null, token: null })
  },
}))
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `providedIn: 'root'` | Module-level variable |
| Class instance state | Module state or Zustand |
| `@Injectable()` singleton | `export const instance` |
| Service injection | Direct import |
