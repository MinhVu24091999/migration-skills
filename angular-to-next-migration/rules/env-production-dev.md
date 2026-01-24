---
title: environment.prod.ts to .env.production
impact: MEDIUM
impactDescription: Production configuration migration
tags: environment, production, configuration, deployment
---

## environment.prod.ts to .env.production

Angular's production environment file contains build-time replacements. Next.js uses `.env.production` for production defaults with runtime overrides.

**Angular Production Environment (before):**

```typescript
// src/environments/environment.prod.ts
export const environment = {
  production: true,

  // API Configuration
  apiUrl: 'https://api.production.myapp.com',
  apiVersion: 'v2',
  apiTimeout: 30000,

  // Authentication
  auth: {
    domain: 'auth.myapp.com',
    clientId: 'prod-client-id-abc123',
    audience: 'https://api.myapp.com',
    redirectUri: 'https://myapp.com/callback',
  },

  // Third-party services
  analytics: {
    googleAnalyticsId: 'G-PROD123ABC',
    mixpanelToken: 'prod-mixpanel-token',
    enabled: true,
  },

  // Feature flags (production defaults)
  features: {
    maintenanceMode: false,
    newDashboard: true,
    experimentalFeatures: false,
  },

  // Logging
  logging: {
    level: 'error',
    sentryDsn: 'https://abc123@o456.ingest.sentry.io/789',
    enableConsole: false,
  },

  // CDN and assets
  cdnUrl: 'https://cdn.myapp.com',
  assetsPath: '/assets',
};
```

```typescript
// Service using production config
@Injectable({ providedIn: 'root' })
export class ConfigService {
  private config = environment;

  get apiUrl(): string {
    return `${this.config.apiUrl}/${this.config.apiVersion}`;
  }

  get isProduction(): boolean {
    return this.config.production;
  }

  isFeatureEnabled(feature: keyof typeof environment.features): boolean {
    return this.config.features[feature];
  }
}
```

**Next.js .env.production (after):**

```bash
# .env.production (committed - production defaults)
# These are DEFAULT values for production builds
# Actual secrets should be set in deployment platform

NODE_ENV=production

# API Configuration
NEXT_PUBLIC_API_URL=https://api.production.myapp.com
NEXT_PUBLIC_API_VERSION=v2
API_TIMEOUT=30000

# Authentication (public keys only)
NEXT_PUBLIC_AUTH_DOMAIN=auth.myapp.com
NEXT_PUBLIC_AUTH_CLIENT_ID=prod-client-id-abc123
NEXT_PUBLIC_AUTH_AUDIENCE=https://api.myapp.com
NEXT_PUBLIC_AUTH_REDIRECT_URI=https://myapp.com/callback

# Analytics
NEXT_PUBLIC_GA_ID=G-PROD123ABC
NEXT_PUBLIC_MIXPANEL_TOKEN=prod-mixpanel-token
NEXT_PUBLIC_ENABLE_ANALYTICS=true

# Feature flags
NEXT_PUBLIC_MAINTENANCE_MODE=false
NEXT_PUBLIC_NEW_DASHBOARD=true
NEXT_PUBLIC_EXPERIMENTAL_FEATURES=false

# Logging
LOG_LEVEL=error
NEXT_PUBLIC_ENABLE_CONSOLE_LOGS=false

# CDN and assets
NEXT_PUBLIC_CDN_URL=https://cdn.myapp.com
NEXT_PUBLIC_ASSETS_PATH=/assets
```

```bash
# Deployment platform environment variables (Vercel, etc.)
# These override .env.production - NEVER commit these

# Secrets (server-only)
SENTRY_DSN=https://abc123@o456.ingest.sentry.io/789
DATABASE_URL=postgresql://user:pass@prod-db:5432/myapp
API_SECRET_KEY=super-secret-production-key
AUTH_SECRET=production-auth-secret

# Override defaults if needed
NEXT_PUBLIC_API_URL=https://api.v2.myapp.com
```

