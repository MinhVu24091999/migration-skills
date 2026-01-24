---
title: :host Selector to Wrapper Patterns
impact: MEDIUM
impactDescription: Host element styling approach change
tags: styling, host, wrapper, components
---

## :host Selector to Wrapper Patterns

Angular's `:host` selector styles the component's host element. React components don't have a host element concept, so use wrapper divs or accept className props.

**Angular :host Selector (before):**

```typescript
@Component({
  selector: 'app-card',
  template: `
    <div class="card-header">{{ title }}</div>
    <div class="card-content">
      <ng-content></ng-content>
    </div>
  `,
  styles: [`
    :host {
      display: block;
      background: white;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
      overflow: hidden;
    }

    :host(.elevated) {
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
    }

    :host(.compact) {
      padding: 0.5rem;
    }

    :host([hidden]) {
      display: none;
    }

    :host(:hover) {
      box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
    }

    :host-context(.dark-theme) {
      background: #333;
      color: white;
    }

    .card-header {
      padding: 1rem;
      border-bottom: 1px solid #eee;
      font-weight: 600;
    }

    .card-content {
      padding: 1rem;
    }
  `]
})
export class CardComponent {
  @Input() title!: string;
  @HostBinding('class.elevated') @Input() elevated = false;
  @HostBinding('class.compact') @Input() compact = false;
}
```

```html
<!-- Usage -->
<app-card title="My Card" elevated>
  Card content here
</app-card>

<app-card title="Compact Card" class="compact">
  Compact content
</app-card>
```

**Next.js Wrapper Pattern (after):**

```tsx
// components/Card/Card.tsx
import styles from './Card.module.css'
import clsx from 'clsx'

interface CardProps {
  title: string
  elevated?: boolean
  compact?: boolean
  hidden?: boolean
  className?: string
  children: React.ReactNode
}

export default function Card({
  title,
  elevated = false,
  compact = false,
  hidden = false,
  className,
  children,
}: CardProps) {
  if (hidden) return null

  return (
    // Wrapper div replaces :host
    <div
      className={clsx(
        styles.card,
        elevated && styles.elevated,
        compact && styles.compact,
        className
      )}
    >
      <div className={styles.header}>{title}</div>
      <div className={styles.content}>{children}</div>
    </div>
  )
}
```

```css
/* components/Card/Card.module.css */
/* :host styles go on the wrapper */
.card {
  display: block;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

/* :host(.elevated) */
.elevated {
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

/* :host(.compact) */
.compact {
  padding: 0.5rem;
}

/* :host(:hover) */
.card:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.15);
}

/* :host-context(.dark-theme) - use CSS variables instead */
:root[data-theme='dark'] .card,
.darkTheme .card {
  background: #333;
  color: white;
}

.header {
  padding: 1rem;
  border-bottom: 1px solid #eee;
  font-weight: 600;
}

.content {
  padding: 1rem;
}
```

**Alternative: Forward className to root element**

```tsx
// components/Button/Button.tsx
import styles from './Button.module.css'
import clsx from 'clsx'

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary'
}

export default function Button({
  variant = 'primary',
  className,
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.button,
        styles[variant],
        className // Allow parent to add classes
      )}
      {...props}
    >
      {children}
    </button>
  )
}
```

```tsx
// Usage - parent can style "host"
<Button className="my-custom-class">Click</Button>

// With CSS Modules, parent styles the button
<Button className={parentStyles.myButton}>Click</Button>
```

**:host-context Alternative - CSS Variables:**

```css
/* Instead of :host-context(.dark-theme) */

/* Define theme via CSS variables */
:root {
  --card-bg: white;
  --card-text: #333;
  --card-border: #eee;
}

[data-theme='dark'] {
  --card-bg: #333;
  --card-text: white;
  --card-border: #555;
}

/* Use variables in component */
.card {
  background: var(--card-bg);
  color: var(--card-text);
}

.header {
  border-bottom: 1px solid var(--card-border);
}
```

**:host-context Alternative - Context/Props:**

```tsx
// contexts/theme-context.tsx
'use client'

import { createContext, useContext } from 'react'

const ThemeContext = createContext<'light' | 'dark'>('light')

export function useThemeContext() {
  return useContext(ThemeContext)
}

// components/Card.tsx
import { useThemeContext } from '@/contexts/theme-context'

export default function Card({ children }) {
  const theme = useThemeContext()

  return (
    <div className={clsx(styles.card, theme === 'dark' && styles.dark)}>
      {children}
    </div>
  )
}
```

**Display Block Pattern:**

```tsx
// Angular :host { display: block } is common

// Pattern 1: Always block display
<div className="block"> {/* or styles.card with display: block */}
  <Card />
</div>

// Pattern 2: Component wrapper with display: block
export default function Card({ className, children }) {
  return (
    <div className={clsx('block', styles.card, className)}>
      {children}
    </div>
  )
}

// Pattern 3: Use 'contents' for transparent wrapper
export default function Card({ children }) {
  return (
    <div className="contents"> {/* Acts like no wrapper */}
      <div className={styles.card}>{children}</div>
    </div>
  )
}
```

**Attribute Selectors:**

```typescript
// Angular - :host([disabled])
@Component({
  styles: [`:host([disabled]) { opacity: 0.5; pointer-events: none; }`]
})
export class MyComponent {
  @HostBinding('attr.disabled') @Input() disabled = false;
}
```

```tsx
// React - prop-based classes
interface Props {
  disabled?: boolean
}

export default function MyComponent({ disabled }: Props) {
  return (
    <div
      className={clsx(styles.component, disabled && styles.disabled)}
      aria-disabled={disabled}
    >
      Content
    </div>
  )
}
```

```css
/* Card.module.css */
.component {
  /* base styles */
}

.disabled {
  opacity: 0.5;
  pointer-events: none;
}
```

**Mapping:**

| Angular :host Pattern | React/Next.js Equivalent |
|----------------------|--------------------------|
| `:host { ... }` | Wrapper div with styles |
| `:host(.class)` | `clsx(styles.base, prop && styles.class)` |
| `:host([attr])` | Prop-based conditional class |
| `:host(:hover)` | `.wrapper:hover` |
| `:host(:focus)` | `.wrapper:focus` or `:focus-within` |
| `:host-context(.parent)` | CSS variables or Context |
| `@HostBinding('class')` | `className` prop + clsx |
| `@HostBinding('style')` | `style` prop |
| `@HostBinding('attr.x')` | Direct attribute prop |
| `:host([hidden])` | Conditional render (`if (!hidden)`) |
