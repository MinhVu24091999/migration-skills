---
title: Convert *ngIf else to Ternary/&&
impact: HIGH
impactDescription: Conditional rendering transformation
tags: directives, ngif, conditional, ternary
---

## Convert *ngIf else to Ternary/&&

Replace Angular's `*ngIf` with else templates to React's ternary operators or logical AND patterns.

**Angular *ngIf with else (before):**

```html
<!-- user-status.component.html -->
<div *ngIf="user; else loading">
  <h1>{{ user.name }}</h1>
  <p>{{ user.email }}</p>
</div>

<ng-template #loading>
  <div class="spinner">Loading...</div>
</ng-template>
```

```typescript
// user-status.component.ts
@Component({
  selector: 'app-user-status',
  templateUrl: './user-status.component.html'
})
export class UserStatusComponent {
  user: User | null = null;
}
```

**Next.js/React Pattern (after):**

```tsx
// components/UserStatus.tsx
interface User {
  name: string
  email: string
}

export function UserStatus({ user }: { user: User | null }) {
  return user ? (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  ) : (
    <div className="spinner">Loading...</div>
  )
}
```

**Multiple conditions with else-if:**

```html
<!-- Angular -->
<div *ngIf="status === 'success'; else checkError">
  <p>Success!</p>
</div>
<ng-template #checkError>
  <div *ngIf="status === 'error'; else pending">
    <p>Error occurred</p>
  </div>
</ng-template>
<ng-template #pending>
  <p>Pending...</p>
</ng-template>
```

```tsx
// React equivalent
export function StatusMessage({ status }) {
  if (status === 'success') {
    return <p>Success!</p>
  }

  if (status === 'error') {
    return <p>Error occurred</p>
  }

  return <p>Pending...</p>
}
```

**Conversion patterns:**

| Angular Pattern | React Pattern |
|-----------------|---------------|
| `*ngIf="x"` | `{x && <Component />}` |
| `*ngIf="x; else y"` | `{x ? <A /> : <B />}` |
| `*ngIf="x; then a; else b"` | `{x ? <A /> : <B />}` |
| `*ngIf="x as item"` | Destructure or use directly |
| Nested `*ngIf` | Nested ternaries or early returns |

**Using the "as" pattern:**

```html
<!-- Angular -->
<div *ngIf="user$ | async as user">
  {{ user.name }}
</div>
```

```tsx
// React - variable already available
export function UserDisplay({ user }) {
  return user && <div>{user.name}</div>
}

// Or with hook for async
export function UserDisplay() {
  const user = useUser() // custom hook

  return user && <div>{user.name}</div>
}
```

**Best practices:**
- Use ternary for if-else scenarios
- Use `&&` for simple conditional rendering
- Extract complex conditions to early returns
- Avoid deeply nested ternaries (use functions instead)
