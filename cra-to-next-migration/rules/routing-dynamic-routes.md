---
title: Use [param] Syntax for Dynamic Segments
impact: CRITICAL
impactDescription: Required for dynamic URLs
tags: routing, dynamic-routes, params
---

## Use [param] Syntax for Dynamic Segments

React Router uses `:param` syntax. Next.js uses `[param]` folder names for dynamic route segments.

**CRA with React Router (before):**

```tsx
// src/App.tsx
<Routes>
  <Route path="/users/:userId" element={<UserProfile />} />
  <Route path="/posts/:postId" element={<Post />} />
</Routes>

// src/pages/UserProfile.tsx
import { useParams } from 'react-router-dom'

export default function UserProfile() {
  const { userId } = useParams()
  return <h1>User: {userId}</h1>
}
```

**Next.js App Router (after):**

```tsx
// app/users/[userId]/page.tsx
export default function UserProfile({
  params,
}: {
  params: { userId: string }
}) {
  return <h1>User: {params.userId}</h1>
}

// app/posts/[postId]/page.tsx
export default function Post({
  params,
}: {
  params: { postId: string }
}) {
  return <h1>Post: {params.postId}</h1>
}
```

**With async params (Next.js 15+):**

```tsx
// app/users/[userId]/page.tsx
export default async function UserProfile({
  params,
}: {
  params: Promise<{ userId: string }>
}) {
  const { userId } = await params
  return <h1>User: {userId}</h1>
}
```

**Multiple dynamic segments:**

```tsx
// app/blog/[category]/[slug]/page.tsx
export default function BlogPost({
  params,
}: {
  params: { category: string; slug: string }
}) {
  return <h1>{params.category}: {params.slug}</h1>
}
```
