---
title: Migrate CanLoad to Dynamic Imports
impact: MEDIUM
impactDescription: Lazy module loading protection
tags: guards, lazy-loading, dynamic-imports, code-splitting
---

## Migrate CanLoad to Dynamic Imports

Convert Angular's CanLoad guard for lazy-loaded modules to Next.js dynamic imports with authentication checks.

**Angular Pattern (before):**

```typescript
// can-load.guard.ts
import { Injectable } from '@angular/core';
import { CanLoad, Route, UrlSegment, Router } from '@angular/router';
import { Observable } from 'rxjs';
import { map, take } from 'rxjs/operators';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class CanLoadGuard implements CanLoad {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canLoad(route: Route, segments: UrlSegment[]): Observable<boolean> {
    const requiredRole = route.data?.['role'];

    return this.authService.user$.pipe(
      take(1),
      map(user => {
        if (!user) {
          this.router.navigate(['/login']);
          return false;
        }

        if (requiredRole && !user.roles.includes(requiredRole)) {
          this.router.navigate(['/forbidden']);
          return false;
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
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
    canLoad: [CanLoadGuard],
    data: { role: 'admin' }
  },
  {
    path: 'reports',
    loadChildren: () => import('./reports/reports.module').then(m => m.ReportsModule),
    canLoad: [CanLoadGuard],
    data: { role: 'analyst' }
  }
];
```

**Next.js Pattern (after) - Dynamic Imports:**

```typescript
// Next.js App Router handles code splitting automatically
// Each route segment is lazily loaded by default

// app/admin/layout.tsx
import { redirect } from 'next/navigation';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';

export default async function AdminLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const session = await getServerSession(authOptions);

  if (!session) {
    redirect('/login');
  }

  if (!session.user?.roles?.includes('admin')) {
    redirect('/forbidden');
  }

  // Layout is only rendered (module loaded) if authorized
  return <div className="admin-layout">{children}</div>;
}
```

**Dynamic component loading with auth check:**

```typescript
// components/ProtectedDynamicComponent.tsx
'use client';

import dynamic from 'next/dynamic';
import { useSession } from 'next-auth/react';
import { useRouter } from 'next/navigation';
import { useEffect, ComponentType } from 'react';

interface ProtectedDynamicOptions {
  loader: () => Promise<{ default: ComponentType<any> }>;
  requiredRole?: string;
  loadingComponent?: React.ReactNode;
}

export function createProtectedDynamic<P extends object>({
  loader,
  requiredRole,
  loadingComponent = <div>Loading...</div>,
}: ProtectedDynamicOptions) {
  const DynamicComponent = dynamic(loader, {
    loading: () => <>{loadingComponent}</>,
    ssr: false, // Only load on client after auth check
  });

  return function ProtectedComponent(props: P) {
    const { data: session, status } = useSession();
    const router = useRouter();

    useEffect(() => {
      if (status === 'unauthenticated') {
        router.push('/login');
      } else if (
        status === 'authenticated' &&
        requiredRole &&
        !session?.user?.roles?.includes(requiredRole)
      ) {
        router.push('/forbidden');
      }
    }, [status, session, router]);

    if (status === 'loading') {
      return <>{loadingComponent}</>;
    }

    if (status !== 'authenticated') {
      return null;
    }

    if (requiredRole && !session?.user?.roles?.includes(requiredRole)) {
      return null;
    }

    return <DynamicComponent {...props} />;
  };
}

// Usage
const AdminDashboard = createProtectedDynamic({
  loader: () => import('@/components/admin/Dashboard'),
  requiredRole: 'admin',
  loadingComponent: <AdminSkeleton />,
});

export function AdminPage() {
  return <AdminDashboard />;
}
```

**Middleware-based lazy route protection:**

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { getToken } from 'next-auth/jwt';

