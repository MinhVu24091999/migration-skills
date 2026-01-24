---
title: APP_INITIALIZER to Runtime Config
impact: MEDIUM
impactDescription: Runtime configuration loading approach
tags: environment, runtime-config, initialization, app-initializer
---

## APP_INITIALIZER to Runtime Config

Angular's APP_INITIALIZER loads configuration before the app starts. Next.js handles runtime configuration through Server Components, API routes, or client-side fetching.

**Angular APP_INITIALIZER (before):**

```typescript
// services/config.service.ts
@Injectable({ providedIn: 'root' })
export class ConfigService {
  private config: AppConfig | null = null;

  constructor(private http: HttpClient) {}

  loadConfig(): Promise<void> {
    return this.http
      .get<AppConfig>('/assets/config.json')
      .pipe(
        tap((config) => {
          this.config = config;
        })
      )
      .toPromise()
      .then(() => {});
  }

  get apiUrl(): string {
    return this.config?.apiUrl ?? '';
  }

  get featureFlags(): FeatureFlags {
    return this.config?.features ?? {};
  }

  getConfig<K extends keyof AppConfig>(key: K): AppConfig[K] {
    if (!this.config) {
      throw new Error('Config not loaded');
    }
    return this.config[key];
  }
}
```

```typescript
// app.module.ts
export function initializeApp(configService: ConfigService) {
  return () => configService.loadConfig();
}

@NgModule({
  providers: [
    {
      provide: APP_INITIALIZER,
      useFactory: initializeApp,
      deps: [ConfigService],
      multi: true,
    },
  ],
})
export class AppModule {}
```

```json
// assets/config.json (loaded at runtime)
{
  "apiUrl": "https://api.myapp.com",
  "features": {
    "enableNewUI": true,
    "enableBetaFeatures": false,
    "maxUploadSize": 10485760
  },
  "theme": {
    "primaryColor": "#1976d2",
    "darkMode": false
  },
  "maintenance": {
    "enabled": false,
    "message": ""
  }
}
```

```typescript
// Component using runtime config
@Component({...})
export class DashboardComponent {
  constructor(private configService: ConfigService) {}

  get showNewUI(): boolean {
    return this.configService.featureFlags.enableNewUI;
  }
}
```

**Next.js Runtime Config (after):**

**Option 1: Server Component with API Route**

```typescript
// app/api/config/route.ts
import { NextResponse } from 'next/server'

// Could fetch from database, config service, etc.
async function getConfig() {
  // In production, this might come from a database or config service
  return {
    apiUrl: process.env.NEXT_PUBLIC_API_URL,
    features: {
      enableNewUI: process.env.FEATURE_NEW_UI === 'true',
      enableBetaFeatures: process.env.FEATURE_BETA === 'true',
      maxUploadSize: parseInt(process.env.MAX_UPLOAD_SIZE || '10485760'),
    },
    theme: {
      primaryColor: process.env.THEME_PRIMARY_COLOR || '#1976d2',
      darkMode: process.env.THEME_DARK_MODE === 'true',
    },
    maintenance: {
      enabled: process.env.MAINTENANCE_MODE === 'true',
      message: process.env.MAINTENANCE_MESSAGE || '',
    },
  }
}

export async function GET() {
  const config = await getConfig()
  return NextResponse.json(config)
}
```

```typescript
// lib/config.ts
import { cache } from 'react'

export interface AppConfig {
  apiUrl: string
  features: {
    enableNewUI: boolean
    enableBetaFeatures: boolean
    maxUploadSize: number
  }
  theme: {
    primaryColor: string
    darkMode: boolean
  }
  maintenance: {
    enabled: boolean
    message: string
  }
}

// Server-side config loading (cached per request)
export const getServerConfig = cache(async (): Promise<AppConfig> => {
  // Direct access on server - no fetch needed
  return {
    apiUrl: process.env.NEXT_PUBLIC_API_URL || '',
    features: {
      enableNewUI: process.env.FEATURE_NEW_UI === 'true',
      enableBetaFeatures: process.env.FEATURE_BETA === 'true',
      maxUploadSize: parseInt(process.env.MAX_UPLOAD_SIZE || '10485760'),
    },
    theme: {
      primaryColor: process.env.THEME_PRIMARY_COLOR || '#1976d2',
      darkMode: process.env.THEME_DARK_MODE === 'true',
    },
    maintenance: {
      enabled: process.env.MAINTENANCE_MODE === 'true',
      message: process.env.MAINTENANCE_MESSAGE || '',
    },
  }
})
```

