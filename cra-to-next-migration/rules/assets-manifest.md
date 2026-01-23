---
title: Configure Web App Manifest
impact: LOW
impactDescription: PWA configuration
tags: assets, manifest, pwa
---

## Configure Web App Manifest

Next.js App Router can generate the web app manifest dynamically or use a static file.

**CRA Pattern (before):**

```json
// public/manifest.json
{
  "short_name": "My App",
  "name": "My Application",
  "icons": [
    {
      "src": "favicon.ico",
      "sizes": "64x64",
      "type": "image/x-icon"
    },
    {
      "src": "logo192.png",
      "type": "image/png",
      "sizes": "192x192"
    }
  ],
  "start_url": ".",
  "display": "standalone",
  "theme_color": "#000000",
  "background_color": "#ffffff"
}
```

```html
<!-- public/index.html -->
<link rel="manifest" href="%PUBLIC_URL%/manifest.json" />
```

**Next.js - Static file:**

```json
// public/manifest.json (same content)
```

```tsx
// app/layout.tsx
export const metadata = {
  manifest: '/manifest.json',
}
```

**Next.js - Dynamic generation (recommended):**

```tsx
// app/manifest.ts
import { MetadataRoute } from 'next'

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'My Application',
    short_name: 'My App',
    description: 'My awesome application',
    start_url: '/',
    display: 'standalone',
    background_color: '#ffffff',
    theme_color: '#000000',
    icons: [
      {
        src: '/icon-192.png',
        sizes: '192x192',
        type: 'image/png',
      },
      {
        src: '/icon-512.png',
        sizes: '512x512',
        type: 'image/png',
      },
    ],
  }
}
```

This generates `/manifest.webmanifest` automatically with proper headers.
