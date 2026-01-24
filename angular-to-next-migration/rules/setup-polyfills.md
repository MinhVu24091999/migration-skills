---
title: Remove zone.js and polyfills.ts
impact: CRITICAL
impactDescription: Zone.js not used in React
tags: setup, polyfills, zone-js, migration
---

## Remove zone.js and polyfills.ts

Angular uses Zone.js for change detection. React uses a different reactivity model and doesn't need Zone.js or Angular's polyfills.

**Angular polyfills.ts (before):**

```typescript
// src/polyfills.ts
import 'zone.js';  // Required for Angular

// Optional polyfills
import 'core-js/es/reflect';
import 'core-js/stable/reflect';
import 'core-js/features/reflect';

// For IE11 support (if needed)
import 'classlist.js';
import 'web-animations-js';
```

**Angular main.ts (before):**

```typescript
// src/main.ts
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app/app.module';

platformBrowserDynamic()
  .bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

**Next.js (after):**

No equivalent files needed. Delete both `polyfills.ts` and `main.ts`.

**Files to delete:**

```
src/polyfills.ts
src/main.ts
src/test.ts
```

**Why Zone.js is not needed:**

| Angular (Zone.js) | React |
|-------------------|-------|
| Automatic change detection | Explicit state updates |
| Patches async APIs globally | No global patching |
| `zone.js` required at runtime | No runtime dependency |
| Detects when to re-render | Re-renders on setState/props change |

**React's reactivity model:**

```tsx
'use client'

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)

  // React knows to re-render because setCount was called
  // No Zone.js needed to detect changes
  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  )
}
```

**If you need polyfills for older browsers:**

```tsx
// app/layout.tsx
import 'core-js/stable' // Only if supporting very old browsers
```

**Note:** Modern browsers supported by Next.js don't typically need polyfills. Next.js handles necessary transpilation automatically.
