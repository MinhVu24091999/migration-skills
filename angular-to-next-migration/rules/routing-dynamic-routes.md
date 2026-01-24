---
title: :id Params to [id] Folders
impact: CRITICAL
impactDescription: Dynamic route segment syntax
tags: routing, dynamic-routes, params
---

## :id Params to [id] Folders

Angular uses `:param` syntax in route paths. Next.js uses `[param]` folder names for dynamic segments.

**Angular Dynamic Routes (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  { path: 'users/:userId', component: UserDetailComponent },
  { path: 'posts/:postId', component: PostDetailComponent },
  { path: 'blog/:category/:slug', component: BlogPostComponent },
];

// user-detail.component.ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-user-detail',
  template: `<h1>User: {{ userId }}</h1>`
})
export class UserDetailComponent implements OnInit {
  userId: string = '';

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    // Snapshot approach
    this.userId = this.route.snapshot.paramMap.get('userId') || '';

    // Or reactive approach
    this.route.paramMap.subscribe(params => {
      this.userId = params.get('userId') || '';
    });
  }
}
```

**Next.js Dynamic Routes (after):**

```
app/
├── users/
│   └── [userId]/
│       └── page.tsx          # /users/:userId
├── posts/
│   └── [postId]/
│       └── page.tsx          # /posts/:postId
└── blog/
    └── [category]/
        └── [slug]/
            └── page.tsx      # /blog/:category/:slug
```

```tsx
// app/users/[userId]/page.tsx
interface Props {
  params: Promise<{ userId: string }>
}

export default async function UserDetailPage({ params }: Props) {
  const { userId } = await params

  return <h1>User: {userId}</h1>
}
```

```tsx
// app/blog/[category]/[slug]/page.tsx
interface Props {
  params: Promise<{ category: string; slug: string }>
}

export default async function BlogPostPage({ params }: Props) {
  const { category, slug } = await params

  return (
    <article>
      <span>Category: {category}</span>
      <h1>Post: {slug}</h1>
    </article>
  )
}
```

**Client component with dynamic params:**

```tsx
// app/users/[userId]/profile/page.tsx
'use client'

import { useParams } from 'next/navigation'
import { useEffect, useState } from 'react'

export default function UserProfilePage() {
  const params = useParams<{ userId: string }>()
  const [user, setUser] = useState(null)

  useEffect(() => {
    fetch(`/api/users/${params.userId}`)
      .then(res => res.json())
      .then(setUser)
  }, [params.userId])

  return <div>{user?.name}</div>
}
```

**Param syntax mapping:**

| Angular | Next.js |
|---------|---------|
| `:userId` | `[userId]` folder |
| `:postId` | `[postId]` folder |
| Multiple params: `:a/:b` | `[a]/[b]` nested folders |
| `route.snapshot.paramMap.get('x')` | `params.x` (server) |
| `route.paramMap.subscribe()` | `useParams()` (client) |
| Optional param `path/:id?` | Use catch-all `[[...id]]` |

**Note:** In Next.js 16+, `params` is a Promise in server components and must be awaited.
