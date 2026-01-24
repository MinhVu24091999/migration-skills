---
title: Hierarchical DI to Provider Nesting
impact: MEDIUM
impactDescription: Scoped service instances
tags: services, hierarchical, providers, scope
---

## Hierarchical DI to Provider Nesting

Angular supports hierarchical DI where child components get different service instances. React achieves this with nested Context providers.

**Angular Hierarchical DI (before):**

```typescript
// logger.service.ts
@Injectable()
export class LoggerService {
  constructor(private prefix: string = 'App') {}

  log(message: string): void {
    console.log(`[${this.prefix}] ${message}`);
  }
}

// Root module provides default instance
@NgModule({
  providers: [{ provide: LoggerService, useValue: new LoggerService('Root') }]
})
export class AppModule {}

// Feature module provides its own instance
@NgModule({
  providers: [{ provide: LoggerService, useValue: new LoggerService('Admin') }]
})
export class AdminModule {}

// Component-level provider
@Component({
  selector: 'app-user-panel',
  providers: [{ provide: LoggerService, useValue: new LoggerService('UserPanel') }],
  template: `...`
})
export class UserPanelComponent {
  constructor(private logger: LoggerService) {
    this.logger.log('Initialized'); // [UserPanel] Initialized
  }
}

// Child component gets parent's instance
@Component({
  selector: 'app-user-list',
  template: `...`
})
export class UserListComponent {
  constructor(private logger: LoggerService) {
    this.logger.log('List loaded'); // [UserPanel] List loaded
  }
}
```

**Next.js Context Nesting (after):**

```tsx
// contexts/LoggerContext.tsx
'use client'

import { createContext, useContext, ReactNode } from 'react'

interface Logger {
  log: (message: string) => void
  prefix: string
}

const LoggerContext = createContext<Logger | null>(null)

interface LoggerProviderProps {
  prefix: string
  children: ReactNode
}

export function LoggerProvider({ prefix, children }: LoggerProviderProps) {
  const logger: Logger = {
    prefix,
    log: (message: string) => {
      console.log(`[${prefix}] ${message}`)
    },
  }

  return (
    <LoggerContext.Provider value={logger}>
      {children}
    </LoggerContext.Provider>
  )
}

export function useLogger() {
  const context = useContext(LoggerContext)
  if (!context) {
    throw new Error('useLogger must be used within LoggerProvider')
  }
  return context
}
```

**Nested providers:**

```tsx
// app/layout.tsx
import { LoggerProvider } from '@/contexts/LoggerContext'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <LoggerProvider prefix="Root">
          {children}
        </LoggerProvider>
      </body>
    </html>
  )
}

// app/admin/layout.tsx
import { LoggerProvider } from '@/contexts/LoggerContext'

export default function AdminLayout({ children }) {
  return (
    <LoggerProvider prefix="Admin">
      {children}
    </LoggerProvider>
  )
}

// components/UserPanel.tsx
'use client'

import { LoggerProvider, useLogger } from '@/contexts/LoggerContext'
import UserList from './UserList'

export default function UserPanel() {
  return (
    <LoggerProvider prefix="UserPanel">
      <UserPanelContent />
    </LoggerProvider>
  )
}

function UserPanelContent() {
  const logger = useLogger()

  useEffect(() => {
    logger.log('Initialized') // [UserPanel] Initialized
  }, [])

  return <UserList />
}

// components/UserList.tsx
'use client'

import { useLogger } from '@/contexts/LoggerContext'

export default function UserList() {
  const logger = useLogger()

  useEffect(() => {
    logger.log('List loaded') // [UserPanel] List loaded (inherits from parent)
  }, [])

  return <ul>...</ul>
}
```

**Multiple context pattern:**

```tsx
// Composable providers
function Providers({ children, config }) {
  return (
    <AuthProvider>
      <ThemeProvider>
        <LoggerProvider prefix={config.appName}>
          <NotificationProvider>
            {children}
          </NotificationProvider>
        </LoggerProvider>
      </ThemeProvider>
    </AuthProvider>
  )
}

// Section-specific overrides
function AdminSection({ children }) {
  return (
    <LoggerProvider prefix="Admin">
      <PermissionProvider requiredRole="admin">
        {children}
      </PermissionProvider>
    </LoggerProvider>
  )
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| Module-level provider | Layout-level provider |
| Component-level provider | Component-level provider |
| Child inherits from parent | Child uses closest provider |
| `@SkipSelf()` | Access parent context manually |
| `@Host()` | Component-level provider only |
| `providedIn: 'any'` | Multiple provider instances |
