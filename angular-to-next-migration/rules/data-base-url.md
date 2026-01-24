---
title: Environment baseUrl to env vars
impact: MEDIUM
impactDescription: API configuration pattern transformation
tags: data-fetching, environment, config, base-url
---

## Environment baseUrl to env vars

Angular uses `environment.ts` files for API base URLs and configuration. Next.js uses `.env` files with different conventions for server-side and client-side environment variables, providing better security and flexibility.

**Angular environment baseUrl (before):**

```typescript
// environments/environment.ts (development)
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  authUrl: 'http://localhost:3000/auth',
  wsUrl: 'ws://localhost:3000',
  googleMapsKey: 'dev-api-key',
  features: {
    enableAnalytics: false,
    enableChat: true,
  },
};

// environments/environment.prod.ts (production)
export const environment = {
  production: true,
  apiUrl: 'https://api.example.com',
  authUrl: 'https://auth.example.com',
  wsUrl: 'wss://ws.example.com',
  googleMapsKey: 'prod-api-key',
  features: {
    enableAnalytics: true,
    enableChat: true,
  },
};

// environments/environment.staging.ts
export const environment = {
  production: false,
  apiUrl: 'https://staging-api.example.com',
  authUrl: 'https://staging-auth.example.com',
  wsUrl: 'wss://staging-ws.example.com',
  googleMapsKey: 'staging-api-key',
  features: {
    enableAnalytics: true,
    enableChat: false,
  },
};

// api.service.ts
import { environment } from '../environments/environment';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private baseUrl = environment.apiUrl;

  constructor(private http: HttpClient) {}

  get<T>(endpoint: string): Observable<T> {
    return this.http.get<T>(`${this.baseUrl}/${endpoint}`);
  }

  post<T>(endpoint: string, data: any): Observable<T> {
    return this.http.post<T>(`${this.baseUrl}/${endpoint}`, data);
  }
}

// auth.service.ts
import { environment } from '../environments/environment';

@Injectable({ providedIn: 'root' })
export class AuthService {
  private authUrl = environment.authUrl;

  login(credentials: Credentials): Observable<AuthResponse> {
    return this.http.post<AuthResponse>(`${this.authUrl}/login`, credentials);
  }
}

// app.component.ts
import { environment } from '../environments/environment';

@Component({
  selector: 'app-root',
  template: `
    <div *ngIf="!environment.production" class="dev-banner">
      Development Mode
    </div>
    <app-analytics *ngIf="environment.features.enableAnalytics"></app-analytics>
  `
})
export class AppComponent {
  environment = environment;
}

// angular.json (build configuration)
{
  "configurations": {
    "production": {
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.prod.ts"
        }
      ]
    },
    "staging": {
      "fileReplacements": [
        {
          "replace": "src/environments/environment.ts",
          "with": "src/environments/environment.staging.ts"
        }
      ]
    }
  }
}
```

**Next.js environment variables (after):**

```bash
# .env.local (development - git ignored)
API_URL=http://localhost:3000/api
AUTH_URL=http://localhost:3000/auth
WS_URL=ws://localhost:3000
DATABASE_URL=postgresql://localhost:5432/myapp
JWT_SECRET=dev-secret-key

# Public variables (exposed to browser)
NEXT_PUBLIC_GOOGLE_MAPS_KEY=dev-api-key
NEXT_PUBLIC_ENABLE_ANALYTICS=false
NEXT_PUBLIC_ENABLE_CHAT=true
```

```bash
# .env.production (production defaults)
API_URL=https://api.example.com
AUTH_URL=https://auth.example.com
WS_URL=wss://ws.example.com

NEXT_PUBLIC_GOOGLE_MAPS_KEY=prod-api-key
NEXT_PUBLIC_ENABLE_ANALYTICS=true
NEXT_PUBLIC_ENABLE_CHAT=true
```

```bash
# .env.staging (staging environment)
API_URL=https://staging-api.example.com
AUTH_URL=https://staging-auth.example.com
WS_URL=wss://staging-ws.example.com

NEXT_PUBLIC_GOOGLE_MAPS_KEY=staging-api-key
NEXT_PUBLIC_ENABLE_ANALYTICS=true
NEXT_PUBLIC_ENABLE_CHAT=false
```

