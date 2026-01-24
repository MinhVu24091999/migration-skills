---
title: canActivate to proxy.ts Middleware
impact: CRITICAL
impactDescription: Route protection patterns
tags: routing, guards, middleware, authentication
---

## canActivate to proxy.ts Middleware

Angular uses route guards for access control. Next.js 16 uses `proxy.ts` (Node.js runtime) for middleware-like functionality.

**Angular Route Guards (before):**

```typescript
// auth.guard.ts
@Injectable({ providedIn: 'root' })
export class AuthGuard implements CanActivate {
  constructor(
    private authService: AuthService,
    private router: Router
  ) {}

  canActivate(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }

    this.router.navigate(['/login'], {
      queryParams: { returnUrl: state.url }
    });
    return false;
  }
}

// role.guard.ts
@Injectable({ providedIn: 'root' })
export class RoleGuard implements CanActivate {
  constructor(private authService: AuthService) {}

  canActivate(route: ActivatedRouteSnapshot): boolean {
    const requiredRole = route.data['role'];
    return this.authService.hasRole(requiredRole);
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
    component: AdminComponent,
    canActivate: [AuthGuard, RoleGuard],
    data: { role: 'admin' }
  }
];
```

**Next.js proxy.ts (after):**

```typescript
// proxy.ts
import { NextRequest, NextResponse } from 'next/server'
import { getSession } from '@/lib/auth'

export async function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl

  // Public routes - no auth needed
  const publicPaths = ['/login', '/register', '/about']
  if (publicPaths.some(path => pathname.startsWith(path))) {
    return NextResponse.next()
  }

  // Check authentication
  const session = await getSession(request)

  // Protected routes
  if (pathname.startsWith('/dashboard') || pathname.startsWith('/admin')) {
    if (!session) {
      const loginUrl = new URL('/login', request.url)
      loginUrl.searchParams.set('returnUrl', pathname)
      return NextResponse.redirect(loginUrl)
    }
  }

  // Role-based routes
  if (pathname.startsWith('/admin')) {
    if (session.user.role !== 'admin') {
      return NextResponse.redirect(new URL('/unauthorized', request.url))
    }
  }

  return NextResponse.next()
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico).*)',
  ],
}
```

**Server Component protection (alternative):**

```tsx
// app/dashboard/page.tsx
import { redirect } from 'next/navigation'
import { getSession } from '@/lib/auth'

export default async function DashboardPage() {
  const session = await getSession()

  if (!session) {
    redirect('/login?returnUrl=/dashboard')
  }

  return <h1>Dashboard for {session.user.name}</h1>
}
```

**Layout-level protection:**

```tsx
// app/admin/layout.tsx
import { redirect } from 'next/navigation'
import { getSession } from '@/lib/auth'

export default async function AdminLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const session = await getSession()

  if (!session) {
    redirect('/login')
  }

  if (session.user.role !== 'admin') {
    redirect('/unauthorized')
  }

  return <div className="admin-layout">{children}</div>
}
```

**Mapping:**

| Angular Guard | Next.js |
|--------------|---------|
| `CanActivate` | `proxy.ts` or layout check |
| `CanActivateChild` | Parent layout check |
| `CanLoad` | `proxy.ts` (prevents loading) |
| Guard service injection | Direct function call |
| `router.navigate` on fail | `NextResponse.redirect` or `redirect()` |
| `route.data['role']` | Check pathname in proxy |
| Multiple guards | Multiple conditions in proxy |

**Note:** Next.js 16's `proxy.ts` runs on Node.js runtime (not Edge), allowing full access to Node.js APIs, databases, and authentication libraries.
