---
title: Core Module Services to Providers/Context
impact: HIGH
impactDescription: Singleton service organization
tags: modules, core, services, singleton, context
---

## Core Module Services to Providers/Context

Angular CoreModule contains singleton services loaded once at app root. In Next.js, use Context providers in the root layout or module-level singletons.

**Angular CoreModule (before):**

```typescript
// core/core.module.ts
import { NgModule, Optional, SkipSelf } from '@angular/core';
import { HttpClientModule, HTTP_INTERCEPTORS } from '@angular/common/http';

import { AuthService } from './services/auth.service';
import { UserService } from './services/user.service';
import { NotificationService } from './services/notification.service';
import { AuthInterceptor } from './interceptors/auth.interceptor';
import { ErrorInterceptor } from './interceptors/error.interceptor';

@NgModule({
  imports: [HttpClientModule],
  providers: [
    AuthService,
    UserService,
    NotificationService,
    { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
    { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true }
  ]
})
export class CoreModule {
  // Prevent reimport
  constructor(@Optional() @SkipSelf() parentModule: CoreModule) {
    if (parentModule) {
      throw new Error('CoreModule already loaded. Import in AppModule only.');
    }
  }
}
```

**Next.js Patterns (after):**

**Pattern 1: Context providers in root layout**

```tsx
// app/providers.tsx
'use client'

import { ReactNode } from 'react'
import { AuthProvider } from '@/contexts/AuthContext'
import { NotificationProvider } from '@/contexts/NotificationContext'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

const queryClient = new QueryClient()

export function Providers({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <NotificationProvider>
          {children}
        </NotificationProvider>
      </AuthProvider>
    </QueryClientProvider>
  )
}
```

```tsx
// app/layout.tsx
import { Providers } from './providers'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  )
}
```

**Pattern 2: Module-level singletons for server-side**

```typescript
// lib/services/user-service.ts
// Module-level singleton - same instance across imports
class UserService {
  private cache = new Map<string, User>()

  async getUser(id: string): Promise<User> {
    if (this.cache.has(id)) {
      return this.cache.get(id)!
    }
    const user = await fetchUser(id)
    this.cache.set(id, user)
    return user
  }
}

// Singleton export
export const userService = new UserService()
```

**Pattern 3: Fetch wrapper for interceptor-like behavior**

```typescript
// lib/fetch.ts
export async function apiFetch(url: string, options: RequestInit = {}) {
  const token = getAuthToken()

  const response = await fetch(url, {
    ...options,
    headers: {
      ...options.headers,
      'Authorization': token ? `Bearer ${token}` : '',
      'Content-Type': 'application/json',
    },
  })

  if (!response.ok) {
    handleError(response)
  }

  return response.json()
}
```

**Core module mapping:**

| Angular CoreModule | Next.js Equivalent |
|-------------------|-------------------|
| Singleton services | Context or module singleton |
| HTTP interceptors | Fetch wrapper function |
| Guard against reimport | Not needed (ES modules are singletons) |
| Root-only providers | Root layout providers |
