---
title: Migrate Role-based Guard to Middleware
impact: HIGH
impactDescription: Role-based access control pattern
tags: guards, authorization, roles, middleware
---

## Migrate Role-based Guard to Middleware

Convert Angular's role-based guards to Next.js middleware with role checking and permission validation.

**Angular Pattern (before):**

```typescript
// role.guard.ts
import { Injectable } from '@angular/core';
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router
} from '@angular/router';
import { Observable } from 'rxjs';
import { map, take } from 'rxjs/operators';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class RoleGuard implements CanActivate {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> {
    const requiredRoles = route.data['roles'] as string[];
    const requiredPermissions = route.data['permissions'] as string[];

    return this.authService.user$.pipe(
      take(1),
      map(user => {
        if (!user) {
          this.router.navigate(['/login']);
          return false;
        }

        // Check roles
        if (requiredRoles && requiredRoles.length > 0) {
          const hasRole = requiredRoles.some(role =>
            user.roles.includes(role)
          );
          if (!hasRole) {
            this.router.navigate(['/forbidden']);
            return false;
          }
        }

        // Check permissions
        if (requiredPermissions && requiredPermissions.length > 0) {
          const hasPermission = requiredPermissions.every(permission =>
            user.permissions.includes(permission)
          );
          if (!hasPermission) {
            this.router.navigate(['/forbidden']);
            return false;
          }
        }

        return true;
      })
    );
  }
}

// app-routing.module.ts
const routes: Routes = [
  {
    path: 'admin',
    component: AdminDashboardComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { roles: ['admin', 'superadmin'] }
  },
  {
    path: 'reports',
    component: ReportsComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { permissions: ['reports:read', 'reports:export'] }
  }
];
```

**Next.js Pattern (after) - Middleware:**

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { getToken } from 'next-auth/jwt';

