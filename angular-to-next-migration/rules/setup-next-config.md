---
title: Create next.config.js from angular.json Settings
impact: CRITICAL
impactDescription: Required for build configuration
tags: setup, config, next-config, angular-json
---

## Create next.config.js from angular.json Settings

Angular uses `angular.json` for build configuration. Next.js uses `next.config.js` (or `.ts`).

**Angular angular.json (before):**

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "outputPath": "dist/my-app",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": ["zone.js"],
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles.css"],
            "scripts": [],
            "baseHref": "/app/"
          },
          "configurations": {
            "production": {
              "budgets": [{ "type": "initial", "maximumWarning": "500kb" }],
              "outputHashing": "all"
            }
          }
        }
      }
    }
  }
}
```

**Next.js next.config.ts (after):**

```typescript
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  // Base path (replaces baseHref)
  basePath: '/app',

  // Output configuration
  output: 'standalone', // For Docker deployments

  // Image optimization
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'example.com',
      },
    ],
  },

  // Redirects (common migration need)
  async redirects() {
    return [
      {
        source: '/old-route',
        destination: '/new-route',
        permanent: true,
      },
    ]
  },

  // Headers
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'X-Frame-Options', value: 'DENY' },
        ],
      },
    ]
  },
}

export default nextConfig
```

**Common angular.json to next.config.js mappings:**

| angular.json | next.config.js |
|--------------|----------------|
| `baseHref` | `basePath` |
| `outputPath` | Build output is `.next/` (not configurable) |
| `assets` | Files in `public/` are served statically |
| `styles` | Import in `app/layout.tsx` |
| `fileReplacements` | Use `.env` files instead |
| `budgets` | Use `@next/bundle-analyzer` |

**Note:** Most Angular build options don't have direct equivalents - Next.js conventions replace explicit configuration.
