---
title: Style Encapsulation Differences
impact: MEDIUM
impactDescription: CSS scoping works differently
tags: gotchas, styles, encapsulation, css
---

## Style Encapsulation Differences

Angular provides ViewEncapsulation options (Emulated, None, ShadowDom). React/Next.js uses CSS Modules or CSS-in-JS for scoping.

**Angular ViewEncapsulation (before):**

```typescript
// Angular - Emulated encapsulation (default)
@Component({
  selector: 'app-card',
  template: `<div class="card"><ng-content></ng-content></div>`,
  styles: [`
    .card {
      border: 1px solid #ccc;
      padding: 16px;
    }
    /* Styles scoped to this component */
  `],
  encapsulation: ViewEncapsulation.Emulated // Default
})
export class CardComponent {}

// Angular adds attributes like _ngcontent-abc-123 for scoping
// Output: <div _ngcontent-abc-123 class="card">...</div>
// CSS: .card[_ngcontent-abc-123] { ... }

// Angular - No encapsulation (global styles)
@Component({
  selector: 'app-global',
  template: `<div class="global-card">...</div>`,
  styles: [`
    .global-card {
      /* These styles are GLOBAL */
      background: blue;
    }
  `],
  encapsulation: ViewEncapsulation.None
})
export class GlobalComponent {}

// Angular - Shadow DOM (true encapsulation)
@Component({
  selector: 'app-shadow',
  template: `<div class="shadow-card">...</div>`,
  styles: [`
    .shadow-card {
      /* Truly encapsulated in Shadow DOM */
      color: white;
    }
  `],
  encapsulation: ViewEncapsulation.ShadowDom
})
export class ShadowComponent {}

// Angular - ::ng-deep to pierce encapsulation
@Component({
  styles: [`
    :host ::ng-deep .child-class {
      /* Affects child components (deprecated but still used) */
      color: red;
    }
  `]
})
```

**React/Next.js Style Scoping (after):**

```tsx
// CSS Modules (recommended) - Scoped by default
// Card.module.css
/*
.card {
  border: 1px solid #ccc;
  padding: 16px;
}

.title {
  font-size: 18px;
}
*/

// Card.tsx
import styles from './Card.module.css';

export function Card({ children }: { children: React.ReactNode }) {
  return (
    <div className={styles.card}>
      <h2 className={styles.title}>Title</h2>
      {children}
    </div>
  );
}
// Output: <div class="Card_card__abc123">...

// Global styles - app/globals.css
/*
* {
  box-sizing: border-box;
}

body {
  font-family: system-ui;
}
*/

// app/layout.tsx
import './globals.css';

export default function RootLayout({ children }) {
  return <html><body>{children}</body></html>;
}
```

**CSS-in-JS alternatives:**

```tsx
// Tailwind CSS (utility classes)
export function Card({ children }: { children: React.ReactNode }) {
  return (
    <div className="border border-gray-300 p-4 rounded-lg">
      <h2 className="text-lg font-semibold">{children}</h2>
    </div>
  );
}

// Inline styles (limited, no pseudo-classes)
export function Card({ children }: { children: React.ReactNode }) {
  return (
    <div style={{ border: '1px solid #ccc', padding: 16 }}>
      {children}
    </div>
  );
}

// styled-components
import styled from 'styled-components';

const StyledCard = styled.div`
  border: 1px solid #ccc;
  padding: 16px;

  &:hover {
    border-color: blue;
  }

  .title {
    font-size: 18px;
  }
`;

export function Card({ children }) {
  return <StyledCard>{children}</StyledCard>;
}
```

**Conditional and dynamic styles:**

```tsx
// CSS Modules with conditional classes
import styles from './Button.module.css';
import clsx from 'clsx';

interface ButtonProps {
  variant: 'primary' | 'secondary';
  size: 'small' | 'large';
  disabled?: boolean;
}

export function Button({ variant, size, disabled, children }: ButtonProps) {
  return (
    <button
      className={clsx(
        styles.button,
        styles[variant],
        styles[size],
        disabled && styles.disabled
      )}
      disabled={disabled}
    >
      {children}
    </button>
  );
}

// With Tailwind
export function Button({ variant, size, disabled, children }: ButtonProps) {
  return (
    <button
      className={clsx(
        'px-4 py-2 rounded',
        variant === 'primary' && 'bg-blue-500 text-white',
        variant === 'secondary' && 'bg-gray-200 text-black',
        size === 'small' && 'text-sm',
        size === 'large' && 'text-lg',
        disabled && 'opacity-50 cursor-not-allowed'
      )}
      disabled={disabled}
    >
      {children}
    </button>
  );
}
```

**Styling child components:**

```tsx
// CSS Modules - Can't directly style child components
// Use props or CSS variables instead

// Parent.module.css
/*
.parent {
  --child-color: blue;
}
*/

// Child.module.css
/*
.child {
  color: var(--child-color, black);
}
*/

// Or pass className as prop
interface ChildProps {
  className?: string;
}

function Child({ className }: ChildProps) {
  return <div className={clsx(styles.child, className)}>Child</div>;
}

function Parent() {
  return (
    <div className={styles.parent}>
      <Child className={styles.customChild} />
    </div>
  );
}
```

**Comparison:**

| Angular | React/Next.js |
|---------|--------------|
| `ViewEncapsulation.Emulated` | CSS Modules |
| `ViewEncapsulation.None` | Global CSS file |
| `ViewEncapsulation.ShadowDom` | Web Components (rare) |
| `::ng-deep` | CSS variables or className props |
| `:host` | Parent element in JSX |
| `:host-context()` | Context + conditional classes |
| Component styles array | CSS Module import |
| styleUrls | Import in component file |
