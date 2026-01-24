---
title: Remove angular.json and Convert Build Options
impact: CRITICAL
impactDescription: Angular CLI config no longer needed
tags: setup, angular-json, build, configuration
---

## Remove angular.json and Convert Build Options

The `angular.json` file is the Angular CLI workspace configuration. Next.js uses conventions and `next.config.js` instead.

**Files to delete:**

```
angular.json
.angular/
src/main.ts
src/polyfills.ts (if exists)
src/test.ts
karma.conf.js
```

**angular.json feature mapping:**

**Build options:**

```json
// angular.json
{
  "architect": {
    "build": {
      "options": {
        "outputPath": "dist/my-app",
        "index": "src/index.html",
        "main": "src/main.ts",
        "polyfills": ["zone.js"],
        "tsConfig": "tsconfig.app.json",
        "inlineStyleLanguage": "scss",
        "assets": ["src/favicon.ico", "src/assets"],
        "styles": ["src/styles.scss"],
        "scripts": []
      }
    }
  }
}
```

**Next.js equivalents:**

| angular.json option | Next.js equivalent |
|--------------------|--------------------|
| `outputPath` | `.next/` (fixed) |
| `index` | `app/layout.tsx` |
| `main` | Not needed - auto entry |
| `polyfills` | Not needed - no Zone.js |
| `assets` | `public/` folder |
| `styles` | Import in `app/layout.tsx` |
| `scripts` | Import in components or use Script |
| `inlineStyleLanguage` | Automatic for imported files |

**Serve options:**

```json
// angular.json
{
  "serve": {
    "options": {
      "port": 4200,
      "proxyConfig": "proxy.conf.json"
    }
  }
}
```

**Next.js equivalent:**

```bash
# Port
next dev -p 3000

# Proxy - use next.config.js rewrites
```

```typescript
// next.config.ts
const nextConfig = {
  async rewrites() {
    return [
      {
        source: '/api/:path*',
        destination: 'http://localhost:8080/api/:path*',
      },
    ]
  },
}
```

**Budget/bundle size analysis:**

```bash
# Install analyzer
npm install @next/bundle-analyzer

# Use in next.config.js
```

```typescript
import bundleAnalyzer from '@next/bundle-analyzer'

const withBundleAnalyzer = bundleAnalyzer({
  enabled: process.env.ANALYZE === 'true',
})

export default withBundleAnalyzer(nextConfig)
```
