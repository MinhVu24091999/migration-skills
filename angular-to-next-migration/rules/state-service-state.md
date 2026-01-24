---
title: Service State to React Context
impact: MEDIUM
impactDescription: Dependency injection to context pattern
tags: state, services, context, providers
---

## Service State to React Context

Angular services with state shared via dependency injection can be migrated to React Context for component tree state sharing.

**Angular Service State (before):**

```typescript
// services/theme.service.ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private theme = new BehaviorSubject<'light' | 'dark'>('light');
  theme$ = this.theme.asObservable();

  constructor() {
    // Initialize from localStorage
    const saved = localStorage.getItem('theme') as 'light' | 'dark';
    if (saved) {
      this.theme.next(saved);
    }
  }

  get currentTheme(): 'light' | 'dark' {
    return this.theme.value;
  }

  setTheme(theme: 'light' | 'dark'): void {
    this.theme.next(theme);
    localStorage.setItem('theme', theme);
    document.documentElement.setAttribute('data-theme', theme);
  }

  toggleTheme(): void {
    this.setTheme(this.currentTheme === 'light' ? 'dark' : 'light');
  }
}
```

```typescript
// services/auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private user = new BehaviorSubject<User | null>(null);
  private token = new BehaviorSubject<string | null>(null);

  user$ = this.user.asObservable();
  isAuthenticated$ = this.user$.pipe(map(user => !!user));

  constructor(private http: HttpClient) {
    this.loadFromStorage();
  }

  private loadFromStorage(): void {
    const token = localStorage.getItem('token');
    const user = localStorage.getItem('user');
    if (token && user) {
      this.token.next(token);
      this.user.next(JSON.parse(user));
    }
  }

  async login(email: string, password: string): Promise<void> {
    const response = await this.http
      .post<{ user: User; token: string }>('/api/auth/login', { email, password })
      .toPromise();

    if (response) {
      this.user.next(response.user);
      this.token.next(response.token);
      localStorage.setItem('token', response.token);
      localStorage.setItem('user', JSON.stringify(response.user));
    }
  }

  logout(): void {
    this.user.next(null);
    this.token.next(null);
    localStorage.removeItem('token');
    localStorage.removeItem('user');
  }

  getToken(): string | null {
    return this.token.value;
  }
}
```

```typescript
// Component usage
@Component({...})
export class NavbarComponent {
  theme$ = this.themeService.theme$;
  user$ = this.authService.user$;

  constructor(
    private themeService: ThemeService,
    private authService: AuthService
  ) {}

  toggleTheme(): void {
    this.themeService.toggleTheme();
  }

  logout(): void {
    this.authService.logout();
  }
}
```

**Next.js React Context (after):**

```typescript
// contexts/theme-context.tsx
'use client'

import {
  createContext,
  useContext,
  useState,
  useEffect,
  useCallback,
  ReactNode,
} from 'react'

type Theme = 'light' | 'dark'

interface ThemeContextValue {
  theme: Theme
  setTheme: (theme: Theme) => void
  toggleTheme: () => void
}

const ThemeContext = createContext<ThemeContextValue | null>(null)

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setThemeState] = useState<Theme>('light')
  const [mounted, setMounted] = useState(false)

  // Initialize from localStorage after mount
  useEffect(() => {
    const saved = localStorage.getItem('theme') as Theme
    if (saved) {
      setThemeState(saved)
    }
    setMounted(true)
  }, [])

  // Apply theme to document
  useEffect(() => {
    if (mounted) {
      document.documentElement.setAttribute('data-theme', theme)
    }
  }, [theme, mounted])

  const setTheme = useCallback((newTheme: Theme) => {
    setThemeState(newTheme)
    localStorage.setItem('theme', newTheme)
  }, [])

  const toggleTheme = useCallback(() => {
    setTheme(theme === 'light' ? 'dark' : 'light')
  }, [theme, setTheme])

  // Prevent hydration mismatch
  if (!mounted) {
    return <>{children}</>
  }

  return (
    <ThemeContext.Provider value={{ theme, setTheme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const context = useContext(ThemeContext)
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider')
  }
  return context
}
```

```typescript
// contexts/auth-context.tsx
'use client'

import {
  createContext,
  useContext,
  useState,
  useEffect,
  useCallback,
  ReactNode,
} from 'react'

interface User {
  id: string
  name: string
  email: string
}

interface AuthContextValue {
  user: User | null
  isAuthenticated: boolean
  isLoading: boolean
  login: (email: string, password: string) => Promise<void>
  logout: () => void
  getToken: () => string | null
}

const AuthContext = createContext<AuthContextValue | null>(null)

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null)
  const [token, setToken] = useState<string | null>(null)
  const [isLoading, setIsLoading] = useState(true)

  // Load from storage on mount
  useEffect(() => {
    const savedToken = localStorage.getItem('token')
    const savedUser = localStorage.getItem('user')

    if (savedToken && savedUser) {
      setToken(savedToken)
      setUser(JSON.parse(savedUser))
    }
    setIsLoading(false)
  }, [])

  const login = useCallback(async (email: string, password: string) => {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password }),
    })

    if (!response.ok) {
      throw new Error('Login failed')
    }

    const data = await response.json()
    setUser(data.user)
    setToken(data.token)
    localStorage.setItem('token', data.token)
    localStorage.setItem('user', JSON.stringify(data.user))
  }, [])

  const logout = useCallback(() => {
    setUser(null)
    setToken(null)
    localStorage.removeItem('token')
    localStorage.removeItem('user')
  }, [])

  const getToken = useCallback(() => token, [token])

  return (
    <AuthContext.Provider
      value={{
        user,
        isAuthenticated: !!user,
        isLoading,
        login,
        logout,
        getToken,
      }}
    >
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const context = useContext(AuthContext)
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider')
  }
  return context
}
```

```tsx
// app/layout.tsx
import { ThemeProvider } from '@/contexts/theme-context'
import { AuthProvider } from '@/contexts/auth-context'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <AuthProvider>
          <ThemeProvider>
            {children}
          </ThemeProvider>
        </AuthProvider>
      </body>
    </html>
  )
}
```

```tsx
// components/Navbar.tsx
'use client'

import { useTheme } from '@/contexts/theme-context'
import { useAuth } from '@/contexts/auth-context'

export default function Navbar() {
  const { theme, toggleTheme } = useTheme()
  const { user, logout, isAuthenticated } = useAuth()

  return (
    <nav>
      <button onClick={toggleTheme}>
        {theme === 'light' ? '🌙' : '☀️'}
      </button>

      {isAuthenticated ? (
        <>
          <span>Welcome, {user?.name}</span>
          <button onClick={logout}>Logout</button>
        </>
      ) : (
        <a href="/login">Login</a>
      )}
    </nav>
  )
}
```

**Mapping:**

| Angular Service Pattern | React Context Equivalent |
|------------------------|-------------------------|
| `@Injectable({ providedIn: 'root' })` | Context at root layout |
| `BehaviorSubject` | `useState` |
| `subject.asObservable()` | Context value |
| `subject.next(value)` | setState function |
| `subject.value` | Current state value |
| Constructor injection | `useContext` hook |
| Service method | Context function |
| `providedIn: 'any'` | Provider at specific level |
| Hierarchical injection | Nested providers |
| Service initialization | `useEffect` on mount |
