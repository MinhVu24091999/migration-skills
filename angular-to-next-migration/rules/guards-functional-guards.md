---
title: Migrate Functional Guards to Middleware
impact: MEDIUM
impactDescription: Modern Angular guard pattern
tags: guards, functional, middleware, routing
---

## Migrate Functional Guards to Middleware

Convert Angular's functional guards (introduced in Angular 14+) to Next.js middleware functions with similar composition patterns.

**Angular Pattern (before):**

```typescript
// Functional guards (Angular 14+)
// auth.guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';
import { map, take } from 'rxjs/operators';

export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  return authService.isAuthenticated$.pipe(
    take(1),
    map(isAuthenticated => {
      if (isAuthenticated) {
        return true;
      }
      return router.createUrlTree(['/login'], {
        queryParams: { returnUrl: state.url }
      });
    })
  );
};

// role.guard.ts
export const roleGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);
  const requiredRoles = route.data['roles'] as string[];

  return authService.user$.pipe(
    take(1),
    map(user => {
      if (!user) {
        return router.createUrlTree(['/login']);
      }
      if (requiredRoles.some(role => user.roles.includes(role))) {
        return true;
      }
      return router.createUrlTree(['/forbidden']);
    })
  );
};

// Composing guards
export const adminGuard: CanActivateFn = (route, state) => {
  const authResult = authGuard(route, state);
  // Chain guards manually or use combineLatest
  return authResult;
};

// app-routing.module.ts
const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardComponent,
    canActivate: [authGuard]
  },
  {
    path: 'admin',
    component: AdminComponent,
    canActivate: [authGuard, roleGuard],
    data: { roles: ['admin'] }
  }
];
```

**Next.js Pattern (after) - Functional Middleware:**

```typescript
// lib/guards/types.ts
import { NextRequest, NextResponse } from 'next/server';

export type GuardContext = {
  pathname: string;
  searchParams: URLSearchParams;
  token: any | null;
};

export type GuardResult =
  | { type: 'allow' }
  | { type: 'redirect'; url: string }
  | { type: 'forbidden' }
  | { type: 'unauthorized' };

export type Guard = (context: GuardContext) => Promise<GuardResult> | GuardResult;
```

**Functional guards:**

```typescript
// lib/guards/auth.ts
import { Guard, GuardResult } from './types';

export const authGuard: Guard = (context): GuardResult => {
  if (!context.token) {
    const returnUrl = encodeURIComponent(context.pathname);
    return { type: 'redirect', url: `/login?returnUrl=${returnUrl}` };
  }
  return { type: 'allow' };
};

// lib/guards/role.ts
export const createRoleGuard = (requiredRoles: string[]): Guard => {
  return (context): GuardResult => {
    if (!context.token) {
      return { type: 'unauthorized' };
    }

    const userRoles = (context.token.roles as string[]) || [];
    const hasRole = requiredRoles.some(role => userRoles.includes(role));

    if (!hasRole) {
      return { type: 'forbidden' };
    }

    return { type: 'allow' };
  };
};

// lib/guards/permission.ts
export const createPermissionGuard = (requiredPermissions: string[]): Guard => {
  return (context): GuardResult => {
    if (!context.token) {
      return { type: 'unauthorized' };
    }

    const userPermissions = (context.token.permissions as string[]) || [];
    const hasAll = requiredPermissions.every(p => userPermissions.includes(p));

    if (!hasAll) {
      return { type: 'forbidden' };
    }

    return { type: 'allow' };
  };
};

// lib/guards/subscription.ts
export const subscriptionGuard: Guard = (context): GuardResult => {
  if (!context.token?.hasActiveSubscription) {
    return { type: 'redirect', url: '/pricing' };
  }
  return { type: 'allow' };
};
```

**Guard composition:**

```typescript
// lib/guards/compose.ts
import { Guard, GuardResult, GuardContext } from './types';

// Run guards sequentially - first failure wins
export const composeGuards = (...guards: Guard[]): Guard => {
  return async (context: GuardContext): Promise<GuardResult> => {
    for (const guard of guards) {
      const result = await guard(context);
      if (result.type !== 'allow') {
        return result;
      }
    }
    return { type: 'allow' };
  };
};

// Run guards in parallel - all must pass
export const allGuards = (...guards: Guard[]): Guard => {
  return async (context: GuardContext): Promise<GuardResult> => {
    const results = await Promise.all(guards.map(g => g(context)));

    for (const result of results) {
      if (result.type !== 'allow') {
        return result;
      }
    }

    return { type: 'allow' };
  };
};

// Any guard passes
export const anyGuard = (...guards: Guard[]): Guard => {
  return async (context: GuardContext): Promise<GuardResult> => {
    const results = await Promise.all(guards.map(g => g(context)));

    if (results.some(r => r.type === 'allow')) {
      return { type: 'allow' };
    }

    // Return the first non-allow result
    return results.find(r => r.type !== 'allow') || { type: 'forbidden' };
  };
};

// Usage
import { authGuard } from './auth';
import { createRoleGuard } from './role';
import { subscriptionGuard } from './subscription';

export const adminGuard = composeGuards(
  authGuard,
  createRoleGuard(['admin', 'superadmin'])
);

export const premiumFeatureGuard = composeGuards(
  authGuard,
  subscriptionGuard
);

export const managerOrAdminGuard = composeGuards(
  authGuard,
  anyGuard(
    createRoleGuard(['admin']),
    createRoleGuard(['manager'])
  )
);
```

