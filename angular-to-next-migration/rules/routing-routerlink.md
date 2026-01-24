---
title: routerLink Directive to Link Component
impact: CRITICAL
impactDescription: Navigation links
tags: routing, routerlink, link, navigation
---

## routerLink Directive to Link Component

Angular uses the `routerLink` directive for navigation. Next.js uses the `Link` component from `next/link`.

**Angular routerLink (before):**

```html
<!-- Simple link -->
<a routerLink="/about">About</a>

<!-- With dynamic segments -->
<a [routerLink]="['/users', user.id]">{{ user.name }}</a>

<!-- With query params -->
<a [routerLink]="['/search']"
   [queryParams]="{ q: searchTerm, page: 1 }">
  Search
</a>

<!-- With fragment -->
<a [routerLink]="['/docs']"
   [fragment]="'section-1'">
  Docs Section 1
</a>

<!-- Preserve query params -->
<a [routerLink]="['/users']"
   [queryParamsHandling]="'preserve'">
  Users
</a>

<!-- Relative link -->
<a [routerLink]="['../sibling']">Sibling Route</a>
<a [routerLink]="['./child']">Child Route</a>

<!-- With state -->
<a [routerLink]="['/checkout']"
   [state]="{ fromCart: true }">
  Checkout
</a>
```

**Next.js Link (after):**

```tsx
import Link from 'next/link'

// Simple link
<Link href="/about">About</Link>

// With dynamic segments
<Link href={`/users/${user.id}`}>{user.name}</Link>

// With query params
<Link href={{ pathname: '/search', query: { q: searchTerm, page: 1 } }}>
  Search
</Link>
// Or using template literal
<Link href={`/search?q=${searchTerm}&page=1`}>Search</Link>

// With fragment/hash
<Link href="/docs#section-1">Docs Section 1</Link>

// Preserve query params (manual)
'use client'
import { useSearchParams } from 'next/navigation'

function PreserveParamsLink() {
  const searchParams = useSearchParams()
  return (
    <Link href={`/users?${searchParams.toString()}`}>
      Users
    </Link>
  )
}

// Relative links are not automatic - use full paths
<Link href="/parent/sibling">Sibling Route</Link>
<Link href="/parent/current/child">Child Route</Link>

// With state (use URL params instead, or client-side state)
// Next.js recommends URL state over router state
<Link href="/checkout?fromCart=true">Checkout</Link>
```

**Prefetching behavior:**

```tsx
// Prefetch enabled by default (in viewport)
<Link href="/about">About</Link>

// Disable prefetch
<Link href="/about" prefetch={false}>About</Link>
```

**Replace vs Push:**

```tsx
// Default: push to history
<Link href="/about">About</Link>

// Replace current history entry
<Link href="/about" replace>About</Link>
```

**Scroll behavior:**

```tsx
// Default: scroll to top
<Link href="/page">Page</Link>

// Preserve scroll position
<Link href="/page" scroll={false}>Page</Link>
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `routerLink="/path"` | `href="/path"` |
| `[routerLink]="['/a', b]"` | ``href={`/a/${b}`}`` |
| `[queryParams]="{...}"` | `href={{ pathname, query }}` |
| `[fragment]="'x'"` | `href="/path#x"` |
| `[queryParamsHandling]` | Manual with `useSearchParams` |
| `[state]="{...}"` | Use URL params instead |
| `routerLinkActive` | See `routing-routerlinkactive` |
