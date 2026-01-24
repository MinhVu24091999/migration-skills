---
title: Angular Signals to useState
impact: MEDIUM
impactDescription: Reactive primitive migration
tags: state, signals, useState, reactivity
---

## Angular Signals to useState

Angular Signals provide fine-grained reactivity similar to React's `useState`. The migration is relatively straightforward as both handle reactive state updates.

**Angular Signals (before):**

```typescript
// components/counter.component.ts
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-counter',
  template: `
    <div>
      <h2>Count: {{ count() }}</h2>
      <h3>Doubled: {{ doubled() }}</h3>
      <p>Status: {{ status() }}</p>

      <button (click)="increment()">+</button>
      <button (click)="decrement()">-</button>
      <button (click)="reset()">Reset</button>
    </div>
  `,
})
export class CounterComponent {
  // Signal (reactive state)
  count = signal(0);

  // Computed signal (derived state)
  doubled = computed(() => this.count() * 2);

  status = computed(() => {
    const c = this.count();
    if (c < 0) return 'Negative';
    if (c === 0) return 'Zero';
    if (c < 10) return 'Low';
    return 'High';
  });

  constructor() {
    // Effect (side effect on signal change)
    effect(() => {
      console.log('Count changed:', this.count());
      localStorage.setItem('count', this.count().toString());
    });
  }

  increment() {
    this.count.update((c) => c + 1);
  }

  decrement() {
    this.count.update((c) => c - 1);
  }

  reset() {
    this.count.set(0);
  }
}
```

```typescript
// components/user-profile.component.ts
import { Component, signal, computed, effect, input } from '@angular/core';

@Component({
  selector: 'app-user-profile',
  template: `
    <div>
      <h2>{{ fullName() }}</h2>
      <p>{{ user().email }}</p>

      <input [value]="user().name" (input)="updateName($event)" />

      <div *ngIf="isEditing()">
        <button (click)="save()">Save</button>
        <button (click)="cancel()">Cancel</button>
      </div>
    </div>
  `,
})
export class UserProfileComponent {
  // Input signal (from parent)
  userId = input.required<string>();

  // Local signals
  user = signal<User>({ id: '', name: '', email: '' });
  originalUser = signal<User | null>(null);
  isEditing = signal(false);

  // Computed
  fullName = computed(() => {
    const u = this.user();
    return `${u.firstName} ${u.lastName}`;
  });

  hasChanges = computed(() => {
    const original = this.originalUser();
    const current = this.user();
    return original && JSON.stringify(original) !== JSON.stringify(current);
  });

  constructor() {
    // Effect to load user when userId changes
    effect(() => {
      const id = this.userId();
      this.loadUser(id);
    });

    // Effect to warn about unsaved changes
    effect(() => {
      if (this.hasChanges()) {
        window.onbeforeunload = () => 'You have unsaved changes';
      } else {
        window.onbeforeunload = null;
      }
    });
  }

  async loadUser(id: string) {
    const response = await fetch(`/api/users/${id}`);
    const user = await response.json();
    this.user.set(user);
    this.originalUser.set(user);
  }

  updateName(event: Event) {
    const name = (event.target as HTMLInputElement).value;
    this.user.update((u) => ({ ...u, name }));
    this.isEditing.set(true);
  }

  save() {
    // Save logic
    this.originalUser.set(this.user());
    this.isEditing.set(false);
  }

  cancel() {
    if (this.originalUser()) {
      this.user.set(this.originalUser()!);
    }
    this.isEditing.set(false);
  }
}
```

**Next.js useState (after):**

```tsx
// components/Counter.tsx
'use client'

import { useState, useMemo, useEffect } from 'react'

export default function Counter() {
  // State (equivalent to signal)
  const [count, setCount] = useState(0)

  // Derived state (equivalent to computed)
  const doubled = useMemo(() => count * 2, [count])

  const status = useMemo(() => {
    if (count < 0) return 'Negative'
    if (count === 0) return 'Zero'
    if (count < 10) return 'Low'
    return 'High'
  }, [count])

  // Side effect (equivalent to effect)
  useEffect(() => {
    console.log('Count changed:', count)
    localStorage.setItem('count', count.toString())
  }, [count])

  const increment = () => setCount((c) => c + 1)
  const decrement = () => setCount((c) => c - 1)
  const reset = () => setCount(0)

  return (
    <div>
      <h2>Count: {count}</h2>
      <h3>Doubled: {doubled}</h3>
      <p>Status: {status}</p>

      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  )
}
```

