---
title: styles.css to app/globals.css
impact: MEDIUM
impactDescription: Global stylesheet organization change
tags: styling, global-styles, css, layout
---

## styles.css to app/globals.css

Angular's `styles.css` (or `styles.scss`) in the root provides global styles. Next.js uses `app/globals.css` imported in the root layout.

**Angular Global Styles (before):**

```json
// angular.json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "src/styles.scss",
              "src/styles/themes.scss",
              "node_modules/normalize.css/normalize.css"
            ]
          }
        }
      }
    }
  }
}
```

```scss
// src/styles.scss
// Global imports
@import 'normalize.css';
@import './styles/variables';
@import './styles/mixins';
@import './styles/typography';
@import './styles/utilities';

// CSS Reset / Base styles
*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
}

body {
  margin: 0;
  font-family: $font-family-base;
  background-color: $bg-color;
  color: $text-color;
  line-height: 1.5;
}

// Typography
h1, h2, h3, h4, h5, h6 {
  margin-top: 0;
  font-weight: 600;
  line-height: 1.2;
}

a {
  color: $link-color;
  text-decoration: none;

  &:hover {
    text-decoration: underline;
  }
}

// Form elements
button {
  cursor: pointer;
  font-family: inherit;
}

input, textarea, select {
  font-family: inherit;
  font-size: inherit;
}

// Utility classes
.container {
  max-width: $container-max-width;
  margin: 0 auto;
  padding: 0 $spacing-md;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}

// Animation classes
.fade-in {
  animation: fadeIn 0.3s ease-in;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

```scss
// src/styles/_variables.scss
$font-family-base: 'Inter', -apple-system, sans-serif;
$bg-color: #ffffff;
$text-color: #333333;
$link-color: #0066cc;
$primary-color: #1976d2;
$container-max-width: 1200px;
$spacing-md: 1rem;
```

**Next.js Global Styles (after):**

```tsx
// app/layout.tsx
import '@/styles/globals.css'
import { Inter } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={inter.variable}>
      <body>{children}</body>
    </html>
  )
}
```

```css
/* styles/globals.css (or app/globals.css) */

/* CSS Custom Properties (Variables) */
:root {
  /* Colors */
  --color-bg: #ffffff;
  --color-text: #333333;
  --color-link: #0066cc;
  --color-primary: #1976d2;
  --color-primary-hover: #1565c0;

  /* Typography */
  --font-family-base: var(--font-inter), -apple-system, BlinkMacSystemFont,
    'Segoe UI', Roboto, sans-serif;
  --font-size-base: 16px;
  --line-height-base: 1.5;

  /* Spacing */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;

  /* Layout */
  --container-max-width: 1200px;

  /* Borders */
  --border-radius-sm: 4px;
  --border-radius-md: 8px;
  --border-radius-lg: 12px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
}

/* Dark mode variables */
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #1a1a1a;
    --color-text: #e0e0e0;
    --color-link: #64b5f6;
  }
}

/* CSS Reset */
*,
*::before,
*::after {
  box-sizing: border-box;
}

* {
  margin: 0;
}

html {
  font-size: var(--font-size-base);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  font-family: var(--font-family-base);
  background-color: var(--color-bg);
  color: var(--color-text);
  line-height: var(--line-height-base);
  min-height: 100vh;
}

/* Typography */
h1,
h2,
h3,
h4,
h5,
h6 {
  font-weight: 600;
  line-height: 1.2;
}

h1 {
  font-size: 2.5rem;
}

h2 {
  font-size: 2rem;
}

h3 {
  font-size: 1.5rem;
}

a {
  color: var(--color-link);
  text-decoration: none;
  transition: color var(--transition-fast);
}

a:hover {
  text-decoration: underline;
}

/* Form Elements */
button {
  cursor: pointer;
  font-family: inherit;
  font-size: inherit;
}

input,
textarea,
select {
  font-family: inherit;
  font-size: inherit;
}

/* Images */
img,
picture,
video,
canvas,
svg {
  display: block;
  max-width: 100%;
}

/* Utility Classes */
.container {
  max-width: var(--container-max-width);
  margin: 0 auto;
  padding: 0 var(--spacing-md);
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

/* Animations */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.fade-in {
  animation: fadeIn var(--transition-normal);
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.slide-up {
  animation: slideUp var(--transition-normal);
}
```

**Organizing Multiple Global Files:**

```tsx
// app/layout.tsx
// Import order matters for specificity
import '@/styles/reset.css'
import '@/styles/variables.css'
import '@/styles/typography.css'
import '@/styles/utilities.css'
import '@/styles/globals.css'
```

**Using SCSS Global Styles:**

```scss
// styles/globals.scss
@use 'variables' as *;
@use 'mixins' as *;

// Use SCSS features
body {
  font-family: $font-family-base;
  @include responsive-padding;
}
```

```tsx
// app/layout.tsx
import '@/styles/globals.scss'
```

**Third-party CSS:**

```tsx
// app/layout.tsx
// Import third-party CSS
import 'normalize.css'
import '@/styles/globals.css'

// Or in globals.css
// @import 'normalize.css';
```

**Mapping:**

| Angular Global Styles | Next.js Global Styles |
|----------------------|----------------------|
| `src/styles.scss` | `app/globals.css` or `styles/globals.css` |
| `angular.json` styles array | Import in `app/layout.tsx` |
| SCSS variables | CSS custom properties or SCSS |
| Multiple style files | Multiple imports in layout |
| `@import` in styles.scss | CSS `@import` or JS imports |
| Third-party CSS in angular.json | Import in layout or globals |
| Build-time inclusion | Import-time inclusion |
| `$variable` | `var(--variable)` |
| `@mixin` | CSS `@layer` or SCSS |
| Global class `.container` | Same - in globals.css |