// Define lazy-loaded route requirements
const lazyRoutes: Record<string, { role?: string; permissions?: string[] }> = {
  '/admin': { role: 'admin' },
  '/reports': { permissions: ['reports:access'] },
  '/analytics': { role: 'analyst' },
};

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Check if this is a protected lazy route
  const matchedRoute = Object.keys(lazyRoutes).find(route =>
    pathname.startsWith(route)
  );

  if (!matchedRoute) {
    return NextResponse.next();
  }

  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  if (!token) {
    // Don't load the module - redirect to login
    return NextResponse.redirect(new URL('/login', request.url));
  }

  const routeConfig = lazyRoutes[matchedRoute];

  if (routeConfig.role) {
    const userRoles = (token.roles as string[]) || [];
    if (!userRoles.includes(routeConfig.role)) {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  if (routeConfig.permissions) {
    const userPermissions = (token.permissions as string[]) || [];
    const hasPermissions = routeConfig.permissions.every(p =>
      userPermissions.includes(p)
    );
    if (!hasPermissions) {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/admin/:path*', '/reports/:path*', '/analytics/:path*'],
};
```

**Route groups for lazy loading with protection:**

```typescript
// File structure for protected lazy routes:
// app/
//   (public)/
//     page.tsx
//     about/page.tsx
//   (protected)/
//     layout.tsx        <- Auth check here
//     dashboard/page.tsx
//   (admin)/
//     layout.tsx        <- Admin role check here
//     admin/page.tsx
//     admin/users/page.tsx

// app/(admin)/layout.tsx
import { redirect } from 'next/navigation';
import { getServerSession } from 'next-auth';

export default async function AdminLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const session = await getServerSession();

  if (!session?.user?.roles?.includes('admin')) {
    redirect('/forbidden');
  }

  // Admin module code only sent to client if authorized
  return (
    <div className="admin-wrapper">
      <AdminSidebar />
      <main>{children}</main>
    </div>
  );
}
```

**Conditional feature loading:**

```typescript
// components/FeatureLoader.tsx
'use client';

import dynamic from 'next/dynamic';
import { useSession } from 'next-auth/react';

// Feature flags with required permissions
const features = {
  advancedAnalytics: {
    component: () => import('@/features/AdvancedAnalytics'),
    permission: 'analytics:advanced',
  },
  adminTools: {
    component: () => import('@/features/AdminTools'),
    role: 'admin',
  },
  betaFeatures: {
    component: () => import('@/features/BetaFeatures'),
    flag: 'beta_enabled',
  },
};

type FeatureKey = keyof typeof features;

export function FeatureLoader({
  feature,
  fallback = null,
  ...props
}: {
  feature: FeatureKey;
  fallback?: React.ReactNode;
  [key: string]: any;
}) {
  const { data: session } = useSession();
  const config = features[feature];

  // Check authorization
  if ('permission' in config) {
    if (!session?.user?.permissions?.includes(config.permission)) {
      return <>{fallback}</>;
    }
  }

  if ('role' in config) {
    if (!session?.user?.roles?.includes(config.role)) {
      return <>{fallback}</>;
    }
  }

  if ('flag' in config) {
    if (!session?.user?.featureFlags?.includes(config.flag)) {
      return <>{fallback}</>;
    }
  }

  // Dynamically load the component
  const DynamicComponent = dynamic(config.component, {
    loading: () => <div>Loading feature...</div>,
  });

  return <DynamicComponent {...props} />;
}

// Usage
export function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>

      <FeatureLoader
        feature="advancedAnalytics"
        fallback={<BasicAnalytics />}
      />

      <FeatureLoader feature="adminTools" />
    </div>
  );
}
```

| Angular | Next.js |
|---------|---------|
| `CanLoad` interface | Layout/Middleware auth check |
| `loadChildren` | Automatic route code splitting |
| `canLoad: [Guard]` | Server Component redirect |
| `route.data['role']` | Route config or layout check |
| Prevents module download | Middleware prevents route access |
| Lazy module loading | `dynamic()` with `ssr: false` |
| Guard service | `getServerSession()` / `getToken()` |
| Observable return | Async function with redirect |
