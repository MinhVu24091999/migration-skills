---
title: Replace fakeAsync/tick with waitFor
impact: MEDIUM
impactDescription: Async testing patterns change
tags: testing, async, fakeAsync, waitFor
---

## Replace fakeAsync/tick with waitFor

Angular uses `fakeAsync` and `tick` to control async operations in tests. React Testing Library uses `waitFor`, `findBy` queries, and standard async/await.

**Angular Async Testing (before):**

```typescript
// async-component.component.spec.ts
import { ComponentFixture, TestBed, fakeAsync, tick, flush, flushMicrotasks } from '@angular/core/testing';
import { AsyncComponent } from './async-component.component';

describe('AsyncComponent', () => {
  let component: AsyncComponent;
  let fixture: ComponentFixture<AsyncComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [AsyncComponent]
    }).compileComponents();

    fixture = TestBed.createComponent(AsyncComponent);
    component = fixture.componentInstance;
  });

  // Testing setTimeout
  it('should update after timeout', fakeAsync(() => {
    component.startTimer();
    expect(component.message).toBe('');

    tick(1000); // Advance virtual time by 1000ms
    fixture.detectChanges();

    expect(component.message).toBe('Timer complete');
  }));

  // Testing interval
  it('should count up with interval', fakeAsync(() => {
    component.startCounter();

    tick(1000);
    expect(component.count).toBe(1);

    tick(1000);
    expect(component.count).toBe(2);

    component.stopCounter();
    flush(); // Flush remaining timers
  }));

  // Testing Promise
  it('should resolve promise', fakeAsync(() => {
    component.loadData();
    expect(component.loading).toBe(true);

    flushMicrotasks(); // Resolve promises
    fixture.detectChanges();

    expect(component.loading).toBe(false);
    expect(component.data).toBeDefined();
  }));

  // Testing Observable with delay
  it('should handle delayed observable', fakeAsync(() => {
    component.fetchWithDelay();

    tick(500);
    expect(component.result).toBeUndefined();

    tick(500);
    fixture.detectChanges();

    expect(component.result).toBe('delayed result');
  }));

  // Testing debounced input
  it('should debounce search', fakeAsync(() => {
    spyOn(component, 'performSearch');

    component.onSearchInput('a');
    component.onSearchInput('ab');
    component.onSearchInput('abc');

    tick(300); // Debounce time
    expect(component.performSearch).toHaveBeenCalledTimes(1);
    expect(component.performSearch).toHaveBeenCalledWith('abc');
  }));

  // Using async/await with waitForAsync
  it('should load async data', waitForAsync(() => {
    component.loadData().then(() => {
      fixture.detectChanges();
      expect(component.data).toBeDefined();
    });
  }));
});
```

**React Testing Library Async (after):**

```tsx
// __tests__/components/AsyncComponent.test.tsx
import { render, screen, waitFor, act } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { AsyncComponent } from '@/components/AsyncComponent';

describe('AsyncComponent', () => {
  beforeEach(() => {
    jest.useFakeTimers();
  });

  afterEach(() => {
    jest.useRealTimers();
  });

  // Testing setTimeout
  it('should update after timeout', async () => {
    render(<AsyncComponent />);

    expect(screen.queryByText('Timer complete')).not.toBeInTheDocument();

    act(() => {
      jest.advanceTimersByTime(1000);
    });

    expect(screen.getByText('Timer complete')).toBeInTheDocument();
  });

  // Testing interval
  it('should count up with interval', () => {
    render(<AsyncComponent />);

    act(() => {
      jest.advanceTimersByTime(1000);
    });
    expect(screen.getByText('Count: 1')).toBeInTheDocument();

    act(() => {
      jest.advanceTimersByTime(1000);
    });
    expect(screen.getByText('Count: 2')).toBeInTheDocument();
  });

  // Testing async data loading
  it('should load data', async () => {
    jest.useRealTimers(); // Use real timers for async operations
    render(<AsyncComponent />);

    expect(screen.getByText('Loading...')).toBeInTheDocument();

    await waitFor(() => {
      expect(screen.queryByText('Loading...')).not.toBeInTheDocument();
    });

    expect(screen.getByText(/data loaded/i)).toBeInTheDocument();
  });

  // Using findBy (combines getBy + waitFor)
  it('should show result after delay', async () => {
    jest.useRealTimers();
    render(<AsyncComponent />);

    const result = await screen.findByText('delayed result');
    expect(result).toBeInTheDocument();
  });

  // Testing debounced input
  it('should debounce search', async () => {
    const onSearch = jest.fn();
    render(<SearchInput onSearch={onSearch} debounceMs={300} />);

    const user = userEvent.setup({ advanceTimers: jest.advanceTimersByTime });
    const input = screen.getByRole('textbox');

    await user.type(input, 'abc');

    // Not called yet during debounce
    expect(onSearch).not.toHaveBeenCalled();

    act(() => {
      jest.advanceTimersByTime(300);
    });

    expect(onSearch).toHaveBeenCalledTimes(1);
    expect(onSearch).toHaveBeenCalledWith('abc');
  });

  // Testing with waitFor and assertions
  it('should show error message', async () => {
    jest.useRealTimers();
    render(<AsyncComponent shouldFail />);

    await waitFor(() => {
      expect(screen.getByRole('alert')).toHaveTextContent('Error loading data');
    });
  });

  // Testing multiple state changes
  it('should go through loading states', async () => {
    jest.useRealTimers();
    render(<AsyncComponent />);

    // Initial state
    expect(screen.getByText('Ready')).toBeInTheDocument();

    // Click to start loading
    await userEvent.click(screen.getByRole('button', { name: /load/i }));

    // Loading state
    expect(screen.getByText('Loading...')).toBeInTheDocument();

    // Loaded state
    await waitFor(() => {
      expect(screen.getByText('Data loaded')).toBeInTheDocument();
    });
  });
});
```

**Comparison table:**

| Angular | React Testing Library |
|---------|----------------------|
| `fakeAsync(() => { })` | `jest.useFakeTimers()` |
| `tick(ms)` | `jest.advanceTimersByTime(ms)` |
| `flush()` | `jest.runAllTimers()` |
| `flushMicrotasks()` | `await Promise.resolve()` or `waitFor` |
| `fixture.detectChanges()` | Automatic (wrap timer advances in `act`) |
| `waitForAsync()` | `async/await` |
| `fixture.whenStable()` | `waitFor()` |

**waitFor options:**

```tsx
await waitFor(
  () => {
    expect(screen.getByText('Loaded')).toBeInTheDocument();
  },
  {
    timeout: 5000,        // Max wait time (default 1000ms)
    interval: 100,        // Check interval (default 50ms)
    onTimeout: (error) => { /* custom error */ },
  }
);
```

**findBy queries (preferred for simple cases):**

```tsx
// Instead of:
await waitFor(() => {
  expect(screen.getByText('Result')).toBeInTheDocument();
});

// Use:
expect(await screen.findByText('Result')).toBeInTheDocument();

// With timeout:
expect(await screen.findByText('Result', {}, { timeout: 3000 })).toBeInTheDocument();
```
