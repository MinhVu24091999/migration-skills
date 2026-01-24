---
title: Bundle Analysis Tools
impact: LOW
impactDescription: Analyze and optimize bundle size
tags: build, bundle, analysis, optimization
---

## Bundle Analysis Tools

Angular uses webpack-bundle-analyzer or source-map-explorer. Next.js has built-in analysis and supports similar tools.

**Angular Bundle Analysis (before):**

```bash
# Install analyzer
npm install webpack-bundle-analyzer --save-dev

# Build with stats
ng build --configuration production --stats-json

# Analyze
npx webpack-bundle-analyzer dist/my-app/stats.json

# Alternative: source-map-explorer
npm install source-map-explorer --save-dev
ng build --configuration production --source-map
npx source-map-explorer dist/my-app/main.*.js
```

```json
// angular.json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kb",
                  "maximumError": "1mb"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "2kb",
                  "maximumError": "4kb"
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

**Next.js Bundle Analysis (after):**

```bash
# Install @next/bundle-analyzer
npm install @next/bundle-analyzer --save-dev
```

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

/** @type {import('next').NextConfig} */
const nextConfig = {
  // your config
};

module.exports = withBundleAnalyzer(nextConfig);
```

```bash
# Run analysis
ANALYZE=true npm run build

# Opens browser with:
# - client.html (client-side bundles)
# - server.html (server-side bundles)
```

**Package.json scripts:**

```json
{
  "scripts": {
    "build": "next build",
    "analyze": "ANALYZE=true next build",
    "analyze:server": "BUNDLE_ANALYZE=server next build",
    "analyze:browser": "BUNDLE_ANALYZE=browser next build"
  }
}
```

**Built-in Next.js bundle info:**

```bash
# Build output shows bundle sizes
npm run build

# Output:
Route (app)                              Size     First Load JS
┌ ○ /                                    5.2 kB         89.1 kB
├ ○ /about                               2.1 kB         86 kB
├ ● /users                               3.4 kB         87.3 kB
├ ● /users/[id]                          4.8 kB         88.7 kB
└ ○ /api/health                          0 B            0 B

○  (Static)   prerendered as static content
●  (SSG)      prerendered as static HTML (uses getStaticProps)
λ  (Server)   server-side renders at runtime

First Load JS shared by all              83.9 kB
  ├ chunks/main-app-abc123.js            28.4 kB
  ├ chunks/webpack-def456.js             1.2 kB
  └ other shared chunks                  54.3 kB
```

**Import cost analysis:**

```bash
# VS Code extension: Import Cost
# Shows inline size of imported packages

# CLI tool
npm install -g import-cost
```

**Tree shaking verification:**

```typescript
// Bad: imports entire library
import _ from 'lodash';
const result = _.pick(obj, ['a', 'b']);

// Good: imports only what's needed
import pick from 'lodash/pick';
const result = pick(obj, ['a', 'b']);

// Best: use native or smaller alternatives
const result = { a: obj.a, b: obj.b };
```

**Modularize imports configuration:**

```javascript
// next.config.js
module.exports = {
  modularizeImports: {
    'lodash': {
      transform: 'lodash/{{member}}',
    },
    '@mui/material': {
      transform: '@mui/material/{{member}}',
    },
    '@mui/icons-material': {
      transform: '@mui/icons-material/{{member}}',
    },
  },
};
```

**Dynamic imports for code splitting:**

```tsx
// Static import (always bundled)
import HeavyComponent from '@/components/HeavyComponent';

// Dynamic import (separate chunk, loaded on demand)
import dynamic from 'next/dynamic';

const HeavyComponent = dynamic(() => import('@/components/HeavyComponent'), {
  loading: () => <p>Loading...</p>,
  ssr: false, // Don't render on server
});

// With named exports
const Chart = dynamic(() =>
  import('@/components/Charts').then((mod) => mod.LineChart)
);
```

**Bundle size budgets (CI/CD):**

```javascript
// next.config.js - experimental size limit
module.exports = {
  experimental: {
    // Will warn if page exceeds limit
    largePageDataBytes: 128 * 1000, // 128KB
  },
};
```

```yaml
# GitHub Actions size check
- name: Check bundle size
  run: |
    npm run build
    # Extract sizes from build output and fail if too large
    node scripts/check-bundle-size.js
```

```javascript
// scripts/check-bundle-size.js
const fs = require('fs');
const path = require('path');

const MAX_FIRST_LOAD_JS = 100 * 1024; // 100KB

const buildManifest = JSON.parse(
  fs.readFileSync('.next/build-manifest.json', 'utf8')
);

// Check sizes and fail if exceeded
// Implementation depends on your requirements
```

**Comparison table:**

| Tool | Angular | Next.js |
|------|---------|---------|
| Bundle analyzer | webpack-bundle-analyzer | @next/bundle-analyzer |
| Source maps | source-map-explorer | Built-in |
| Size limits | angular.json budgets | Build output / custom |
| Stats file | --stats-json | ANALYZE=true |
| Build output | Manual config | Automatic display |
| Dynamic imports | loadChildren | next/dynamic |
