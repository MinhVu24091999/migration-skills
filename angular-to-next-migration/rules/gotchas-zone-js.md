---
title: Zone.js Removal Implications
impact: HIGH
impactDescription: Angular's change detection foundation doesn't exist in React
tags: gotchas, zone-js, change-detection, migration
---

## Zone.js Removal Implications

Angular uses Zone.js to automatically detect async operations and trigger change detection. React has no Zone.js and requires explicit state updates.

**How Zone.js works in Angular:**

```typescript
// Angular - Zone.js intercepts all async operations
@Component({
  selector: 'app-timer',
  template: `<div>{{ counter }}</div>`
})
export class TimerComponent implements OnInit {
  counter = 0;

  ngOnInit() {
    // Zone.js patches setTimeout
    // Angular automatically detects when this completes
    // and triggers change detection
    setTimeout(() => {
      this.counter = 1; // UI updates automatically
    }, 1000);

    // Same with HTTP calls
    this.http.get('/api/data').subscribe(data => {
      this.data = data; // UI updates automatically
    });

    // And event listeners
    document.addEventListener('click', () => {
      this.clicked = true; // UI updates automatically
    });

    // And Promises
    fetch('/api/data').then(response => {
      this.response = response; // UI updates automatically
    });
  }
}
```

**React - Explicit state updates required:**

```tsx
// React - No Zone.js, must explicitly update state
'use client'

import { useState, useEffect } from 'react';

export function Timer() {
  const [counter, setCounter] = useState(0);
  const [data, setData] = useState(null);
  const [clicked, setClicked] = useState(false);

  useEffect(() => {
    // Must call setState to trigger re-render
    const timer = setTimeout(() => {
      setCounter(1); // Explicit state update
    }, 1000);

    return () => clearTimeout(timer);
  }, []);

  useEffect(() => {
    // Async data fetching
    fetch('/api/data')
      .then(res => res.json())
      .then(data => setData(data)); // Explicit state update
  }, []);

  useEffect(() => {
    // Event listeners need explicit handlers
    const handleClick = () => {
      setClicked(true); // Explicit state update
    };

    document.addEventListener('click', handleClick);
    return () => document.removeEventListener('click', handleClick);
  }, []);

  return <div>{counter}</div>;
}
```

**Common migration mistakes:**

```typescript
// WRONG - Mutating state directly (works in Angular, breaks in React)
function BadComponent() {
  const [items, setItems] = useState([]);

  const addItem = () => {
    items.push('new item'); // Won't trigger re-render!
    // setItems(items); // Still won't work - same reference
  };
}

// CORRECT - Create new state
function GoodComponent() {
  const [items, setItems] = useState<string[]>([]);

  const addItem = () => {
    setItems([...items, 'new item']); // New array, triggers re-render
  };
}

// WRONG - Expecting automatic updates from async operations
function BadAsync() {
  let data = null; // Not state!

  useEffect(() => {
    fetch('/api').then(res => {
      data = res; // Won't re-render
    });
  }, []);
}

// CORRECT - Use state for async results
function GoodAsync() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch('/api').then(res => res.json()).then(setData);
  }, []);
}
```

**Zone.js features that don't exist in React:**

| Zone.js Feature | React Approach |
|-----------------|----------------|
| Automatic change detection | `useState`, `useReducer` |
| Patched setTimeout/setInterval | Manual cleanup in `useEffect` |
| Patched Promise | Async state management |
| Patched XHR/fetch | `useEffect` + state |
| Patched addEventListener | Event handlers on elements |
| Error handling zones | Error boundaries |
| Zone contexts | React Context |

**Handling intervals and subscriptions:**

```tsx
// Angular - Zone.js tracks intervals automatically
ngOnInit() {
  setInterval(() => {
    this.tick++;
  }, 1000);
}

// React - Must manage lifecycle
useEffect(() => {
  const interval = setInterval(() => {
    setTick(t => t + 1);
  }, 1000);

  // Critical: cleanup to prevent memory leaks
  return () => clearInterval(interval);
}, []);
```

**Advantages of no Zone.js:**

1. **Predictable updates**: You know exactly when state changes
2. **Better performance**: No global async interception
3. **Smaller bundle**: Zone.js adds ~100KB
4. **Easier debugging**: No zone context confusion
5. **Standard JavaScript**: Async behaves normally

**NgZone.runOutsideAngular equivalent:**

```typescript
// Angular - escape Zone.js for performance
constructor(private ngZone: NgZone) {}

startAnimation() {
  this.ngZone.runOutsideAngular(() => {
    // This won't trigger change detection
    requestAnimationFrame(this.animate);
  });
}

// React - already outside any zone
// Use refs for values that shouldn't trigger re-renders
const animationRef = useRef(0);

const startAnimation = () => {
  const animate = () => {
    animationRef.current++; // No re-render
    requestAnimationFrame(animate);
  };
  requestAnimationFrame(animate);
};
```

**Manual change detection equivalent:**

```typescript
// Angular - force change detection
constructor(private cdr: ChangeDetectorRef) {}

forceUpdate() {
  this.cdr.detectChanges();
}

// React - force re-render (rarely needed)
const [, forceUpdate] = useReducer(x => x + 1, 0);

// But usually just update state properly instead
```
