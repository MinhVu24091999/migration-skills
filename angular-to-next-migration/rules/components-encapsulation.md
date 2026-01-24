---
title: ViewEncapsulation to CSS Modules
impact: MEDIUM
impactDescription: Style scoping strategy
tags: components, encapsulation, css-modules, styles
---

## ViewEncapsulation to CSS Modules

Angular's ViewEncapsulation controls style scoping. CSS Modules provide similar scoping in Next.js.

**Angular ViewEncapsulation (before):**

```typescript
// Emulated (default) - adds attribute selectors
@Component({
  selector: 'app-button',
  template: `<button class="btn">{{ label }}</button>`,
  styles: [`
    .btn {
      padding: 0.5rem 1rem;
      border: none;
      background: blue;
      color: white;
    }
  `],
  encapsulation: ViewEncapsulation.Emulated
})
export class ButtonComponent {
  @Input() label = 'Click';
}
// Output: <button _ngcontent-abc class="btn">

// None - global styles
@Component({
  selector: 'app-global-styles',
  template: `<div class="global">Content</div>`,
  styles: [`.global { color: red; }`],
  encapsulation: ViewEncapsulation.None
})
export class GlobalStylesComponent {}
// Styles apply globally

// ShadowDom - true encapsulation
@Component({
  selector: 'app-shadow',
  template: `<div class="shadow">Content</div>`,
  styles: [`.shadow { color: blue; }`],
  encapsulation: ViewEncapsulation.ShadowDom
})
export class ShadowComponent {}
// Uses actual Shadow DOM
```

**Next.js CSS Modules (after):**

**Emulated equivalent - CSS Modules (default approach):**

```tsx
// components/Button.tsx
import styles from './Button.module.css'

interface ButtonProps {
  label?: string
}

export default function Button({ label = 'Click' }: ButtonProps) {
  return <button className={styles.btn}>{label}</button>
}
```

```css
/* components/Button.module.css */
.btn {
  padding: 0.5rem 1rem;
  border: none;
  background: blue;
  color: white;
}
/* Output: .Button_btn__a1b2c */
```

**None equivalent - Global CSS:**

```tsx
// app/layout.tsx
import './globals.css' // Global styles

export default function Layout({ children }) {
  return <html><body>{children}</body></html>
}
```

```css
/* app/globals.css */
.global {
  color: red;
}
/* Applies to entire app */
```

**Or inline global styles in CSS Module:**

```css
/* Component.module.css */
:global(.global-class) {
  color: red;
}

.localClass {
  composes: global-class from global;
}
```

**ShadowDom equivalent:**

True Shadow DOM is rarely needed in React. CSS Modules provide sufficient isolation. If needed:

```tsx
'use client'

import { useRef, useEffect } from 'react'

export default function ShadowComponent() {
  const hostRef = useRef<HTMLDivElement>(null)

  useEffect(() => {
    if (hostRef.current && !hostRef.current.shadowRoot) {
      const shadow = hostRef.current.attachShadow({ mode: 'open' })
      shadow.innerHTML = `
        <style>.shadow { color: blue; }</style>
        <div class="shadow">Content</div>
      `
    }
  }, [])

  return <div ref={hostRef} />
}
```

**Encapsulation mapping:**

| Angular | Next.js |
|---------|---------|
| `ViewEncapsulation.Emulated` | CSS Modules (`.module.css`) |
| `ViewEncapsulation.None` | Global CSS or `:global()` |
| `ViewEncapsulation.ShadowDom` | Rarely needed |
| `:host` selector | Wrapper element styles |
| `::ng-deep` | `:global()` in CSS Modules |

**Note:** CSS Modules are the recommended approach in Next.js. They provide automatic scoping similar to Angular's emulated encapsulation without runtime overhead.
