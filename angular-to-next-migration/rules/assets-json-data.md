---
title: Migrate JSON File Import Patterns
impact: LOW
impactDescription: Static data import transformation
tags: assets, json, data, imports
---

## Migrate JSON File Import Patterns

Replace Angular JSON data handling with Next.js import patterns and data fetching strategies.

**Angular JSON Handling (before):**

```typescript
// data.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable()
export class DataService {
  constructor(private http: HttpClient) {}

  // Fetching JSON at runtime
  getConfig(): Observable<Config> {
    return this.http.get<Config>('assets/data/config.json');
  }

  getCountries(): Observable<Country[]> {
    return this.http.get<Country[]>('assets/data/countries.json');
  }
}
```

```typescript
// Using resolveJsonModule in tsconfig
// component.ts
import * as configData from '../assets/data/config.json';

@Component({...})
export class MyComponent {
  config = configData;
}
```

**Next.js Pattern (after) - Direct Import:**

```tsx
// app/page.tsx (Server Component)
import config from '@/data/config.json'
import countries from '@/data/countries.json'

interface Config {
  appName: string
  version: string
  features: string[]
}

interface Country {
  code: string
  name: string
}

// TypeScript knows the shape at build time
export default function Page() {
  return (
    <div>
      <h1>{(config as Config).appName}</h1>
      <ul>
        {(countries as Country[]).map((country) => (
          <li key={country.code}>{country.name}</li>
        ))}
      </ul>
    </div>
  )
}
```

**With type assertion file:**

```typescript
// data/config.json
{
  "appName": "My App",
  "version": "1.0.0",
  "features": ["auth", "dashboard"]
}
```

```typescript
// types/config.ts
export interface Config {
  appName: string
  version: string
  features: string[]
}
```

```tsx
// app/page.tsx
import configData from '@/data/config.json'
import type { Config } from '@/types/config'

const config: Config = configData

export default function Page() {
  return <h1>{config.appName}</h1>
}
```

**Runtime fetch (for dynamic data):**

```tsx
// lib/data.ts
export async function getConfig() {
  // From public folder at runtime
  const res = await fetch(`${process.env.NEXT_PUBLIC_BASE_URL}/data/config.json`, {
    next: { revalidate: 3600 } // Cache for 1 hour
  })
  return res.json()
}

// From external API
export async function getCountries() {
  const res = await fetch('https://api.example.com/countries')
  return res.json()
}
```

```tsx
// app/page.tsx
import { getConfig, getCountries } from '@/lib/data'

export default async function Page() {
  const [config, countries] = await Promise.all([
    getConfig(),
    getCountries()
  ])

  return (
    <div>
      <h1>{config.appName}</h1>
      {/* ... */}
    </div>
  )
}
```

**JSON import patterns:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| `HttpClient.get('assets/...')` | Direct import or fetch |
| `import * as data from '*.json'` | `import data from '*.json'` |
| Runtime loading | Build-time import (preferred) |
| Observable pattern | Async/await or direct import |

**Large JSON files:**

```tsx
// For large files, fetch at runtime to avoid bundle bloat
// lib/largeData.ts
export async function getLargeDataset() {
  const res = await fetch(`${process.env.NEXT_PUBLIC_BASE_URL}/data/large-dataset.json`)
  return res.json()
}

// Use with React Suspense
// app/data/page.tsx
import { Suspense } from 'react'

async function DataList() {
  const data = await getLargeDataset()
  return <ul>{/* render data */}</ul>
}

export default function DataPage() {
  return (
    <Suspense fallback={<div>Loading data...</div>}>
      <DataList />
    </Suspense>
  )
}
```

**TypeScript configuration:**

```json
// tsconfig.json
{
  "compilerOptions": {
    "resolveJsonModule": true,
    "esModuleInterop": true
  }
}
```

**Organizing data files:**

```
project/
├── data/                    # Imported at build time
│   ├── config.json
│   ├── navigation.json
│   └── constants.json
├── public/
│   └── data/               # Fetched at runtime
│       ├── large-dataset.json
│       └── dynamic-config.json
└── app/
    └── ...
```

**Best practices:**
- Import small, static JSON directly
- Fetch large JSON files at runtime
- Use typed imports for type safety
- Place frequently updated data in public/
- Consider environment-specific data files