```tsx
// components/UserProfile.tsx
'use client'

import { useState, useMemo, useEffect } from 'react'

interface User {
  id: string
  firstName: string
  lastName: string
  email: string
}

interface UserProfileProps {
  userId: string // equivalent to input signal
}

export default function UserProfile({ userId }: UserProfileProps) {
  // Local state (equivalent to signals)
  const [user, setUser] = useState<User | null>(null)
  const [originalUser, setOriginalUser] = useState<User | null>(null)
  const [isEditing, setIsEditing] = useState(false)

  // Computed values (equivalent to computed signals)
  const fullName = useMemo(() => {
    if (!user) return ''
    return `${user.firstName} ${user.lastName}`
  }, [user])

  const hasChanges = useMemo(() => {
    return (
      originalUser &&
      user &&
      JSON.stringify(originalUser) !== JSON.stringify(user)
    )
  }, [originalUser, user])

  // Effect to load user when userId changes
  useEffect(() => {
    async function loadUser() {
      const response = await fetch(`/api/users/${userId}`)
      const data = await response.json()
      setUser(data)
      setOriginalUser(data)
    }
    loadUser()
  }, [userId])

  // Effect for unsaved changes warning
  useEffect(() => {
    if (hasChanges) {
      const handler = (e: BeforeUnloadEvent) => {
        e.preventDefault()
        e.returnValue = 'You have unsaved changes'
      }
      window.addEventListener('beforeunload', handler)
      return () => window.removeEventListener('beforeunload', handler)
    }
  }, [hasChanges])

  const updateName = (e: React.ChangeEvent<HTMLInputElement>) => {
    setUser((prev) => (prev ? { ...prev, firstName: e.target.value } : null))
    setIsEditing(true)
  }

  const save = () => {
    setOriginalUser(user)
    setIsEditing(false)
  }

  const cancel = () => {
    if (originalUser) {
      setUser(originalUser)
    }
    setIsEditing(false)
  }

  if (!user) return <div>Loading...</div>

  return (
    <div>
      <h2>{fullName}</h2>
      <p>{user.email}</p>

      <input value={user.firstName} onChange={updateName} />

      {isEditing && (
        <div>
          <button onClick={save}>Save</button>
          <button onClick={cancel}>Cancel</button>
        </div>
      )}
    </div>
  )
}
```

**Object State with Signals vs useState:**

```typescript
// Angular - multiple signals for object
const firstName = signal('');
const lastName = signal('');
const email = signal('');

// Update one field
firstName.set('John');
```

```tsx
// React - object state with useState
const [user, setUser] = useState({ firstName: '', lastName: '', email: '' })

// Update one field (spread required)
setUser(prev => ({ ...prev, firstName: 'John' }))

// Or use multiple useState for independent updates
const [firstName, setFirstName] = useState('')
const [lastName, setLastName] = useState('')
const [email, setEmail] = useState('')
```

**Mapping:**

| Angular Signals | React useState/useMemo |
|-----------------|----------------------|
| `signal(initialValue)` | `useState(initialValue)` |
| `mySignal()` | `myState` (direct access) |
| `mySignal.set(value)` | `setMyState(value)` |
| `mySignal.update(fn)` | `setMyState(prev => fn(prev))` |
| `computed(() => ...)` | `useMemo(() => ..., [deps])` |
| `effect(() => ...)` | `useEffect(() => ..., [deps])` |
| `input()` / `input.required()` | Props |
| `model()` (two-way) | State + callback prop |
| `untracked()` | Access without dependency |
| Signal in service | Zustand store or Context |
