---
title: Structural Directives Overview
impact: HIGH
impactDescription: Core template transformation pattern
tags: directives, structural, ngif, ngfor, ngswitch
---

## Structural Directives Overview

Angular structural directives (`*ngIf`, `*ngFor`, `*ngSwitch`) transform into React's JSX conditional and iterative patterns.

**Angular Structural Directives (before):**

```html
<!-- app.component.html -->
<div *ngIf="isLoggedIn">
  <p>Welcome, {{ user.name }}</p>
</div>

<ul>
  <li *ngFor="let item of items">{{ item.name }}</li>
</ul>

<div [ngSwitch]="status">
  <p *ngSwitchCase="'active'">Active</p>
  <p *ngSwitchCase="'pending'">Pending</p>
  <p *ngSwitchDefault>Unknown</p>
</div>
```

**Next.js/React Pattern (after):**

```tsx
// components/App.tsx
export function App({ isLoggedIn, user, items, status }) {
  return (
    <>
      {isLoggedIn && (
        <div>
          <p>Welcome, {user.name}</p>
        </div>
      )}

      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>

      <div>
        {status === 'active' && <p>Active</p>}
        {status === 'pending' && <p>Pending</p>}
        {status !== 'active' && status !== 'pending' && <p>Unknown</p>}
      </div>
    </>
  )
}
```

**Key Transformation Patterns:**

| Angular Directive | React/JSX Equivalent |
|-------------------|---------------------|
| `*ngIf="condition"` | `{condition && <Component />}` |
| `*ngIf="condition; else other"` | `{condition ? <A /> : <B />}` |
| `*ngFor="let item of items"` | `{items.map(item => <Component key={id} />)}` |
| `[ngSwitch]` + `*ngSwitchCase` | Multiple `&&` conditions or ternary |
| `*ngSwitchDefault` | Final else condition |

**Alternative switch pattern with object mapping:**

```tsx
// components/StatusDisplay.tsx
const statusComponents = {
  active: <p>Active</p>,
  pending: <p>Pending</p>,
  default: <p>Unknown</p>,
}

export function StatusDisplay({ status }) {
  return (
    <div>
      {statusComponents[status] || statusComponents.default}
    </div>
  )
}
```

**Important differences:**
- React requires explicit keys for list items
- No template reference variables (`#ref`)
- JSX expressions must return single root or fragment
- Structural changes happen via re-render, not DOM manipulation
