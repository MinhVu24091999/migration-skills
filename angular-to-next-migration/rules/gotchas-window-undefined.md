---
title: Browser APIs Undefined in SSR
impact: HIGH
impactDescription: Window, document, localStorage don't exist on server
tags: gotchas, ssr, browser-apis, window
---

## Browser APIs Undefined in SSR

Next.js renders components on the server where browser APIs don't exist. Angular Universal has similar issues, but Next.js SSR is the default.

**Common errors:**

```tsx
// ERROR: ReferenceError: window is not defined
function BadComponent() {
  const width = window.innerWidth; // Crashes on server
  return <div>Width: {width}</div>;
}

// ERROR: ReferenceError: document is not defined
function BadDocument() {
  const element = document.getElementById('app'); // Crashes on server
  return <div>{element?.textContent}</div>;
}

// ERROR: ReferenceError: localStorage is not defined
function BadStorage() {
  const token = localStorage.getItem('token'); // Crashes on server
  return <div>Token: {token}</div>;
}
```

**Solution 1: Check if window exists:**

```tsx
'use client'

function SafeWindowAccess() {
  const isClient = typeof window !== 'undefined';

  if (!isClient) {
    return <div>Loading...</div>; // Server render
  }

  return <div>Width: {window.innerWidth}</div>;
}

// Helper function
function isBrowser(): boolean {
  return typeof window !== 'undefined';
}
```

**Solution 2: Use useEffect (recommended):**

```tsx
'use client'

import { useState, useEffect } from 'react';

function WindowWidth() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    // Only runs on client
    setWidth(window.innerWidth);

    const handleResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return <div>Width: {width}</div>;
}

function LocalStorageAccess() {
  const [token, setToken] = useState<string | null>(null);

  useEffect(() => {
    setToken(localStorage.getItem('token'));
  }, []);

  return <div>Token: {token ?? 'Not logged in'}</div>;
}
```

**Solution 3: Dynamic import with ssr: false:**

```tsx
// For entire components that need browser APIs
import dynamic from 'next/dynamic';

const MapComponent = dynamic(
  () => import('@/components/Map'),
  {
    ssr: false,
    loading: () => <div>Loading map...</div>
  }
);

// For third-party libraries
const ChartComponent = dynamic(
  () => import('react-chartjs-2').then(mod => mod.Line),
  { ssr: false }
);

export default function Page() {
  return (
    <div>
      <h1>Dashboard</h1>
      <MapComponent />
      <ChartComponent data={chartData} />
    </div>
  );
}
```

**Solution 4: Custom hooks:**

```tsx
// hooks/useLocalStorage.ts
'use client'

import { useState, useEffect } from 'react';

export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(initialValue);
  const [isLoaded, setIsLoaded] = useState(false);

  useEffect(() => {
    const stored = localStorage.getItem(key);
    if (stored) {
      setValue(JSON.parse(stored));
    }
    setIsLoaded(true);
  }, [key]);

  useEffect(() => {
    if (isLoaded) {
      localStorage.setItem(key, JSON.stringify(value));
    }
  }, [key, value, isLoaded]);

  return [value, setValue, isLoaded] as const;
}

// hooks/useWindowSize.ts
export function useWindowSize() {
  const [size, setSize] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const updateSize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };

    updateSize();
    window.addEventListener('resize', updateSize);
    return () => window.removeEventListener('resize', updateSize);
  }, []);

  return size;
}

// hooks/useMediaQuery.ts
export function useMediaQuery(query: string) {
  const [matches, setMatches] = useState(false);

  useEffect(() => {
    const mediaQuery = window.matchMedia(query);
    setMatches(mediaQuery.matches);

    const handler = (e: MediaQueryListEvent) => setMatches(e.matches);
    mediaQuery.addEventListener('change', handler);
    return () => mediaQuery.removeEventListener('change', handler);
  }, [query]);

  return matches;
}
```

**Browser APIs and their solutions:**

| Browser API | Solution |
|------------|----------|
| `window` | useEffect or typeof check |
| `document` | useEffect or useRef |
| `localStorage` | useEffect + useState |
| `sessionStorage` | useEffect + useState |
| `navigator` | useEffect |
| `location` | usePathname(), useSearchParams() |
| `history` | useRouter() |
| `matchMedia` | useEffect with state |
| `ResizeObserver` | useEffect with cleanup |
| `IntersectionObserver` | useEffect with cleanup |
| `WebSocket` | useEffect with cleanup |
| `requestAnimationFrame` | useEffect with cleanup |

**Server Component vs Client Component:**

```tsx
// Server Component - NO browser APIs
// app/page.tsx (default is Server Component)
export default async function Page() {
  // Can use: fetch, fs, database
  // Cannot use: window, document, localStorage, hooks

  const data = await fetch('https://api.example.com/data');
  return <div>{data.title}</div>;
}

// Client Component - HAS browser APIs (after hydration)
// components/ClientComponent.tsx
'use client'

import { useState, useEffect } from 'react';

export function ClientComponent() {
  // Can use: hooks, browser APIs (in useEffect)
  // Cannot use: async component, fs, direct database

  const [width, setWidth] = useState(0);

  useEffect(() => {
    setWidth(window.innerWidth);
  }, []);

  return <div>Width: {width}</div>;
}
```

**Environment detection:**

```typescript
// lib/env.ts
export const isServer = typeof window === 'undefined';
export const isClient = !isServer;

export const isBrowser = () => typeof window !== 'undefined';

export const safeWindow = isClient ? window : undefined;
export const safeDocument = isClient ? document : undefined;
export const safeLocalStorage = isClient ? localStorage : undefined;
```

**Angular Universal comparison:**

```typescript
// Angular Universal
import { isPlatformBrowser } from '@angular/common';
import { PLATFORM_ID } from '@angular/core';

constructor(@Inject(PLATFORM_ID) private platformId: Object) {}

ngOnInit() {
  if (isPlatformBrowser(this.platformId)) {
    // Safe to use browser APIs
  }
}

// Next.js
useEffect(() => {
  // Safe to use browser APIs
}, []);
```
