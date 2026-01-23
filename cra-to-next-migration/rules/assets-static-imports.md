---
title: Use Static Imports for Assets
impact: MEDIUM
impactDescription: Better asset handling
tags: assets, imports, static
---

## Use Static Imports for Assets

Import images and other assets directly for automatic optimization and type safety.

**CRA Pattern (before):**

```tsx
// src/components/Logo.tsx
import logo from './logo.png'

export function Logo() {
  return <img src={logo} alt="Logo" />
}
```

**Next.js Pattern (after):**

```tsx
// components/Logo.tsx
import Image from 'next/image'
import logo from './logo.png'

export function Logo() {
  return (
    <Image
      src={logo}        // StaticImageData - includes dimensions
      alt="Logo"
      // width and height inferred from import
    />
  )
}
```

**Benefits of static imports in Next.js:**
- Automatic width/height detection
- Prevents Cumulative Layout Shift
- Enables blur placeholder
- Optimized at build time

**With blur placeholder:**

```tsx
import Image from 'next/image'
import heroImage from './hero.jpg'

export function Hero() {
  return (
    <Image
      src={heroImage}
      alt="Hero"
      placeholder="blur" // Automatic blur placeholder from import
    />
  )
}
```

**Importing other assets:**

```tsx
// SVGs as React components (requires config)
import Logo from './logo.svg'

// JSON data
import data from './data.json'

// Fonts (prefer next/font instead)
import fontFile from './font.woff2'
```

**SVG as component (optional config):**

```js
// next.config.js
module.exports = {
  webpack(config) {
    config.module.rules.push({
      test: /\.svg$/,
      use: ['@svgr/webpack'],
    })
    return config
  },
}
```
