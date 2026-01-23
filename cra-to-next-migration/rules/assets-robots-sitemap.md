---
title: Generate robots.txt and Sitemap
impact: MEDIUM
impactDescription: Better SEO setup
tags: assets, robots, sitemap, seo
---

## Generate robots.txt and Sitemap

Next.js App Router can generate `robots.txt` and `sitemap.xml` dynamically or use static files.

**CRA Pattern (before):**

```
public/
├── robots.txt
└── sitemap.xml
```

```txt
# public/robots.txt
User-agent: *
Allow: /
Sitemap: https://example.com/sitemap.xml
```

**Next.js - Static files (same as CRA):**

```
public/
├── robots.txt
└── sitemap.xml
```

**Next.js - Dynamic generation (recommended):**

```tsx
// app/robots.ts
import { MetadataRoute } from 'next'

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: '*',
      allow: '/',
      disallow: '/admin/',
    },
    sitemap: 'https://example.com/sitemap.xml',
  }
}
```

```tsx
// app/sitemap.ts
import { MetadataRoute } from 'next'

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: 'https://example.com',
      lastModified: new Date(),
      changeFrequency: 'yearly',
      priority: 1,
    },
    {
      url: 'https://example.com/about',
      lastModified: new Date(),
      changeFrequency: 'monthly',
      priority: 0.8,
    },
  ]
}
```

**Dynamic sitemap from data:**

```tsx
// app/sitemap.ts
import { MetadataRoute } from 'next'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await fetchAllPosts()

  const postUrls = posts.map((post) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: post.updatedAt,
  }))

  return [
    { url: 'https://example.com', lastModified: new Date() },
    ...postUrls,
  ]
}
```
