---
title: retry/catchError to try-catch
impact: MEDIUM
impactDescription: Error handling and retry patterns
tags: rxjs, retry, catcherror, error-handling
---

## retry/catchError to try-catch

RxJS error operators have JavaScript equivalents using try-catch and async patterns.

**Angular retry/catchError (before):**

```typescript
// Retry on failure
@Injectable({ providedIn: 'root' })
export class ApiService {
  getData(): Observable<Data> {
    return this.http.get<Data>('/api/data').pipe(
      retry(3),
      catchError(error => {
        console.error('Failed after retries:', error);
        return throwError(() => new Error('Request failed'));
      })
    );
  }

  // Retry with delay
  getDataWithDelay(): Observable<Data> {
    return this.http.get<Data>('/api/data').pipe(
      retryWhen(errors =>
        errors.pipe(
          delay(1000),
          take(3)
        )
      ),
      catchError(error => {
        this.notificationService.error('Failed to load data');
        return of(null);
      })
    );
  }

  // Exponential backoff
  getWithBackoff(): Observable<Data> {
    return this.http.get<Data>('/api/data').pipe(
      retryWhen(errors =>
        errors.pipe(
          mergeMap((error, i) => {
            const retryAttempt = i + 1;
            if (retryAttempt > 3) {
              return throwError(() => error);
            }
            const delayTime = Math.pow(2, retryAttempt) * 1000;
            return timer(delayTime);
          })
        )
      )
    );
  }
}

// Component error handling
@Component({ ... })
export class DataComponent implements OnInit {
  data: Data | null = null;
  error: string | null = null;

  ngOnInit(): void {
    this.apiService.getData().pipe(
      catchError(err => {
        this.error = err.message;
        return EMPTY;
      })
    ).subscribe(data => this.data = data);
  }
}
```

**Next.js try-catch (after):**

**Basic retry function:**

```typescript
// lib/fetch-utils.ts
export async function fetchWithRetry<T>(
  url: string,
  options?: RequestInit,
  retries = 3
): Promise<T> {
  let lastError: Error | null = null

  for (let attempt = 0; attempt < retries; attempt++) {
    try {
      const response = await fetch(url, options)
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }
      return response.json()
    } catch (error) {
      lastError = error as Error
      console.warn(`Attempt ${attempt + 1} failed:`, error)
    }
  }

  throw lastError || new Error('Request failed')
}
```

**With delay between retries:**

```typescript
// lib/fetch-utils.ts
async function sleep(ms: number) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

export async function fetchWithRetryAndDelay<T>(
  url: string,
  options?: RequestInit,
  retries = 3,
  delayMs = 1000
): Promise<T> {
  let lastError: Error | null = null

  for (let attempt = 0; attempt < retries; attempt++) {
    try {
      const response = await fetch(url, options)
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }
      return response.json()
    } catch (error) {
      lastError = error as Error
      console.warn(`Attempt ${attempt + 1} failed, retrying in ${delayMs}ms`)

      if (attempt < retries - 1) {
        await sleep(delayMs)
      }
    }
  }

  throw lastError || new Error('Request failed')
}
```

**Exponential backoff:**

```typescript
export async function fetchWithExponentialBackoff<T>(
  url: string,
  options?: RequestInit,
  maxRetries = 3
): Promise<T> {
  let lastError: Error | null = null

  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      const response = await fetch(url, options)
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}`)
      }
      return response.json()
    } catch (error) {
      lastError = error as Error

      if (attempt < maxRetries - 1) {
        const delayMs = Math.pow(2, attempt + 1) * 1000
        console.warn(`Attempt ${attempt + 1} failed, retrying in ${delayMs}ms`)
        await sleep(delayMs)
      }
    }
  }

  throw lastError || new Error('Request failed after retries')
}
```

**Usage in components:**

```tsx
// Server Component
import { fetchWithRetry } from '@/lib/fetch-utils'

export default async function DataPage() {
  try {
    const data = await fetchWithRetry<Data>('/api/data')
    return <DataDisplay data={data} />
  } catch (error) {
    // Will trigger error.tsx boundary
    throw error
  }
}
```

```tsx
// Client Component
'use client'

import { useState, useEffect } from 'react'
import { fetchWithRetry } from '@/lib/fetch-utils'

export default function DataComponent() {
  const [data, setData] = useState<Data | null>(null)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    fetchWithRetry<Data>('/api/data')
      .then(setData)
      .catch(err => setError(err.message))
  }, [])

  if (error) return <div>Error: {error}</div>
  if (!data) return <div>Loading...</div>

  return <DataDisplay data={data} />
}
```

**Mapping:**

| RxJS | JavaScript |
|------|------------|
| `retry(n)` | Loop with try-catch |
| `retryWhen(delay())` | `await sleep()` in catch |
| `catchError(...)` | `try-catch` |
| `catchError(() => of(default))` | Return default in catch |
| `catchError(() => EMPTY)` | Return null/undefined |
| `catchError(() => throwError())` | Re-throw in catch |
