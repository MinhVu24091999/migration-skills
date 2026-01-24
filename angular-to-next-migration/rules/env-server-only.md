---
title: Server-only Environment Variables
impact: HIGH
impactDescription: Security-critical secret management
tags: environment, server-only, secrets, security
---

## Server-only Environment Variables

Angular doesn't have built-in separation between server and client secrets. Next.js enforces server-only variables for sensitive data through the `server-only` package and environment variable patterns.

**Angular - No Server/Client Separation (before):**

```typescript
// src/environments/environment.ts
// All values bundled into client JavaScript
export const environment = {
  production: false,
  // These get exposed in the browser bundle!
  databaseUrl: 'postgres://user:password@localhost:5432/db',
  jwtSecret: 'super-secret-jwt-key',
  stripeSecretKey: 'sk_test_xxx',
  awsAccessKey: 'AKIA...',
  awsSecretKey: 'xxx',
  emailApiKey: 'sendgrid-api-key',
  encryptionKey: 'aes-256-key',
};
```

```typescript
// Backend would need separate config
// Often handled by having separate backend project
// or server-side rendering with careful imports
```

**Next.js - Enforced Server-only Variables (after):**

```bash
# .env.local - Server-only secrets (no NEXT_PUBLIC_ prefix)

# Database
DATABASE_URL=postgres://user:password@localhost:5432/db
DATABASE_POOL_SIZE=10

# Authentication
JWT_SECRET=super-secret-jwt-key-min-32-chars
AUTH_SECRET=nextauth-secret-key
SESSION_SECRET=session-encryption-key

# Payment processing
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Cloud services
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=xxx
AWS_REGION=us-east-1
S3_BUCKET=my-app-uploads

# Email
SENDGRID_API_KEY=SG.xxx
EMAIL_FROM=noreply@myapp.com

# Third-party APIs
OPENAI_API_KEY=sk-xxx
GITHUB_TOKEN=ghp_xxx

# Encryption
ENCRYPTION_KEY=32-byte-encryption-key-here
```

```typescript
// lib/server-only.ts
import 'server-only' // Throws error if imported in client component

// Server-only utilities and secrets
export const serverSecrets = {
  database: {
    url: process.env.DATABASE_URL!,
    poolSize: parseInt(process.env.DATABASE_POOL_SIZE || '10'),
  },
  auth: {
    jwtSecret: process.env.JWT_SECRET!,
    sessionSecret: process.env.SESSION_SECRET!,
  },
  stripe: {
    secretKey: process.env.STRIPE_SECRET_KEY!,
    webhookSecret: process.env.STRIPE_WEBHOOK_SECRET!,
  },
  aws: {
    accessKeyId: process.env.AWS_ACCESS_KEY_ID!,
    secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY!,
    region: process.env.AWS_REGION || 'us-east-1',
    s3Bucket: process.env.S3_BUCKET!,
  },
  email: {
    apiKey: process.env.SENDGRID_API_KEY!,
    from: process.env.EMAIL_FROM!,
  },
  encryption: {
    key: process.env.ENCRYPTION_KEY!,
  },
}

// Validate all required secrets exist at startup
export function validateSecrets() {
  const required = [
    'DATABASE_URL',
    'JWT_SECRET',
    'STRIPE_SECRET_KEY',
  ]

  const missing = required.filter((key) => !process.env[key])

  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(', ')}`)
  }
}
```

```typescript
// lib/db.ts
import 'server-only'
import { PrismaClient } from '@prisma/client'
import { serverSecrets } from './server-only'

// Database client - server only
const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({
    datasources: {
      db: { url: serverSecrets.database.url },
    },
  })

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = db
}
```

```typescript
// lib/stripe.ts
import 'server-only'
import Stripe from 'stripe'
import { serverSecrets } from './server-only'

export const stripe = new Stripe(serverSecrets.stripe.secretKey, {
  apiVersion: '2023-10-16',
})

