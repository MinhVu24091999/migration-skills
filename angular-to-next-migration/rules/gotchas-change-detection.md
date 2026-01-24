---
title: No Change Detection System in React
impact: HIGH
impactDescription: React's rendering model is fundamentally different from Angular
tags: gotchas, change-detection, rendering, performance
---

## No Change Detection System in React

Angular has explicit change detection strategies (Default vs OnPush). React re-renders based on state/props changes with a virtual DOM diffing approach.

**Angular Change Detection (before):**

```typescript
// Angular - Default change detection
@Component({
  selector: 'app-default',
  template: `
    <div>{{ computeExpensiveValue() }}</div>
    <child-component [data]="data"></child-component>
  `
})
export class DefaultComponent {
  data = { name: 'test' };

  // Called on EVERY change detection cycle
  computeExpensiveValue() {
    console.log('Computing...'); // Runs frequently
    return heavyComputation();
  }
}

// Angular - OnPush change detection
@Component({
  selector: 'app-onpush',
  template: `<div>{{ data.name }}</div>`,
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class OnPushComponent {
  @Input() data: Data;

  constructor(private cdr: ChangeDetectorRef) {}

  // Only re-renders when:
  // 1. @Input reference changes
  // 2. Event handler in template fires
  // 3. Async pipe receives new value
  // 4. Manual markForCheck() or detectChanges()

  forceUpdate() {
    this.cdr.markForCheck();
  }
}
```

**React Rendering Model (after):**

```tsx
// React - Re-renders when state or props change
function DefaultComponent({ data }: { data: Data }) {
  // This runs on every render
  const expensiveValue = computeExpensiveValue();

  return (
    <div>
      {expensiveValue}
      <ChildComponent data={data} />
    </div>
  );
}

// React - Memoization for expensive computations
function OptimizedComponent({ data }: { data: Data }) {
  // Only recomputes when dependencies change
  const expensiveValue = useMemo(() => {
    console.log('Computing...');
    return heavyComputation(data);
  }, [data]);

  return <div>{expensiveValue}</div>;
}

// React - Prevent unnecessary child re-renders
const MemoizedChild = memo(function ChildComponent({ data }: { data: Data }) {
  return <div>{data.name}</div>;
});

// Usage
function Parent() {
  const [count, setCount] = useState(0);
  const data = useMemo(() => ({ name: 'test' }), []); // Stable reference

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      {/* Won't re-render when count changes because data reference is stable */}
      <MemoizedChild data={data} />
    </>
  );
}
```

**Change detection triggers comparison:**

| Angular Trigger | React Equivalent |
|----------------|-----------------|
| Zone.js async completion | `setState()` call |
| Input binding change | Props change |
| Event in template | Event handler |
| `detectChanges()` | `setState()` or `forceUpdate()` |
| `markForCheck()` | Parent `setState()` |
| Async pipe | State update from effect |

**Optimizing re-renders:**

```tsx
// 1. useMemo - memoize expensive computations
const expensiveResult = useMemo(() => {
  return items.filter(item => item.active).map(transform);
}, [items]);

// 2. useCallback - memoize functions for child props
const handleClick = useCallback((id: string) => {
  setSelected(id);
}, []); // Empty deps = function never changes

// 3. React.memo - prevent re-render if props unchanged
const ExpensiveList = memo(function ExpensiveList({ items }: Props) {
  return items.map(item => <ExpensiveItem key={item.id} item={item} />);
});

// 4. Children as props to prevent re-render
function Parent({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>{count}</button>
      {/* children won't re-render when count changes */}
      {children}
    </div>
  );
}
```

**Common performance pitfalls:**

```tsx
// BAD - Creates new object every render
function Bad() {
  return <Child style={{ color: 'red' }} />; // New object each render
}

// GOOD - Stable reference
const style = { color: 'red' };
function Good() {
  return <Child style={style} />;
}

// BAD - Creates new function every render
function Bad() {
  return <button onClick={() => doSomething()}>Click</button>; // New function
}

// GOOD - Memoized callback (if Child is memoized)
function Good() {
  const handleClick = useCallback(() => doSomething(), []);
  return <MemoizedButton onClick={handleClick}>Click</MemoizedButton>;
}

// BAD - Inline array map creates new array
function Bad({ items }) {
  return <List items={items.map(transform)} />; // New array each render
}

// GOOD - Memoized transformation
function Good({ items }) {
  const transformed = useMemo(() => items.map(transform), [items]);
  return <List items={transformed} />;
}
```

**React DevTools Profiler:**

Use React DevTools to identify unnecessary re-renders:

1. Install React DevTools browser extension
2. Open DevTools > Profiler tab
3. Record interactions
4. Look for highlighted components (re-rendered)
5. Check "Why did this render?" feature

**Virtual DOM vs Angular's incremental DOM:**

```
Angular Change Detection:
1. Zone.js detects async completion
2. Start from root component
3. Check all bindings in template
4. Update DOM directly where needed

React Rendering:
1. setState() called
2. Component function re-executes
3. Returns new virtual DOM tree
4. React diffs old vs new virtual DOM
5. Applies minimal DOM updates
```
