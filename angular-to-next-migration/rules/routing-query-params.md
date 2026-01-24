---
title: queryParams to searchParams
impact: HIGH
impactDescription: Query string parameter access
tags: routing, query-params, searchparams, url
---

## queryParams to searchParams

Angular uses `queryParamMap` for query string access. Next.js uses `searchParams` prop or `useSearchParams` hook.

**Angular Query Params (before):**

```typescript
// search.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-search',
  template: `
    <input [(ngModel)]="searchTerm" (keyup.enter)="search()">
    <select [(ngModel)]="sortBy" (change)="search()">
      <option value="date">Date</option>
      <option value="name">Name</option>
    </select>
    <div>Page: {{ page }}</div>
  `
})
export class SearchComponent implements OnInit, OnDestroy {
  searchTerm = '';
  sortBy = 'date';
  page = 1;
  private subscription?: Subscription;

  constructor(
    private route: ActivatedRoute,
    private router: Router
  ) {}

  ngOnInit(): void {
    // Snapshot
    this.searchTerm = this.route.snapshot.queryParamMap.get('q') || '';
    this.sortBy = this.route.snapshot.queryParamMap.get('sort') || 'date';
    this.page = parseInt(this.route.snapshot.queryParamMap.get('page') || '1');

    // Reactive
    this.subscription = this.route.queryParamMap.subscribe(params => {
      this.searchTerm = params.get('q') || '';
      this.sortBy = params.get('sort') || 'date';
      this.page = parseInt(params.get('page') || '1');
    });
  }

  search(): void {
    this.router.navigate([], {
      queryParams: {
        q: this.searchTerm,
        sort: this.sortBy,
        page: 1
      },
      queryParamsHandling: 'merge'
    });
  }

  ngOnDestroy(): void {
    this.subscription?.unsubscribe();
  }
}
```

**Next.js searchParams (after):**

**Server Component:**

```tsx
// app/search/page.tsx
interface Props {
  searchParams: Promise<{
    q?: string
    sort?: string
    page?: string
  }>
}

export default async function SearchPage({ searchParams }: Props) {
  const params = await searchParams
  const searchTerm = params.q || ''
  const sortBy = params.sort || 'date'
  const page = parseInt(params.page || '1')

  const results = await searchAPI(searchTerm, sortBy, page)

  return (
    <div>
      <SearchForm
        initialTerm={searchTerm}
        initialSort={sortBy}
      />
      <Results data={results} />
      <Pagination currentPage={page} />
    </div>
  )
}
```

**Client Component:**

```tsx
// components/SearchForm.tsx
'use client'

import { useSearchParams, useRouter, usePathname } from 'next/navigation'
import { useState, useCallback } from 'react'

export default function SearchForm() {
  const searchParams = useSearchParams()
  const router = useRouter()
  const pathname = usePathname()

  // Read current values
  const currentTerm = searchParams.get('q') || ''
  const currentSort = searchParams.get('sort') || 'date'
  const currentPage = parseInt(searchParams.get('page') || '1')

  const [term, setTerm] = useState(currentTerm)
  const [sort, setSort] = useState(currentSort)

  // Update URL with new params
  const updateParams = useCallback((updates: Record<string, string>) => {
    const params = new URLSearchParams(searchParams.toString())

    Object.entries(updates).forEach(([key, value]) => {
      if (value) {
        params.set(key, value)
      } else {
        params.delete(key)
      }
    })

    router.push(`${pathname}?${params.toString()}`)
  }, [searchParams, router, pathname])

  const handleSearch = () => {
    updateParams({ q: term, sort, page: '1' })
  }

  const handleSortChange = (newSort: string) => {
    setSort(newSort)
    updateParams({ sort: newSort, page: '1' })
  }

  return (
    <div>
      <input
        value={term}
        onChange={e => setTerm(e.target.value)}
        onKeyDown={e => e.key === 'Enter' && handleSearch()}
      />
      <select value={sort} onChange={e => handleSortChange(e.target.value)}>
        <option value="date">Date</option>
        <option value="name">Name</option>
      </select>
      <button onClick={handleSearch}>Search</button>
    </div>
  )
}
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `queryParamMap.get('x')` | `searchParams.x` (server) or `.get('x')` (client) |
| `queryParamMap.has('x')` | `'x' in searchParams` or `.has('x')` |
| `queryParamMap.getAll('x')` | `.getAll('x')` |
| `queryParamMap.subscribe()` | `useSearchParams()` (reactive) |
| `router.navigate([], { queryParams })` | `router.push()` with URLSearchParams |
| `queryParamsHandling: 'merge'` | Manual merge with current params |
| `queryParamsHandling: 'preserve'` | `searchParams.toString()` |
