---
title: Understanding dist/ to .next/ Structure Change
impact: MEDIUM
impactDescription: Build output location and structure differs
tags: build, output, deployment
---

## Understanding dist/ to .next/ Structure Change

Angular builds to a configurable `dist/` folder with static files. Next.js builds to `.next/` with a more complex structure supporting SSR.

**Angular dist/ structure (before):**

```
dist/
└── my-app/
    ├── index.html              # Entry point
    ├── main.abc123.js          # Application code
    ├── polyfills.def456.js     # Polyfills
    ├── runtime.ghi789.js       # Webpack runtime
    ├── styles.jkl012.css       # Global styles
    ├── vendor.mno345.js        # Third-party libraries
    ├── lazy-module.pqr678.js   # Lazy-loaded chunks
    ├── assets/
    │   ├── images/
    │   ├── fonts/
    │   └── i18n/
    ├── favicon.ico
    └── 3rdpartylicenses.txt
```

**Next.js .next/ structure (after):**

```
.next/
├── cache/                      # Build cache
│   ├── webpack/
│   └── fetch-cache/
├── server/                     # Server-side code
│   ├── app/                    # App Router pages
│   │   ├── page.js
│   │   ├── page_client-reference-manifest.js
│   │   └── users/
│   │       └── [id]/
│   │           └── page.js
│   ├── pages/                  # Pages Router (if used)
│   ├── chunks/
│   ├── app-paths-manifest.json
│   ├── middleware-manifest.json
│   └── server-reference-manifest.json
├── static/                     # Static assets
│   ├── chunks/
│   │   ├── app/
│   │   ├── pages/
│   │   └── webpack-*.js
│   ├── css/
│   │   └── app/
│   │       └── layout.css
│   └── media/                  # Images, fonts
├── BUILD_ID                    # Unique build identifier
├── build-manifest.json
├── package.json
├── prerender-manifest.json
├── react-loadable-manifest.json
├── required-server-files.json
└── routes-manifest.json
```

**Static files location:**

```
# Angular - assets in dist
src/assets/images/logo.png -> dist/my-app/assets/images/logo.png

# Next.js - public folder (not in .next)
public/images/logo.png -> served at /images/logo.png

# Built static assets
.next/static/media/logo.abc123.png
```

**Accessing static assets in code:**

```typescript
// Angular
// In template
<img src="assets/images/logo.png">
// In TypeScript
const url = 'assets/images/logo.png';

// Next.js
// Public folder - direct path
<img src="/images/logo.png" />

// Using next/image (recommended)
import Image from 'next/image';
<Image src="/images/logo.png" width={200} height={100} alt="Logo" />

// Imported assets (automatically optimized)
import logo from '@/public/images/logo.png';
<Image src={logo} alt="Logo" />
```

**Build manifests:**

```javascript
// Next.js build-manifest.json
{
  "polyfillFiles": [],
  "devFiles": [],
  "ampDevFiles": [],
  "lowPriorityFiles": [],
  "rootMainFiles": [],
  "pages": {
    "/_app": ["static/chunks/pages/_app.js"],
    "/": ["static/chunks/pages/index.js"],
    "/users": ["static/chunks/pages/users.js"]
  }
}

// routes-manifest.json
{
  "version": 3,
  "basePath": "",
  "redirects": [],
  "rewrites": [],
  "headers": [],
  "dynamicRoutes": [
    { "page": "/users/[id]", "regex": "^/users/([^/]+?)(?:/)?$" }
  ],
  "staticRoutes": [
    { "page": "/", "regex": "^/(?:/)?$" },
    { "page": "/about", "regex": "^/about(?:/)?$" }
  ]
}
```

**gitignore differences:**

```gitignore
# Angular
/dist

# Next.js
/.next
/out        # Static export output
```

**Output configuration:**

```javascript
// next.config.js
module.exports = {
  // Standard build (SSR-capable)
  // output: undefined (default)

  // Standalone for containers (includes dependencies)
  output: 'standalone',

  // Static export (HTML/CSS/JS only)
  output: 'export',

  // Custom output directory for static export
  distDir: 'build', // Changes .next to build (rarely needed)
};
```

**Deployment file requirements:**

```
# Angular - deploy dist folder contents
dist/my-app/*

# Next.js SSR - need .next, node_modules, package.json
.next/
node_modules/
package.json
next.config.js
public/

# Next.js standalone - self-contained
.next/standalone/
.next/static/
public/

# Next.js static export
out/
```

**Key differences:**

| Aspect | Angular dist/ | Next.js .next/ |
|--------|--------------|----------------|
| Location | Configurable | Fixed (.next) |
| Content | Static files only | Server + static |
| Deployment | Copy to web server | Node.js server or static |
| Caching | Manual versioning | Automatic content hashing |
| Server code | None | Included for SSR |
| Size | Smaller | Larger (includes server) |
