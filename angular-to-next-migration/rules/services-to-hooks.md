---
title: Services to Custom Hooks
impact: HIGH
impactDescription: Reusable logic extraction
tags: services, hooks, reusable, logic
---

## Services to Custom Hooks

Angular services encapsulate reusable logic. React custom hooks serve a similar purpose for stateful logic.

**Angular Service (before):**

```typescript
// window-size.service.ts
@Injectable({ providedIn: 'root' })
export class WindowSizeService {
  private size = new BehaviorSubject({ width: 0, height: 0 });
  size$ = this.size.asObservable();

  constructor() {
    if (typeof window !== 'undefined') {
      this.updateSize();
      window.addEventListener('resize', () => this.updateSize());
    }
  }

  private updateSize(): void {
    this.size.next({
      width: window.innerWidth,
      height: window.innerHeight
    });
  }

  isMobile(): boolean {
    return this.size.value.width < 768;
  }
}

// local-storage.service.ts
@Injectable({ providedIn: 'root' })
export class LocalStorageService {
  get<T>(key: string, defaultValue: T): T {
    const item = localStorage.getItem(key);
    return item ? JSON.parse(item) : defaultValue;
  }

  set<T>(key: string, value: T): void {
    localStorage.setItem(key, JSON.stringify(value));
  }

  remove(key: string): void {
    localStorage.removeItem(key);
  }
}

// Component usage
@Component({ ... })
export class ResponsiveComponent implements OnInit, OnDestroy {
  isMobile = false;
  private subscription?: Subscription;

  constructor(private windowSize: WindowSizeService) {}

  ngOnInit(): void {
    this.subscription = this.windowSize.size$.subscribe(size => {
      this.isMobile = size.width < 768;
    });
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }
}
```

**Next.js Custom Hooks (after):**

```tsx
// hooks/useWindowSize.ts
'use client'

import { useState, useEffect } from 'react'

interface WindowSize {
  width: number
  height: number
}

export function useWindowSize() {
  const [size, setSize] = useState<WindowSize>({
    width: typeof window !== 'undefined' ? window.innerWidth : 0,
    height: typeof window !== 'undefined' ? window.innerHeight : 0,
  })

  useEffect(() => {
    function handleResize() {
      setSize({
        width: window.innerWidth,
        height: window.innerHeight,
      })
    }

    window.addEventListener('resize', handleResize)
    handleResize() // Initial size

    return () => window.removeEventListener('resize', handleResize)
  }, [])

  const isMobile = size.width < 768
  const isTablet = size.width >= 768 && size.width < 1024
  const isDesktop = size.width >= 1024

  return { ...size, isMobile, isTablet, isDesktop }
}
```

```tsx
// hooks/useLocalStorage.ts
'use client'

import { useState, useEffect } from 'react'

export function useLocalStorage<T>(key: string, initialValue: T) {
  // Get from localStorage or use initial value
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue
    try {
      const item = window.localStorage.getItem(key)
      return item ? JSON.parse(item) : initialValue
    } catch {
      return initialValue
    }
  })

  // Update localStorage when value changes
  useEffect(() => {
    if (typeof window === 'undefined') return
    try {
      window.localStorage.setItem(key, JSON.stringify(storedValue))
    } catch (error) {
      console.error('Error saving to localStorage:', error)
    }
  }, [key, storedValue])

  const remove = () => {
    setStoredValue(initialValue)
    if (typeof window !== 'undefined') {
      window.localStorage.removeItem(key)
    }
  }

  return [storedValue, setStoredValue, remove] as const
}
```

**Usage in components:**

```tsx
'use client'

import { useWindowSize } from '@/hooks/useWindowSize'
import { useLocalStorage } from '@/hooks/useLocalStorage'

export default function ResponsiveComponent() {
  const { width, isMobile, isDesktop } = useWindowSize()
  const [theme, setTheme] = useLocalStorage('theme', 'light')

  return (
    <div>
      <p>Width: {width}px</p>
      {isMobile && <MobileNav />}
      {isDesktop && <DesktopNav />}

      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        Theme: {theme}
      </button>
    </div>
  )
}
```

**More custom hook examples:**

```tsx
// hooks/useDebounce.ts
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay)
    return () => clearTimeout(timer)
  }, [value, delay])

  return debouncedValue
}

// hooks/useAsync.ts
export function useAsync<T>(asyncFn: () => Promise<T>, deps: any[] = []) {
  const [state, setState] = useState<{
    data: T | null
    loading: boolean
    error: Error | null
  }>({ data: null, loading: true, error: null })

  useEffect(() => {
    let cancelled = false
    setState(s => ({ ...s, loading: true }))

    asyncFn()
      .then(data => !cancelled && setState({ data, loading: false, error: null }))
      .catch(error => !cancelled && setState({ data: null, loading: false, error }))

    return () => { cancelled = true }
  }, deps)

  return state
}
```

**Mapping:**

| Angular Service | React Hook |
|-----------------|------------|
| `@Injectable()` class | `function useX()` |
| BehaviorSubject | `useState` |
| `constructor` + init | `useEffect` with `[]` deps |
| `ngOnDestroy` cleanup | `useEffect` return function |
| Service injection | Call hook in component |
| Observable subscription | Hook manages state |
