---
title: Migrate Font Files to next/font
impact: MEDIUM
impactDescription: Optimized font loading
tags: assets, fonts, next-font, typography
---

## Migrate Font Files to next/font

Replace Angular font loading with Next.js's optimized `next/font` system.

**Angular Font Loading (before):**

```css
/* styles.css or angular.json styles */
@font-face {
  font-family: 'CustomFont';
  src: url('assets/fonts/custom-font.woff2') format('woff2'),
       url('assets/fonts/custom-font.woff') format('woff');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: 'CustomFont';
  src: url('assets/fonts/custom-font-bold.woff2') format('woff2');
  font-weight: 700;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: 'CustomFont', sans-serif;
}
```

```html
<!-- index.html for Google Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;700&display=swap" rel="stylesheet">
```

**Next.js Pattern (after) - Google Fonts:**

```tsx
// app/layout.tsx
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  weight: ['400', '500', '700'],
  display: 'swap',
  variable: '--font-inter',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={inter.variable}>
      <body className={inter.className}>{children}</body>
    </html>
  )
}
```

**Local fonts with next/font:**

```tsx
// app/layout.tsx
import localFont from 'next/font/local'

const customFont = localFont({
  src: [
    {
      path: '../public/fonts/custom-font.woff2',
      weight: '400',
      style: 'normal',
    },
    {
      path: '../public/fonts/custom-font-bold.woff2',
      weight: '700',
      style: 'normal',
    },
  ],
  display: 'swap',
  variable: '--font-custom',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={customFont.variable}>
      <body className={customFont.className}>{children}</body>
    </html>
  )
}
```

**Multiple fonts:**

```tsx
// app/layout.tsx
import { Inter, Roboto_Mono } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter',
})

const robotoMono = Roboto_Mono({
  subsets: ['latin'],
  variable: '--font-roboto-mono',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={`${inter.variable} ${robotoMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

```css
/* app/globals.css */
body {
  font-family: var(--font-inter), sans-serif;
}

code, pre {
  font-family: var(--font-roboto-mono), monospace;
}
```

**With Tailwind CSS:**

```js
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      fontFamily: {
        sans: ['var(--font-inter)', 'sans-serif'],
        mono: ['var(--font-roboto-mono)', 'monospace'],
      },
    },
  },
}
```

```tsx
// Usage in components
<h1 className="font-sans">Heading with Inter</h1>
<code className="font-mono">Code with Roboto Mono</code>
```

**Migration mapping:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| Google Fonts `<link>` | `next/font/google` import |
| `@font-face` CSS | `localFont()` from `next/font/local` |
| `font-display: swap` | `display: 'swap'` option |
| CSS variable | `variable` option |
| Multiple weights | `weight` array |

**Font configuration options:**

```tsx
const font = Inter({
  subsets: ['latin', 'latin-ext'],  // Character subsets
  weight: ['400', '500', '700'],     // Specific weights
  style: ['normal', 'italic'],       // Font styles
  display: 'swap',                   // font-display value
  variable: '--font-inter',          // CSS variable name
  preload: true,                     // Preload font files
  fallback: ['system-ui', 'arial'],  // Fallback fonts
  adjustFontFallback: true,          // Adjust fallback metrics
})
```

**Benefits of next/font:**
- Zero layout shift (automatic size-adjust)
- Self-hosted (no external requests)
- Automatic font subsetting
- Preload critical fonts
- CSS variable support
- TypeScript support
