---
title: CSS Variables Migration
impact: LOW
impactDescription: CSS custom properties work identically
tags: styling, css-variables, custom-properties, theming
---

## CSS Variables Migration

CSS custom properties (variables) work the same in Angular and Next.js. The migration involves reorganizing where they're defined and used.

**Angular CSS Variables (before):**

```scss
// src/styles/_variables.scss
:root {
  // Colors
  --color-primary: #1976d2;
  --color-primary-light: #42a5f5;
  --color-primary-dark: #1565c0;
  --color-secondary: #dc004e;
  --color-background: #ffffff;
  --color-surface: #f5f5f5;
  --color-text: #333333;
  --color-text-secondary: #666666;
  --color-border: #e0e0e0;

  // Spacing
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;

  // Typography
  --font-family: 'Inter', -apple-system, sans-serif;
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 1.5rem;

  // Borders
  --border-radius-sm: 4px;
  --border-radius-md: 8px;
  --border-radius-lg: 16px;

  // Shadows
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);

  // Transitions
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
}

// Dark theme
[data-theme='dark'] {
  --color-background: #121212;
  --color-surface: #1e1e1e;
  --color-text: #e0e0e0;
  --color-text-secondary: #a0a0a0;
  --color-border: #333333;
}
```

```scss
// component.scss
.card {
  background-color: var(--color-surface);
  border-radius: var(--border-radius-md);
  padding: var(--spacing-md);
  box-shadow: var(--shadow-md);
  transition: box-shadow var(--transition-normal);

  &:hover {
    box-shadow: var(--shadow-lg);
  }
}

.card-title {
  font-size: var(--font-size-lg);
  color: var(--color-text);
  margin-bottom: var(--spacing-sm);
}

.card-content {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
}
```

```typescript
// Theme service
@Injectable({ providedIn: 'root' })
export class ThemeService {
  setTheme(theme: 'light' | 'dark') {
    document.documentElement.setAttribute('data-theme', theme);
  }

  setColor(name: string, value: string) {
    document.documentElement.style.setProperty(`--color-${name}`, value);
  }
}
```

**Next.js CSS Variables (after):**

```css
/* styles/variables.css */
:root {
  /* Colors */
  --color-primary: #1976d2;
  --color-primary-light: #42a5f5;
  --color-primary-dark: #1565c0;
  --color-secondary: #dc004e;
  --color-background: #ffffff;
  --color-surface: #f5f5f5;
  --color-text: #333333;
  --color-text-secondary: #666666;
  --color-border: #e0e0e0;

  /* Spacing */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;

  /* Typography */
  --font-family: 'Inter', -apple-system, sans-serif;
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;
  --font-size-lg: 1.25rem;
  --font-size-xl: 1.5rem;

  /* Borders */
  --border-radius-sm: 4px;
  --border-radius-md: 8px;
  --border-radius-lg: 16px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 300ms ease;
}

/* Dark theme */
[data-theme='dark'] {
  --color-background: #121212;
  --color-surface: #1e1e1e;
  --color-text: #e0e0e0;
  --color-text-secondary: #a0a0a0;
  --color-border: #333333;
}

/* System preference dark mode */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme='light']) {
    --color-background: #121212;
    --color-surface: #1e1e1e;
    --color-text: #e0e0e0;
    --color-text-secondary: #a0a0a0;
    --color-border: #333333;
  }
}
```

```css
/* components/Card/Card.module.css */
.card {
  background-color: var(--color-surface);
  border-radius: var(--border-radius-md);
  padding: var(--spacing-md);
  box-shadow: var(--shadow-md);
  transition: box-shadow var(--transition-normal);
}

.card:hover {
  box-shadow: var(--shadow-lg);
}

.cardTitle {
  font-size: var(--font-size-lg);
  color: var(--color-text);
  margin-bottom: var(--spacing-sm);
}

.cardContent {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
}
```

