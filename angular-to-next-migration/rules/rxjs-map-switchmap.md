---
title: map/switchMap to async/await
impact: HIGH
impactDescription: Async transformation patterns
tags: rxjs, switchmap, map, async
---

## map/switchMap to async/await

RxJS `switchMap` handles dependent async operations. In React, use sequential async/await.

**Angular switchMap (before):**

```typescript
// Dependent requests with switchMap
@Component({ ... })
export class UserPostsComponent implements OnInit {
  posts: Post[] = [];

  constructor(
    private route: ActivatedRoute,
    private userService: UserService,
    private postService: PostService
  ) {}

  ngOnInit(): void {
    // Get user ID from route, then fetch user, then fetch posts
    this.route.params.pipe(
      map(params => params['userId']),
      switchMap(userId => this.userService.getUser(userId)),
      switchMap(user => this.postService.getPostsByAuthor(user.id)),
      tap(posts => this.posts = posts)
    ).subscribe();
  }
}

// Search with debounce and switchMap
@Component({ ... })
export class SearchComponent {
  searchControl = new FormControl('');
  results$: Observable<SearchResult[]>;

  constructor(private searchService: SearchService) {
    this.results$ = this.searchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(term => term
        ? this.searchService.search(term)
        : of([])
      )
    );
  }
}

// Chained API calls
getUserWithPosts(userId: string): Observable<UserWithPosts> {
  return this.getUser(userId).pipe(
    switchMap(user =>
      this.getPostsByUser(user.id).pipe(
        map(posts => ({ ...user, posts }))
      )
    )
  );
}
```

**Next.js async/await (after):**

**Server Component (sequential await):**

```tsx
// app/users/[userId]/posts/page.tsx
import { getUser } from '@/lib/user-service'
import { getPostsByAuthor } from '@/lib/post-service'

interface Props {
  params: Promise<{ userId: string }>
}

export default async function UserPostsPage({ params }: Props) {
  const { userId } = await params

  // Sequential async calls (like switchMap)
  const user = await getUser(userId)
  const posts = await getPostsByAuthor(user.id)

  return (
    <div>
      <h1>{user.name}'s Posts</h1>
      {posts.map(post => (
        <article key={post.id}>{post.title}</article>
      ))}
    </div>
  )
}
```

**Client Component with state:**

```tsx
// components/UserPosts.tsx
'use client'

import { useState, useEffect } from 'react'
import { getUser } from '@/lib/user-service'
import { getPostsByAuthor } from '@/lib/post-service'

export default function UserPosts({ userId }: { userId: string }) {
  const [posts, setPosts] = useState<Post[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    let cancelled = false

    async function fetchData() {
      setLoading(true)
      try {
        // Sequential calls - equivalent to switchMap chain
        const user = await getUser(userId)
        const userPosts = await getPostsByAuthor(user.id)

        if (!cancelled) {
          setPosts(userPosts)
        }
      } finally {
        if (!cancelled) {
          setLoading(false)
        }
      }
    }

    fetchData()

    return () => { cancelled = true }
  }, [userId])

  if (loading) return <div>Loading...</div>

  return (
    <div>
      {posts.map(post => (
        <article key={post.id}>{post.title}</article>
      ))}
    </div>
  )
}
```

**Search with debounce:**

```tsx
// components/Search.tsx
'use client'

import { useState, useEffect, useDeferredValue } from 'react'
import { search } from '@/lib/search-service'

export default function Search() {
  const [term, setTerm] = useState('')
  const deferredTerm = useDeferredValue(term)
  const [results, setResults] = useState<SearchResult[]>([])

  useEffect(() => {
    if (!deferredTerm) {
      setResults([])
      return
    }

    let cancelled = false

    search(deferredTerm).then(data => {
      if (!cancelled) {
        setResults(data)
      }
    })

    // Like switchMap - cancels previous request
    return () => { cancelled = true }
  }, [deferredTerm])

  return (
    <div>
      <input
        value={term}
        onChange={e => setTerm(e.target.value)}
        placeholder="Search..."
      />
      {results.map(result => (
        <div key={result.id}>{result.title}</div>
      ))}
    </div>
  )
}
```

**Helper function for chained calls:**

```typescript
// lib/user-service.ts
export async function getUserWithPosts(userId: string): Promise<UserWithPosts> {
  const user = await getUser(userId)
  const posts = await getPostsByUser(user.id)
  return { ...user, posts }
}
```

**Mapping:**

| RxJS | JavaScript/React |
|------|------------------|
| `switchMap(x => obs$)` | Sequential `await` |
| `map(x => y)` | `const y = transform(x)` |
| Previous subscription cancelled | `cancelled` flag in effect |
| `debounceTime()` | `useDeferredValue` or lodash debounce |
| `distinctUntilChanged()` | Effect dependency array |
