---
title: Static Site Generation Export
impact: MEDIUM
impactDescription: Export as static HTML/CSS/JS like Angular
tags: build, static, export, ssg
---

## Static Site Generation Export

Next.js can export static HTML files similar to Angular's build output, useful for static hosting without a Node.js server.

**Enable static export:**

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'export',

  // Optional: Change output directory (default is 'out')
  distDir: 'dist',

  // Required for static export with images
  images: {
    unoptimized: true,
  },

  // Trailing slash for static hosting compatibility
  trailingSlash: true,
};

module.exports = nextConfig;
```

**Build and export:**

```bash
# Build static site
npm run build

# Output directory
ls out/
# or ls dist/ if distDir is set
```

**Static export output structure:**

```
out/
├── index.html
├── about.html
├── about/
│   └── index.html          # With trailingSlash: true
├── users/
│   ├── index.html
│   └── [id]/               # Dynamic routes pre-rendered
│       ├── 1.html
│       ├── 2.html
│       └── 3.html
├── _next/
│   ├── static/
│   │   ├── chunks/
│   │   ├── css/
│   │   └── media/
│   └── data/               # JSON data for client navigation
├── images/                 # From public folder
├── favicon.ico
└── 404.html
```

**Comparison with Angular output:**

```
# Angular dist/ (similar structure)
dist/my-app/
├── index.html
├── main.abc123.js
├── styles.def456.css
├── assets/
└── favicon.ico

# Next.js out/
out/
├── index.html
├── about.html              # Pre-rendered pages
├── _next/static/           # Hashed assets
└── images/                 # Public assets
```

**Generating static params for dynamic routes:**

```tsx
// app/users/[id]/page.tsx

// This function tells Next.js which pages to generate at build time
export async function generateStaticParams() {
  const users = await fetch('https://api.example.com/users').then(r => r.json());

  return users.map((user: { id: string }) => ({
    id: user.id,
  }));
}

// Or hardcoded
export async function generateStaticParams() {
  return [
    { id: '1' },
    { id: '2' },
    { id: '3' },
  ];
}

export default async function UserPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const user = await fetch(`https://api.example.com/users/${id}`).then(r => r.json());

  return <div>{user.name}</div>;
}
```

**Static export limitations:**

```typescript
// These features are NOT supported with static export:

// 1. Dynamic routes without generateStaticParams
// app/users/[id]/page.tsx - MUST have generateStaticParams

// 2. Server Actions
'use server'
export async function submitForm() {} // Won't work

// 3. Route Handlers with dynamic logic
// app/api/users/route.ts
export async function GET(request: Request) {
  // Only works if it can be statically determined
}

// 4. Middleware
// middleware.ts - Not supported

// 5. Incremental Static Regeneration (ISR)
export const revalidate = 60; // Not supported

// 6. Dynamic headers/cookies
import { headers, cookies } from 'next/headers'; // Won't work
```

**What works with static export:**

```tsx
// Server Components (rendered at build time)
export default async function Page() {
  const data = await fetch('https://api.example.com/data');
  return <div>{data.title}</div>;
}

// Client Components
'use client'
export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}

// Static API data fetching (at build time)
async function getData() {
  const res = await fetch('https://api.example.com/data', {
    cache: 'force-cache' // Cached at build time
  });
  return res.json();
}
```

**Deployment to static hosting:**

```bash
# Build static export
npm run build

# Deploy to various platforms

# GitHub Pages
npx gh-pages -d out

# Netlify (netlify.toml)
[build]
  command = "npm run build"
  publish = "out"

# AWS S3
aws s3 sync out/ s3://my-bucket --delete

# Firebase Hosting (firebase.json)
{
  "hosting": {
    "public": "out",
    "ignore": ["firebase.json", "**/.*"]
  }
}
```

**nginx configuration for static export:**

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/out;

    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    # Handle client-side routing
    location /_next/static {
        alias /var/www/out/_next/static;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    error_page 404 /404.html;
}
```
