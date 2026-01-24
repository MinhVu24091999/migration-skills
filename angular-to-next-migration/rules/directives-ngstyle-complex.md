---
title: Convert Complex ngStyle to Style Objects
impact: LOW
impactDescription: Dynamic inline style management
tags: directives, ngstyle, styles, inline
---

## Convert Complex ngStyle to Style Objects

Replace Angular's `[ngStyle]` with React's style prop and CSS custom properties.

**Angular ngStyle Patterns (before):**

```html
<!-- Various ngStyle patterns -->

<!-- Object literal -->
<div [ngStyle]="{
  'background-color': bgColor,
  'font-size.px': fontSize,
  'width.%': widthPercent
}">Content</div>

<!-- Conditional styles -->
<div [ngStyle]="{
  'color': isError ? 'red' : 'green',
  'font-weight': isImportant ? 'bold' : 'normal'
}">Status</div>

<!-- Method returning styles -->
<div [ngStyle]="getStyles()">Dynamic</div>

<!-- Combined with ngClass -->
<div
  [ngClass]="{'active': isActive}"
  [ngStyle]="{'opacity': isActive ? 1 : 0.5}">
  Combined
</div>
```

```typescript
// component.ts
@Component({...})
export class MyComponent {
  bgColor = '#f0f0f0';
  fontSize = 16;
  widthPercent = 50;
  isError = false;
  isImportant = true;

  getStyles(): { [key: string]: string } {
    return {
      'transform': `translateX(${this.offset}px)`,
      'transition': 'transform 0.3s ease'
    };
  }
}
```

**Next.js/React Pattern (after):**

```tsx
// components/MyComponent.tsx
'use client'

import { CSSProperties, useMemo } from 'react'
import clsx from 'clsx'

interface MyComponentProps {
  bgColor?: string
  fontSize?: number
  widthPercent?: number
  isError?: boolean
  isImportant?: boolean
  isActive?: boolean
  offset?: number
}

export function MyComponent({
  bgColor = '#f0f0f0',
  fontSize = 16,
  widthPercent = 50,
  isError = false,
  isImportant = true,
  isActive = false,
  offset = 0,
}: MyComponentProps) {
  // Object literal equivalent
  const basicStyles: CSSProperties = {
    backgroundColor: bgColor,
    fontSize: `${fontSize}px`,
    width: `${widthPercent}%`,
  }

  // Conditional styles
  const statusStyles: CSSProperties = {
    color: isError ? 'red' : 'green',
    fontWeight: isImportant ? 'bold' : 'normal',
  }

  // Computed styles (memoized for performance)
  const dynamicStyles = useMemo<CSSProperties>(() => ({
    transform: `translateX(${offset}px)`,
    transition: 'transform 0.3s ease',
  }), [offset])

  // Combined class and style
  const combinedStyles: CSSProperties = {
    opacity: isActive ? 1 : 0.5,
  }

  return (
    <>
      <div style={basicStyles}>Content</div>
      <div style={statusStyles}>Status</div>
      <div style={dynamicStyles}>Dynamic</div>
      <div
        className={clsx({ active: isActive })}
        style={combinedStyles}
      >
        Combined
      </div>
    </>
  )
}
```

**Angular unit suffixes to React:**

| Angular ngStyle | React style |
|-----------------|-------------|
| `'font-size.px': 16` | `fontSize: '16px'` or `fontSize: 16` |
| `'width.%': 50` | `width: '50%'` |
| `'height.em': 2` | `height: '2em'` |
| `'margin.rem': 1` | `margin: '1rem'` |
| `'rotate.deg': 45` | `transform: 'rotate(45deg)'` |

**Using CSS Custom Properties:**

```tsx
// components/ThemedBox.tsx
interface ThemedBoxProps {
  primaryColor: string
  secondaryColor: string
  spacing: number
}

export function ThemedBox({
  primaryColor,
  secondaryColor,
  spacing
}: ThemedBoxProps) {
  const cssVariables = {
    '--primary-color': primaryColor,
    '--secondary-color': secondaryColor,
    '--spacing': `${spacing}px`,
  } as CSSProperties

  return (
    <div style={cssVariables} className="themed-box">
      {/* Children can use var(--primary-color) etc. */}
    </div>
  )
}
```

**Style object utility function:**

```tsx
// lib/styles.ts
import { CSSProperties } from 'react'

type StyleInput = CSSProperties | undefined | null | false

export function mergeStyles(...styles: StyleInput[]): CSSProperties {
  return styles.reduce<CSSProperties>((merged, style) => {
    if (!style) return merged
    return { ...merged, ...style }
  }, {})
}

// Usage
function Component({ isHighlighted, customStyle }) {
  return (
    <div
      style={mergeStyles(
        { padding: '1rem' },
        isHighlighted && { backgroundColor: 'yellow' },
        customStyle
      )}
    >
      Content
    </div>
  )
}
```

**Animation styles with CSS-in-JS alternative:**

```tsx
// For complex animations, consider CSS modules or styled-components
// components/AnimatedBox.module.css
/*
.box {
  transition: transform 0.3s ease;
}
.box[data-active="true"] {
  transform: scale(1.1);
}
*/

// components/AnimatedBox.tsx
import styles from './AnimatedBox.module.css'

export function AnimatedBox({ isActive }: { isActive: boolean }) {
  return (
    <div
      className={styles.box}
      data-active={isActive}
    >
      Content
    </div>
  )
}
```

**Best practices:**
- Use CSS classes for static styles
- Use inline styles for truly dynamic values
- Prefer CSS custom properties for theming
- Memoize computed style objects for performance
- Consider CSS modules for complex styling needs