**Middleware with guards:**

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { getToken } from 'next-auth/jwt';
import { Guard, GuardContext, GuardResult } from '@/lib/guards/types';
import { authGuard } from '@/lib/guards/auth';
import { adminGuard, premiumFeatureGuard } from '@/lib/guards/compose';

// Route to guard mapping
const routeGuards: Array<{ pattern: RegExp; guard: Guard }> = [
  { pattern: /^\/admin/, guard: adminGuard },
  { pattern: /^\/premium/, guard: premiumFeatureGuard },
  { pattern: /^\/dashboard/, guard: authGuard },
  { pattern: /^\/profile/, guard: authGuard },
];

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Find matching guard
  const match = routeGuards.find(({ pattern }) => pattern.test(pathname));

  if (!match) {
    return NextResponse.next();
  }

  // Build context
  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  const context: GuardContext = {
    pathname,
    searchParams: request.nextUrl.searchParams,
    token,
  };

  // Run guard
  const result = await match.guard(context);

  // Handle result
  return handleGuardResult(request, result);
}

function handleGuardResult(
  request: NextRequest,
  result: GuardResult
): NextResponse {
  switch (result.type) {
    case 'allow':
      return NextResponse.next();

    case 'redirect':
      return NextResponse.redirect(new URL(result.url, request.url));

    case 'unauthorized':
      const loginUrl = new URL('/login', request.url);
      loginUrl.searchParams.set('returnUrl', request.nextUrl.pathname);
      return NextResponse.redirect(loginUrl);

    case 'forbidden':
      return NextResponse.redirect(new URL('/forbidden', request.url));
  }
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
};
```

**Guard factory with configuration:**

```typescript
// lib/guards/factory.ts
import { Guard, GuardResult } from './types';

interface RouteGuardConfig {
  requireAuth?: boolean;
  roles?: string[];
  permissions?: string[];
  customCheck?: (token: any) => boolean;
  redirectTo?: string;
}

export const createRouteGuard = (config: RouteGuardConfig): Guard => {
  return (context): GuardResult => {
    // Auth check
    if (config.requireAuth && !context.token) {
      return { type: 'unauthorized' };
    }

    // Role check
    if (config.roles && config.roles.length > 0) {
      const userRoles = (context.token?.roles as string[]) || [];
      if (!config.roles.some(role => userRoles.includes(role))) {
        return config.redirectTo
          ? { type: 'redirect', url: config.redirectTo }
          : { type: 'forbidden' };
      }
    }

    // Permission check
    if (config.permissions && config.permissions.length > 0) {
      const userPermissions = (context.token?.permissions as string[]) || [];
      if (!config.permissions.every(p => userPermissions.includes(p))) {
        return { type: 'forbidden' };
      }
    }

    // Custom check
    if (config.customCheck && !config.customCheck(context.token)) {
      return { type: 'forbidden' };
    }

    return { type: 'allow' };
  };
};

// Usage
const dashboardGuard = createRouteGuard({
  requireAuth: true,
});

const adminGuard = createRouteGuard({
  requireAuth: true,
  roles: ['admin', 'superadmin'],
});

const reportExportGuard = createRouteGuard({
  requireAuth: true,
  permissions: ['reports:read', 'reports:export'],
});

const betaGuard = createRouteGuard({
  requireAuth: true,
  customCheck: (token) => token?.featureFlags?.includes('beta'),
  redirectTo: '/waitlist',
});
```

**React hook for client-side guard checks:**

```typescript
// hooks/useGuard.ts
'use client';

import { useSession } from 'next-auth/react';
import { useMemo } from 'react';

type GuardCheck = (session: any) => boolean;

export function useGuard(check: GuardCheck) {
  const { data: session, status } = useSession();

  const result = useMemo(() => {
    if (status === 'loading') {
      return { isLoading: true, isAllowed: false };
    }
    return { isLoading: false, isAllowed: check(session) };
  }, [session, status, check]);

  return result;
}

// Predefined guards
export const useAuthGuard = () => useGuard((session) => !!session);

export const useRoleGuard = (roles: string[]) =>
  useGuard((session) =>
    roles.some(role => session?.user?.roles?.includes(role))
  );

export const usePermissionGuard = (permissions: string[]) =>
  useGuard((session) =>
    permissions.every(p => session?.user?.permissions?.includes(p))
  );

// Usage
'use client';

function AdminButton() {
  const { isLoading, isAllowed } = useRoleGuard(['admin']);

  if (isLoading || !isAllowed) return null;

  return <button>Admin Action</button>;
}
```

| Angular | Next.js |
|---------|---------|
| `CanActivateFn` type | `Guard` type |
| `inject()` for services | Closure/context parameter |
| `route.data['roles']` | Guard factory parameter |
| Observable return | Promise or sync return |
| `router.createUrlTree()` | `GuardResult` object |
| Guard array in route | `composeGuards()` function |
| DI-based composition | Functional composition |
| Route config | Route pattern matching |
