---
title: @Input() to Props
impact: CRITICAL
impactDescription: Component input data passing
tags: components, input, props, data-flow
---

## @Input() to Props

Angular uses `@Input()` decorator for parent-to-child data flow. React passes data through props.

**Angular @Input (before):**

```typescript
// user-card.component.ts
import { Component, Input } from '@angular/core';

interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
}

@Component({
  selector: 'app-user-card',
  template: `
    <div class="user-card" [class.highlighted]="highlighted">
      <h3>{{ user.name }}</h3>
      <p>{{ user.email }}</p>
      <span class="role">{{ user.role }}</span>
      <span *ngIf="showBadge" class="badge">{{ badgeText }}</span>
    </div>
  `
})
export class UserCardComponent {
  @Input() user!: User;                          // Required input
  @Input() highlighted = false;                  // Optional with default
  @Input() showBadge = true;                     // Optional with default
  @Input('badge') badgeText = 'Active';          // Aliased input
  @Input()
  set size(value: 'sm' | 'md' | 'lg') {          // Input with setter
    this._size = value;
    this.updateStyles();
  }
  private _size: 'sm' | 'md' | 'lg' = 'md';
}

// Usage in parent template
// <app-user-card
//   [user]="currentUser"
//   [highlighted]="isSelected"
//   badge="Premium">
// </app-user-card>
```

**Next.js Props (after):**

```tsx
// components/UserCard.tsx
import { useMemo } from 'react'
import styles from './UserCard.module.css'
import clsx from 'clsx'

interface User {
  id: string
  name: string
  email: string
  role: 'admin' | 'user'
}

interface UserCardProps {
  user: User                           // Required prop
  highlighted?: boolean                // Optional prop
  showBadge?: boolean                  // Optional prop
  badge?: string                       // Renamed from badgeText
  size?: 'sm' | 'md' | 'lg'           // Optional with type
}

export default function UserCard({
  user,
  highlighted = false,                 // Default value
  showBadge = true,
  badge = 'Active',
  size = 'md',
}: UserCardProps) {
  // Equivalent to setter logic
  const sizeStyles = useMemo(() => {
    return styles[`size-${size}`]
  }, [size])

  return (
    <div className={clsx(
      styles.userCard,
      highlighted && styles.highlighted,
      sizeStyles
    )}>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      <span className={styles.role}>{user.role}</span>
      {showBadge && <span className={styles.badge}>{badge}</span>}
    </div>
  )
}

// Usage in parent component
import UserCard from '@/components/UserCard'

export default function UserList() {
  return (
    <UserCard
      user={currentUser}
      highlighted={isSelected}
      badge="Premium"
    />
  )
}
```

**Input patterns mapping:**

| Angular @Input | React Props |
|---------------|-------------|
| `@Input() name: Type` | `name: Type` in interface |
| `@Input() name = default` | `name = default` in destructuring |
| `@Input('alias') name` | Just use the preferred name |
| `@Input() set name(v)` | `useMemo` or `useEffect` for derived state |
| Required input | Non-optional in interface |
| Optional input | `name?: Type` with default |

**TypeScript benefits:**

```tsx
// Props are fully typed
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'danger'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  onClick?: () => void
  children: React.ReactNode
}

// TypeScript catches errors at compile time
<Button variant="invalid" /> // Error!
```
