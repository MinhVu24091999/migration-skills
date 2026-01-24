---
title: templateUrl to Inline JSX
impact: CRITICAL
impactDescription: Core template migration
tags: components, template, jsx, migration
---

## templateUrl to Inline JSX

Angular separates templates into `.html` files referenced by `templateUrl`. React components return JSX directly.

**Angular Template (before):**

```typescript
// user-list.component.ts
@Component({
  selector: 'app-user-list',
  templateUrl: './user-list.component.html',
  styleUrls: ['./user-list.component.scss']
})
export class UserListComponent {
  users: User[] = [];
  selectedUser: User | null = null;

  selectUser(user: User): void {
    this.selectedUser = user;
  }
}
```

```html
<!-- user-list.component.html -->
<div class="user-list">
  <h1>Users</h1>

  <div *ngIf="users.length === 0" class="empty-state">
    No users found
  </div>

  <ul *ngIf="users.length > 0">
    <li *ngFor="let user of users; trackBy: trackByUserId"
        [class.selected]="user === selectedUser"
        (click)="selectUser(user)">
      <img [src]="user.avatar" [alt]="user.name">
      <span>{{ user.name }}</span>
      <span class="email">{{ user.email }}</span>
    </li>
  </ul>

  <div *ngIf="selectedUser" class="user-details">
    <h2>{{ selectedUser.name }}</h2>
    <p>{{ selectedUser.bio }}</p>
  </div>
</div>
```

**Next.js JSX (after):**

```tsx
// components/UserList.tsx
'use client'

import { useState } from 'react'
import Image from 'next/image'
import styles from './UserList.module.css'

interface User {
  id: string
  name: string
  email: string
  avatar: string
  bio: string
}

interface UserListProps {
  users: User[]
}

export default function UserList({ users }: UserListProps) {
  const [selectedUser, setSelectedUser] = useState<User | null>(null)

  return (
    <div className={styles.userList}>
      <h1>Users</h1>

      {users.length === 0 && (
        <div className={styles.emptyState}>
          No users found
        </div>
      )}

      {users.length > 0 && (
        <ul>
          {users.map((user) => (
            <li
              key={user.id}
              className={user === selectedUser ? styles.selected : ''}
              onClick={() => setSelectedUser(user)}
            >
              <Image
                src={user.avatar}
                alt={user.name}
                width={40}
                height={40}
              />
              <span>{user.name}</span>
              <span className={styles.email}>{user.email}</span>
            </li>
          ))}
        </ul>
      )}

      {selectedUser && (
        <div className={styles.userDetails}>
          <h2>{selectedUser.name}</h2>
          <p>{selectedUser.bio}</p>
        </div>
      )}
    </div>
  )
}
```

**Template syntax conversion:**

| Angular Template | JSX |
|-----------------|-----|
| `{{ expression }}` | `{expression}` |
| `*ngIf="condition"` | `{condition && <Element />}` |
| `*ngFor="let item of items"` | `{items.map(item => <Element key={...} />)}` |
| `[property]="value"` | `property={value}` |
| `(event)="handler()"` | `onEvent={() => handler()}` |
| `[class.name]="condition"` | `className={condition ? 'name' : ''}` |
| `trackBy: fn` | `key={uniqueId}` |
