---
title: Client-side Variables Need NEXT_PUBLIC_
impact: HIGH
impactDescription: Critical security and functionality requirement
tags: environment, NEXT_PUBLIC, client-side, security
---

## Client-side Variables Need NEXT_PUBLIC_

Angular environment files make all variables available everywhere. In Next.js, only variables prefixed with `NEXT_PUBLIC_` are exposed to the browser.

**Angular - All Variables Accessible (before):**

```typescript
// src/environments/environment.ts
export const environment = {
  // All accessible from any component
  apiUrl: 'https://api.myapp.com',
  apiKey: 'secret-api-key',        // SECURITY RISK - exposed to client
  stripePublicKey: 'pk_test_xxx',
  stripeSecretKey: 'sk_test_xxx',  // SECURITY RISK - exposed to client
  databaseUrl: 'postgres://...',    // SECURITY RISK - exposed to client
  jwtSecret: 'my-jwt-secret',       // SECURITY RISK - exposed to client

  // Feature flags - all client accessible
  enableAnalytics: true,
  enableDebugMode: false,
};
```

```typescript
// component.ts - All environment values accessible
import { environment } from '../environments/environment';

@Component({...})
export class MyComponent {
  // These all work, but some shouldn't be in client code
  apiUrl = environment.apiUrl;
  apiKey = environment.apiKey;           // Bad: secret in client
  stripeKey = environment.stripePublicKey;
  dbUrl = environment.databaseUrl;       // Bad: secret in client
}
```

**Next.js - Explicit Public/Private Separation (after):**

```bash
# .env.local

# Server-only variables (NO prefix) - NEVER exposed to browser
API_KEY=secret-api-key
STRIPE_SECRET_KEY=sk_test_xxx
DATABASE_URL=postgres://user:pass@host:5432/db
JWT_SECRET=my-jwt-secret
INTERNAL_API_URL=http://internal-service:3000

# Client-accessible variables (NEXT_PUBLIC_ prefix) - Safe to expose
NEXT_PUBLIC_API_URL=https://api.myapp.com
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
NEXT_PUBLIC_ENABLE_ANALYTICS=true
NEXT_PUBLIC_ENABLE_DEBUG_MODE=false
NEXT_PUBLIC_APP_VERSION=1.0.0
NEXT_PUBLIC_SENTRY_DSN=https://public@sentry.io/123
```

```tsx
// Client Component - Only NEXT_PUBLIC_ variables work
'use client'

export default function ClientComponent() {
  // These WORK - prefixed with NEXT_PUBLIC_
  const apiUrl = process.env.NEXT_PUBLIC_API_URL          // Works
  const stripeKey = process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY  // Works
  const analytics = process.env.NEXT_PUBLIC_ENABLE_ANALYTICS  // Works

  // These are UNDEFINED - not prefixed
  const apiKey = process.env.API_KEY              // undefined
  const dbUrl = process.env.DATABASE_URL          // undefined
  const jwtSecret = process.env.JWT_SECRET        // undefined

  // Common mistake - checking non-public vars
  if (process.env.DEBUG_MODE) {  // Always undefined in client
    console.log('Debug mode')     // Never runs
  }

  return <div>API: {apiUrl}</div>
}
```

```typescript
// Server Component or API Route - ALL variables accessible
import { headers } from 'next/headers'

export default async function ServerComponent() {
  // Server-only variables - accessible here
  const apiKey = process.env.API_KEY                    // Works
  const dbUrl = process.env.DATABASE_URL                // Works
  const jwtSecret = process.env.JWT_SECRET              // Works

  // Public variables also work on server
  const apiUrl = process.env.NEXT_PUBLIC_API_URL        // Works

  // Safe to use secrets for server-side operations
  const data = await fetch(`${process.env.INTERNAL_API_URL}/data`, {
    headers: { 'Authorization': `Bearer ${apiKey}` }
  })

  return <div>Data loaded securely</div>
}
```

