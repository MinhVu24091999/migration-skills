---
title: Migrate Auth Guard to Middleware Redirect
impact: HIGH
impactDescription: Authentication-based route protection
tags: guards, authentication, middleware, redirect
---

## Migrate Auth Guard to Middleware Redirect

Convert Angular's authentication guard to Next.js middleware for edge-level authentication checks with redirect support.

**Angular Pattern (before):**

```typescript
// auth.guard.ts
import { Injectable } from '@angular/core';
import {
  CanActivate,
  CanActivateChild,
  CanLoad,
  Route,
  UrlSegment,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router,
  UrlTree
} from '@angular/router';
import { Observable } from 'rxjs';
import { map, take } from 'rxjs/operators';
import { AuthService } from './auth.service';

@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate, CanActivateChild, CanLoad {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean | UrlTree> {
    return this.checkAuth(state.url);
  }

  canActivateChild(
    childRoute: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean | UrlTree> {
    return this.canActivate(childRoute, state);
  }

  canLoad(route: Route, segments: UrlSegment[]): Observable<boolean | UrlTree> {
    const url = segments.map(s => s.path).join('/');
    return this.checkAuth(`/${url}`);
  }

  private checkAuth(redirectUrl: string): Observable<boolean | UrlTree> {
    return this.authService.user$.pipe(
      take(1),
      map(user => {
        if (user) {
          // Check token expiration
          if (this.authService.isTokenExpired()) {
            this.authService.logout();
            return this.router.createUrlTree(['/login'], {
              queryParams: { returnUrl: redirectUrl, expired: true }
            });
          }
          return true;
        }

        return this.router.createUrlTree(['/login'], {
          queryParams: { returnUrl: redirectUrl }
        });
      })
    );
  }
}

// app-routing.module.ts
const routes: Routes = [
  { path: 'login', component: LoginComponent },
  {
    path: 'app',
    canActivate: [AuthGuard],
    canActivateChild: [AuthGuard],
    children: [
      { path: 'dashboard', component: DashboardComponent },
      { path: 'profile', component: ProfileComponent },
    ]
  }
];
```

**Next.js Pattern (after) - Middleware:**

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { getToken } from 'next-auth/jwt';

const publicRoutes = ['/login', '/register', '/forgot-password', '/reset-password'];
const authRoutes = ['/login', '/register'];

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Allow public routes
  if (publicRoutes.some(route => pathname.startsWith(route))) {
    const token = await getToken({
      req: request,
      secret: process.env.NEXTAUTH_SECRET,
    });

    // Redirect authenticated users away from auth pages
    if (token && authRoutes.some(route => pathname.startsWith(route))) {
      return NextResponse.redirect(new URL('/dashboard', request.url));
    }

    return NextResponse.next();
  }

  // Check authentication for all other routes
  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  if (!token) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('returnUrl', pathname + request.nextUrl.search);
    return NextResponse.redirect(loginUrl);
  }

  // Check token expiration
  if (token.exp && Date.now() >= token.exp * 1000) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('returnUrl', pathname);
    loginUrl.searchParams.set('expired', 'true');
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: [
    '/((?!api|_next/static|_next/image|favicon.ico|public).*)',
  ],
};
```

**With session refresh handling:**

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';
import { getToken } from 'next-auth/jwt';

export async function middleware(request: NextRequest) {
  const token = await getToken({
    req: request,
    secret: process.env.NEXTAUTH_SECRET,
  });

  const { pathname } = request.nextUrl;

  // Public routes - no auth required
  if (isPublicRoute(pathname)) {
    return NextResponse.next();
  }

  // No token - redirect to login
  if (!token) {
    return redirectToLogin(request, pathname);
  }

  // Token expired - try refresh or redirect
  if (isTokenExpired(token)) {
    // For API routes, return 401
    if (pathname.startsWith('/api')) {
      return NextResponse.json(
        { error: 'Token expired' },
        { status: 401 }
      );
    }

    // For pages, redirect to login with expired flag
    return redirectToLogin(request, pathname, true);
  }

  // Token valid - allow request
  const response = NextResponse.next();

  // Add user info to headers for downstream use
  response.headers.set('x-user-id', token.sub || '');
  response.headers.set('x-user-role', (token.role as string) || 'user');

  return response;
}

function isPublicRoute(pathname: string): boolean {
  const publicRoutes = ['/login', '/register', '/forgot-password', '/', '/about'];
  return publicRoutes.some(route => pathname === route || pathname.startsWith(`${route}/`));
}

function isTokenExpired(token: any): boolean {
  if (!token.exp) return false;
  // Add 60 second buffer
  return Date.now() >= (token.exp * 1000) - 60000;
}

function redirectToLogin(
  request: NextRequest,
  returnUrl: string,
  expired = false
): NextResponse {
  const loginUrl = new URL('/login', request.url);
  loginUrl.searchParams.set('returnUrl', returnUrl);
  if (expired) {
    loginUrl.searchParams.set('expired', 'true');
  }
  return NextResponse.redirect(loginUrl);
}
```

