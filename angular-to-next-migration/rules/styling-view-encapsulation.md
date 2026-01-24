---
title: ViewEncapsulation to CSS Modules
impact: MEDIUM
impactDescription: Style scoping strategy change
tags: styling, view-encapsulation, css-modules, scoping
---

## ViewEncapsulation to CSS Modules

Angular provides three ViewEncapsulation modes for style scoping. Next.js uses CSS Modules for scoping, with options for global styles.

**Angular ViewEncapsulation (before):**

```typescript
// Emulated (default) - Angular adds attributes for scoping
@Component({
  selector: 'app-button',
  template: `<button class="btn">{{ label }}</button>`,
  styles: [`
    .btn {
      padding: 8px 16px;
      border-radius: 4px;
    }
  `],
  encapsulation: ViewEncapsulation.Emulated
})
export class ButtonComponent {
  @Input() label = 'Click';
}
// Rendered: <button class="btn" _ngcontent-abc123>

// None - styles are global
@Component({
  selector: 'app-theme',
  template: `<div class="theme-wrapper"><ng-content></ng-content></div>`,
  styles: [`
    .theme-wrapper {
      --primary-color: blue;
    }
    /* These styles leak globally */
    body {
      font-family: 'Inter', sans-serif;
    }
  `],
  encapsulation: ViewEncapsulation.None
})
export class ThemeComponent {}

// ShadowDom - true shadow DOM encapsulation
@Component({
  selector: 'app-isolated',
  template: `<div class="isolated">Content</div>`,
  styles: [`
    .isolated {
      color: red;
    }
  `],
  encapsulation: ViewEncapsulation.ShadowDom
})
export class IsolatedComponent {}
```

```typescript
// Using ::ng-deep to pierce encapsulation
@Component({
  styles: [`
    :host {
      display: block;
    }
    ::ng-deep .child-component .internal-class {
      color: blue;
    }
  `],
  encapsulation: ViewEncapsulation.Emulated
})
export class ParentComponent {}
```

**Next.js CSS Modules and Global Styles (after):**

**Emulated (default) -> CSS Modules:**

```tsx
// components/Button/Button.tsx
import styles from './Button.module.css'

interface ButtonProps {
  label?: string
  onClick?: () => void
}

export default function Button({ label = 'Click', onClick }: ButtonProps) {
  return (
    <button className={styles.btn} onClick={onClick}>
      {label}
    </button>
  )
}
```

```css
/* components/Button/Button.module.css */
/* Automatically scoped - generates unique class names */
.btn {
  padding: 8px 16px;
  border-radius: 4px;
  border: none;
  cursor: pointer;
}

/* Rendered: <button class="Button_btn__x7d3k"> */
```

**None -> Global CSS:**

```tsx
// app/layout.tsx
import './globals.css'
import { ThemeProvider } from './ThemeProvider'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <ThemeProvider>{children}</ThemeProvider>
      </body>
    </html>
  )
}
```

```css
/* app/globals.css */
/* Global styles - no scoping */
:root {
  --primary-color: blue;
  --font-family: 'Inter', sans-serif;
}

body {
  font-family: var(--font-family);
  margin: 0;
  padding: 0;
}

/* Global utility classes */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}
```

```tsx
// Alternative: Global styles via :global in CSS Modules
// components/Theme/Theme.module.css
.themeWrapper {
  /* Scoped to this component */
  display: contents;
}

:global(body) {
  /* Global style from within a module */
  font-family: 'Inter', sans-serif;
}

:global(.some-global-class) {
  color: blue;
}
```

**ShadowDom -> CSS Modules (closest equivalent):**

```tsx
// CSS Modules provide similar isolation without actual Shadow DOM
// For true isolation, use iframe or Web Components

import styles from './Isolated.module.css'

export default function Isolated() {
  return (
    <div className={styles.isolated}>
      {/* Styles are scoped, won't leak out */}
      Content
    </div>
  )
}
```

**::ng-deep Alternative - CSS Variables:**

```css
/* Parent passes values via CSS variables */
/* components/Parent/Parent.module.css */
.parent {
  /* Define variables that children can use */
  --child-text-color: blue;
  --child-padding: 1rem;
}
```

```css
/* components/Child/Child.module.css */
.child {
  /* Use variables from parent */
  color: var(--child-text-color, black);
  padding: var(--child-padding, 0.5rem);
}
```

**::ng-deep Alternative - Passing className:**

```tsx
// components/Parent.tsx
import styles from './Parent.module.css'
import Child from './Child'

export default function Parent() {
  return (
    <div className={styles.parent}>
      {/* Pass className to child for styling */}
      <Child className={styles.customChild} />
    </div>
  )
}
```

```tsx
// components/Child.tsx
import styles from './Child.module.css'
import clsx from 'clsx'

interface ChildProps {
  className?: string
}

export default function Child({ className }: ChildProps) {
  return (
    <div className={clsx(styles.child, className)}>
      Child content
    </div>
  )
}
```

```css
/* components/Parent/Parent.module.css */
.parent {
  padding: 1rem;
}

/* Style child from parent */
.customChild {
  color: blue;
  font-weight: bold;
}
```

**Global Style Targeting Children:**

```css
/* app/globals.css */
/* When you need to style third-party components */
.my-page .third-party-component {
  /* Override third-party styles */
  background: white;
}

/* Or use :global in module */
/* Page.module.css */
.page :global(.third-party-component) {
  background: white;
}
```

**Conditional Global/Scoped:**

```css
/* components/Widget/Widget.module.css */

/* Scoped class */
.widget {
  padding: 1rem;
}

/* Global class accessible from this module's scope */
.widget :global(.external-class) {
  margin: 0;
}

/* Mix scoped and global */
.widget :global(.react-datepicker) {
  /* Style third-party component */
  border-color: var(--primary-color);
}
```

**Mapping:**

| ViewEncapsulation | Next.js Equivalent |
|-------------------|-------------------|
| `ViewEncapsulation.Emulated` | CSS Modules (default) |
| `ViewEncapsulation.None` | Global CSS imports |
| `ViewEncapsulation.ShadowDom` | CSS Modules (similar isolation) |
| `:host` | Wrapper element styles |
| `:host-context()` | CSS variables or parent className |
| `::ng-deep` | `:global()` or CSS variables |
| `_ngcontent-xxx` attributes | Hashed class names `_xxx123` |
| Component-scoped by default | Module-scoped by `.module.css` |
| `styles: []` inline | Not recommended in Next.js |
| Style priority/specificity | Same CSS specificity rules |
