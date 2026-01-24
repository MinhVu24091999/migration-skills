---
title: environment.ts to .env Files
impact: HIGH
impactDescription: Configuration management paradigm change
tags: environment, configuration, env-files, build
---

## environment.ts to .env Files

Angular uses TypeScript environment files that are replaced at build time. Next.js uses `.env` files with runtime environment variables.

**Angular Environment Files (before):**

```typescript
// src/environments/environment.ts (development)
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  apiKey: 'dev-api-key-12345',
  firebase: {
    apiKey: 'AIzaSyDev...',
    authDomain: 'myapp-dev.firebaseapp.com',
    projectId: 'myapp-dev',
    storageBucket: 'myapp-dev.appspot.com',
  },
  features: {
    enableAnalytics: false,
    enableChat: true,
    enableBetaFeatures: true,
  },
  stripe: {
    publishableKey: 'pk_test_...',
  },
  sentry: {
    dsn: '',
  },
};
```

```typescript
// src/environments/environment.prod.ts (production)
export const environment = {
  production: true,
  apiUrl: 'https://api.myapp.com',
  apiKey: 'prod-api-key-secret',
  firebase: {
    apiKey: 'AIzaSyProd...',
    authDomain: 'myapp.firebaseapp.com',
    projectId: 'myapp-prod',
    storageBucket: 'myapp-prod.appspot.com',
  },
  features: {
    enableAnalytics: true,
    enableChat: true,
    enableBetaFeatures: false,
  },
  stripe: {
    publishableKey: 'pk_live_...',
  },
  sentry: {
    dsn: 'https://abc123@sentry.io/123',
  },
};
```

```json
// angular.json - file replacement configuration
{
  "configurations": {
    "production": {
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.prod.ts"
        }
      ]
    }
  }
}
```

```typescript
// Usage in Angular
import { environment } from '../environments/environment';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private baseUrl = environment.apiUrl;

  constructor(private http: HttpClient) {}

  getData() {
    return this.http.get(`${this.baseUrl}/data`, {
      headers: { 'X-API-Key': environment.apiKey }
    });
  }
}
```

**Next.js .env Files (after):**

```bash
# .env.local (local development - git ignored)
# Server-only variables (no prefix)
API_KEY=dev-api-key-12345
DATABASE_URL=postgresql://localhost:5432/myapp
SENTRY_DSN=

# Client-accessible variables (NEXT_PUBLIC_ prefix)
NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSyDev...
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=myapp-dev.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=myapp-dev
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=myapp-dev.appspot.com
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_CHAT=true
NEXT_PUBLIC_ENABLE_BETA_FEATURES=true
```

```bash
# .env.development (development defaults - can commit)
NEXT_PUBLIC_API_URL=http://localhost:3000/api
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_BETA_FEATURES=true
```

```bash
# .env.production (production defaults - can commit)
NEXT_PUBLIC_API_URL=https://api.myapp.com
NEXT_PUBLIC_ENABLE_ANALYTICS=true
NEXT_PUBLIC_ENABLE_BETA_FEATURES=false
```

```bash
# .env (shared defaults - can commit)
NEXT_PUBLIC_APP_NAME=MyApp
NEXT_PUBLIC_ENABLE_CHAT=true
```

```gitignore
# .gitignore
.env.local
.env.*.local
```

```typescript
// lib/env.ts - Type-safe environment access
const getEnvVar = (key: string, fallback?: string): string => {
  const value = process.env[key] ?? fallback
  if (value === undefined) {
    throw new Error(`Missing environment variable: ${key}`)
  }
  return value
}

const getPublicEnvVar = (key: string, fallback?: string): string => {
  // For client-side access, must use NEXT_PUBLIC_ prefix
  const value = process.env[key] ?? fallback
  if (value === undefined) {
    throw new Error(`Missing environment variable: ${key}`)
  }
  return value
}

// Server-only environment (only accessible in Server Components/API routes)
export const serverEnv = {
  apiKey: getEnvVar('API_KEY'),
  databaseUrl: getEnvVar('DATABASE_URL'),
  sentryDsn: process.env.SENTRY_DSN || '',
} as const

// Client-accessible environment
export const publicEnv = {
  apiUrl: getPublicEnvVar('NEXT_PUBLIC_API_URL'),
  firebase: {
    apiKey: getPublicEnvVar('NEXT_PUBLIC_FIREBASE_API_KEY'),
    authDomain: getPublicEnvVar('NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN'),
    projectId: getPublicEnvVar('NEXT_PUBLIC_FIREBASE_PROJECT_ID'),
    storageBucket: getPublicEnvVar('NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET'),
  },
  stripe: {
    publishableKey: getPublicEnvVar('NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY'),
  },
  features: {
    enableAnalytics: process.env.NEXT_PUBLIC_ENABLE_ANALYTICS === 'true',
    enableChat: process.env.NEXT_PUBLIC_ENABLE_CHAT === 'true',
    enableBetaFeatures: process.env.NEXT_PUBLIC_ENABLE_BETA_FEATURES === 'true',
  },
} as const

// Production check (built-in)
export const isProduction = process.env.NODE_ENV === 'production'
export const isDevelopment = process.env.NODE_ENV === 'development'
```

```typescript
// Usage in Server Component or API Route
import { serverEnv, publicEnv } from '@/lib/env'

export async function GET() {
  const response = await fetch(`${publicEnv.apiUrl}/data`, {
    headers: { 'X-API-Key': serverEnv.apiKey }, // Server-only
  })
  return Response.json(await response.json())
}
```

```tsx
// Usage in Client Component
'use client'

import { publicEnv } from '@/lib/env'

export default function Analytics() {
  // Only public env vars work in client components
  if (!publicEnv.features.enableAnalytics) {
    return null
  }

  return <AnalyticsScript />
}
```

**Type Definitions:**

```typescript
// types/env.d.ts
declare namespace NodeJS {
  interface ProcessEnv {
    // Server-only
    API_KEY: string
    DATABASE_URL: string
    SENTRY_DSN?: string

    // Client-accessible
    NEXT_PUBLIC_API_URL: string
    NEXT_PUBLIC_FIREBASE_API_KEY: string
    NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN: string
    NEXT_PUBLIC_FIREBASE_PROJECT_ID: string
    NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET: string
    NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY: string
    NEXT_PUBLIC_ENABLE_ANALYTICS: string
    NEXT_PUBLIC_ENABLE_CHAT: string
    NEXT_PUBLIC_ENABLE_BETA_FEATURES: string
  }
}
```

**Mapping:**

| Angular Environment | Next.js .env |
|--------------------|--------------|
| `environment.ts` | `.env.development` + `.env.local` |
| `environment.prod.ts` | `.env.production` |
| `environment.staging.ts` | `.env.staging` (custom) |
| `fileReplacements` in angular.json | Automatic by file name |
| `environment.production` | `process.env.NODE_ENV === 'production'` |
| All vars accessible everywhere | `NEXT_PUBLIC_` prefix for client |
| Build-time replacement | Runtime access (mostly) |
| Import from environments | Import from lib/env or `process.env` |
| Object structure | Flat key-value (organize in code) |
| Type safety via TypeScript | Type declarations + validation |