```tsx
// contexts/theme-context.tsx
'use client'

import { createContext, useContext, useEffect, useState } from 'react'

type Theme = 'light' | 'dark' | 'system'

interface ThemeContextValue {
  theme: Theme
  setTheme: (theme: Theme) => void
  resolvedTheme: 'light' | 'dark'
}

const ThemeContext = createContext<ThemeContextValue | null>(null)

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setThemeState] = useState<Theme>('system')
  const [resolvedTheme, setResolvedTheme] = useState<'light' | 'dark'>('light')

  useEffect(() => {
    // Get saved theme
    const saved = localStorage.getItem('theme') as Theme
    if (saved) {
      setThemeState(saved)
    }
  }, [])

  useEffect(() => {
    const root = document.documentElement

    if (theme === 'system') {
      const systemDark = window.matchMedia('(prefers-color-scheme: dark)').matches
      root.removeAttribute('data-theme')
      setResolvedTheme(systemDark ? 'dark' : 'light')
    } else {
      root.setAttribute('data-theme', theme)
      setResolvedTheme(theme)
    }
  }, [theme])

  const setTheme = (newTheme: Theme) => {
    setThemeState(newTheme)
    localStorage.setItem('theme', newTheme)
  }

  return (
    <ThemeContext.Provider value={{ theme, setTheme, resolvedTheme }}>
      {children}
    </ThemeContext.Provider>
  )
}

export function useTheme() {
  const context = useContext(ThemeContext)
  if (!context) throw new Error('useTheme must be used within ThemeProvider')
  return context
}
```

```tsx
// hooks/use-css-variable.ts
'use client'

export function useCSSVariable() {
  const setVariable = (name: string, value: string) => {
    document.documentElement.style.setProperty(name, value)
  }

  const getVariable = (name: string): string => {
    return getComputedStyle(document.documentElement).getPropertyValue(name).trim()
  }

  const removeVariable = (name: string) => {
    document.documentElement.style.removeProperty(name)
  }

  return { setVariable, getVariable, removeVariable }
}

// Usage
function ThemeCustomizer() {
  const { setVariable } = useCSSVariable()

  const handleColorChange = (color: string) => {
    setVariable('--color-primary', color)
  }

  return (
    <input
      type="color"
      onChange={(e) => handleColorChange(e.target.value)}
    />
  )
}
```

**With Tailwind CSS:**

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: 'var(--color-primary)',
        'primary-light': 'var(--color-primary-light)',
        secondary: 'var(--color-secondary)',
        surface: 'var(--color-surface)',
      },
      spacing: {
        xs: 'var(--spacing-xs)',
        sm: 'var(--spacing-sm)',
        md: 'var(--spacing-md)',
        lg: 'var(--spacing-lg)',
        xl: 'var(--spacing-xl)',
      },
      borderRadius: {
        sm: 'var(--border-radius-sm)',
        md: 'var(--border-radius-md)',
        lg: 'var(--border-radius-lg)',
      },
      boxShadow: {
        sm: 'var(--shadow-sm)',
        md: 'var(--shadow-md)',
        lg: 'var(--shadow-lg)',
      },
    },
  },
}
```

```tsx
// Using Tailwind with CSS variables
<div className="bg-surface text-primary rounded-md p-md shadow-md">
  Styled with CSS variables via Tailwind
</div>
```

**Mapping:**

| Angular CSS Variables | Next.js CSS Variables |
|----------------------|----------------------|
| `src/styles/_variables.scss` | `styles/variables.css` |
| Import in `styles.scss` | Import in `globals.css` or layout |
| `var(--name)` | `var(--name)` (identical) |
| `[data-theme='dark']` | `[data-theme='dark']` (identical) |
| ThemeService | useTheme hook + context |
| `setProperty()` | `setProperty()` (identical) |
| SCSS variables + CSS vars | CSS vars or both |
| `@mixin` with CSS vars | CSS vars in utilities |
| `prefers-color-scheme` | `prefers-color-scheme` (identical) |
| Runtime theme switching | Same DOM manipulation |
