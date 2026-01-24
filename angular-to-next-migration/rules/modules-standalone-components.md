---
title: Standalone Components to React Components
impact: CRITICAL
impactDescription: Angular 14+ standalone pattern conversion
tags: modules, standalone, components, migration
---

## Standalone Components to React Components

Angular 14+ introduced standalone components that don't need NgModule. These convert more directly to React components.

**Angular Standalone Component (before):**

```typescript
// user-card.component.ts
import { Component, Input } from '@angular/core';
import { CommonModule } from '@angular/common';
import { RouterLink } from '@angular/router';

@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule, RouterLink],
  template: `
    <div class="user-card">
      <img [src]="user.avatar" [alt]="user.name">
      <h3>{{ user.name }}</h3>
      <p>{{ user.email }}</p>
      <a [routerLink]="['/users', user.id]">View Profile</a>
    </div>
  `,
  styles: [`
    .user-card {
      padding: 1rem;
      border: 1px solid #ccc;
    }
  `]
})
export class UserCardComponent {
  @Input() user!: {
    id: string;
    name: string;
    email: string;
    avatar: string;
  };
}
```

**Next.js React Component (after):**

```tsx
// components/UserCard.tsx
import Link from 'next/link'
import styles from './UserCard.module.css'

interface User {
  id: string
  name: string
  email: string
  avatar: string
}

interface UserCardProps {
  user: User
}

export default function UserCard({ user }: UserCardProps) {
  return (
    <div className={styles.userCard}>
      <img src={user.avatar} alt={user.name} />
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      <Link href={`/users/${user.id}`}>View Profile</Link>
    </div>
  )
}
```

```css
/* components/UserCard.module.css */
.userCard {
  padding: 1rem;
  border: 1px solid #ccc;
}
```

**Standalone component patterns:**

| Angular Standalone | React Equivalent |
|-------------------|------------------|
| `standalone: true` | Default (all components) |
| `imports: [CommonModule]` | Not needed |
| `imports: [RouterLink]` | `import Link from 'next/link'` |
| `imports: [OtherComponent]` | `import OtherComponent from './...'` |
| `@Input()` | Props interface |
| Inline `template` | JSX return |
| Inline `styles` | CSS Modules or inline |

**The migration is simpler because:**
- Standalone components already have explicit dependencies
- No NgModule registration to remove
- Import list maps to ES imports
