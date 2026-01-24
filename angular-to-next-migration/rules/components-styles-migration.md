---
title: styleUrls to CSS Modules or Inline Styles
impact: HIGH
impactDescription: Component styling approach change
tags: components, styles, css-modules, styling
---

## styleUrls to CSS Modules or Inline Styles

Angular uses `styleUrls` to link component styles with automatic encapsulation. Next.js uses CSS Modules for scoped styles.

**Angular Styles (before):**

```typescript
// card.component.ts
@Component({
  selector: 'app-card',
  templateUrl: './card.component.html',
  styleUrls: ['./card.component.scss'],
  encapsulation: ViewEncapsulation.Emulated // Default
})
export class CardComponent {
  @Input() title!: string;
  @Input() elevated = false;
}
```

```scss
/* card.component.scss */
:host {
  display: block;
}

.card {
  padding: 1rem;
  border-radius: 8px;
  background: white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);

  &.elevated {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }
}

.card-title {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.card-content {
  color: #666;
}
```

**Next.js CSS Modules (after):**

```tsx
// components/Card.tsx
import styles from './Card.module.css'
import clsx from 'clsx'

interface CardProps {
  title: string
  elevated?: boolean
  children: React.ReactNode
}

export default function Card({ title, elevated = false, children }: CardProps) {
  return (
    <div className={clsx(styles.card, elevated && styles.elevated)}>
      <h3 className={styles.cardTitle}>{title}</h3>
      <div className={styles.cardContent}>{children}</div>
    </div>
  )
}
```

```css
/* components/Card.module.css */
.card {
  display: block;
  padding: 1rem;
  border-radius: 8px;
  background: white;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.elevated {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.cardTitle {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.cardContent {
  color: #666;
}
```

**SCSS to CSS Module:**

```css
/* Card.module.scss - SCSS also works */
.card {
  padding: 1rem;

  &.elevated {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  .cardTitle {
    font-size: 1.25rem;
  }
}
```

**Style patterns mapping:**

| Angular | Next.js CSS Modules |
|---------|-------------------|
| `:host` | Wrapper div or direct styles |
| `:host(.class)` | Parent passes className |
| `::ng-deep` | Global styles or CSS variables |
| `[class.name]="condition"` | `clsx(styles.class, condition && styles.name)` |
| ViewEncapsulation.Emulated | CSS Modules (automatic) |
| ViewEncapsulation.None | Regular `.css` import |
| ViewEncapsulation.ShadowDom | Not commonly used in React |

**Inline styles for dynamic values:**

```tsx
interface BoxProps {
  color: string
  size: number
}

export default function Box({ color, size }: BoxProps) {
  return (
    <div
      style={{
        backgroundColor: color,
        width: size,
        height: size,
      }}
    />
  )
}
```
