---
title: InjectionToken to Typed Context
impact: MEDIUM
impactDescription: Type-safe dependency tokens
tags: services, injection-token, context, typescript
---

## InjectionToken to Typed Context

Angular uses `InjectionToken` for type-safe non-class dependencies. React uses typed Context or environment variables.

**Angular InjectionToken (before):**

```typescript
// tokens.ts
import { InjectionToken } from '@angular/core';

export const API_URL = new InjectionToken<string>('API_URL');
export const FEATURE_FLAGS = new InjectionToken<FeatureFlags>('FEATURE_FLAGS');
export const ANALYTICS_CONFIG = new InjectionToken<AnalyticsConfig>('ANALYTICS_CONFIG');
export const DATE_FORMAT = new InjectionToken<string>('DATE_FORMAT', {
  providedIn: 'root',
  factory: () => 'yyyy-MM-dd'
});

// Module configuration
@NgModule({
  providers: [
    { provide: API_URL, useValue: 'https://api.example.com' },
    { provide: FEATURE_FLAGS, useValue: { darkMode: true, newUI: false } },
    { provide: ANALYTICS_CONFIG, useFactory: analyticsConfigFactory }
  ]
})
export class AppModule {}

// Component usage
@Component({ ... })
export class ApiComponent {
  constructor(
    @Inject(API_URL) private apiUrl: string,
    @Inject(FEATURE_FLAGS) private features: FeatureFlags,
    @Optional() @Inject(ANALYTICS_CONFIG) private analytics?: AnalyticsConfig
  ) {}

  fetch(): void {
    if (this.features.newUI) {
      // Use new UI
    }
    fetch(this.apiUrl + '/data');
  }
}
```

**Next.js Typed Context (after):**

**Pattern 1: Environment variables (for simple values)**

```typescript
// lib/config.ts
// Type-safe environment config

interface Config {
  apiUrl: string
  analyticsId: string
  dateFormat: string
}

export const config: Config = {
  apiUrl: process.env.NEXT_PUBLIC_API_URL || 'https://api.example.com',
  analyticsId: process.env.NEXT_PUBLIC_ANALYTICS_ID || '',
  dateFormat: 'yyyy-MM-dd',
}

// Usage
import { config } from '@/lib/config'

async function fetchData() {
  return fetch(`${config.apiUrl}/data`)
}
```

**Pattern 2: Typed Context (for complex/runtime values)**

```tsx
// contexts/ConfigContext.tsx
'use client'

import { createContext, useContext, ReactNode } from 'react'

interface FeatureFlags {
  darkMode: boolean
  newUI: boolean
  betaFeatures: boolean
}

interface AnalyticsConfig {
  enabled: boolean
  trackingId: string
}

interface ConfigContextType {
  apiUrl: string
  featureFlags: FeatureFlags
  analytics?: AnalyticsConfig
  dateFormat: string
}

const ConfigContext = createContext<ConfigContextType | null>(null)

interface ConfigProviderProps {
  children: ReactNode
  config?: Partial<ConfigContextType>
}

const defaultConfig: ConfigContextType = {
  apiUrl: process.env.NEXT_PUBLIC_API_URL || '',
  featureFlags: {
    darkMode: true,
    newUI: false,
    betaFeatures: false,
  },
  analytics: undefined,
  dateFormat: 'yyyy-MM-dd',
}

export function ConfigProvider({ children, config }: ConfigProviderProps) {
  const value = { ...defaultConfig, ...config }

  return (
    <ConfigContext.Provider value={value}>
      {children}
    </ConfigContext.Provider>
  )
}

export function useConfig() {
  const context = useContext(ConfigContext)
  if (!context) {
    throw new Error('useConfig must be used within ConfigProvider')
  }
  return context
}

// Specific hooks for common access patterns
export function useFeatureFlags() {
  return useConfig().featureFlags
}

export function useApiUrl() {
  return useConfig().apiUrl
}
```

**Usage:**

```tsx
// app/providers.tsx
'use client'

import { ConfigProvider } from '@/contexts/ConfigContext'

export function Providers({ children }) {
  return (
    <ConfigProvider
      config={{
        analytics: {
          enabled: process.env.NODE_ENV === 'production',
          trackingId: process.env.NEXT_PUBLIC_ANALYTICS_ID || '',
        },
      }}
    >
      {children}
    </ConfigProvider>
  )
}

// components/ApiComponent.tsx
'use client'

import { useConfig, useFeatureFlags } from '@/contexts/ConfigContext'

export default function ApiComponent() {
  const { apiUrl, analytics } = useConfig()
  const features = useFeatureFlags()

  const handleFetch = async () => {
    if (features.newUI) {
      // Use new UI logic
    }

    const data = await fetch(`${apiUrl}/data`)
    analytics?.enabled && trackEvent('data_fetched')
  }

  return <button onClick={handleFetch}>Fetch</button>
}
```

**Pattern 3: Generic typed context factory**

```tsx
// lib/create-typed-context.ts
import { createContext, useContext, ReactNode } from 'react'

export function createTypedContext<T>(displayName: string) {
  const Context = createContext<T | null>(null)
  Context.displayName = displayName

  function useTypedContext() {
    const context = useContext(Context)
    if (context === null) {
      throw new Error(`use${displayName} must be used within ${displayName}Provider`)
    }
    return context
  }

  function Provider({ value, children }: { value: T; children: ReactNode }) {
    return <Context.Provider value={value}>{children}</Context.Provider>
  }

  return [Provider, useTypedContext] as const
}

// Usage
const [ApiUrlProvider, useApiUrl] = createTypedContext<string>('ApiUrl')
const [FeaturesProvider, useFeatures] = createTypedContext<FeatureFlags>('Features')
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `InjectionToken<T>` | Typed Context or config |
| `@Inject(TOKEN)` | `useContext()` or config import |
| `useValue` provider | Context value or env var |
| `useFactory` provider | Factory in provider |
| `@Optional()` | Optional type + `?.` |
| Default factory | Default value in config/context |