// Route configuration with required roles/permissions
const routeConfig: Record<string, { roles?: string[]; permissions?: string[] }> = {
  '/admin': { roles: ['admin', 'superadmin'] },
  '/admin/users': { roles: ['admin', 'superadmin'], permissions: ['users:manage'] },
  '/reports': { permissions: ['reports:read'] },
  '/reports/export': { permissions: ['reports:read', 'reports:export'] },
  '/settings': { roles: ['admin'] },
};

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  // Find matching route config (check most specific first)
  const matchedRoute = Object.keys(routeConfig)
    .sort((a, b) => b.length - a.length)
    .find(route => pathname.startsWith(route));

  if (!matchedRoute) {
    return NextResponse.next();
  }

  const config = routeConfig[matchedRoute];

  // Not authenticated
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  const userRoles = (token.roles as string[]) || [];
  const userPermissions = (token.permissions as string[]) || [];

  // Check roles
  if (config.roles && config.roles.length > 0) {
    const hasRole = config.roles.some(role => userRoles.includes(role));
    if (!hasRole) {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  // Check permissions
  if (config.permissions && config.permissions.length > 0) {
    const hasAllPermissions = config.permissions.every(
      permission => userPermissions.includes(permission)
    );
    if (!hasAllPermissions) {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/admin/:path*', '/reports/:path*', '/settings/:path*'],
};
```

**Reusable guard functions:**

```typescript
// lib/guards/roleGuard.ts
import { NextRequest, NextResponse } from 'next/server';
import { getToken } from 'next-auth/jwt';

interface GuardConfig {
  roles?: string[];
  permissions?: string[];
  matchMode?: 'any' | 'all';
}

export async function checkRoleAccess(
  request: NextRequest,
  config: GuardConfig
): Promise<NextResponse | null> {
  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  const userRoles = (token.roles as string[]) || [];
  const userPermissions = (token.permissions as string[]) || [];
  const matchMode = config.matchMode || 'any';

  // Check roles
  if (config.roles && config.roles.length > 0) {
    const hasAccess = matchMode === 'any'
      ? config.roles.some(role => userRoles.includes(role))
      : config.roles.every(role => userRoles.includes(role));

    if (!hasAccess) {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  // Check permissions
  if (config.permissions && config.permissions.length > 0) {
    const hasAccess = matchMode === 'any'
      ? config.permissions.some(p => userPermissions.includes(p))
      : config.permissions.every(p => userPermissions.includes(p));

    if (!hasAccess) {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  return null; // Access granted
}

// middleware.ts
import { checkRoleAccess } from '@/lib/guards/roleGuard';

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  if (pathname.startsWith('/admin')) {
    const redirect = await checkRoleAccess(request, {
      roles: ['admin', 'superadmin'],
    });
    if (redirect) return redirect;
  }

  if (pathname.startsWith('/reports/export')) {
    const redirect = await checkRoleAccess(request, {
      permissions: ['reports:read', 'reports:export'],
      matchMode: 'all',
    });
    if (redirect) return redirect;
  }

  return NextResponse.next();
}
```

**Server Component role check:**

```typescript
// lib/auth/checkRole.ts
import { getServerSession } from 'next-auth';
import { redirect } from 'next/navigation';
import { authOptions } from './authOptions';

export async function requireRole(roles: string[]) {
  const session = await getServerSession(authOptions);

  if (!session) {
    redirect('/login');
  }

  const userRoles = session.user?.roles || [];
  const hasRole = roles.some(role => userRoles.includes(role));

  if (!hasRole) {
    redirect('/forbidden');
  }

  return session;
}

export async function requirePermissions(permissions: string[]) {
  const session = await getServerSession(authOptions);

  if (!session) {
    redirect('/login');
  }

  const userPermissions = session.user?.permissions || [];
  const hasAllPermissions = permissions.every(p => userPermissions.includes(p));

  if (!hasAllPermissions) {
    redirect('/forbidden');
  }

  return session;
}

// app/admin/page.tsx
import { requireRole } from '@/lib/auth/checkRole';

export default async function AdminPage() {
  const session = await requireRole(['admin', 'superadmin']);

  return (
    <div>
      <h1>Admin Dashboard</h1>
      <p>Welcome, {session.user?.name}</p>
    </div>
  );
}
```

**Client-side role-based rendering:**

```typescript
// components/RoleGate.tsx
'use client';

import { useSession } from 'next-auth/react';
import { ReactNode } from 'react';

interface RoleGateProps {
  children: ReactNode;
  roles?: string[];
  permissions?: string[];
  fallback?: ReactNode;
}

export function RoleGate({
  children,
  roles,
  permissions,
  fallback = null,
}: RoleGateProps) {
  const { data: session, status } = useSession();

  if (status === 'loading') {
    return null;
  }

  if (!session) {
    return fallback;
  }

  const userRoles = session.user?.roles || [];
  const userPermissions = session.user?.permissions || [];

  if (roles && roles.length > 0) {
    const hasRole = roles.some(role => userRoles.includes(role));
    if (!hasRole) return fallback;
  }

  if (permissions && permissions.length > 0) {
    const hasPermission = permissions.every(p => userPermissions.includes(p));
    if (!hasPermission) return fallback;
  }

  return <>{children}</>;
}

// Usage
export function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>

      <RoleGate roles={['admin']}>
        <AdminPanel />
      </RoleGate>

      <RoleGate permissions={['reports:export']}>
        <ExportButton />
      </RoleGate>

      <RoleGate
        roles={['manager', 'admin']}
        fallback={<p>Contact your manager for access</p>}
      >
        <TeamManagement />
      </RoleGate>
    </div>
  );
}
```

**Custom hook for role checks:**

```typescript
// hooks/useRole.ts
'use client';

import { useSession } from 'next-auth/react';

export function useRole() {
  const { data: session } = useSession();

  const userRoles = session?.user?.roles || [];
  const userPermissions = session?.user?.permissions || [];

  const hasRole = (...roles: string[]) =>
    roles.some(role => userRoles.includes(role));

  const hasPermission = (...permissions: string[]) =>
    permissions.every(p => userPermissions.includes(p));

  const hasAnyPermission = (...permissions: string[]) =>
    permissions.some(p => userPermissions.includes(p));

  const isAdmin = () => hasRole('admin', 'superadmin');
  const isManager = () => hasRole('manager', 'admin', 'superadmin');

  return {
    roles: userRoles,
    permissions: userPermissions,
    hasRole,
    hasPermission,
    hasAnyPermission,
    isAdmin,
    isManager,
  };
}

// Usage
'use client';

export function NavigationMenu() {
  const { hasRole, hasPermission } = useRole();

  return (
    <nav>
      <Link href="/dashboard">Dashboard</Link>
      {hasRole('admin') && <Link href="/admin">Admin</Link>}
      {hasPermission('reports:read') && <Link href="/reports">Reports</Link>}
    </nav>
  );
}
```

| Angular | Next.js |
|---------|---------|
| `RoleGuard` class | Middleware + `checkRoleAccess` |
| `route.data['roles']` | Route config object |
| `route.data['permissions']` | Route config object |
| `user.roles.includes()` | `token.roles.includes()` |
| Observable return | Async function with redirect |
| Service injection | `getToken()` / `getServerSession()` |
| `*ngIf` with role check | `<RoleGate>` component |
| Template role binding | `useRole()` hook |
