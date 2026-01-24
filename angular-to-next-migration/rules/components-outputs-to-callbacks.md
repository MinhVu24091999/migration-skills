---
title: @Output() EventEmitter to Callback Props
impact: CRITICAL
impactDescription: Child-to-parent communication
tags: components, output, events, callbacks
---

## @Output() EventEmitter to Callback Props

Angular uses `@Output()` with `EventEmitter` for child-to-parent communication. React uses callback props.

**Angular @Output (before):**

```typescript
// search-input.component.ts
import { Component, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-search-input',
  template: `
    <div class="search">
      <input
        [value]="searchTerm"
        (input)="onInputChange($event)"
        (keyup.enter)="onSearch()"
        placeholder="Search...">
      <button (click)="onSearch()">Search</button>
      <button (click)="onClear()">Clear</button>
    </div>
  `
})
export class SearchInputComponent {
  searchTerm = '';

  @Output() search = new EventEmitter<string>();
  @Output() clear = new EventEmitter<void>();
  @Output('termChange') searchTermChange = new EventEmitter<string>();

  onInputChange(event: Event): void {
    const value = (event.target as HTMLInputElement).value;
    this.searchTerm = value;
    this.searchTermChange.emit(value);
  }

  onSearch(): void {
    this.search.emit(this.searchTerm);
  }

  onClear(): void {
    this.searchTerm = '';
    this.clear.emit();
    this.searchTermChange.emit('');
  }
}

// Parent usage
// <app-search-input
//   (search)="handleSearch($event)"
//   (clear)="handleClear()"
//   (termChange)="handleTermChange($event)">
// </app-search-input>
```

**Next.js Callback Props (after):**

```tsx
// components/SearchInput.tsx
'use client'

import { useState, useCallback } from 'react'
import styles from './SearchInput.module.css'

interface SearchInputProps {
  onSearch?: (term: string) => void
  onClear?: () => void
  onTermChange?: (term: string) => void
  initialValue?: string
}

export default function SearchInput({
  onSearch,
  onClear,
  onTermChange,
  initialValue = '',
}: SearchInputProps) {
  const [searchTerm, setSearchTerm] = useState(initialValue)

  const handleInputChange = useCallback((e: React.ChangeEvent<HTMLInputElement>) => {
    const value = e.target.value
    setSearchTerm(value)
    onTermChange?.(value)
  }, [onTermChange])

  const handleSearch = useCallback(() => {
    onSearch?.(searchTerm)
  }, [onSearch, searchTerm])

  const handleClear = useCallback(() => {
    setSearchTerm('')
    onClear?.()
    onTermChange?.('')
  }, [onClear, onTermChange])

  const handleKeyDown = useCallback((e: React.KeyboardEvent) => {
    if (e.key === 'Enter') {
      handleSearch()
    }
  }, [handleSearch])

  return (
    <div className={styles.search}>
      <input
        value={searchTerm}
        onChange={handleInputChange}
        onKeyDown={handleKeyDown}
        placeholder="Search..."
      />
      <button onClick={handleSearch}>Search</button>
      <button onClick={handleClear}>Clear</button>
    </div>
  )
}

// Parent usage
import SearchInput from '@/components/SearchInput'

export default function SearchPage() {
  const handleSearch = (term: string) => {
    console.log('Searching:', term)
  }

  const handleClear = () => {
    console.log('Cleared')
  }

  return (
    <SearchInput
      onSearch={handleSearch}
      onClear={handleClear}
      onTermChange={(term) => console.log('Term:', term)}
    />
  )
}
```

**Output patterns mapping:**

| Angular @Output | React Callback |
|----------------|----------------|
| `@Output() event = new EventEmitter<T>()` | `onEvent?: (value: T) => void` |
| `@Output('alias') event` | Just use preferred name |
| `this.event.emit(value)` | `onEvent?.(value)` |
| `(event)="handler($event)"` | `onEvent={handler}` |
| `EventEmitter<void>` | `() => void` |
| Multiple emits | Multiple callback props |

**Naming convention:**

Angular uses noun-based names (`search`, `change`), while React convention uses `on` prefix (`onSearch`, `onChange`).