```typescript
// lib/env.ts - Type-safe environment configuration
const requiredServerEnvs = [
  'API_URL',
  'AUTH_URL',
  'DATABASE_URL',
  'JWT_SECRET',
] as const;

const requiredClientEnvs = [
  'NEXT_PUBLIC_GOOGLE_MAPS_KEY',
] as const;

// Validate server environment variables
function validateServerEnv() {
  for (const key of requiredServerEnvs) {
    if (!process.env[key]) {
      throw new Error(`Missing required environment variable: ${key}`);
    }
  }
}

// Server-side config (not exposed to client)
export const serverConfig = {
  apiUrl: process.env.API_URL!,
  authUrl: process.env.AUTH_URL!,
  wsUrl: process.env.WS_URL!,
  databaseUrl: process.env.DATABASE_URL!,
  jwtSecret: process.env.JWT_SECRET!,
  isProduction: process.env.NODE_ENV === 'production',
};

// Client-side config (NEXT_PUBLIC_ prefix)
export const clientConfig = {
  googleMapsKey: process.env.NEXT_PUBLIC_GOOGLE_MAPS_KEY!,
  enableAnalytics: process.env.NEXT_PUBLIC_ENABLE_ANALYTICS === 'true',
  enableChat: process.env.NEXT_PUBLIC_ENABLE_CHAT === 'true',
  isProduction: process.env.NODE_ENV === 'production',
};

// Validate on server startup
if (typeof window === 'undefined') {
  validateServerEnv();
}
```

```typescript
// lib/api.ts - Using environment variables
import { serverConfig } from './env';

export async function fetchFromApi<T>(endpoint: string): Promise<T> {
  const response = await fetch(`${serverConfig.apiUrl}/${endpoint}`);

  if (!response.ok) {
    throw new Error(`API error: ${response.status}`);
  }

  return response.json();
}
```

```typescript
// lib/auth.ts
import { serverConfig } from './env';

export async function login(credentials: Credentials): Promise<AuthResponse> {
  const response = await fetch(`${serverConfig.authUrl}/login`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(credentials),
  });

  if (!response.ok) {
    throw new Error('Login failed');
  }

  return response.json();
}
```

```tsx
// app/layout.tsx - Using client config
import { clientConfig } from '@/lib/env';
import { Analytics } from '@/components/Analytics';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        {!clientConfig.isProduction && (
          <div className="dev-banner">Development Mode</div>
        )}
        {children}
        {clientConfig.enableAnalytics && <Analytics />}
      </body>
    </html>
  );
}
```

**API Routes using environment variables:**

```typescript
// app/api/proxy/[...path]/route.ts
import { serverConfig } from '@/lib/env';
import { NextRequest, NextResponse } from 'next/server';

export async function GET(
  request: NextRequest,
  { params }: { params: Promise<{ path: string[] }> }
) {
  const { path } = await params;
  const endpoint = path.join('/');

  const response = await fetch(`${serverConfig.apiUrl}/${endpoint}`, {
    headers: {
      'Authorization': request.headers.get('Authorization') || '',
    },
  });

  const data = await response.json();
  return NextResponse.json(data);
}
```

**Feature flags with environment variables:**

```typescript
// lib/features.ts
export const features = {
  enableAnalytics: process.env.NEXT_PUBLIC_ENABLE_ANALYTICS === 'true',
  enableChat: process.env.NEXT_PUBLIC_ENABLE_CHAT === 'true',
  enableBetaFeatures: process.env.NEXT_PUBLIC_ENABLE_BETA === 'true',
  maxUploadSize: parseInt(process.env.NEXT_PUBLIC_MAX_UPLOAD_SIZE || '10', 10),
};

// Usage in components
import { features } from '@/lib/features';

export function ChatWidget() {
  if (!features.enableChat) {
    return null;
  }

  return <div className="chat-widget">...</div>;
}
```

**Environment-specific next.config.js:**

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  env: {
    // Build-time variables
    BUILD_TIME: new Date().toISOString(),
  },

  // Different configs based on environment
  ...(process.env.NODE_ENV === 'production' && {
    compiler: {
      removeConsole: true,
    },
  }),

  async rewrites() {
    return [
      {
        source: '/api/external/:path*',
        destination: `${process.env.API_URL}/:path*`,
      },
    ];
  },
};

module.exports = nextConfig;
```

**Type definitions for environment variables:**

```typescript
// types/env.d.ts
declare namespace NodeJS {
  interface ProcessEnv {
    // Server-side only
    API_URL: string;
    AUTH_URL: string;
    WS_URL: string;
    DATABASE_URL: string;
    JWT_SECRET: string;

    // Client-side (NEXT_PUBLIC_)
    NEXT_PUBLIC_GOOGLE_MAPS_KEY: string;
    NEXT_PUBLIC_ENABLE_ANALYTICS: string;
    NEXT_PUBLIC_ENABLE_CHAT: string;

    // Node environment
    NODE_ENV: 'development' | 'production' | 'test';
  }
}
```

**Mapping:**

| Angular Environment | Next.js Environment |
|--------------------|---------------------|
| `environment.ts` | `.env.local` |
| `environment.prod.ts` | `.env.production` |
| `environment.staging.ts` | `.env.staging` |
| `environment.apiUrl` | `process.env.API_URL` |
| Build-time file replacement | Runtime `process.env` |
| `import { environment }` | `import { config }` from wrapper |
| All variables accessible | `NEXT_PUBLIC_` for client |
| `environment.production` | `process.env.NODE_ENV === 'production'` |
| angular.json configurations | `.env.*` files + scripts |
| Compiled into bundle | Server: runtime, Client: build time |