```tsx
// app/layout.tsx - Server Component loads config
import { getServerConfig } from '@/lib/config'
import { ConfigProvider } from '@/contexts/config-context'
import MaintenancePage from '@/components/MaintenancePage'

export default async function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const config = await getServerConfig()

  // Check maintenance mode before rendering
  if (config.maintenance.enabled) {
    return (
      <html>
        <body>
          <MaintenancePage message={config.maintenance.message} />
        </body>
      </html>
    )
  }

  return (
    <html>
      <body>
        <ConfigProvider initialConfig={config}>
          {children}
        </ConfigProvider>
      </body>
    </html>
  )
}
```

**Option 2: React Context for Client Access**

```tsx
// contexts/config-context.tsx
'use client'

import { createContext, useContext, ReactNode } from 'react'
import { AppConfig } from '@/lib/config'

const ConfigContext = createContext<AppConfig | null>(null)

interface ConfigProviderProps {
  initialConfig: AppConfig
  children: ReactNode
}

export function ConfigProvider({ initialConfig, children }: ConfigProviderProps) {
  return (
    <ConfigContext.Provider value={initialConfig}>
      {children}
    </ConfigContext.Provider>
  )
}

export function useConfig(): AppConfig {
  const config = useContext(ConfigContext)
  if (!config) {
    throw new Error('useConfig must be used within ConfigProvider')
  }
  return config
}

// Convenience hooks
export function useFeatureFlag(flag: keyof AppConfig['features']): boolean {
  const config = useConfig()
  return config.features[flag] as boolean
}

export function useTheme() {
  const config = useConfig()
  return config.theme
}
```

```tsx
// components/Dashboard.tsx
'use client'

import { useConfig, useFeatureFlag } from '@/contexts/config-context'

export default function Dashboard() {
  const config = useConfig()
  const showNewUI = useFeatureFlag('enableNewUI')

  return (
    <div style={{ color: config.theme.primaryColor }}>
      {showNewUI ? <NewDashboard /> : <LegacyDashboard />}
    </div>
  )
}
```

**Option 3: Dynamic Config with SWR**

```typescript
// hooks/use-config.ts
'use client'

import useSWR from 'swr'
import { AppConfig } from '@/lib/config'

const fetcher = (url: string) => fetch(url).then((res) => res.json())

export function useRemoteConfig() {
  const { data, error, isLoading, mutate } = useSWR<AppConfig>(
    '/api/config',
    fetcher,
    {
      revalidateOnFocus: false,
      revalidateOnReconnect: true,
      refreshInterval: 60000, // Refresh every minute
    }
  )

  return {
    config: data,
    error,
    isLoading,
    refresh: mutate,
  }
}
```

```tsx
// components/FeatureGate.tsx
'use client'

import { useRemoteConfig } from '@/hooks/use-config'

interface FeatureGateProps {
  feature: string
  children: React.ReactNode
  fallback?: React.ReactNode
}

export function FeatureGate({ feature, children, fallback = null }: FeatureGateProps) {
  const { config, isLoading } = useRemoteConfig()

  if (isLoading || !config) {
    return fallback
  }

  const isEnabled = config.features[feature as keyof typeof config.features]
  return isEnabled ? children : fallback
}
```

**Option 4: External Config Service**

```typescript
// lib/config-service.ts
import { cache } from 'react'

interface RemoteConfig {
  // From LaunchDarkly, ConfigCat, etc.
  features: Record<string, boolean>
  settings: Record<string, string | number>
}

// Cached per request on server
export const getRemoteConfig = cache(async (): Promise<RemoteConfig> => {
  const response = await fetch(
    `${process.env.CONFIG_SERVICE_URL}/config`,
    {
      headers: {
        Authorization: `Bearer ${process.env.CONFIG_SERVICE_API_KEY}`,
      },
      next: { revalidate: 60 }, // Cache for 60 seconds
    }
  )

  if (!response.ok) {
    // Return defaults on failure
    return {
      features: {},
      settings: {},
    }
  }

  return response.json()
})
```

**Mapping:**

| Angular APP_INITIALIZER | Next.js Runtime Config |
|------------------------|----------------------|
| `APP_INITIALIZER` provider | Server Component data fetching |
| `configService.loadConfig()` | `getServerConfig()` function |
| Promise-based initialization | Async Server Component |
| Config loaded before bootstrap | Config passed as props to layout |
| Injectable ConfigService | React Context or direct imports |
| `config.json` asset | API route or env vars |
| Blocking app startup | Suspense boundaries |
| Single config load | Cached with `cache()` |
| Runtime HTTP fetch | Server-side direct access |
| Config service injection | `useConfig()` hook |
