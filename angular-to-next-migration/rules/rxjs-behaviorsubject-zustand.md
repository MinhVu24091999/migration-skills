---
title: BehaviorSubject to Zustand
impact: HIGH
impactDescription: Global reactive state
tags: rxjs, behaviorsubject, zustand, state
---

## BehaviorSubject to Zustand

Angular services often use BehaviorSubject for global state. Zustand provides similar functionality in React.

**Angular BehaviorSubject Service (before):**

```typescript
// auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private userSubject = new BehaviorSubject<User | null>(null);
  private loadingSubject = new BehaviorSubject<boolean>(false);
  private errorSubject = new BehaviorSubject<string | null>(null);

  user$ = this.userSubject.asObservable();
  loading$ = this.loadingSubject.asObservable();
  error$ = this.errorSubject.asObservable();
  isAuthenticated$ = this.user$.pipe(map(user => !!user));

  get currentUser(): User | null {
    return this.userSubject.value;
  }

  async login(credentials: Credentials): Promise<void> {
    this.loadingSubject.next(true);
    this.errorSubject.next(null);

    try {
      const user = await this.http.post<User>('/api/login', credentials).toPromise();
      this.userSubject.next(user!);
      localStorage.setItem('user', JSON.stringify(user));
    } catch (error) {
      this.errorSubject.next('Login failed');
      throw error;
    } finally {
      this.loadingSubject.next(false);
    }
  }

  logout(): void {
    this.userSubject.next(null);
    localStorage.removeItem('user');
  }

  initializeFromStorage(): void {
    const stored = localStorage.getItem('user');
    if (stored) {
      this.userSubject.next(JSON.parse(stored));
    }
  }
}

// Component
@Component({ ... })
export class ProfileComponent {
  user$ = this.authService.user$;
  loading$ = this.authService.loading$;

  constructor(private authService: AuthService) {}
}
```

**Next.js Zustand Store (after):**

```typescript
// stores/auth-store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface User {
  id: string
  name: string
  email: string
}

interface Credentials {
  email: string
  password: string
}

interface AuthState {
  user: User | null
  loading: boolean
  error: string | null

  // Computed
  isAuthenticated: () => boolean

  // Actions
  login: (credentials: Credentials) => Promise<void>
  logout: () => void
  clearError: () => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set, get) => ({
      user: null,
      loading: false,
      error: null,

      isAuthenticated: () => get().user !== null,

      login: async (credentials) => {
        set({ loading: true, error: null })

        try {
          const response = await fetch('/api/login', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(credentials),
          })

          if (!response.ok) {
            throw new Error('Login failed')
          }

          const user = await response.json()
          set({ user, loading: false })
        } catch (error) {
          set({
            error: error instanceof Error ? error.message : 'Login failed',
            loading: false,
          })
          throw error
        }
      },

      logout: () => {
        set({ user: null, error: null })
      },

      clearError: () => {
        set({ error: null })
      },
    }),
    {
      name: 'auth-storage', // localStorage key
      partialize: (state) => ({ user: state.user }), // Only persist user
    }
  )
)
```

**Usage in components:**

```tsx
// components/Profile.tsx
'use client'

import { useAuthStore } from '@/stores/auth-store'

export default function Profile() {
  // Select specific slices for performance
  const user = useAuthStore(state => state.user)
  const loading = useAuthStore(state => state.loading)
  const logout = useAuthStore(state => state.logout)

  if (loading) return <div>Loading...</div>
  if (!user) return <div>Not logged in</div>

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <button onClick={logout}>Logout</button>
    </div>
  )
}

// components/LoginForm.tsx
'use client'

import { useState } from 'react'
import { useAuthStore } from '@/stores/auth-store'

export default function LoginForm() {
  const { login, loading, error } = useAuthStore()
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    try {
      await login({ email, password })
    } catch {
      // Error is in store
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {error && <div className="error">{error}</div>}
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        disabled={loading}
      />
      <input
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
        disabled={loading}
      />
      <button type="submit" disabled={loading}>
        {loading ? 'Logging in...' : 'Login'}
      </button>
    </form>
  )
}
```

**Accessing store outside React:**

```typescript
// Can access store state outside components
const currentUser = useAuthStore.getState().user
const isAuth = useAuthStore.getState().isAuthenticated()

// Subscribe to changes outside React
const unsubscribe = useAuthStore.subscribe(
  state => console.log('User changed:', state.user)
)
```

**Mapping:**

| RxJS BehaviorSubject | Zustand |
|---------------------|---------|
| `new BehaviorSubject(init)` | `create((set, get) => ({ value: init }))` |
| `subject.next(val)` | `set({ value: val })` |
| `subject.value` | `get().value` or `useStore(s => s.value)` |
| `subject.asObservable()` | `useStore(selector)` |
| `combineLatest` derived | Computed in store or selector |
| `localStorage` manual | `persist` middleware |
