---
title: ng-container to React Fragments
impact: MEDIUM
impactDescription: Grouping without DOM nodes
tags: template, ng-container, fragments, grouping
---

## ng-container to React Fragments

Angular uses `<ng-container>` as a grouping element that doesn't render a DOM node. React uses Fragments for the same purpose.

**Angular ng-container (before):**

```html
<!-- Grouping without adding DOM element -->
<ng-container *ngIf="isLoggedIn">
  <span>Welcome</span>
  <span>{{ user.name }}</span>
</ng-container>

<!-- Multiple structural directives -->
<ng-container *ngFor="let item of items">
  <ng-container *ngIf="item.visible">
    <span>{{ item.name }}</span>
  </ng-container>
</ng-container>

<!-- In tables (avoiding invalid DOM) -->
<table>
  <tr>
    <ng-container *ngFor="let cell of row.cells">
      <td>{{ cell.value }}</td>
    </ng-container>
  </tr>
</table>

<!-- With ngSwitch -->
<ng-container [ngSwitch]="status">
  <span *ngSwitchCase="'active'">Active</span>
  <span *ngSwitchCase="'inactive'">Inactive</span>
</ng-container>

<!-- Template outlet -->
<ng-container *ngTemplateOutlet="template; context: ctx"></ng-container>

<!-- In definition lists -->
<dl>
  <ng-container *ngFor="let item of items">
    <dt>{{ item.term }}</dt>
    <dd>{{ item.definition }}</dd>
  </ng-container>
</dl>
```

**Next.js React Fragments (after):**

```tsx
// Grouping without adding DOM element
{isLoggedIn && (
  <>
    <span>Welcome</span>
    <span>{user.name}</span>
  </>
)}

// Nested conditions
{items.map(item => (
  item.visible && (
    <React.Fragment key={item.id}>
      <span>{item.name}</span>
    </React.Fragment>
  )
))}

// In tables
<table>
  <tr>
    {row.cells.map(cell => (
      <td key={cell.id}>{cell.value}</td>
    ))}
  </tr>
</table>

// With conditionals
{status === 'active' ? (
  <span>Active</span>
) : status === 'inactive' ? (
  <span>Inactive</span>
) : null}

// Rendering multiple elements from map
{items.map(item => (
  <React.Fragment key={item.id}>
    <span>{item.name}</span>
    <span>{item.value}</span>
  </React.Fragment>
))}

// In definition lists
<dl>
  {items.map(item => (
    <React.Fragment key={item.id}>
      <dt>{item.term}</dt>
      <dd>{item.definition}</dd>
    </React.Fragment>
  ))}
</dl>
```

**Fragment syntax options:**

```tsx
import { Fragment } from 'react'

// Long syntax (required when using key)
<Fragment key={id}>
  <ChildA />
  <ChildB />
</Fragment>

// Or
<React.Fragment key={id}>
  <ChildA />
  <ChildB />
</React.Fragment>

// Short syntax (no key allowed)
<>
  <ChildA />
  <ChildB />
</>
```

**When to use each:**

```tsx
// Use <> for simple grouping
function Header() {
  return (
    <>
      <Logo />
      <Nav />
    </>
  )
}

// Use Fragment when you need a key
function List({ items }) {
  return (
    <dl>
      {items.map(item => (
        <Fragment key={item.id}>
          <dt>{item.term}</dt>
          <dd>{item.definition}</dd>
        </Fragment>
      ))}
    </dl>
  )
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `<ng-container>` | `<>...</>` or `<Fragment>` |
| `<ng-container *ngIf>` | `{condition && <>...</>}` |
| `<ng-container *ngFor>` | Map with `<Fragment key>` |
| `<ng-container [ngSwitch]>` | Ternary or switch function |
| No key needed | Use `<Fragment key>` in loops |
