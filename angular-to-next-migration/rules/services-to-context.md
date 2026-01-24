---
title: DI Services to React Context
impact: HIGH
impactDescription: Shared state and dependencies
tags: services, context, di, state
---

## DI Services to React Context

Angular's dependency injection provides services to component trees. React Context provides similar hierarchical access.

**Angular Service with DI (before):**

```typescript
// theme.service.ts
@Injectable({ providedIn: 'root' })
export class ThemeService {
  private theme = new BehaviorSubject<'light' | 'dark'>('light');
  theme$ = this.theme.asObservable();

  toggleTheme(): void {
    this.theme.next(this.theme.value === 'light' ? 'dark' : 'light');
  }

  setTheme(theme: 'light' | 'dark'): void {
    this.theme.next(theme);
  }
}

// Component using service
@Component({ ... })
export class HeaderComponent {
  theme$ = this.themeService.theme$;

  constructor(private themeService: ThemeService) {}

  toggleTheme(): void {
    this.themeService.toggleTheme();
  }
}

// Child component - same service instance
@Component({ ... })
export class ThemeToggleComponent {
  constructor(private themeService: ThemeService) {}

  toggle(): void {
    this.themeService.toggleTheme();
  }
}
```

**Next.js React Context (after):**

```tsx
// contexts/ThemeContext.tsx
'use client'

import {
  createContext,
  useContext,
  useState,
  useCallback,
  ReactNode,
} from 'react'

type Theme = 'light' | 'dark'

interface ThemeContextType {
  theme: Theme
  toggleTheme: () => void
  setTheme: (theme: Theme) => void
}

const ThemeContext = createContext<ThemeContextType | null>(null)

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setThemeState] = useState<Theme>('light')

  const toggleTheme = useCallback(() => {
    setThemeState(prev => prev === 'light' ? 'dark' : 'light')
  }, [])

  const setTheme = useCallback((newTheme: Theme) => {
    setThemeState(newTheme)
  }, [])

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme, setTheme }}>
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

**Setup in root layout:**

```tsx
// app/layout.tsx
import { ThemeProvider } from '@/contexts/ThemeContext'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <ThemeProvider>
          {children}
        </ThemeProvider>
      </body>
    </html>
  )
}
```

**Usage in components:**

```tsx
// components/Header.tsx
'use client'

import { useTheme } from '@/contexts/ThemeContext'

export default function Header() {
  const { theme, toggleTheme } = useTheme()

  return (
    <header className={theme}>
      <button onClick={toggleTheme}>
        Current: {theme}
      </button>
    </header>
  )
}

// components/ThemeToggle.tsx
'use client'

import { useTheme } from '@/contexts/ThemeContext'

export default function ThemeToggle() {
  const { toggleTheme } = useTheme()

  return (
    <button onClick={toggleTheme}>
      Toggle Theme
    </button>
  )
}
```

**Multiple providers:**

```tsx
// app/providers.tsx
'use client'

import { ReactNode } from 'react'
import { ThemeProvider } from '@/contexts/ThemeContext'
import { AuthProvider } from '@/contexts/AuthContext'
import { NotificationProvider } from '@/contexts/NotificationContext'

export function Providers({ children }: { children: ReactNode }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <NotificationProvider>
          {children}
        </NotificationProvider>
      </ThemeProvider>
    </AuthProvider>
  )
}

// app/layout.tsx
import { Providers } from './providers'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

**Mapping:**

| Angular DI | React Context |
|------------|---------------|
| `@Injectable()` | `createContext()` |
| `providedIn: 'root'` | Provider in root layout |
| Constructor injection | `useContext()` hook |
| BehaviorSubject | `useState` in provider |
| Service methods | Context value functions |
| Hierarchical DI | Nested providers |
