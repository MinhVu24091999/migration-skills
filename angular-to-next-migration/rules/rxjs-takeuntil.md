---
title: takeUntil to useEffect Cleanup
impact: HIGH
impactDescription: Subscription lifecycle management
tags: rxjs, takeuntil, useeffect, cleanup
---

## takeUntil to useEffect Cleanup

Angular uses `takeUntil` pattern for unsubscribing. React's `useEffect` return function handles cleanup.

**Angular takeUntil (before):**

```typescript
// Common takeUntil pattern
@Component({ ... })
export class DataComponent implements OnInit, OnDestroy {
  private destroy$ = new Subject<void>();
  data: Data[] = [];
  polling: boolean = false;

  constructor(private dataService: DataService) {}

  ngOnInit(): void {
    // Auto-unsubscribe when component destroys
    this.dataService.getData().pipe(
      takeUntil(this.destroy$)
    ).subscribe(data => this.data = data);

    // Multiple subscriptions with same destroy$
    this.dataService.getUpdates().pipe(
      takeUntil(this.destroy$)
    ).subscribe(update => this.handleUpdate(update));

    // Polling with takeUntil
    interval(5000).pipe(
      takeUntil(this.destroy$),
      switchMap(() => this.dataService.pollData())
    ).subscribe(data => this.data = data);
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}

// With takeWhile
@Component({ ... })
export class ConditionalComponent implements OnInit {
  private isActive = true;

  ngOnInit(): void {
    this.service.getData().pipe(
      takeWhile(() => this.isActive)
    ).subscribe(data => this.process(data));
  }

  stop(): void {
    this.isActive = false;
  }
}
```

**Next.js useEffect Cleanup (after):**

**Basic cleanup pattern:**

```tsx
'use client'

import { useState, useEffect } from 'react'
import { getData, subscribeToUpdates } from '@/lib/data-service'

export default function DataComponent() {
  const [data, setData] = useState<Data[]>([])

  useEffect(() => {
    let cancelled = false

    // Fetch data
    getData().then(result => {
      if (!cancelled) {
        setData(result)
      }
    })

    // Cleanup function (like takeUntil + ngOnDestroy)
    return () => {
      cancelled = true
    }
  }, [])

  return <DataDisplay data={data} />
}
```

**Multiple subscriptions:**

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function MultiSubscriptionComponent() {
  const [data, setData] = useState<Data[]>([])
  const [notifications, setNotifications] = useState<Notification[]>([])

  // Separate effects for different subscriptions
  useEffect(() => {
    let cancelled = false

    getData().then(result => {
      if (!cancelled) setData(result)
    })

    return () => { cancelled = true }
  }, [])

  useEffect(() => {
    let cancelled = false

    const unsubscribe = subscribeToNotifications(notification => {
      if (!cancelled) {
        setNotifications(prev => [...prev, notification])
      }
    })

    return () => {
      cancelled = true
      unsubscribe()
    }
  }, [])

  return <div>...</div>
}
```

**Polling with cleanup:**

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function PollingComponent() {
  const [data, setData] = useState<Data | null>(null)

  useEffect(() => {
    let cancelled = false

    // Initial fetch
    fetchData().then(result => {
      if (!cancelled) setData(result)
    })

    // Polling interval
    const intervalId = setInterval(() => {
      fetchData().then(result => {
        if (!cancelled) setData(result)
      })
    }, 5000)

    // Cleanup - stops polling on unmount
    return () => {
      cancelled = true
      clearInterval(intervalId)
    }
  }, [])

  return <DataDisplay data={data} />
}
```

**AbortController for fetch:**

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function AbortableComponent({ url }: { url: string }) {
  const [data, setData] = useState<Data | null>(null)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    const abortController = new AbortController()

    fetch(url, { signal: abortController.signal })
      .then(res => res.json())
      .then(setData)
      .catch(err => {
        // Don't set error if it was an abort
        if (err.name !== 'AbortError') {
          setError(err)
        }
      })

    // Abort fetch on cleanup
    return () => {
      abortController.abort()
    }
  }, [url])

  return <div>...</div>
}
```

**Custom hook for subscriptions:**

```tsx
// hooks/useSubscription.ts
import { useEffect, useRef } from 'react'

export function useSubscription<T>(
  subscribe: (callback: (value: T) => void) => () => void,
  callback: (value: T) => void,
  deps: any[] = []
) {
  const callbackRef = useRef(callback)
  callbackRef.current = callback

  useEffect(() => {
    const unsubscribe = subscribe(value => {
      callbackRef.current(value)
    })

    return unsubscribe
  }, deps)
}

// Usage
useSubscription(
  (cb) => websocket.onMessage(cb),
  (message) => setMessages(prev => [...prev, message]),
  [websocket]
)
```

**Mapping:**

| RxJS | React |
|------|-------|
| `takeUntil(destroy$)` | `return () => { cancelled = true }` |
| `destroy$.next()` | Effect cleanup runs |
| `ngOnDestroy` | Effect cleanup function |
| `takeWhile(() => active)` | Check flag in callback |
| Multiple `takeUntil(destroy$)` | Multiple effects or refs |
| `subscription.unsubscribe()` | Cleanup function |
