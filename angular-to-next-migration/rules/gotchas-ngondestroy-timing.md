---
title: Cleanup Timing Differences
impact: MEDIUM
impactDescription: Component cleanup works differently between frameworks
tags: gotchas, lifecycle, cleanup, ngOnDestroy
---

## Cleanup Timing Differences

Angular's ngOnDestroy runs synchronously before component removal. React's useEffect cleanup runs asynchronously and has different timing guarantees.

**Angular ngOnDestroy (before):**

```typescript
// Angular - ngOnDestroy timing
@Component({
  selector: 'app-data-fetcher',
  template: `<div>{{ data }}</div>`
})
export class DataFetcherComponent implements OnInit, OnDestroy {
  private subscription: Subscription | null = null;
  private intervalId: number | null = null;
  private websocket: WebSocket | null = null;
  data: string = '';

  constructor(private dataService: DataService) {}

  ngOnInit() {
    // Subscribe to data stream
    this.subscription = this.dataService.data$.subscribe(data => {
      this.data = data;
    });

    // Start interval
    this.intervalId = window.setInterval(() => {
      this.poll();
    }, 5000);

    // Open WebSocket
    this.websocket = new WebSocket('ws://example.com');
    this.websocket.onmessage = (event) => {
      this.handleMessage(event.data);
    };
  }

  // Called synchronously, BEFORE component is removed from DOM
  ngOnDestroy() {
    console.log('Destroying - DOM still exists');

    // Unsubscribe from observables
    this.subscription?.unsubscribe();

    // Clear intervals/timeouts
    if (this.intervalId !== null) {
      clearInterval(this.intervalId);
    }

    // Close WebSocket
    this.websocket?.close();

    // DOM element still accessible here
    // (though not recommended to use it)
  }
}

// DestroyRef (Angular 16+) - Automatic cleanup
@Component({...})
export class ModernComponent {
  constructor(
    private dataService: DataService,
    private destroyRef: DestroyRef
  ) {
    this.dataService.data$
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe(data => this.data = data);
  }
}
```

**React useEffect Cleanup (after):**

```tsx
// React - useEffect cleanup timing
'use client'

import { useState, useEffect, useRef } from 'react';

export function DataFetcher() {
  const [data, setData] = useState('');
  const websocketRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    // Setup
    const abortController = new AbortController();

    // Subscribe to data - use abort for cleanup
    const fetchData = async () => {
      try {
        const response = await fetch('/api/data', {
          signal: abortController.signal
        });
        const result = await response.json();
        setData(result);
      } catch (e) {
        if (e instanceof Error && e.name !== 'AbortError') {
          console.error(e);
        }
      }
    };
    fetchData();

    // Start interval
    const intervalId = setInterval(() => {
      // poll
    }, 5000);

    // Open WebSocket
    const ws = new WebSocket('ws://example.com');
    ws.onmessage = (event) => {
      setData(event.data);
    };
    websocketRef.current = ws;

    // Cleanup function - runs AFTER component unmounts
    return () => {
      console.log('Cleanup - component already unmounted');

      // Abort pending requests
      abortController.abort();

      // Clear interval
      clearInterval(intervalId);

      // Close WebSocket
      ws.close();
    };
  }, []); // Empty deps = run once on mount

  return <div>{data}</div>;
}
```

**Key timing differences:**

| Aspect | Angular ngOnDestroy | React useEffect cleanup |
|--------|--------------------|-----------------------|
| When runs | Before unmount | After unmount |
| Synchronous | Yes | No (scheduled) |
| DOM access | DOM still exists | DOM removed |
| Execution | Immediate | Batched with other cleanups |
| Order | Predictable | Can vary |

**Multiple effects with cleanups:**

```tsx
// Each effect manages its own cleanup
function MultipleEffects() {
  useEffect(() => {
    const subscription = eventBus.subscribe('event-a', handleA);
    return () => subscription.unsubscribe();
  }, []);

  useEffect(() => {
    const subscription = eventBus.subscribe('event-b', handleB);
    return () => subscription.unsubscribe();
  }, []);

  // Cleanups run in reverse order of effect creation
}
```

**Effect cleanup on dependency change:**

```tsx
// Cleanup also runs when dependencies change
function DependencyCleanup({ userId }: { userId: string }) {
  useEffect(() => {
    console.log(`Setting up for user ${userId}`);
    const subscription = subscribeToUser(userId);

    return () => {
      // Runs when userId changes OR component unmounts
      console.log(`Cleaning up for user ${userId}`);
      subscription.unsubscribe();
    };
  }, [userId]);
}
```

**Ref-based cleanup for synchronous needs:**

```tsx
// Use refs when you need synchronous-like cleanup
function SynchronousCleanup() {
  const cleanupRef = useRef<(() => void) | null>(null);

  useEffect(() => {
    const resource = acquireResource();

    cleanupRef.current = () => {
      resource.release();
    };

    return () => {
      cleanupRef.current?.();
    };
  }, []);

  // Can also call cleanup manually when needed
  const handleReset = () => {
    cleanupRef.current?.();
    // Re-acquire resource...
  };
}
```

**Strict Mode double-invocation:**

```tsx
// In React 18 Strict Mode, effects run twice in development
// This helps catch cleanup issues

useEffect(() => {
  // Runs twice in dev mode
  const ws = new WebSocket(url);

  return () => {
    // Must properly cleanup to handle double-invoke
    ws.close();
  };
}, [url]);
```

**Common cleanup patterns:**

```tsx
// AbortController for fetch
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal });
  return () => controller.abort();
}, [url]);

// Event listeners
useEffect(() => {
  const handler = (e: Event) => { /* ... */ };
  window.addEventListener('resize', handler);
  return () => window.removeEventListener('resize', handler);
}, []);

// Timers
useEffect(() => {
  const id = setTimeout(callback, delay);
  return () => clearTimeout(id);
}, [callback, delay]);

// Subscriptions
useEffect(() => {
  const sub = observable.subscribe(handler);
  return () => sub.unsubscribe();
}, [observable]);
```
