---
title: Configure Data Revalidation Strategies
impact: HIGH
impactDescription: Control cache freshness
tags: data-fetching, caching, revalidation, isr
---

## Configure Data Revalidation Strategies

Next.js provides multiple revalidation strategies to control when cached data is refreshed.

**CRA Pattern (before):**

```tsx
// No built-in caching - every fetch is fresh
useEffect(() => {
  fetch('/api/posts').then(res => res.json()).then(setPosts)
}, [])
```

**Next.js App Router - Time-based Revalidation:**

```tsx
// app/posts/page.tsx
export default async function Posts() {
  // Revalidate every 60 seconds
  const res = await fetch('https://api.example.com/posts', {
    next: { revalidate: 60 }
  })
  const posts = await res.json()
  return <PostList posts={posts} />
}
```

**Next.js App Router - On-demand Revalidation:**

```tsx
// app/posts/page.tsx
export default async function Posts() {
  const res = await fetch('https://api.example.com/posts', {
    next: { tags: ['posts'] }
  })
  const posts = await res.json()
  return <PostList posts={posts} />
}

// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache'

export async function POST() {
  revalidateTag('posts')
  return Response.json({ revalidated: true })
}
```

**Revalidation options:**

```tsx
// No caching - always fresh
fetch(url, { cache: 'no-store' })

// Cache forever (default for static)
fetch(url, { cache: 'force-cache' })

// Time-based revalidation
fetch(url, { next: { revalidate: 3600 } })

// Tag-based for on-demand revalidation
fetch(url, { next: { tags: ['collection'] } })
```

**Page-level configuration:**

```tsx
// app/posts/page.tsx
export const revalidate = 60 // Revalidate every 60 seconds
export const dynamic = 'force-dynamic' // Always SSR

export default async function Posts() {
  // ...
}
```