**Type-safe Environment Variables:**

```typescript
// lib/env.ts - Validated environment access

// Server-only environment
function getServerEnv() {
  // Only call this in server context
  if (typeof window !== 'undefined') {
    throw new Error('Server environment accessed on client')
  }

  const required = {
    API_KEY: process.env.API_KEY,
    DATABASE_URL: process.env.DATABASE_URL,
    JWT_SECRET: process.env.JWT_SECRET,
    STRIPE_SECRET_KEY: process.env.STRIPE_SECRET_KEY,
  }

  // Validate all required vars exist
  for (const [key, value] of Object.entries(required)) {
    if (!value) {
      throw new Error(`Missing required server env var: ${key}`)
    }
  }

  return required as { [K in keyof typeof required]: string }
}

// Client-safe environment
function getPublicEnv() {
  const required = {
    NEXT_PUBLIC_API_URL: process.env.NEXT_PUBLIC_API_URL,
    NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY:
      process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY,
  }

  const optional = {
    NEXT_PUBLIC_ENABLE_ANALYTICS:
      process.env.NEXT_PUBLIC_ENABLE_ANALYTICS === 'true',
    NEXT_PUBLIC_ENABLE_DEBUG_MODE:
      process.env.NEXT_PUBLIC_ENABLE_DEBUG_MODE === 'true',
  }

  // Validate required vars
  for (const [key, value] of Object.entries(required)) {
    if (!value) {
      throw new Error(`Missing required public env var: ${key}`)
    }
  }

  return {
    ...(required as { [K in keyof typeof required]: string }),
    ...optional,
  }
}

// Export for use
export const serverEnv = typeof window === 'undefined' ? getServerEnv() : null
export const publicEnv = getPublicEnv()
```

```tsx
// Usage examples

// Client Component
'use client'
import { publicEnv } from '@/lib/env'

export function StripeButton() {
  // Safe - uses public env
  return (
    <StripeProvider publishableKey={publicEnv.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY}>
      <PaymentForm />
    </StripeProvider>
  )
}

// Server Component
import { serverEnv, publicEnv } from '@/lib/env'

export async function PaymentProcessor() {
  // Safe - server-only access to secret
  const stripe = new Stripe(serverEnv!.STRIPE_SECRET_KEY)

  // Process payment...
  return <div>Payment processed</div>
}
```

**Common Mistakes and Fixes:**

```tsx
// WRONG - Secret exposed to client
'use client'
const API_KEY = process.env.API_KEY // undefined, but even if it worked, BAD!

// RIGHT - Use server action or API route
'use client'
import { fetchData } from '@/actions/data'

export function DataComponent() {
  const handleClick = async () => {
    // Server action uses secret internally
    const data = await fetchData()
  }
}

// actions/data.ts
'use server'
export async function fetchData() {
  // Safe - runs on server
  const response = await fetch(url, {
    headers: { 'Authorization': `Bearer ${process.env.API_KEY}` }
  })
  return response.json()
}
```

```tsx
// WRONG - Trying to use server var in client
'use client'
const dbUrl = process.env.DATABASE_URL // undefined

// RIGHT - Fetch data through server
// Server Component fetches data, passes to client
async function ServerParent() {
  const data = await db.query('SELECT * FROM items')
  return <ClientChild data={data} />
}
```

**Mapping:**

| Angular Environment | Next.js Environment |
|--------------------|---------------------|
| All vars accessible everywhere | Explicit public/private split |
| `environment.apiKey` | `process.env.API_KEY` (server only) |
| `environment.publicKey` | `process.env.NEXT_PUBLIC_KEY` (anywhere) |
| No prefix convention | `NEXT_PUBLIC_` prefix required for client |
| Secrets in environment.ts | Secrets in .env (no prefix) |
| Build-time bundling | Runtime access with restrictions |
| Security by obscurity | Enforced security boundary |
| All services can access | Server Components/Actions for secrets |
