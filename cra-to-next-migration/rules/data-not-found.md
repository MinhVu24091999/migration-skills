---
title: Handle notFound() Properly
impact: MEDIUM
impactDescription: Graceful missing data handling
tags: data-fetching, not-found, 404
---

## Handle notFound() Properly

Use `notFound()` to show a 404 page when data doesn't exist, instead of returning null or throwing errors.

**CRA Pattern (before):**

```tsx
// src/pages/UserProfile.tsx
import { useState, useEffect } from 'react'
import { useParams, Navigate } from 'react-router-dom'

export default function UserProfile() {
  const { userId } = useParams()
  const [user, setUser] = useState(null)
  const [notFound, setNotFound] = useState(false)

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => {
        if (res.status === 404) {
          setNotFound(true)
          return null
        }
        return res.json()
      })
      .then(setUser)
  }, [userId])

  if (notFound) {
    return <Navigate to="/404" />
    // or return <NotFoundMessage />
  }

  return user ? <Profile user={user} /> : <Loading />
}
```

**Next.js App Router (after):**

```tsx
// app/users/[userId]/page.tsx
import { notFound } from 'next/navigation'

export default async function UserProfile({
  params,
}: {
  params: { userId: string }
}) {
  const user = await fetchUser(params.userId)

  if (!user) {
    notFound() // Renders the nearest not-found.tsx
  }

  return <Profile user={user} />
}

// app/users/[userId]/not-found.tsx
import Link from 'next/link'

export default function UserNotFound() {
  return (
    <div>
      <h2>User Not Found</h2>
      <p>The user you're looking for doesn't exist.</p>
      <Link href="/users">Browse all users</Link>
    </div>
  )
}
```

**With API response check:**

```tsx
// app/posts/[slug]/page.tsx
import { notFound } from 'next/navigation'

export default async function Post({ params }) {
  const res = await fetch(`https://api.example.com/posts/${params.slug}`)

  if (res.status === 404) {
    notFound()
  }

  if (!res.ok) {
    throw new Error('Failed to fetch post') // Goes to error.tsx
  }

  const post = await res.json()
  return <Article post={post} />
}
```

**Key difference:** `notFound()` triggers the 404 UI while errors trigger `error.tsx`. Use the appropriate one for the situation.
