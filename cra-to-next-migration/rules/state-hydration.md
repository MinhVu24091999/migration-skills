---
title: Handle Hydration Mismatches
impact: HIGH
impactDescription: Prevent SSR/client differences
tags: state, hydration, ssr
---

## Handle Hydration Mismatches

Hydration mismatches occur when server-rendered HTML differs from client render. Handle them properly.

**Common causes:**
- Reading `localStorage` during render
- Using `Date.now()` or `Math.random()`
- Browser-only APIs in initial render
- Different data on server vs client

**CRA (no issue):**

```tsx
// Works fine - no SSR
function Component() {
  const theme = localStorage.getItem('theme') || 'light'
  return <div className={theme}>{/* ... */}</div>
}
```

**Next.js - Causes mismatch:**

```tsx
// BAD: Different on server vs client
function Component() {
  const theme = localStorage.getItem('theme') || 'light' // Error: localStorage undefined on server
  return <div className={theme}>{/* ... */}</div>
}
```

**Solution 1: useEffect for client-only values**

```tsx
'use client'

function Component() {
  const [theme, setTheme] = useState('light') // Default for SSR

  useEffect(() => {
    // Only runs on client
    setTheme(localStorage.getItem('theme') || 'light')
  }, [])

  return <div className={theme}>{/* ... */}</div>
}
```

**Solution 2: Suppress specific mismatches**

```tsx
'use client'

function Timestamp() {
  return (
    <time suppressHydrationWarning>
      {new Date().toLocaleString()}
    </time>
  )
}
```

**Solution 3: Client-only rendering**

```tsx
'use client'

import { useEffect, useState } from 'react'

function ClientOnly({ children }) {
  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  if (!mounted) return null // Or a skeleton

  return children
}

// Usage
<ClientOnly>
  <ComponentThatUsesLocalStorage />
</ClientOnly>
```

**Solution 4: Dynamic import with ssr: false**

```tsx
import dynamic from 'next/dynamic'

const ClientOnlyComponent = dynamic(
  () => import('./ClientOnlyComponent'),
  { ssr: false }
)
```
