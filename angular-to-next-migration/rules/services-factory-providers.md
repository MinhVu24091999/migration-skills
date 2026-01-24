---
title: useFactory to Factory Functions
impact: MEDIUM
impactDescription: Dynamic service creation
tags: services, factory, providers, dynamic
---

## useFactory to Factory Functions

Angular's `useFactory` provider creates services dynamically. React uses factory functions or custom providers.

**Angular useFactory (before):**

```typescript
// API client with dynamic config
export function apiClientFactory(
  http: HttpClient,
  config: ConfigService
): ApiClient {
  return new ApiClient(
    http,
    config.get('apiUrl'),
    config.get('apiKey')
  );
}

@NgModule({
  providers: [
    {
      provide: ApiClient,
      useFactory: apiClientFactory,
      deps: [HttpClient, ConfigService]
    }
  ]
})
export class AppModule {}

// Conditional service based on environment
export function loggerFactory(env: EnvironmentService): LoggerService {
  if (env.isProduction()) {
    return new ProductionLoggerService();
  }
  return new DevelopmentLoggerService();
}

@NgModule({
  providers: [
    {
      provide: LoggerService,
      useFactory: loggerFactory,
      deps: [EnvironmentService]
    }
  ]
})
export class CoreModule {}

// Feature toggle based service
export function featureServiceFactory(
  features: FeatureFlagService,
  oldService: LegacyService,
  newService: ModernService
): DataService {
  return features.isEnabled('newDataService')
    ? newService
    : oldService;
}
```

**Next.js Factory Patterns (after):**

**Pattern 1: Factory function export**

```typescript
// lib/api-client.ts
interface ApiClientConfig {
  baseUrl: string
  apiKey: string
}

class ApiClient {
  constructor(private config: ApiClientConfig) {}

  async get<T>(path: string): Promise<T> {
    const response = await fetch(`${this.config.baseUrl}${path}`, {
      headers: { 'X-API-Key': this.config.apiKey },
    })
    return response.json()
  }
}

// Factory function
export function createApiClient(config?: Partial<ApiClientConfig>) {
  return new ApiClient({
    baseUrl: config?.baseUrl || process.env.NEXT_PUBLIC_API_URL || '',
    apiKey: config?.apiKey || process.env.API_KEY || '',
  })
}

// Default instance
export const apiClient = createApiClient()
```

**Pattern 2: Context with factory**

```tsx
// contexts/ApiClientContext.tsx
'use client'

import { createContext, useContext, ReactNode, useMemo } from 'react'
import { createApiClient, ApiClient } from '@/lib/api-client'

const ApiClientContext = createContext<ApiClient | null>(null)

interface ApiClientProviderProps {
  baseUrl?: string
  apiKey?: string
  children: ReactNode
}

export function ApiClientProvider({
  baseUrl,
  apiKey,
  children,
}: ApiClientProviderProps) {
  const client = useMemo(
    () => createApiClient({ baseUrl, apiKey }),
    [baseUrl, apiKey]
  )

  return (
    <ApiClientContext.Provider value={client}>
      {children}
    </ApiClientContext.Provider>
  )
}

export function useApiClient() {
  const context = useContext(ApiClientContext)
  if (!context) {
    throw new Error('useApiClient must be used within ApiClientProvider')
  }
  return context
}
```

**Pattern 3: Conditional service based on environment**

```typescript
// lib/logger.ts
interface Logger {
  log: (message: string) => void
  error: (message: string, error?: Error) => void
}

class ProductionLogger implements Logger {
  log(message: string) {
    // Send to monitoring service
    fetch('/api/logs', {
      method: 'POST',
      body: JSON.stringify({ level: 'info', message }),
    })
  }

  error(message: string, error?: Error) {
    // Send to error tracking
    fetch('/api/logs', {
      method: 'POST',
      body: JSON.stringify({ level: 'error', message, stack: error?.stack }),
    })
  }
}

class DevelopmentLogger implements Logger {
  log(message: string) {
    console.log(`[DEV] ${message}`)
  }

  error(message: string, error?: Error) {
    console.error(`[DEV ERROR] ${message}`, error)
  }
}

// Factory function
export function createLogger(): Logger {
  if (process.env.NODE_ENV === 'production') {
    return new ProductionLogger()
  }
  return new DevelopmentLogger()
}

export const logger = createLogger()
```

**Pattern 4: Feature flag based service**

```typescript
// lib/services/data-service.ts
import { featureFlags } from '@/lib/feature-flags'

interface DataService {
  fetchData: () => Promise<Data[]>
}

class LegacyDataService implements DataService {
  async fetchData() {
    return fetch('/api/v1/data').then(r => r.json())
  }
}

class ModernDataService implements DataService {
  async fetchData() {
    return fetch('/api/v2/data').then(r => r.json())
  }
}

export function createDataService(): DataService {
  if (featureFlags.isEnabled('newDataService')) {
    return new ModernDataService()
  }
  return new LegacyDataService()
}

export const dataService = createDataService()
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `useFactory` provider | Factory function |
| `deps: [A, B]` | Import/pass dependencies |
| Provider in module | Context or module export |
| Runtime factory | Factory runs at import/render |
| Conditional service | Conditional in factory |
