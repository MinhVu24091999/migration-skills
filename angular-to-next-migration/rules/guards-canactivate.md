---
title: Migrate CanActivate Guards to Middleware
impact: HIGH
impactDescription: Route protection pattern
tags: guards, middleware, routing, authentication
---

## Migrate CanActivate Guards to Middleware

Convert Angular's CanActivate route guards to Next.js middleware for protecting routes at the edge.

**Angular Pattern (before):**

```typescript
// auth.guard.ts
import { Injectable } from '@angular/core';
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router,
  UrlTree
} from '@angular/router';
import { Observable } from 'rxjs';
import { map, take } from 'rxjs/operators';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean | UrlTree> | Promise<boolean | UrlTree> | boolean | UrlTree {
    return this.authService.isAuthenticated$.pipe(
      take(1),
      map(isAuthenticated => {
        if (isAuthenticated) {
          return true;
        }

        // Store intended URL for post-login redirect
        return this.router.createUrlTree(['/login'], {
          queryParams: { returnUrl: state.url }
        });
      })
    );
  }
}

// app-routing.module.ts
const routes: Routes = [
  {
    path: 'dashboard',
    component: DashboardComponent,
    canActivate: [AuthGuard]
  },
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module'),
    canActivate: [AuthGuard, AdminGuard]
  }
];
```

**Next.js Pattern (after) - Middleware:**

```typescript
// middleware.ts (at project root)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { getToken } from 'next-auth/jwt';

// Define protected routes
const protectedRoutes = ['/dashboard', '/profile', '/settings'];
const adminRoutes = ['/admin'];
const authRoutes = ['/login', '/register'];

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Get session token
  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  const isAuthenticated = !!token;

  // Redirect authenticated users away from auth pages
  if (authRoutes.some(route => pathname.startsWith(route))) {
    if (isAuthenticated) {
      return NextResponse.redirect(new URL('/dashboard', request.url));
    }
    return NextResponse.next();
  }

  // Check protected routes
  if (protectedRoutes.some(route => pathname.startsWith(route))) {
    if (!isAuthenticated) {
      const loginUrl = new URL('/login', request.url);
      loginUrl.searchParams.set('returnUrl', pathname);
      return NextResponse.redirect(loginUrl);
    }
  }

  // Check admin routes
  if (adminRoutes.some(route => pathname.startsWith(route))) {
    if (!isAuthenticated) {
      return NextResponse.redirect(new URL('/login', request.url));
    }

    if (token?.role !== 'admin') {
      return NextResponse.redirect(new URL('/forbidden', request.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: [
    /*
     * Match all routes except:
     * - api (API routes)
     * - _next/static (static files)
     * - _next/image (image optimization)
     * - favicon.ico
     * - public files
     */
    '/((?!api|_next/static|_next/image|favicon.ico|public).*)',
  ],
};
```

**Alternative: Server Component Layout Guard:**

```typescript
// app/(protected)/layout.tsx
import { redirect } from 'next/navigation';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';

export default async function ProtectedLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const session = await getServerSession(authOptions);

  if (!session) {
    redirect('/login');
  }

  return <>{children}</>;
}

// app/(protected)/dashboard/page.tsx
// This page is automatically protected by the layout
export default function DashboardPage() {
  return <div>Protected Dashboard</div>;
}
```

**Combining multiple guard conditions:**

```typescript
// lib/guards/index.ts
import { NextRequest, NextResponse } from 'next/server';
import { getToken } from 'next-auth/jwt';

type GuardResult = { allowed: true } | { allowed: false; redirect: string };

type Guard = (
  request: NextRequest,
  token: any
) => Promise<GuardResult> | GuardResult;

// Auth guard
export const authGuard: Guard = (request, token) => {
  if (!token) {
    const returnUrl = request.nextUrl.pathname;
    return { allowed: false, redirect: `/login?returnUrl=${returnUrl}` };
  }
  return { allowed: true };
};

// Admin guard
export const adminGuard: Guard = (request, token) => {
  if (token?.role !== 'admin') {
    return { allowed: false, redirect: '/forbidden' };
  }
  return { allowed: true };
};

// Subscription guard
export const subscriptionGuard: Guard = (request, token) => {
  if (!token?.hasActiveSubscription) {
    return { allowed: false, redirect: '/pricing' };
  }
  return { allowed: true };
};

// Guard runner
export async function runGuards(
  request: NextRequest,
  guards: Guard[]
): Promise<NextResponse> {
  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  for (const guard of guards) {
    const result = await guard(request, token);
    if (!result.allowed) {
      return NextResponse.redirect(new URL(result.redirect, request.url));
    }
  }

  return NextResponse.next();
}

// middleware.ts
import { runGuards, authGuard, adminGuard, subscriptionGuard } from '@/lib/guards';

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  if (pathname.startsWith('/admin')) {
    return runGuards(request, [authGuard, adminGuard]);
  }

  if (pathname.startsWith('/premium')) {
    return runGuards(request, [authGuard, subscriptionGuard]);
  }

  if (pathname.startsWith('/dashboard')) {
    return runGuards(request, [authGuard]);
  }

  return NextResponse.next();
}
```

**Client-side guard hook (for dynamic checks):**

```typescript
// hooks/useGuard.ts
'use client';

import { useEffect } from 'react';
import { useRouter } from 'next/navigation';
import { useSession } from 'next-auth/react';

export function useAuthGuard() {
  const router = useRouter();
  const { status, data: session } = useSession();

  useEffect(() => {
    if (status === 'unauthenticated') {
      router.push('/login');
    }
  }, [status, router]);

  return { isLoading: status === 'loading', session };
}

// Usage in a client component
'use client';

export function ProtectedComponent() {
  const { isLoading, session } = useAuthGuard();

  if (isLoading) return <LoadingSpinner />;
  if (!session) return null; // Will redirect

  return <div>Protected Content for {session.user?.name}</div>;
}
```

| Angular | Next.js |
|---------|---------|
| `CanActivate` interface | Middleware function |
| `canActivate: [Guard]` | Route matching in middleware |
| `ActivatedRouteSnapshot` | `NextRequest` object |
| `RouterStateSnapshot.url` | `request.nextUrl.pathname` |
| `Router.createUrlTree()` | `NextResponse.redirect()` |
| Observable return | Promise or direct response |
| Multiple guards array | Sequential guard checks |
| Lazy-loaded module guards | Layout-based protection |
