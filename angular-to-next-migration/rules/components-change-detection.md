---
title: ChangeDetection Strategy to React Patterns
impact: MEDIUM
impactDescription: Performance optimization approach
tags: components, change-detection, performance, optimization
---

## ChangeDetection Strategy to React Patterns

Angular has explicit change detection strategies (Default, OnPush). React handles re-renders automatically with options for optimization.

**Angular Change Detection (before):**

```typescript
// Default change detection - checks everything
@Component({
  selector: 'app-user-list',
  template: `
    <div *ngFor="let user of users">
      <app-user-card [user]="user"></app-user-card>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.Default
})
export class UserListComponent {
  users: User[] = [];
}

// OnPush - only checks on input changes or events
@Component({
  selector: 'app-user-card',
  template: `
    <div class="card">
      <h3>{{ user.name }}</h3>
      <p>{{ computeExpensiveValue() }}</p>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserCardComponent {
  @Input() user!: User;

  constructor(private cdr: ChangeDetectorRef) {}

  computeExpensiveValue(): string {
    // Expensive computation
    return this.user.name.toUpperCase();
  }

  // Manually trigger change detection
  forceUpdate(): void {
    this.cdr.markForCheck();
  }
}
```

**Next.js React Patterns (after):**

```tsx
// components/UserList.tsx
import UserCard from './UserCard'

interface UserListProps {
  users: User[]
}

export default function UserList({ users }: UserListProps) {
  return (
    <div>
      {users.map(user => (
        <UserCard key={user.id} user={user} />
      ))}
    </div>
  )
}
```

```tsx
// components/UserCard.tsx
import { memo, useMemo } from 'react'

interface UserCardProps {
  user: User
}

// memo() is similar to OnPush - only re-renders if props change
const UserCard = memo(function UserCard({ user }: UserCardProps) {
  // useMemo for expensive computations
  const expensiveValue = useMemo(() => {
    return user.name.toUpperCase()
  }, [user.name])

  return (
    <div className="card">
      <h3>{user.name}</h3>
      <p>{expensiveValue}</p>
    </div>
  )
})

export default UserCard
```

**Custom comparison for memo:**

```tsx
// More control over when to re-render
const UserCard = memo(
  function UserCard({ user }: UserCardProps) {
    return <div>{user.name}</div>
  },
  // Custom comparison (like ngDoCheck)
  (prevProps, nextProps) => {
    return prevProps.user.id === nextProps.user.id &&
           prevProps.user.name === nextProps.user.name
  }
)
```

**useCallback for stable function references:**

```tsx
'use client'

import { useCallback, memo } from 'react'

function ParentComponent() {
  // Without useCallback, new function on every render
  // With useCallback, stable reference
  const handleClick = useCallback((id: string) => {
    console.log('Clicked:', id)
  }, [])

  return <UserCard onClick={handleClick} />
}

// Child won't re-render if onClick reference is stable
const UserCard = memo(function UserCard({ onClick }) {
  return <button onClick={() => onClick('123')}>Click</button>
})
```

**Change detection mapping:**

| Angular | React |
|---------|-------|
| `ChangeDetectionStrategy.Default` | Default React behavior |
| `ChangeDetectionStrategy.OnPush` | `memo()` wrapper |
| `ChangeDetectorRef.markForCheck()` | State update triggers re-render |
| `ChangeDetectorRef.detectChanges()` | Not needed |
| Expensive computation in template | `useMemo()` |
| Stable callback reference | `useCallback()` |

**Note:** Don't over-optimize. Use `memo`, `useMemo`, and `useCallback` only when you've identified performance issues. React is already very efficient.
