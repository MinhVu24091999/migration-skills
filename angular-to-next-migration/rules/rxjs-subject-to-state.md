---
title: Subject/BehaviorSubject to useState
impact: HIGH
impactDescription: Reactive state management
tags: rxjs, subject, behaviorsubject, usestate
---

## Subject/BehaviorSubject to useState

Angular uses RxJS Subjects for reactive state. React uses `useState` hook.

**Angular Subject (before):**

```typescript
// notification.service.ts
@Injectable({ providedIn: 'root' })
export class NotificationService {
  private notificationsSubject = new BehaviorSubject<Notification[]>([]);
  notifications$ = this.notificationsSubject.asObservable();

  private countSubject = new BehaviorSubject<number>(0);
  count$ = this.countSubject.asObservable();

  add(notification: Notification): void {
    const current = this.notificationsSubject.value;
    this.notificationsSubject.next([...current, notification]);
    this.countSubject.next(this.countSubject.value + 1);
  }

  remove(id: string): void {
    const current = this.notificationsSubject.value;
    this.notificationsSubject.next(current.filter(n => n.id !== id));
  }

  clear(): void {
    this.notificationsSubject.next([]);
    this.countSubject.next(0);
  }
}

// Component
@Component({ ... })
export class NotificationListComponent implements OnInit, OnDestroy {
  notifications: Notification[] = [];
  private subscription?: Subscription;

  constructor(private notificationService: NotificationService) {}

  ngOnInit(): void {
    this.subscription = this.notificationService.notifications$
      .subscribe(notifications => this.notifications = notifications);
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }
}
```

**Next.js useState (after):**

**Pattern 1: Local component state**

```tsx
// components/NotificationList.tsx
'use client'

import { useState } from 'react'

interface Notification {
  id: string
  message: string
  type: 'info' | 'error' | 'success'
}

export default function NotificationList() {
  const [notifications, setNotifications] = useState<Notification[]>([])

  const addNotification = (notification: Notification) => {
    setNotifications(prev => [...prev, notification])
  }

  const removeNotification = (id: string) => {
    setNotifications(prev => prev.filter(n => n.id !== id))
  }

  const clearNotifications = () => {
    setNotifications([])
  }

  return (
    <div>
      {notifications.map(notification => (
        <div key={notification.id}>
          {notification.message}
          <button onClick={() => removeNotification(notification.id)}>
            Dismiss
          </button>
        </div>
      ))}
    </div>
  )
}
```

**Pattern 2: Context for shared state**

```tsx
// contexts/NotificationContext.tsx
'use client'

import { createContext, useContext, useState, useCallback, ReactNode } from 'react'

interface Notification {
  id: string
  message: string
  type: 'info' | 'error' | 'success'
}

interface NotificationContextType {
  notifications: Notification[]
  count: number
  add: (notification: Omit<Notification, 'id'>) => void
  remove: (id: string) => void
  clear: () => void
}

const NotificationContext = createContext<NotificationContextType | null>(null)

export function NotificationProvider({ children }: { children: ReactNode }) {
  const [notifications, setNotifications] = useState<Notification[]>([])

  const add = useCallback((notification: Omit<Notification, 'id'>) => {
    const id = crypto.randomUUID()
    setNotifications(prev => [...prev, { ...notification, id }])
  }, [])

  const remove = useCallback((id: string) => {
    setNotifications(prev => prev.filter(n => n.id !== id))
  }, [])

  const clear = useCallback(() => {
    setNotifications([])
  }, [])

  return (
    <NotificationContext.Provider
      value={{
        notifications,
        count: notifications.length,
        add,
        remove,
        clear,
      }}
    >
      {children}
    </NotificationContext.Provider>
  )
}

export function useNotifications() {
  const context = useContext(NotificationContext)
  if (!context) {
    throw new Error('useNotifications must be used within NotificationProvider')
  }
  return context
}
```

**Usage:**

```tsx
// components/NotificationTrigger.tsx
'use client'

import { useNotifications } from '@/contexts/NotificationContext'

export default function NotificationTrigger() {
  const { add, count } = useNotifications()

  return (
    <div>
      <span>Notifications: {count}</span>
      <button onClick={() => add({ message: 'Hello!', type: 'info' })}>
        Add Notification
      </button>
    </div>
  )
}

// components/NotificationDisplay.tsx
'use client'

import { useNotifications } from '@/contexts/NotificationContext'

export default function NotificationDisplay() {
  const { notifications, remove, clear } = useNotifications()

  return (
    <div>
      {notifications.map(n => (
        <div key={n.id}>
          {n.message}
          <button onClick={() => remove(n.id)}>×</button>
        </div>
      ))}
      {notifications.length > 0 && (
        <button onClick={clear}>Clear All</button>
      )}
    </div>
  )
}
```

**Mapping:**

| RxJS | React |
|------|-------|
| `new BehaviorSubject(initial)` | `useState(initial)` |
| `subject.next(value)` | `setState(value)` |
| `subject.value` | Current state value |
| `subject.asObservable()` | State passed via props/context |
| `.subscribe()` | Component re-renders automatically |
| `.unsubscribe()` | Not needed with useState |
