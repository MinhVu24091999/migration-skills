---
title: Convert Angular CLI Structure to Next.js App Router
impact: CRITICAL
impactDescription: Required first step for migration
tags: setup, structure, app-router, migration
---

## Convert Angular CLI Structure to Next.js App Router

Angular CLI uses a `src/app/` structure with `angular.json` configuration. Next.js App Router uses an `app/` directory where folders define routes.

**Angular Structure (before):**

```
my-app/
├── angular.json
├── src/
│   ├── main.ts
│   ├── index.html
│   ├── polyfills.ts
│   ├── styles.css
│   ├── app/
│   │   ├── app.module.ts
│   │   ├── app.component.ts
│   │   ├── app.component.html
│   │   ├── app-routing.module.ts
│   │   ├── home/
│   │   │   ├── home.component.ts
│   │   │   └── home.component.html
│   │   └── users/
│   │       ├── users.component.ts
│   │       └── users.component.html
│   ├── assets/
│   └── environments/
└── package.json
```

**Next.js App Router Structure (after):**

```
my-app/
├── next.config.js
├── app/
│   ├── layout.tsx        # Root layout (replaces index.html + app.component)
│   ├── page.tsx          # Home page (/)
│   ├── globals.css
│   ├── users/
│   │   └── page.tsx      # Users page (/users)
│   └── about/
│       └── page.tsx      # About page (/about)
├── components/           # Shared components (outside app/)
├── lib/                  # Utilities, services
├── public/               # Static assets (replaces src/assets)
└── package.json
```

**Root Layout (app/layout.tsx):**

```tsx
// Replaces index.html and app.component.ts
import './globals.css'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

**Key differences:**
- No `main.ts` bootstrap file needed
- No `angular.json` - use `next.config.js`
- No module files (`.module.ts`)
- Routes defined by folder structure, not routing modules
- Components are just functions, no decorators
