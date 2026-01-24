---
title: routerLinkActive to usePathname
impact: MEDIUM
impactDescription: Active link styling
tags: routing, routerlinkactive, active-link, navigation
---

## routerLinkActive to usePathname

Angular uses `routerLinkActive` directive for active link styling. Next.js uses `usePathname` hook to check the current route.

**Angular routerLinkActive (before):**

```html
<!-- Basic active class -->
<a routerLink="/dashboard"
   routerLinkActive="active">
  Dashboard
</a>

<!-- Multiple classes -->
<a routerLink="/users"
   routerLinkActive="active highlighted">
  Users
</a>

<!-- Exact match only -->
<a routerLink="/"
   routerLinkActive="active"
   [routerLinkActiveOptions]="{ exact: true }">
  Home
</a>

<!-- Access active state -->
<a routerLink="/settings"
   routerLinkActive="active"
   #rla="routerLinkActive">
  Settings {{ rla.isActive ? '(current)' : '' }}
</a>

<!-- Parent routes -->
<nav>
  <a routerLink="/admin"
     routerLinkActive="active"
     [routerLinkActiveOptions]="{ exact: false }">
    Admin  <!-- Active for /admin, /admin/users, /admin/settings -->
  </a>
</nav>
```

```css
.active {
  font-weight: bold;
  color: blue;
}
```

**Next.js usePathname (after):**

```tsx
// components/NavLink.tsx
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'
import clsx from 'clsx'

interface NavLinkProps {
  href: string
  children: React.ReactNode
  exact?: boolean
}

export default function NavLink({ href, children, exact = false }: NavLinkProps) {
  const pathname = usePathname()

  const isActive = exact
    ? pathname === href
    : pathname.startsWith(href)

  return (
    <Link
      href={href}
      className={clsx(
        'nav-link',
        isActive && 'active'
      )}
    >
      {children}
      {isActive && ' (current)'}
    </Link>
  )
}
```

```tsx
// Usage in navigation
'use client'

import NavLink from '@/components/NavLink'

export default function Navigation() {
  return (
    <nav>
      {/* Exact match for home */}
      <NavLink href="/" exact>Home</NavLink>

      {/* Prefix match - active for /dashboard/* */}
      <NavLink href="/dashboard">Dashboard</NavLink>

      {/* Prefix match - active for /users/* */}
      <NavLink href="/users">Users</NavLink>

      {/* Prefix match - active for /admin/* */}
      <NavLink href="/admin">Admin</NavLink>
    </nav>
  )
}
```

**With multiple classes:**

```tsx
'use client'

import Link from 'next/link'
import { usePathname } from 'next/navigation'
import clsx from 'clsx'
import styles from './NavLink.module.css'

export default function NavLink({ href, children }) {
  const pathname = usePathname()
  const isActive = pathname === href || pathname.startsWith(`${href}/`)

  return (
    <Link
      href={href}
      className={clsx(
        styles.link,
        isActive && styles.active,
        isActive && styles.highlighted
      )}
    >
      {children}
    </Link>
  )
}
```

**Server component alternative (without usePathname):**

```tsx
// For server components, pass pathname as prop
import { headers } from 'next/headers'

async function getPathname() {
  const headersList = await headers()
  return headersList.get('x-pathname') || '/'
}
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `routerLinkActive="class"` | `className={isActive && 'class'}` |
| `{ exact: true }` | `pathname === href` |
| `{ exact: false }` | `pathname.startsWith(href)` |
| `#rla="routerLinkActive"` | `const isActive = ...` |
| `rla.isActive` | `isActive` variable |
| Multiple classes | `clsx()` utility |
