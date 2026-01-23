---
title: Handle Build-Time Env Vars
impact: HIGH
impactDescription: Environment at build time
tags: build, environment, configuration
---

## Handle Build-Time Env Vars

Environment variables are embedded at build time. Understand the implications.

**CRA (same behavior):**

```bash
# Variables baked into the bundle at build time
REACT_APP_API_URL=https://api.example.com npm run build
```

**Next.js:**

```bash
# Public vars baked at build time
NEXT_PUBLIC_API_URL=https://api.example.com npm run build
```

**Implications:**

```tsx
// This value is baked in at build time
const apiUrl = process.env.NEXT_PUBLIC_API_URL
// After build: const apiUrl = "https://api.example.com"
```

**Multi-environment builds:**

```bash
# Method 1: Build per environment
# Staging build
NEXT_PUBLIC_API_URL=https://staging-api.com npm run build
# Deploy to staging

# Production build (separate)
NEXT_PUBLIC_API_URL=https://api.com npm run build
# Deploy to production

# Method 2: Use .env files
# .env.production
NEXT_PUBLIC_API_URL=https://api.com

# .env.staging (custom)
NEXT_PUBLIC_API_URL=https://staging-api.com

# Build with custom env
npx dotenv -e .env.staging -- next build
```

**Runtime variables (server-side):**

```tsx
// These are read at runtime, not build time
// app/api/data/route.ts
export async function GET() {
  const apiKey = process.env.API_KEY // Read at runtime
  return fetch(`https://api.com/data?key=${apiKey}`)
}
```

**CI/CD configuration:**

```yaml
# GitHub Actions example
jobs:
  build:
    steps:
      - name: Build
        env:
          NEXT_PUBLIC_API_URL: ${{ vars.API_URL }}
          NEXT_PUBLIC_GA_ID: ${{ vars.GA_ID }}
        run: npm run build
```
