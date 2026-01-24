---
title: Angular SCSS to Next.js SCSS
impact: LOW
impactDescription: SCSS configuration and usage patterns
tags: styling, scss, sass, configuration
---

## Angular SCSS to Next.js SCSS

Both Angular and Next.js support SCSS out of the box. The migration mainly involves configuration changes and path adjustments.

**Angular SCSS Setup (before):**

```json
// angular.json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": ["src/styles.scss"],
            "stylePreprocessorOptions": {
              "includePaths": ["src/styles", "node_modules"]
            }
          }
        }
      }
    }
  }
}
```

```scss
// src/styles/_variables.scss
$primary-color: #1976d2;
$secondary-color: #dc004e;
$spacing-unit: 8px;
$border-radius: 4px;

$breakpoints: (
  'sm': 576px,
  'md': 768px,
  'lg': 992px,
  'xl': 1200px,
);

// Typography
$font-family-base: 'Inter', sans-serif;
$font-size-base: 16px;
$font-weights: (
  'light': 300,
  'regular': 400,
  'medium': 500,
  'bold': 700,
);
```

```scss
// src/styles/_mixins.scss
@use 'variables' as *;

@mixin respond-to($breakpoint) {
  @if map-has-key($breakpoints, $breakpoint) {
    @media (min-width: map-get($breakpoints, $breakpoint)) {
      @content;
    }
  }
}

@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

@mixin button-base {
  padding: $spacing-unit * 1.5 $spacing-unit * 3;
  border-radius: $border-radius;
  border: none;
  cursor: pointer;
  font-family: $font-family-base;
  font-weight: map-get($font-weights, 'medium');
  transition: all 0.2s ease;
}

@mixin elevation($level: 1) {
  @if $level == 1 {
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.12);
  } @else if $level == 2 {
    box-shadow: 0 3px 6px rgba(0, 0, 0, 0.16);
  } @else if $level == 3 {
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.19);
  }
}
```

```scss
// src/app/components/button/button.component.scss
@use 'variables' as *;
@use 'mixins' as *;

.btn {
  @include button-base;

  &--primary {
    background-color: $primary-color;
    color: white;

    &:hover {
      background-color: darken($primary-color, 10%);
    }
  }

  &--secondary {
    background-color: $secondary-color;
    color: white;
  }

  &--large {
    padding: $spacing-unit * 2 $spacing-unit * 4;
    font-size: $font-size-base * 1.25;
  }

  @include respond-to('md') {
    min-width: 200px;
  }
}
```

**Next.js SCSS Setup (after):**

```bash
# Install sass (if not already installed)
npm install sass
```

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  sassOptions: {
    includePaths: ['./styles'],
    // Prepend imports to every SCSS file
    prependData: `@use "variables" as *; @use "mixins" as *;`,
  },
}

module.exports = nextConfig
```

```scss
// styles/_variables.scss
$primary-color: #1976d2;
$secondary-color: #dc004e;
$spacing-unit: 8px;
$border-radius: 4px;

$breakpoints: (
  'sm': 576px,
  'md': 768px,
  'lg': 992px,
  'xl': 1200px,
);

// Typography
$font-family-base: 'Inter', sans-serif;
$font-size-base: 16px;
$font-weights: (
  'light': 300,
  'regular': 400,
  'medium': 500,
  'bold': 700,
);

// Export as CSS custom properties for JS access
:root {
  --primary-color: #{$primary-color};
  --secondary-color: #{$secondary-color};
  --spacing-unit: #{$spacing-unit};
  --border-radius: #{$border-radius};
}
```

```scss
// styles/_mixins.scss
@use 'variables' as *;

@mixin respond-to($breakpoint) {
  @if map-has-key($breakpoints, $breakpoint) {
    @media (min-width: map-get($breakpoints, $breakpoint)) {
      @content;
    }
  }
}

@mixin flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

@mixin button-base {
  padding: $spacing-unit * 1.5 $spacing-unit * 3;
  border-radius: $border-radius;
  border: none;
  cursor: pointer;
  font-family: $font-family-base;
  font-weight: map-get($font-weights, 'medium');
  transition: all 0.2s ease;
}

@mixin elevation($level: 1) {
  @if $level == 1 {
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.12);
  } @else if $level == 2 {
    box-shadow: 0 3px 6px rgba(0, 0, 0, 0.16);
  } @else if $level == 3 {
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.19);
  }
}
```

```scss
// components/Button/Button.module.scss
// With prependData, variables and mixins are auto-imported
// Otherwise: @use '@/styles/variables' as *;

.btn {
  @include button-base;

  &.primary {
    background-color: $primary-color;
    color: white;

    &:hover {
      background-color: darken($primary-color, 10%);
    }
  }

  &.secondary {
    background-color: $secondary-color;
    color: white;
  }

  &.large {
    padding: $spacing-unit * 2 $spacing-unit * 4;
    font-size: $font-size-base * 1.25;
  }

  @include respond-to('md') {
    min-width: 200px;
  }
}
```

```tsx
// components/Button/Button.tsx
import styles from './Button.module.scss'
import clsx from 'clsx'

interface ButtonProps {
  variant?: 'primary' | 'secondary'
  size?: 'default' | 'large'
  children: React.ReactNode
  onClick?: () => void
}

export default function Button({
  variant = 'primary',
  size = 'default',
  children,
  onClick,
}: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.btn,
        styles[variant],
        size === 'large' && styles.large
      )}
      onClick={onClick}
    >
      {children}
    </button>
  )
}
```

**Path Aliases for SCSS:**

```json
// tsconfig.json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./*"],
      "@styles/*": ["./styles/*"]
    }
  }
}
```

```scss
// Without prependData, use path aliases
@use '@styles/variables' as *;
@use '@styles/mixins' as *;

.component {
  color: $primary-color;
}
```

**Global SCSS with Next.js:**

```scss
// styles/globals.scss
@use 'variables' as *;
@use 'mixins' as *;

// Reset
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  font-family: $font-family-base;
  font-size: $font-size-base;
  line-height: 1.5;
}

// Global utilities using SCSS
@each $name, $size in $breakpoints {
  .hide-#{$name} {
    @include respond-to($name) {
      display: none;
    }
  }
}

// Generate spacing utilities
@for $i from 1 through 5 {
  .mt-#{$i} {
    margin-top: $spacing-unit * $i;
  }
  .mb-#{$i} {
    margin-bottom: $spacing-unit * $i;
  }
  .p-#{$i} {
    padding: $spacing-unit * $i;
  }
}
```

```tsx
// app/layout.tsx
import '@/styles/globals.scss'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

**Mapping:**

| Angular SCSS | Next.js SCSS |
|--------------|--------------|
| `stylePreprocessorOptions.includePaths` | `sassOptions.includePaths` in next.config.js |
| `@import 'variables'` | `@use 'variables' as *` (modern SCSS) |
| Component `.scss` files | `.module.scss` files |
| Global `styles.scss` | `globals.scss` imported in layout |
| BEM class `.btn--primary` | Module class `styles.primary` |
| `angular.json` config | `next.config.js` sassOptions |
| Auto-import via includePaths | `prependData` option |
| `/deep/` or `::ng-deep` | `:global()` in CSS Modules |
| `@angular/material` theming | CSS variables or theme provider |
| `node_modules` in includePaths | Same - add to includePaths |
