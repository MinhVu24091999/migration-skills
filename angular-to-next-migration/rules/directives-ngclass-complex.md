---
title: Convert Complex ngClass to clsx/classnames
impact: MEDIUM
impactDescription: Dynamic class management
tags: directives, ngclass, clsx, classnames
---

## Convert Complex ngClass to clsx/classnames

Replace Angular's `[ngClass]` with clsx or classnames library for conditional CSS classes.

**Angular ngClass Patterns (before):**

```html
<!-- Various ngClass patterns -->

<!-- Object syntax -->
<div [ngClass]="{
  'active': isActive,
  'disabled': isDisabled,
  'highlight': isHighlighted && !isDisabled
}">Content</div>

<!-- Array syntax -->
<div [ngClass]="['base-class', dynamicClass, isSpecial ? 'special' : '']">
  Content
</div>

<!-- String expression -->
<div [ngClass]="currentTheme + '-theme'">Content</div>

<!-- Method returning classes -->
<div [ngClass]="getClasses()">Content</div>
```

```typescript
// component.ts
@Component({...})
export class MyComponent {
  isActive = true;
  isDisabled = false;
  isHighlighted = true;
  isSpecial = true;
  dynamicClass = 'custom';
  currentTheme = 'dark';

  getClasses(): string[] {
    return [
      'base',
      this.isActive ? 'active' : 'inactive',
      `size-${this.size}`
    ];
  }
}
```

**Next.js/React Pattern (after) - Using clsx:**

```tsx
// components/MyComponent.tsx
'use client'

import clsx from 'clsx'

interface MyComponentProps {
  isActive?: boolean
  isDisabled?: boolean
  isHighlighted?: boolean
  isSpecial?: boolean
  dynamicClass?: string
  currentTheme?: string
  size?: 'sm' | 'md' | 'lg'
}

export function MyComponent({
  isActive = false,
  isDisabled = false,
  isHighlighted = false,
  isSpecial = false,
  dynamicClass = '',
  currentTheme = 'light',
  size = 'md',
}: MyComponentProps) {
  // Object syntax equivalent
  const objectClasses = clsx({
    active: isActive,
    disabled: isDisabled,
    highlight: isHighlighted && !isDisabled,
  })

  // Array syntax equivalent
  const arrayClasses = clsx([
    'base-class',
    dynamicClass,
    isSpecial && 'special',
  ])

  // String template equivalent
  const themeClass = `${currentTheme}-theme`

  // Function equivalent
  const computedClasses = clsx(
    'base',
    isActive ? 'active' : 'inactive',
    `size-${size}`
  )

  return (
    <>
      <div className={objectClasses}>Object syntax</div>
      <div className={arrayClasses}>Array syntax</div>
      <div className={themeClass}>Theme class</div>
      <div className={computedClasses}>Computed classes</div>
    </>
  )
}
```

**Using classnames library (alternative):**

```tsx
// components/Button.tsx
import classNames from 'classnames'

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  loading?: boolean
  className?: string
  children: React.ReactNode
}

export function Button({
  variant = 'primary',
  size = 'md',
  disabled = false,
  loading = false,
  className,
  children,
}: ButtonProps) {
  return (
    <button
      className={classNames(
        'btn',
        `btn-${variant}`,
        `btn-${size}`,
        {
          'btn-disabled': disabled,
          'btn-loading': loading,
        },
        className // Allow additional classes from parent
      )}
      disabled={disabled || loading}
    >
      {children}
    </button>
  )
}
```

**Angular to clsx/classnames mapping:**

| Angular ngClass | clsx/classnames |
|-----------------|-----------------|
| `[ngClass]="{'active': isActive}"` | `clsx({ active: isActive })` |
| `[ngClass]="['a', 'b']"` | `clsx('a', 'b')` or `clsx(['a', 'b'])` |
| `[ngClass]="condition ? 'a' : 'b'"` | `clsx(condition ? 'a' : 'b')` |
| `[ngClass]="getClasses()"` | `clsx(getClasses())` |
| `class="static" [ngClass]="dynamic"` | `clsx('static', dynamic)` |

**With Tailwind CSS and tailwind-merge:**

```tsx
// lib/cn.ts - Common utility combining clsx and tailwind-merge
import { clsx, type ClassValue } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

```tsx
// components/Card.tsx
import { cn } from '@/lib/cn'

interface CardProps {
  variant?: 'default' | 'elevated'
  className?: string
}

export function Card({ variant = 'default', className }: CardProps) {
  return (
    <div
      className={cn(
        'rounded-lg border p-4',
        variant === 'elevated' && 'shadow-lg',
        className // Allows overriding classes
      )}
    >
      {/* content */}
    </div>
  )
}
```

**Installation:**

```bash
# clsx (recommended - smaller bundle)
npm install clsx

# classnames (alternative)
npm install classnames

# For Tailwind projects
npm install clsx tailwind-merge
```
