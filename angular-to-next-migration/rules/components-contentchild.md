---
title: @ContentChild to Children Pattern
impact: MEDIUM
impactDescription: Content projection references
tags: components, contentchild, children, composition
---

## @ContentChild to Children Pattern

Angular uses `@ContentChild` to access projected content. React uses the `children` prop and named slots through props.

**Angular @ContentChild (before):**

```typescript
// card.component.ts
import { Component, ContentChild, TemplateRef, AfterContentInit } from '@angular/core';

@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <div class="card-header" *ngIf="headerTemplate">
        <ng-container *ngTemplateOutlet="headerTemplate"></ng-container>
      </div>
      <div class="card-body">
        <ng-content></ng-content>
      </div>
      <div class="card-footer" *ngIf="footerTemplate">
        <ng-container *ngTemplateOutlet="footerTemplate"></ng-container>
      </div>
    </div>
  `
})
export class CardComponent implements AfterContentInit {
  @ContentChild('header') headerTemplate?: TemplateRef<any>;
  @ContentChild('footer') footerTemplate?: TemplateRef<any>;
  @ContentChild('customContent') customContent?: ElementRef;

  ngAfterContentInit(): void {
    if (this.customContent) {
      console.log('Custom content found');
    }
  }
}

// Usage
// <app-card>
//   <ng-template #header>
//     <h2>Card Title</h2>
//   </ng-template>
//
//   <p>Card body content</p>
//
//   <ng-template #footer>
//     <button>Action</button>
//   </ng-template>
// </app-card>
```

**Next.js Children Pattern (after):**

```tsx
// components/Card.tsx
import { ReactNode } from 'react'
import styles from './Card.module.css'

interface CardProps {
  header?: ReactNode
  footer?: ReactNode
  children: ReactNode
}

export default function Card({ header, footer, children }: CardProps) {
  return (
    <div className={styles.card}>
      {header && (
        <div className={styles.cardHeader}>
          {header}
        </div>
      )}
      <div className={styles.cardBody}>
        {children}
      </div>
      {footer && (
        <div className={styles.cardFooter}>
          {footer}
        </div>
      )}
    </div>
  )
}

// Usage
import Card from '@/components/Card'

export default function Page() {
  return (
    <Card
      header={<h2>Card Title</h2>}
      footer={<button>Action</button>}
    >
      <p>Card body content</p>
    </Card>
  )
}
```

**Compound component pattern (alternative):**

```tsx
// components/Card/index.tsx
import { ReactNode, createContext, useContext } from 'react'
import styles from './Card.module.css'

const CardContext = createContext<boolean>(false)

interface CardProps {
  children: ReactNode
}

function Card({ children }: CardProps) {
  return (
    <CardContext.Provider value={true}>
      <div className={styles.card}>{children}</div>
    </CardContext.Provider>
  )
}

function Header({ children }: { children: ReactNode }) {
  const inCard = useContext(CardContext)
  if (!inCard) throw new Error('Card.Header must be inside Card')
  return <div className={styles.header}>{children}</div>
}

function Body({ children }: { children: ReactNode }) {
  return <div className={styles.body}>{children}</div>
}

function Footer({ children }: { children: ReactNode }) {
  return <div className={styles.footer}>{children}</div>
}

Card.Header = Header
Card.Body = Body
Card.Footer = Footer

export default Card

// Usage
<Card>
  <Card.Header>
    <h2>Title</h2>
  </Card.Header>
  <Card.Body>
    <p>Content</p>
  </Card.Body>
  <Card.Footer>
    <button>Action</button>
  </Card.Footer>
</Card>
```

**Mapping:**

| Angular | React |
|---------|-------|
| `@ContentChild('name')` | Named prop: `name?: ReactNode` |
| `<ng-content>` | `{children}` |
| `<ng-template #name>` | `name={<Element />}` |
| `ngAfterContentInit` | `useEffect` with children dependency |
