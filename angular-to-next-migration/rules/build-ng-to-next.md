---
title: Migrate ng build to next build
impact: CRITICAL
impactDescription: Build system completely changes
tags: build, cli, migration
---

## Migrate ng build to next build

Angular CLI uses `ng build` with Webpack under the hood. Next.js uses `next build` with its own optimized build system.

**Angular Build Commands (before):**

```bash
# Development build
ng build

# Production build
ng build --configuration production
ng build --prod  # deprecated alias

# Build with specific options
ng build --output-path=dist/custom
ng build --base-href=/app/
ng build --deploy-url=https://cdn.example.com/
ng build --source-map
ng build --aot
ng build --build-optimizer
ng build --named-chunks
ng build --stats-json

# Watch mode
ng build --watch
```

**Next.js Build Commands (after):**

```bash
# Development server (no separate build needed)
npm run dev
# or: next dev

# Production build
npm run build
# or: next build

# Start production server
npm run start
# or: next start

# Build with analysis
ANALYZE=true npm run build

# Build for static export
npm run build  # with output: 'export' in config
```

**Package.json scripts comparison:**

```json
// Angular
{
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "build:prod": "ng build --configuration production",
    "watch": "ng build --watch --configuration development",
    "test": "ng test"
  }
}

// Next.js
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "jest"
  }
}
```

**angular.json build configuration (before):**

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "builder": "@angular-devkit/build-angular:browser",
          "options": {
            "outputPath": "dist/my-app",
            "index": "src/index.html",
            "main": "src/main.ts",
            "polyfills": "src/polyfills.ts",
            "tsConfig": "tsconfig.app.json",
            "assets": ["src/favicon.ico", "src/assets"],
            "styles": ["src/styles.scss"],
            "scripts": [],
            "aot": true,
            "sourceMap": true
          },
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kb",
                  "maximumError": "1mb"
                }
              ],
              "outputHashing": "all",
              "sourceMap": false,
              "optimization": true
            },
            "development": {
              "buildOptimizer": false,
              "optimization": false,
              "sourceMap": true
            }
          }
        }
      }
    }
  }
}
```

**next.config.js (after):**

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Output directory is always .next (not configurable)
  // Use 'standalone' for container deployments
  output: 'standalone', // or 'export' for static

  // Asset prefix for CDN
  assetPrefix: process.env.CDN_URL || '',

  // Base path for sub-directory deployment
  basePath: '/app',

  // Disable source maps in production
  productionBrowserSourceMaps: false,

  // Enable source maps in production (if needed)
  // productionBrowserSourceMaps: true,

  // Compiler options
  compiler: {
    // Remove console.log in production
    removeConsole: process.env.NODE_ENV === 'production',
  },

  // Image optimization
  images: {
    domains: ['cdn.example.com'],
    unoptimized: false, // Set true for static export
  },

  // Environment variables
  env: {
    CUSTOM_VAR: process.env.CUSTOM_VAR,
  },

  // Webpack customization (if needed)
  webpack: (config, { isServer }) => {
    // Custom webpack config
    return config;
  },
};

module.exports = nextConfig;
```

**Build output comparison:**

```
# Angular output (dist/)
dist/
├── my-app/
│   ├── index.html
│   ├── main.abc123.js
│   ├── polyfills.def456.js
│   ├── runtime.ghi789.js
│   ├── styles.jkl012.css
│   ├── vendor.mno345.js
│   ├── assets/
│   └── 3rdpartylicenses.txt

# Next.js output (.next/)
.next/
├── cache/
├── server/
│   ├── app/
│   ├── pages/
│   └── chunks/
├── static/
│   ├── chunks/
│   ├── css/
│   └── media/
├── BUILD_ID
├── build-manifest.json
├── package.json
└── routes-manifest.json
```

**Environment-specific builds:**

```bash
# Angular
ng build --configuration=staging
ng build --configuration=production

# Next.js uses environment files
# .env.local (local development)
# .env.development (development)
# .env.production (production)

# Or set variables at build time
NODE_ENV=production API_URL=https://api.example.com npm run build
```

**Command mapping:**

| Angular CLI | Next.js |
|------------|---------|
| `ng build` | `next build` |
| `ng serve` | `next dev` |
| `ng serve --prod` | `next build && next start` |
| `ng build --watch` | `next dev` (auto-watches) |
| `ng build --source-map` | `productionBrowserSourceMaps: true` |
| `ng build --base-href` | `basePath` in config |
| `ng build --deploy-url` | `assetPrefix` in config |
| `ng build --stats-json` | `ANALYZE=true` with bundle analyzer |