export async function createPaymentIntent(amount: number, currency: string) {
  return stripe.paymentIntents.create({
    amount,
    currency,
  })
}
```

```typescript
// lib/auth.ts
import 'server-only'
import jwt from 'jsonwebtoken'
import { serverSecrets } from './server-only'

export function signToken(payload: object): string {
  return jwt.sign(payload, serverSecrets.auth.jwtSecret, {
    expiresIn: '7d',
  })
}

export function verifyToken(token: string) {
  return jwt.verify(token, serverSecrets.auth.jwtSecret)
}
```

**Using Server-only in Server Components:**

```tsx
// app/admin/users/page.tsx
import { db } from '@/lib/db'
import { verifyToken } from '@/lib/auth'
import { cookies } from 'next/headers'

// This is a Server Component - safe to use server-only imports
export default async function AdminUsersPage() {
  const cookieStore = await cookies()
  const token = cookieStore.get('auth-token')?.value

  if (!token) {
    redirect('/login')
  }

  // Safe - runs on server
  const decoded = verifyToken(token)
  const users = await db.user.findMany()

  return (
    <div>
      <h1>Admin Users</h1>
      {users.map((user) => (
        <div key={user.id}>{user.email}</div>
      ))}
    </div>
  )
}
```

**Using Server-only in API Routes:**

```typescript
// app/api/payments/route.ts
import { stripe, createPaymentIntent } from '@/lib/stripe'
import { verifyToken } from '@/lib/auth'
import { NextRequest, NextResponse } from 'next/server'

export async function POST(request: NextRequest) {
  // Verify authentication
  const token = request.headers.get('authorization')?.split(' ')[1]
  if (!token) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  try {
    verifyToken(token) // Uses server-only JWT secret
  } catch {
    return NextResponse.json({ error: 'Invalid token' }, { status: 401 })
  }

  const { amount, currency } = await request.json()

  // Safe - uses server-only Stripe secret
  const paymentIntent = await createPaymentIntent(amount, currency)

  return NextResponse.json({
    clientSecret: paymentIntent.client_secret, // Safe to send to client
  })
}
```

**Using Server-only in Server Actions:**

```typescript
// actions/user.ts
'use server'

import { db } from '@/lib/db'
import { signToken } from '@/lib/auth'
import { cookies } from 'next/headers'
import bcrypt from 'bcrypt'

export async function login(email: string, password: string) {
  // All server-only operations
  const user = await db.user.findUnique({ where: { email } })

  if (!user || !await bcrypt.compare(password, user.passwordHash)) {
    return { error: 'Invalid credentials' }
  }

  // Sign token with server-only secret
  const token = signToken({ userId: user.id, email: user.email })

  // Set HTTP-only cookie
  const cookieStore = await cookies()
  cookieStore.set('auth-token', token, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'strict',
    maxAge: 60 * 60 * 24 * 7, // 7 days
  })

  return { success: true }
}
```

**Error Prevention:**

```tsx
// components/PaymentForm.tsx
'use client'

// This would cause a build error!
// import { stripe } from '@/lib/stripe' // ERROR: server-only

// Instead, use server action
import { processPayment } from '@/actions/payment'

export default function PaymentForm() {
  const handleSubmit = async (formData: FormData) => {
    // Server action handles the secret key
    const result = await processPayment(formData)
  }

  return <form action={handleSubmit}>...</form>
}
```

**Mapping:**

| Angular Approach | Next.js Server-only |
|-----------------|---------------------|
| All env in client bundle | Non-prefixed vars server-only |
| Manual backend separation | `server-only` package enforcement |
| Secrets in environment.ts | Secrets in .env without prefix |
| No build-time protection | Build error if client imports |
| Runtime exposure risk | Compile-time safety |
| Separate backend project | API routes & Server Actions |
| Service injection | Direct module imports |
| Environment object | `process.env` access |
