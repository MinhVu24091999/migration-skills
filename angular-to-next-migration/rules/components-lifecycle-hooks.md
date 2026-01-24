---
title: ngOnInit/ngOnDestroy to useEffect
impact: CRITICAL
impactDescription: Component lifecycle management
tags: components, lifecycle, useeffect, hooks
---

## ngOnInit/ngOnDestroy to useEffect

Angular has multiple lifecycle hooks. React uses `useEffect` for side effects with cleanup functions.

**Angular Lifecycle Hooks (before):**

```typescript
// user-dashboard.component.ts
import {
  Component,
  OnInit,
  OnDestroy,
  OnChanges,
  AfterViewInit,
  Input,
  SimpleChanges
} from '@angular/core';
import { Subscription, interval } from 'rxjs';

@Component({
  selector: 'app-user-dashboard',
  template: `<div>{{ user?.name }}</div>`
})
export class UserDashboardComponent implements OnInit, OnDestroy, OnChanges, AfterViewInit {
  @Input() userId!: string;
  user: User | null = null;
  private subscription?: Subscription;
  private pollSubscription?: Subscription;

  constructor(private userService: UserService) {}

  ngOnChanges(changes: SimpleChanges): void {
    // Called when @Input() values change
    if (changes['userId'] && !changes['userId'].firstChange) {
      this.loadUser();
    }
  }

  ngOnInit(): void {
    // Called once after first ngOnChanges
    console.log('Component initialized');
    this.loadUser();

    // Start polling
    this.pollSubscription = interval(30000).subscribe(() => {
      this.loadUser();
    });
  }

  ngAfterViewInit(): void {
    // Called after view is initialized
    console.log('View initialized');
  }

  ngOnDestroy(): void {
    // Cleanup
    console.log('Component destroyed');
    this.subscription?.unsubscribe();
    this.pollSubscription?.unsubscribe();
  }

  private loadUser(): void {
    this.subscription?.unsubscribe();
    this.subscription = this.userService.getUser(this.userId).subscribe(
      user => this.user = user
    );
  }
}
```

**Next.js useEffect (after):**

```tsx
// components/UserDashboard.tsx
'use client'

import { useState, useEffect, useRef } from 'react'
import { getUser } from '@/lib/user-service'

interface UserDashboardProps {
  userId: string
}

export default function UserDashboard({ userId }: UserDashboardProps) {
  const [user, setUser] = useState<User | null>(null)
  const isFirstRender = useRef(true)

  // Replaces ngOnInit and ngOnChanges for userId
  useEffect(() => {
    console.log('Loading user (ngOnInit / ngOnChanges equivalent)')

    let cancelled = false

    async function loadUser() {
      const userData = await getUser(userId)
      if (!cancelled) {
        setUser(userData)
      }
    }

    loadUser()

    // Replaces ngOnDestroy for this effect
    return () => {
      cancelled = true
      console.log('Cleanup for userId change')
    }
  }, [userId]) // Re-runs when userId changes

  // Replaces ngOnInit for one-time setup
  useEffect(() => {
    console.log('Component mounted (ngOnInit equivalent)')

    return () => {
      console.log('Component unmounted (ngOnDestroy equivalent)')
    }
  }, []) // Empty deps = run once

  // Replaces interval subscription
  useEffect(() => {
    const intervalId = setInterval(() => {
      getUser(userId).then(setUser)
    }, 30000)

    return () => {
      clearInterval(intervalId) // Cleanup on unmount
    }
  }, [userId])

  // Replaces ngAfterViewInit
  useEffect(() => {
    console.log('View initialized (ngAfterViewInit equivalent)')
    // DOM is now available
  }, [])

  return <div>{user?.name}</div>
}
```

**Lifecycle mapping:**

| Angular Lifecycle | React Equivalent |
|------------------|------------------|
| `ngOnInit` | `useEffect(() => {}, [])` |
| `ngOnDestroy` | `useEffect` return function |
| `ngOnChanges` | `useEffect(() => {}, [deps])` |
| `ngAfterViewInit` | `useEffect(() => {}, [])` (DOM ready) |
| `ngAfterContentInit` | `useEffect` with children deps |
| `ngDoCheck` | Not needed (React handles) |

**Key differences:**

1. **Multiple effects**: React encourages splitting into multiple `useEffect` calls by concern
2. **Cleanup**: Return a function from `useEffect` instead of separate `ngOnDestroy`
3. **Dependencies**: Explicitly declare what triggers re-runs
4. **Timing**: `useEffect` runs after render, not before like some Angular hooks