**Server Component layout protection:**

```typescript
// app/(authenticated)/layout.tsx
import { redirect } from 'next/navigation';
import { getServerSession } from 'next-auth';
import { authOptions } from '@/lib/auth';

export default async function AuthenticatedLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  const session = await getServerSession(authOptions);

  if (!session) {
    redirect('/login');
  }

  // Check session expiration
  if (session.expires && new Date(session.expires) < new Date()) {
    redirect('/login?expired=true');
  }

  return (
    <div className="authenticated-layout">
      <nav>Welcome, {session.user?.name}</nav>
      {children}
    </div>
  );
}
```

**Login page with return URL handling:**

```typescript
// app/login/page.tsx
'use client';

import { signIn } from 'next-auth/react';
import { useSearchParams, useRouter } from 'next/navigation';
import { useState } from 'react';

export default function LoginPage() {
  const searchParams = useSearchParams();
  const router = useRouter();
  const returnUrl = searchParams.get('returnUrl') || '/dashboard';
  const expired = searchParams.get('expired') === 'true';

  const [error, setError] = useState<string | null>(null);

  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);

    const result = await signIn('credentials', {
      email: formData.get('email'),
      password: formData.get('password'),
      redirect: false,
    });

    if (result?.error) {
      setError('Invalid credentials');
    } else {
      router.push(returnUrl);
    }
  };

  return (
    <div>
      {expired && (
        <div className="alert alert-warning">
          Your session has expired. Please log in again.
        </div>
      )}

      <form onSubmit={handleSubmit}>
        <input name="email" type="email" placeholder="Email" required />
        <input name="password" type="password" placeholder="Password" required />
        {error && <p className="error">{error}</p>}
        <button type="submit">Log In</button>
      </form>
    </div>
  );
}
```

**API route protection:**

```typescript
// lib/auth/withAuth.ts
import { getServerSession } from 'next-auth';
import { NextResponse } from 'next/server';
import { authOptions } from './authOptions';

type Handler = (
  request: Request,
  context: { params: any; session: any }
) => Promise<Response>;

export function withAuth(handler: Handler): Handler {
  return async (request, context) => {
    const session = await getServerSession(authOptions);

    if (!session) {
      return NextResponse.json(
        { error: 'Unauthorized' },
        { status: 401 }
      );
    }

    return handler(request, { ...context, session });
  };
}

// app/api/user/route.ts
import { withAuth } from '@/lib/auth/withAuth';

export const GET = withAuth(async (request, { session }) => {
  return NextResponse.json({ user: session.user });
});
```

| Angular | Next.js |
|---------|---------|
| `AuthGuard` class | Middleware function |
| `canActivate` | Route matching in middleware |
| `canActivateChild` | Layout-based protection |
| `canLoad` | Dynamic import with middleware |
| `authService.user$` | `getToken()` / `getServerSession()` |
| `Router.createUrlTree()` | `NextResponse.redirect()` |
| `queryParams` | `searchParams.set()` |
| Token expiration check | JWT `exp` claim check |
| Service injection | Direct imports |
