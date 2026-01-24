---
title: Router.navigate to useRouter().push
impact: HIGH
impactDescription: Programmatic navigation
tags: routing, navigate, router, programmatic
---

## Router.navigate to useRouter().push

Angular uses the `Router` service for programmatic navigation. Next.js uses the `useRouter` hook.

**Angular Router (before):**

```typescript
// navigation.service.ts
import { Injectable } from '@angular/core';
import { Router, NavigationExtras } from '@angular/router';

@Injectable({ providedIn: 'root' })
export class NavigationService {
  constructor(private router: Router) {}

  // Simple navigation
  goToHome(): void {
    this.router.navigate(['/']);
  }

  // With params
  goToUser(userId: string): void {
    this.router.navigate(['/users', userId]);
  }

  // With query params
  goToSearch(term: string): void {
    this.router.navigate(['/search'], {
      queryParams: { q: term, page: 1 }
    });
  }

  // Preserve query params
  goToNextPage(): void {
    this.router.navigate(['/results'], {
      queryParamsHandling: 'preserve'
    });
  }

  // Replace history
  replaceRoute(path: string): void {
    this.router.navigate([path], { replaceUrl: true });
  }

  // Relative navigation
  goToChild(): void {
    this.router.navigate(['child'], { relativeTo: this.route });
  }

  // With state
  goToCheckout(cart: Cart): void {
    this.router.navigate(['/checkout'], {
      state: { cart }
    });
  }

  // Using navigateByUrl
  goToUrl(url: string): void {
    this.router.navigateByUrl(url);
  }
}
```

**Next.js useRouter (after):**

```tsx
// components/Navigation.tsx
'use client'

import { useRouter, useSearchParams, usePathname } from 'next/navigation'

export default function Navigation() {
  const router = useRouter()
  const searchParams = useSearchParams()
  const pathname = usePathname()

  // Simple navigation
  const goToHome = () => {
    router.push('/')
  }

  // With params
  const goToUser = (userId: string) => {
    router.push(`/users/${userId}`)
  }

  // With query params
  const goToSearch = (term: string) => {
    router.push(`/search?q=${encodeURIComponent(term)}&page=1`)
  }

  // Or using URLSearchParams
  const goToSearchAlt = (term: string) => {
    const params = new URLSearchParams({ q: term, page: '1' })
    router.push(`/search?${params.toString()}`)
  }

  // Preserve current query params
  const goToNextPage = () => {
    router.push(`/results?${searchParams.toString()}`)
  }

  // Replace history (no back)
  const replaceRoute = (path: string) => {
    router.replace(path)
  }

  // Relative-like navigation (build full path)
  const goToChild = () => {
    router.push(`${pathname}/child`)
  }

  // Refresh current route (re-fetch server data)
  const refresh = () => {
    router.refresh()
  }

  // Go back
  const goBack = () => {
    router.back()
  }

  // Go forward
  const goForward = () => {
    router.forward()
  }

  return (
    <div>
      <button onClick={goToHome}>Home</button>
      <button onClick={() => goToUser('123')}>User 123</button>
      <button onClick={() => goToSearch('react')}>Search</button>
      <button onClick={goBack}>Back</button>
    </div>
  )
}
```

**Handling navigation state:**

```tsx
// Instead of router state, use URL params or a store
'use client'

import { useRouter } from 'next/navigation'

export function goToCheckout(cart: Cart) {
  // Option 1: Store in URL (recommended for shareable state)
  const params = new URLSearchParams({ cartId: cart.id })
  router.push(`/checkout?${params}`)

  // Option 2: Store in client state/store before navigating
  useCartStore.setState({ cart })
  router.push('/checkout')
}
```

**Mapping:**

| Angular Router | Next.js useRouter |
|---------------|-------------------|
| `router.navigate(['/path'])` | `router.push('/path')` |
| `router.navigate(['/a', b])` | ``router.push(`/a/${b}`)`` |
| `{ queryParams: {...} }` | Query string in URL |
| `{ replaceUrl: true }` | `router.replace()` |
| `{ relativeTo: route }` | Build full path manually |
| `{ state: {...} }` | URL params or store |
| `router.navigateByUrl()` | `router.push()` |
| N/A | `router.refresh()` |
| N/A | `router.back()` |
| N/A | `router.forward()` |