```typescript
// lib/config.ts - Production-aware configuration
type Environment = 'development' | 'production' | 'test'

interface Config {
  env: Environment
  isProduction: boolean
  isDevelopment: boolean
  api: {
    url: string
    version: string
    timeout: number
  }
  auth: {
    domain: string
    clientId: string
    audience: string
    redirectUri: string
  }
  analytics: {
    googleAnalyticsId: string
    mixpanelToken: string
    enabled: boolean
  }
  features: {
    maintenanceMode: boolean
    newDashboard: boolean
    experimentalFeatures: boolean
  }
  logging: {
    level: string
    enableConsole: boolean
  }
  cdn: {
    url: string
    assetsPath: string
  }
}

function getConfig(): Config {
  const env = (process.env.NODE_ENV || 'development') as Environment

  return {
    env,
    isProduction: env === 'production',
    isDevelopment: env === 'development',

    api: {
      url: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:3000/api',
      version: process.env.NEXT_PUBLIC_API_VERSION || 'v1',
      timeout: parseInt(process.env.API_TIMEOUT || '30000'),
    },

    auth: {
      domain: process.env.NEXT_PUBLIC_AUTH_DOMAIN || '',
      clientId: process.env.NEXT_PUBLIC_AUTH_CLIENT_ID || '',
      audience: process.env.NEXT_PUBLIC_AUTH_AUDIENCE || '',
      redirectUri: process.env.NEXT_PUBLIC_AUTH_REDIRECT_URI || '',
    },

    analytics: {
      googleAnalyticsId: process.env.NEXT_PUBLIC_GA_ID || '',
      mixpanelToken: process.env.NEXT_PUBLIC_MIXPANEL_TOKEN || '',
      enabled: process.env.NEXT_PUBLIC_ENABLE_ANALYTICS === 'true',
    },

    features: {
      maintenanceMode: process.env.NEXT_PUBLIC_MAINTENANCE_MODE === 'true',
      newDashboard: process.env.NEXT_PUBLIC_NEW_DASHBOARD !== 'false',
      experimentalFeatures:
        process.env.NEXT_PUBLIC_EXPERIMENTAL_FEATURES === 'true',
    },

    logging: {
      level: process.env.LOG_LEVEL || (env === 'production' ? 'error' : 'debug'),
      enableConsole: process.env.NEXT_PUBLIC_ENABLE_CONSOLE_LOGS !== 'false',
    },

    cdn: {
      url: process.env.NEXT_PUBLIC_CDN_URL || '',
      assetsPath: process.env.NEXT_PUBLIC_ASSETS_PATH || '/assets',
    },
  }
}

export const config = getConfig()

// Feature flag helper
export function isFeatureEnabled(
  feature: keyof Config['features']
): boolean {
  return config.features[feature]
}
```

```tsx
// Usage in components
import { config, isFeatureEnabled } from '@/lib/config'

export default function App() {
  // Check production mode
  if (config.isProduction && config.features.maintenanceMode) {
    return <MaintenancePage />
  }

  return (
    <div>
      {/* Feature flag check */}
      {isFeatureEnabled('newDashboard') ? (
        <NewDashboard />
      ) : (
        <LegacyDashboard />
      )}

      {/* Production-only analytics */}
      {config.isProduction && config.analytics.enabled && (
        <Analytics gaId={config.analytics.googleAnalyticsId} />
      )}
    </div>
  )
}
```

**Build-time vs Runtime:**

```typescript
// next.config.js - Build-time configuration
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Environment-specific configuration
  env: {
    // These become build-time constants
    BUILD_TIME: new Date().toISOString(),
    APP_VERSION: process.env.npm_package_version,
  },

  // Production optimizations (automatic in production)
  ...(process.env.NODE_ENV === 'production' && {
    compiler: {
      removeConsole: {
        exclude: ['error', 'warn'],
      },
    },
  }),

  // CDN configuration for production
  assetPrefix:
    process.env.NODE_ENV === 'production'
      ? process.env.NEXT_PUBLIC_CDN_URL
      : undefined,
}

module.exports = nextConfig
```

**Mapping:**

| Angular environment.prod.ts | Next.js Production |
|----------------------------|-------------------|
| `environment.prod.ts` file | `.env.production` file |
| `production: true` | `NODE_ENV=production` (automatic) |
| All values in one object | Flat env vars + config module |
| Build-time replacement | Runtime access (mostly) |
| Single source file | `.env.production` + platform vars |
| `fileReplacements` | Automatic by `NODE_ENV` |
| Feature flags object | Individual `NEXT_PUBLIC_*` vars |
| CDN url in environment | `assetPrefix` in next.config.js |
| Logging config | Conditional by `NODE_ENV` |
| Secrets in code | Platform environment variables |
