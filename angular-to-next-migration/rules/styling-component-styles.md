---
title: styleUrls to CSS Modules
impact: HIGH
impactDescription: Component styling approach transformation
tags: styling, css-modules, styleUrls, components
---

## styleUrls to CSS Modules

Angular uses `styleUrls` in component decorators for scoped styles. Next.js uses CSS Modules with `.module.css` files for component-scoped styling.

**Angular styleUrls (before):**

```typescript
// components/card/card.component.ts
@Component({
  selector: 'app-card',
  templateUrl: './card.component.html',
  styleUrls: ['./card.component.scss']
})
export class CardComponent {
  @Input() title!: string;
  @Input() variant: 'default' | 'outlined' | 'elevated' = 'default';
  @Input() disabled = false;
}
```

```html
<!-- card.component.html -->
<div class="card"
     [class.card--outlined]="variant === 'outlined'"
     [class.card--elevated]="variant === 'elevated'"
     [class.card--disabled]="disabled">
  <div class="card__header">
    <h3 class="card__title">{{ title }}</h3>
  </div>
  <div class="card__content">
    <ng-content></ng-content>
  </div>
  <div class="card__footer">
    <ng-content select="[card-footer]"></ng-content>
  </div>
</div>
```

```scss
// card.component.scss
.card {
  border-radius: 8px;
  background: white;
  padding: 1rem;
  transition: box-shadow 0.2s ease;

  &--outlined {
    border: 1px solid #e0e0e0;
  }

  &--elevated {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  }

  &--disabled {
    opacity: 0.5;
    pointer-events: none;
  }

  &__header {
    margin-bottom: 1rem;
    border-bottom: 1px solid #f0f0f0;
    padding-bottom: 0.5rem;
  }

  &__title {
    font-size: 1.25rem;
    font-weight: 600;
    margin: 0;
    color: #333;
  }

  &__content {
    color: #666;
    line-height: 1.6;
  }

  &__footer {
    margin-top: 1rem;
    padding-top: 0.5rem;
    border-top: 1px solid #f0f0f0;
    display: flex;
    gap: 0.5rem;
    justify-content: flex-end;
  }
}
```

**Next.js CSS Modules (after):**

```tsx
// components/Card/Card.tsx
import styles from './Card.module.css'
import clsx from 'clsx'

interface CardProps {
  title: string
  variant?: 'default' | 'outlined' | 'elevated'
  disabled?: boolean
  children: React.ReactNode
  footer?: React.ReactNode
}

export default function Card({
  title,
  variant = 'default',
  disabled = false,
  children,
  footer,
}: CardProps) {
  return (
    <div
      className={clsx(
        styles.card,
        variant === 'outlined' && styles.outlined,
        variant === 'elevated' && styles.elevated,
        disabled && styles.disabled
      )}
    >
      <div className={styles.header}>
        <h3 className={styles.title}>{title}</h3>
      </div>
      <div className={styles.content}>{children}</div>
      {footer && <div className={styles.footer}>{footer}</div>}
    </div>
  )
}
```

```css
/* components/Card/Card.module.css */
.card {
  border-radius: 8px;
  background: white;
  padding: 1rem;
  transition: box-shadow 0.2s ease;
}

.outlined {
  border: 1px solid #e0e0e0;
}

.elevated {
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.disabled {
  opacity: 0.5;
  pointer-events: none;
}

.header {
  margin-bottom: 1rem;
  border-bottom: 1px solid #f0f0f0;
  padding-bottom: 0.5rem;
}

.title {
  font-size: 1.25rem;
  font-weight: 600;
  margin: 0;
  color: #333;
}

.content {
  color: #666;
  line-height: 1.6;
}

.footer {
  margin-top: 1rem;
  padding-top: 0.5rem;
  border-top: 1px solid #f0f0f0;
  display: flex;
  gap: 0.5rem;
  justify-content: flex-end;
}
```

**Using SCSS Modules:**

```scss
// components/Card/Card.module.scss
// SCSS features still work with CSS Modules

$card-radius: 8px;
$card-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);

.card {
  border-radius: $card-radius;
  background: white;
  padding: 1rem;
  transition: box-shadow 0.2s ease;

  // Nesting works
  &:hover {
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }
}

.outlined {
  border: 1px solid #e0e0e0;
}

.elevated {
  box-shadow: $card-shadow;
}

// Can compose classes
.cardLarge {
  composes: card;
  padding: 2rem;
}
```

**Dynamic Styles Pattern:**

```tsx
// Angular - dynamic [ngStyle]
// <div [ngStyle]="{ 'background-color': bgColor, 'padding': padding + 'px' }">

// Next.js - inline styles for dynamic values
interface DynamicCardProps {
  backgroundColor?: string
  padding?: number
  children: React.ReactNode
}

export function DynamicCard({
  backgroundColor = 'white',
  padding = 16,
  children,
}: DynamicCardProps) {
  return (
    <div
      className={styles.card}
      style={{
        backgroundColor,
        padding: `${padding}px`,
      }}
    >
      {children}
    </div>
  )
}
```

**Multiple Style Files:**

```typescript
// Angular - multiple styleUrls
@Component({
  styleUrls: ['./card.component.scss', './card-theme.scss']
})
```

```tsx
// Next.js - import multiple modules
import baseStyles from './Card.module.css'
import themeStyles from './CardTheme.module.css'
import clsx from 'clsx'

export function Card({ children }) {
  return (
    <div className={clsx(baseStyles.card, themeStyles.themed)}>
      {children}
    </div>
  )
}
```

**CSS Module with TypeScript:**

```typescript
// Card.module.css.d.ts (auto-generated or manual)
declare const styles: {
  readonly card: string
  readonly outlined: string
  readonly elevated: string
  readonly disabled: string
  readonly header: string
  readonly title: string
  readonly content: string
  readonly footer: string
}
export default styles
```

```bash
# For auto-generation, install:
npm install -D typescript-plugin-css-modules

# tsconfig.json
{
  "compilerOptions": {
    "plugins": [
      { "name": "typescript-plugin-css-modules" }
    ]
  }
}
```

**Mapping:**

| Angular styleUrls | Next.js CSS Modules |
|-------------------|---------------------|
| `styleUrls: ['./x.scss']` | `import styles from './X.module.css'` |
| BEM `.card__header` | `styles.header` (flat names preferred) |
| `[class.active]="isActive"` | `clsx(styles.item, isActive && styles.active)` |
| `[ngClass]="{'a': x, 'b': y}"` | `clsx({ [styles.a]: x, [styles.b]: y })` |
| `:host` selector | Wrapper div styles or parent passes className |
| Multiple styleUrls | Multiple module imports + clsx |
| `::ng-deep` | Global styles or CSS variables |
| SCSS variables | SCSS variables or CSS custom properties |
| Component encapsulation | CSS Modules automatic scoping |
| `styles: []` inline | Template literals (not recommended) |
