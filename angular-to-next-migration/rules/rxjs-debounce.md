---
title: debounceTime to useDeferredValue/lodash
impact: MEDIUM
impactDescription: Input debouncing patterns
tags: rxjs, debounce, usedeferredvalue, search
---

## debounceTime to useDeferredValue/lodash

RxJS `debounceTime` delays emissions. React 18+ has `useDeferredValue`, or use lodash debounce.

**Angular debounceTime (before):**

```typescript
// Search with debounce
@Component({
  template: `
    <input [formControl]="searchControl" placeholder="Search...">
    <div *ngFor="let result of results$ | async">{{ result.name }}</div>
  `
})
export class SearchComponent implements OnInit {
  searchControl = new FormControl('');
  results$!: Observable<SearchResult[]>;

  constructor(private searchService: SearchService) {}

  ngOnInit(): void {
    this.results$ = this.searchControl.valueChanges.pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap(term => term
        ? this.searchService.search(term)
        : of([])
      )
    );
  }
}

// Input with debounced validation
@Component({ ... })
export class FormComponent {
  usernameControl = new FormControl('');
  usernameAvailable$!: Observable<boolean>;

  ngOnInit(): void {
    this.usernameAvailable$ = this.usernameControl.valueChanges.pipe(
      debounceTime(500),
      distinctUntilChanged(),
      switchMap(username => this.userService.checkAvailability(username))
    );
  }
}
```

**Next.js useDeferredValue (after):**

**Pattern 1: useDeferredValue (React 18+)**

```tsx
// components/Search.tsx
'use client'

import { useState, useDeferredValue, useEffect } from 'react'
import { search } from '@/lib/search-service'

export default function Search() {
  const [inputValue, setInputValue] = useState('')
  const deferredValue = useDeferredValue(inputValue)
  const [results, setResults] = useState<SearchResult[]>([])
  const [isSearching, setIsSearching] = useState(false)

  // Shows stale content while loading
  const isStale = inputValue !== deferredValue

  useEffect(() => {
    if (!deferredValue) {
      setResults([])
      return
    }

    let cancelled = false
    setIsSearching(true)

    search(deferredValue).then(data => {
      if (!cancelled) {
        setResults(data)
        setIsSearching(false)
      }
    })

    return () => { cancelled = true }
  }, [deferredValue])

  return (
    <div>
      <input
        value={inputValue}
        onChange={e => setInputValue(e.target.value)}
        placeholder="Search..."
      />
      <div style={{ opacity: isStale ? 0.7 : 1 }}>
        {results.map(result => (
          <div key={result.id}>{result.name}</div>
        ))}
      </div>
    </div>
  )
}
```

**Pattern 2: Custom debounce hook**

```tsx
// hooks/useDebounce.ts
import { useState, useEffect } from 'react'

export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value)
    }, delay)

    return () => clearTimeout(timer)
  }, [value, delay])

  return debouncedValue
}

// Usage
'use client'

import { useState, useEffect } from 'react'
import { useDebounce } from '@/hooks/useDebounce'

export default function Search() {
  const [term, setTerm] = useState('')
  const debouncedTerm = useDebounce(term, 300)
  const [results, setResults] = useState<SearchResult[]>([])

  useEffect(() => {
    if (debouncedTerm) {
      search(debouncedTerm).then(setResults)
    } else {
      setResults([])
    }
  }, [debouncedTerm])

  return (
    <div>
      <input
        value={term}
        onChange={e => setTerm(e.target.value)}
        placeholder="Search..."
      />
      {results.map(r => <div key={r.id}>{r.name}</div>)}
    </div>
  )
}
```

**Pattern 3: Debounced callback with lodash**

```tsx
// components/UsernameInput.tsx
'use client'

import { useState, useCallback, useEffect } from 'react'
import debounce from 'lodash/debounce'
import { checkUsernameAvailability } from '@/lib/user-service'

export default function UsernameInput() {
  const [username, setUsername] = useState('')
  const [isAvailable, setIsAvailable] = useState<boolean | null>(null)
  const [checking, setChecking] = useState(false)

  // eslint-disable-next-line react-hooks/exhaustive-deps
  const checkAvailability = useCallback(
    debounce(async (value: string) => {
      if (!value) {
        setIsAvailable(null)
        return
      }

      setChecking(true)
      const available = await checkUsernameAvailability(value)
      setIsAvailable(available)
      setChecking(false)
    }, 500),
    []
  )

  useEffect(() => {
    checkAvailability(username)
  }, [username, checkAvailability])

  return (
    <div>
      <input
        value={username}
        onChange={e => setUsername(e.target.value)}
        placeholder="Username"
      />
      {checking && <span>Checking...</span>}
      {isAvailable === true && <span>Available!</span>}
      {isAvailable === false && <span>Taken</span>}
    </div>
  )
}
```

**Mapping:**

| RxJS | React |
|------|-------|
| `debounceTime(300)` | `useDeferredValue` or custom hook |
| `distinctUntilChanged()` | Effect dependency array |
| `valueChanges.pipe(...)` | `onChange` + useEffect |
| Observable subscription | State + effect |
| Automatic cleanup | Effect cleanup function |
