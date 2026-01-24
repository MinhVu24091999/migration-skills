---
title: Migrate assets/ Folder to public/
impact: MEDIUM
impactDescription: Static file serving location change
tags: assets, static, public, files
---

## Migrate assets/ Folder to public/

Move Angular's `src/assets/` folder contents to Next.js's `public/` directory.

**Angular assets/ Structure (before):**

```
src/
├── assets/
│   ├── images/
│   │   ├── logo.png
│   │   └── hero.jpg
│   ├── icons/
│   │   └── favicon.ico
│   ├── fonts/
│   │   └── custom-font.woff2
│   └── data/
│       └── config.json
├── app/
│   └── ...
└── index.html
```

```json
// angular.json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "assets": [
              "src/favicon.ico",
              "src/assets"
            ]
          }
        }
      }
    }
  }
}
```

```html
<!-- Angular usage -->
<img src="assets/images/logo.png" alt="Logo">
<link rel="icon" href="assets/icons/favicon.ico">
```

**Next.js public/ Structure (after):**

```
public/
├── images/
│   ├── logo.png
│   └── hero.jpg
├── icons/
│   └── favicon.ico
├── fonts/
│   └── custom-font.woff2
└── data/
    └── config.json
app/
├── layout.tsx
├── page.tsx
└── ...
```

```tsx
// Next.js usage - reference from root /
// app/components/Header.tsx
import Image from 'next/image'

export function Header() {
  return (
    <header>
      {/* Using next/image */}
      <Image
        src="/images/logo.png"
        alt="Logo"
        width={200}
        height={50}
      />

      {/* Regular img for specific cases */}
      <img src="/images/logo.png" alt="Logo" />
    </header>
  )
}
```

**Migration steps:**

1. **Copy directory structure:**
```bash
# From Angular project
cp -r src/assets/* ../nextjs-project/public/
```

2. **Update references:**

| Angular Path | Next.js Path |
|--------------|--------------|
| `assets/images/logo.png` | `/images/logo.png` |
| `assets/icons/favicon.ico` | `/favicon.ico` |
| `assets/fonts/custom.woff2` | `/fonts/custom.woff2` |

3. **Handle favicon specially:**
```tsx
// app/layout.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  icons: {
    icon: '/favicon.ico',
    apple: '/apple-touch-icon.png',
  },
}
```

**Fetching JSON data files:**

```typescript
// Angular
@Injectable()
export class ConfigService {
  constructor(private http: HttpClient) {}

  getConfig() {
    return this.http.get('assets/data/config.json');
  }
}
```

```tsx
// Next.js - Server Component (recommended)
// app/page.tsx
import config from '@/public/data/config.json'

export default function Page() {
  return <div>{config.appName}</div>
}

// Or fetch at runtime
async function getConfig() {
  const res = await fetch(`${process.env.NEXT_PUBLIC_BASE_URL}/data/config.json`)
  return res.json()
}
```

**Environment-specific assets:**

```typescript
// Angular - environment files
// src/environments/environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://api.example.com',
  assetsPath: 'https://cdn.example.com/assets'
};
```

```tsx
// Next.js - environment variables
// .env.production
NEXT_PUBLIC_ASSETS_URL=https://cdn.example.com

// Usage
<Image
  src={`${process.env.NEXT_PUBLIC_ASSETS_URL}/images/logo.png`}
  alt="Logo"
  width={200}
  height={50}
/>
```

**Key differences:**

| Feature | Angular | Next.js |
|---------|---------|---------|
| Static folder | `src/assets/` | `public/` |
| URL prefix | `assets/` | `/` (root) |
| Build processing | Configured in angular.json | Automatic |
| Cache busting | Webpack hashing | Headers/CDN |

**Important notes:**
- Files in `public/` are served at the root URL
- No processing/optimization for files in `public/`
- Use `next/image` imports for optimized images
- `public/` contents are copied as-is to build output
- Don't store sensitive data in `public/`
