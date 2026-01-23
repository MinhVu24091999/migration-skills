---
title: Understand Revalidation
impact: MEDIUM
impactDescription: ISR behavior can be confusing
tags: gotchas, revalidation, isr, caching
---

## Understand Revalidation

Incremental Static Regeneration (ISR) revalidation can be confusing. Understand how it works.

**How revalidation works:**

```tsx
// app/posts/page.tsx
export const revalidate = 60 // Revalidate every 60 seconds

export default async function Posts() {
  const posts = await fetchPosts()
  return <PostList posts={posts} />
}
```

**Revalidation timeline:**
1. Build: Page rendered, cached
2. Request at 0s: Serve cached page
3. Request at 30s: Serve cached page (< 60s)
4. Request at 61s: Serve cached page, trigger background revalidation
5. Request at 62s: Serve NEW cached page (if revalidation succeeded)

**Key insight:** Revalidation is "stale-while-revalidate" - the NEXT request gets fresh data, not the current one.

**Per-fetch revalidation:**

```tsx
// Different revalidation per fetch
export default async function Page() {
  // Revalidate every hour
  const posts = await fetch('/api/posts', {
    next: { revalidate: 3600 }
  })

  // Revalidate every minute
  const comments = await fetch('/api/comments', {
    next: { revalidate: 60 }
  })

  // Never cache
  const user = await fetch('/api/user', {
    cache: 'no-store'
  })
}
```

**On-demand revalidation:**

```tsx
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from 'next/cache'

export async function POST(request: Request) {
  // Revalidate specific path
  revalidatePath('/posts')

  // Revalidate by tag
  revalidateTag('posts')

  return Response.json({ revalidated: true })
}

// Usage in fetch
const posts = await fetch('/api/posts', {
  next: { tags: ['posts'] }
})
```

**Testing revalidation:**
```bash
# Build and start production server
npm run build && npm start

# Revalidation doesn't work in development!
# Always test with production build
```
