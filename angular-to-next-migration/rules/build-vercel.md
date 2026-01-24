---
title: Deploy to Vercel
impact: LOW
impactDescription: Vercel is the recommended platform for Next.js
tags: build, deploy, vercel, hosting
---

## Deploy to Vercel

Vercel is the platform created by the Next.js team, offering zero-configuration deployment with optimal defaults.

**Deploy from Git (recommended):**

1. Push code to GitHub/GitLab/Bitbucket
2. Import project at vercel.com/new
3. Vercel auto-detects Next.js and configures build

**Deploy from CLI:**

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy (first time - creates project)
vercel

# Deploy to production
vercel --prod

# Deploy with environment variables
vercel --env DATABASE_URL=postgres://...

# Deploy specific directory
vercel ./my-app
```

**vercel.json configuration:**

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": ".next",
  "installCommand": "npm install",
  "framework": "nextjs",

  "env": {
    "DATABASE_URL": "@database-url"
  },

  "headers": [
    {
      "source": "/api/(.*)",
      "headers": [
        { "key": "Access-Control-Allow-Origin", "value": "*" }
      ]
    }
  ],

  "redirects": [
    {
      "source": "/old-page",
      "destination": "/new-page",
      "permanent": true
    }
  ],

  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://api.example.com/:path*"
    }
  ],

  "regions": ["iad1", "sfo1"]
}
```

**Environment variables:**

```bash
# Via CLI
vercel env add DATABASE_URL production

# Via dashboard
# Settings > Environment Variables

# Local development
# Create .env.local (gitignored)
DATABASE_URL=postgres://localhost:5432/mydb
NEXT_PUBLIC_API_URL=http://localhost:3001
```

**Preview deployments:**

```bash
# Every push to non-production branch creates a preview
# URL format: project-name-git-branch-username.vercel.app

# Comment on PR with preview URL
# Automatic via Vercel GitHub integration
```

**Domain configuration:**

```bash
# Add custom domain via CLI
vercel domains add example.com

# Or in dashboard: Settings > Domains

# Automatic SSL certificates
# Automatic www/non-www redirects
```

**Comparison with Angular deployment:**

```bash
# Angular to Firebase/Netlify
ng build --configuration production
firebase deploy
# or
netlify deploy --prod --dir=dist/my-app

# Next.js to Vercel
vercel --prod
# That's it - no build command needed, Vercel runs it
```

**Serverless functions:**

```typescript
// app/api/users/route.ts
// Automatically deployed as serverless functions on Vercel

export async function GET() {
  const users = await db.query('SELECT * FROM users');
  return Response.json(users);
}

export async function POST(request: Request) {
  const body = await request.json();
  const user = await db.insert('users', body);
  return Response.json(user, { status: 201 });
}
```

**Edge functions:**

```typescript
// app/api/geo/route.ts
export const runtime = 'edge';

export async function GET(request: Request) {
  const country = request.headers.get('x-vercel-ip-country');
  return Response.json({ country });
}
```

**Cron jobs:**

```json
// vercel.json
{
  "crons": [
    {
      "path": "/api/cron/daily-report",
      "schedule": "0 8 * * *"
    }
  ]
}
```

```typescript
// app/api/cron/daily-report/route.ts
export async function GET(request: Request) {
  // Verify cron secret
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return new Response('Unauthorized', { status: 401 });
  }

  // Run daily report
  await generateDailyReport();
  return Response.json({ success: true });
}
```

**Monorepo support:**

```json
// vercel.json in root
{
  "buildCommand": "cd apps/web && npm run build",
  "outputDirectory": "apps/web/.next",
  "installCommand": "npm install"
}

// Or use root package.json workspace
// Vercel auto-detects Turborepo, Nx, etc.
```

**Build output API (advanced):**

```javascript
// For custom build pipelines
// .vercel/output/config.json
{
  "version": 3,
  "routes": [
    { "src": "/api/.*", "dest": "/api" },
    { "handle": "filesystem" },
    { "src": "/(.*)", "dest": "/index.html" }
  ]
}
```

**Comparison table:**

| Feature | Angular + Firebase | Next.js + Vercel |
|---------|-------------------|------------------|
| Build command | Manual config | Auto-detected |
| Preview deploys | Manual setup | Automatic |
| Serverless functions | Cloud Functions | Built-in API routes |
| Edge computing | Limited | Native support |
| ISR | Not applicable | Native support |
| Analytics | Firebase Analytics | Vercel Analytics |
| Caching | Manual CDN setup | Automatic |
