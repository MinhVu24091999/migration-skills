---
title: ng-content to children Prop
impact: HIGH
impactDescription: Content projection patterns
tags: template, ng-content, children, composition
---

## ng-content to children Prop

Angular uses `<ng-content>` for content projection (transclusion). React uses the `children` prop.

**Angular ng-content (before):**

```html
<!-- Basic content projection -->
<!-- card.component.html -->
<div class="card">
  <ng-content></ng-content>
</div>

<!-- Usage -->
<app-card>
  <p>This content is projected into the card</p>
</app-card>

<!-- Multiple slots with select -->
<!-- modal.component.html -->
<div class="modal">
  <header>
    <ng-content select="[modal-header]"></ng-content>
  </header>
  <main>
    <ng-content></ng-content>
  </main>
  <footer>
    <ng-content select="[modal-footer]"></ng-content>
  </footer>
</div>

<!-- Usage -->
<app-modal>
  <h2 modal-header>Modal Title</h2>
  <p>Modal body content</p>
  <button modal-footer>Close</button>
</app-modal>

<!-- Select by element -->
<ng-content select="header"></ng-content>
<ng-content select=".custom-class"></ng-content>
<ng-content select="app-custom"></ng-content>

<!-- Conditional projection -->
<div class="wrapper">
  <ng-content *ngIf="showContent"></ng-content>
</div>
```

**Next.js children Prop (after):**

**Basic content projection:**

```tsx
// components/Card.tsx
interface CardProps {
  children: React.ReactNode
}

export default function Card({ children }: CardProps) {
  return <div className="card">{children}</div>
}

// Usage
<Card>
  <p>This content is projected into the card</p>
</Card>
```

**Multiple slots with named props:**

```tsx
// components/Modal.tsx
interface ModalProps {
  header?: React.ReactNode
  footer?: React.ReactNode
  children: React.ReactNode
}

export default function Modal({ header, footer, children }: ModalProps) {
  return (
    <div className="modal">
      {header && <header>{header}</header>}
      <main>{children}</main>
      {footer && <footer>{footer}</footer>}
    </div>
  )
}

// Usage
<Modal
  header={<h2>Modal Title</h2>}
  footer={<button>Close</button>}
>
  <p>Modal body content</p>
</Modal>
```

**Compound components pattern:**

```tsx
// components/Modal/index.tsx
import { createContext, useContext, ReactNode } from 'react'

const ModalContext = createContext(false)

interface ModalProps {
  children: ReactNode
}

function Modal({ children }: ModalProps) {
  return (
    <ModalContext.Provider value={true}>
      <div className="modal">{children}</div>
    </ModalContext.Provider>
  )
}

function Header({ children }: { children: ReactNode }) {
  return <header className="modal-header">{children}</header>
}

function Body({ children }: { children: ReactNode }) {
  return <main className="modal-body">{children}</main>
}

function Footer({ children }: { children: ReactNode }) {
  return <footer className="modal-footer">{children}</footer>
}

Modal.Header = Header
Modal.Body = Body
Modal.Footer = Footer

export default Modal

// Usage
<Modal>
  <Modal.Header>
    <h2>Modal Title</h2>
  </Modal.Header>
  <Modal.Body>
    <p>Modal body content</p>
  </Modal.Body>
  <Modal.Footer>
    <button>Close</button>
  </Modal.Footer>
</Modal>
```

**Conditional children rendering:**

```tsx
interface WrapperProps {
  showContent: boolean
  children: React.ReactNode
}

function Wrapper({ showContent, children }: WrapperProps) {
  return (
    <div className="wrapper">
      {showContent && children}
    </div>
  )
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `<ng-content>` | `{children}` |
| `<ng-content select="[name]">` | Named prop: `header?: ReactNode` |
| Multiple `<ng-content select>` | Multiple named props |
| `@ContentChild` | Access via props or Context |
| `@ContentChildren` | Children manipulation via `React.Children` |
