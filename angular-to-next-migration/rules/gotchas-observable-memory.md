---
title: Observable Subscriptions vs Hooks Memory Management
impact: HIGH
impactDescription: Memory leak patterns differ between frameworks
tags: gotchas, observables, memory, subscriptions
---

## Observable Subscriptions vs Hooks Memory Management

Angular requires manual subscription cleanup to prevent memory leaks. React hooks automatically clean up when components unmount if patterns are followed correctly.

**Angular Subscription Leaks (before):**

```typescript
// Angular - Common memory leak patterns
@Component({
  selector: 'app-leaky',
  template: `<div>{{ data }}</div>`
})
export class LeakyComponent implements OnInit {
  data = '';

  constructor(private dataService: DataService) {}

  ngOnInit() {
    // MEMORY LEAK: No unsubscribe!
    this.dataService.getData().subscribe(data => {
      this.data = data;
    });

    // MEMORY LEAK: Interval keeps running
    interval(1000).subscribe(() => {
      this.tick();
    });
  }
}

// Angular - Proper cleanup patterns
@Component({
  selector: 'app-safe',
  template: `<div>{{ data }}</div>`
})
export class SafeComponent implements OnInit, OnDestroy {
  data = '';
  private destroy$ = new Subject<void>();

  constructor(private dataService: DataService) {}

  ngOnInit() {
    // Pattern 1: takeUntil with destroy subject
    this.dataService.getData()
      .pipe(takeUntil(this.destroy$))
      .subscribe(data => {
        this.data = data;
      });

    // Pattern 2: Store and unsubscribe
    this.subscription = this.dataService.getOther().subscribe();
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
    this.subscription?.unsubscribe();
  }
}

// Angular 16+ with takeUntilDestroyed
@Component({...})
export class ModernComponent {
  data = '';

  constructor(private dataService: DataService) {
    this.dataService.getData()
      .pipe(takeUntilDestroyed())
      .subscribe(data => this.data = data);
  }
}

// Using async pipe (automatic cleanup)
@Component({
  template: `<div>{{ data$ | async }}</div>`
})
export class AsyncPipeComponent {
  data$ = this.dataService.getData();
  constructor(private dataService: DataService) {}
}
```

**React Hooks Pattern (after):**

```tsx
// React - Automatic cleanup with useEffect
'use client'

import { useState, useEffect } from 'react';

export function SafeComponent() {
  const [data, setData] = useState('');

  useEffect(() => {
    // Setup subscription
    const subscription = dataService.getData().subscribe(data => {
      setData(data);
    });

    // Cleanup automatically called on unmount
    return () => {
      subscription.unsubscribe();
    };
  }, []);

  return <div>{data}</div>;
}

// Using fetch with AbortController
export function FetchComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    fetch('/api/data', { signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(err => {
        if (err.name !== 'AbortError') {
          console.error(err);
        }
      });

    // Abort fetch on cleanup
    return () => controller.abort();
  }, []);

  return <div>{data}</div>;
}

// Custom hook for subscriptions
function useSubscription<T>(observable: Observable<T>, initialValue: T): T {
  const [value, setValue] = useState(initialValue);

  useEffect(() => {
    const subscription = observable.subscribe(setValue);
    return () => subscription.unsubscribe();
  }, [observable]);

  return value;
}

// Usage
function MyComponent() {
  const data = useSubscription(dataService.data$, null);
  return <div>{data}</div>;
}
```

**Common React memory leak patterns to avoid:**

```tsx
// LEAK: Setting state after unmount
function LeakyComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    // If component unmounts before fetch completes...
    fetch('/api/data')
      .then(res => res.json())
      .then(data => {
        setData(data); // LEAK: setState on unmounted component
      });
    // No cleanup!
  }, []);
}

// FIXED: Use AbortController
function FixedComponent() {
  const [data, setData] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    fetch('/api/data', { signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(err => {
        if (err.name !== 'AbortError') throw err;
      });

    return () => controller.abort();
  }, []);
}

// LEAK: Event listener not removed
function LeakyEventComponent() {
  useEffect(() => {
    window.addEventListener('resize', handleResize);
    // No cleanup!
  }, []);
}

// FIXED: Remove event listener
function FixedEventComponent() {
  useEffect(() => {
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
}

// LEAK: Timer not cleared
function LeakyTimerComponent() {
  useEffect(() => {
    setInterval(() => {
      console.log('tick');
    }, 1000);
    // No cleanup!
  }, []);
}

// FIXED: Clear timer
function FixedTimerComponent() {
  useEffect(() => {
    const id = setInterval(() => {
      console.log('tick');
    }, 1000);
    return () => clearInterval(id);
  }, []);
}
```

**Using useCallback with dependencies:**

```tsx
// Stale closure issue
function StaleClosureComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      console.log(count); // Always logs 0 (stale closure)
    }, 1000);
    return () => clearInterval(id);
  }, []); // Missing dependency
}

// Fixed with proper dependencies
function FixedClosureComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      console.log(count);
    }, 1000);
    return () => clearInterval(id);
  }, [count]); // Recreates interval when count changes
}

// Better: Use setState callback
function BetterClosureComponent() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount(c => c + 1); // No dependency on count
    }, 1000);
    return () => clearInterval(id);
  }, []);
}
```

**Comparison table:**

| Aspect | Angular Observables | React Hooks |
|--------|-------------------|-------------|
| Cleanup trigger | ngOnDestroy | useEffect return |
| Manual tracking | Yes (takeUntil, unsubscribe) | In cleanup function |
| Automatic cleanup | async pipe | useEffect cleanup |
| Abort fetch | Manually with subscription | AbortController |
| Memory leak source | Missing unsubscribe | Missing cleanup |
| Best practice | takeUntilDestroyed | useEffect cleanup |
