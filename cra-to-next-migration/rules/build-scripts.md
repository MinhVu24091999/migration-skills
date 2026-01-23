---
title: Update Build Scripts
impact: MEDIUM
impactDescription: Different build commands
tags: build, scripts, npm
---

## Update Build Scripts

Replace CRA's react-scripts with Next.js build commands.

**CRA package.json (before):**

```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
```

**Next.js package.json (after):**

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "test": "jest",
    "test:watch": "jest --watch"
  }
}
```

**Script mapping:**

| CRA | Next.js | Purpose |
|-----|---------|---------|
| `npm start` | `npm run dev` | Development server |
| `npm run build` | `npm run build` | Production build |
| (N/A) | `npm start` | Production server |
| `npm test` | `npm test` | Run tests |
| `npm run eject` | (N/A) | Not needed |

**Additional useful scripts:**

```json
{
  "scripts": {
    "dev": "next dev",
    "dev:turbo": "next dev --turbo",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "lint:fix": "next lint --fix",
    "type-check": "tsc --noEmit",
    "test": "jest",
    "test:watch": "jest --watch",
    "test:ci": "jest --ci",
    "e2e": "playwright test",
    "analyze": "ANALYZE=true next build"
  }
}
```

**Environment-specific builds:**

```json
{
  "scripts": {
    "build:staging": "NEXT_PUBLIC_ENV=staging next build",
    "build:prod": "NEXT_PUBLIC_ENV=production next build"
  }
}
```
