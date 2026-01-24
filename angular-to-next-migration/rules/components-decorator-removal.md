---
title: Remove @Component Decorator
impact: CRITICAL
impactDescription: Fundamental component structure change
tags: components, decorator, migration
---

## Remove @Component Decorator

Angular components use the `@Component` decorator with metadata. React components are plain functions that return JSX.

**Angular Component (before):**

```typescript
// user-profile.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { UserService } from '../services/user.service';
import { User } from '../models/user.model';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.component.html',
  styleUrls: ['./user-profile.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class UserProfileComponent implements OnInit, OnDestroy {
  user: User | null = null;
  loading = true;
  private subscription: Subscription | null = null;

  constructor(
    private route: ActivatedRoute,
    private userService: UserService
  ) {}

  ngOnInit(): void {
    const userId = this.route.snapshot.paramMap.get('id');
    if (userId) {
      this.subscription = this.userService.getUser(userId).subscribe({
        next: (user) => {
          this.user = user;
          this.loading = false;
        },
        error: () => this.loading = false
      });
    }
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }
}
```

**Next.js Server Component (after):**

```tsx
// app/users/[id]/page.tsx
import { getUser } from '@/lib/user-service'
import styles from './page.module.css'

interface Props {
  params: Promise<{ id: string }>
}

export default async function UserProfile({ params }: Props) {
  const { id } = await params
  const user = await getUser(id)

  if (!user) {
    return <div>User not found</div>
  }

  return (
    <div className={styles.profile}>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Next.js Client Component (when interactivity needed):**

```tsx
// components/UserProfile.tsx
'use client'

import { useState, useEffect } from 'react'
import { getUser } from '@/lib/user-service'
import styles from './UserProfile.module.css'

interface UserProfileProps {
  userId: string
}

export default function UserProfile({ userId }: UserProfileProps) {
  const [user, setUser] = useState<User | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    getUser(userId)
      .then(setUser)
      .finally(() => setLoading(false))
  }, [userId])

  if (loading) return <div>Loading...</div>
  if (!user) return <div>User not found</div>

  return (
    <div className={styles.profile}>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Decorator metadata mapping:**

| @Component property | React equivalent |
|--------------------|------------------|
| `selector` | Export name / filename |
| `templateUrl` | JSX return value |
| `styleUrls` | CSS Module import |
| `changeDetection` | React handles this automatically |
| `encapsulation` | CSS Modules for scoping |
| `providers` | Props or Context |
