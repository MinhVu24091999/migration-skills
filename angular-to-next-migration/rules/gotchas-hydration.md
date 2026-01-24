---
title: SSR Hydration Mismatches
impact: HIGH
impactDescription: Server and client HTML must match
tags: gotchas, hydration, ssr, debugging
---

## SSR Hydration Mismatches

Angular Universal has similar issues, but Next.js hydration errors are more common due to the default SSR. Client and server rendered HTML must match exactly.

**What causes hydration mismatches:**

```tsx
// Problem 1: Using browser-only APIs during render
'use client'

function BadComponent() {
  // ERROR: window doesn't exist on server
  const width = window.innerWidth;

  return <div>Width: {width}</div>;
}

// Fix: Check for browser or use useEffect
function GoodComponent() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    setWidth(window.innerWidth);
  }, []);

  return <div>Width: {width}</div>;
}

// Problem 2: Using Date/time that differs server vs client
function BadTimestamp() {
  // Server time !== Client time
  return <span>{new Date().toLocaleString()}</span>;
}

// Fix: Render on client only
function GoodTimestamp() {
  const [time, setTime] = useState<string | null>(null);

  useEffect(() => {
    setTime(new Date().toLocaleString());
  }, []);

  // Show nothing or placeholder until client renders
  if (!time) return <span>Loading...</span>;
  return <span>{time}</span>;
}

// Problem 3: Random values
function BadRandom() {
  // Different on server vs client
  return <div>ID: {Math.random()}</div>;
}

// Fix: Use useId() for stable IDs
import { useId } from 'react';

function GoodRandom() {
  const id = useId();
  return <div>ID: {id}</div>;
}

// Problem 4: Conditional rendering based on auth
function BadAuthCheck() {
  // localStorage not available on server
  const isLoggedIn = localStorage.getItem('token');

  return isLoggedIn ? <Dashboard /> : <Login />;
}

// Fix: Use state and effect
function GoodAuthCheck() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    setIsLoggedIn(!!localStorage.getItem('token'));
    setIsLoading(false);
  }, []);

  if (isLoading) return <LoadingSkeleton />;
  return isLoggedIn ? <Dashboard /> : <Login />;
}
```

**Common mismatch scenarios:**

```tsx
// Problem 5: Third-party scripts that modify DOM
function BadThirdParty() {
  return (
    <div>
      {/* External script adds content, causing mismatch */}
      <div id="chat-widget"></div>
    </div>
  );
}

// Fix: Render container only on client
function GoodThirdParty() {
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true);
  }, []);

  if (!mounted) return null;
  return <div id="chat-widget"></div>;
}

// Problem 6: Browser extensions modify DOM
// Not much you can do, but suppressHydrationWarning can help

// Problem 7: Different data on server vs client
function BadData() {
  // If API returns different data on server vs client
  const data = useSWR('/api/data');
  return <div>{data?.value}</div>;
}

// Fix: Use consistent data fetching or Suspense
async function GoodData() {
  // Server Component - fetches once on server
  const data = await fetch('/api/data').then(r => r.json());
  return <div>{data.value}</div>;
}
```

**Debugging hydration errors:**

```tsx
// Next.js shows helpful error messages:
// "Text content does not match server-rendered HTML"
// "Expected server HTML to contain a matching <div> in <div>"

// Use suppressHydrationWarning for intentional mismatches
function IntentionalMismatch() {
  return (
    <time
      dateTime={new Date().toISOString()}
      suppressHydrationWarning
    >
      {new Date().toLocaleString()}
    </time>
  );
}

// Use dynamic import with ssr: false for client-only components
import dynamic from 'next/dynamic';

const ClientOnlyComponent = dynamic(
  () => import('./ClientOnlyComponent'),
  { ssr: false }
);

function Page() {
  return (
    <div>
      <ServerContent />
      <ClientOnlyComponent /> {/* Won't cause hydration mismatch */}
    </div>
  );
}
```

**Pattern: useHasMounted hook:**

```tsx
// hooks/useHasMounted.ts
import { useState, useEffect } from 'react';

export function useHasMounted() {
  const [hasMounted, setHasMounted] = useState(false);

  useEffect(() => {
    setHasMounted(true);
  }, []);

  return hasMounted;
}

// Usage
function Component() {
  const hasMounted = useHasMounted();

  // Render placeholder on server, real content on client
  if (!hasMounted) {
    return <div className="skeleton" />;
  }

  return <div>{window.innerWidth}</div>;
}
```

**Comparison with Angular Universal:**

| Angular Universal | Next.js |
|------------------|---------|
| TransferState | Server Components (no transfer needed) |
| isPlatformBrowser() | useEffect or dynamic import |
| PLATFORM_ID injection | typeof window check |
| State transfer API | Automatic with RSC |
| Manual hydration | Automatic |

**Best practices:**

1. **Avoid browser APIs during render** - Use useEffect
2. **Don't use random values** - Use useId()
3. **Be careful with dates/times** - Render on client
4. **Use Server Components when possible** - No hydration needed
5. **Use dynamic() with ssr: false** - For client-only libs
6. **Test in production mode** - Development can hide issues

```bash
# Test for hydration issues
npm run build && npm run start
# Check browser console for hydration errors
```
