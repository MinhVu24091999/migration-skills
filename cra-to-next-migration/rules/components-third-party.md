---
title: Wrap Third-Party Client Components
impact: MEDIUM
impactDescription: Handle external library components
tags: components, third-party, libraries
---

## Wrap Third-Party Client Components

Many third-party libraries export Client Components that need `'use client'`. Create wrapper components to use them in Server Components.

**CRA Pattern (before):**

```tsx
// Direct import works - everything is client
import { Carousel } from 'some-carousel-library'
import { DatePicker } from 'some-datepicker'

export default function Page() {
  return (
    <div>
      <Carousel items={items} />
      <DatePicker onChange={handleChange} />
    </div>
  )
}
```

**Next.js Pattern (after):**

```tsx
// components/Carousel.tsx
'use client'

// Re-export with 'use client' directive
export { Carousel } from 'some-carousel-library'

// Or create a wrapper with custom props
import { Carousel as BaseCarousel } from 'some-carousel-library'

export function Carousel(props) {
  return <BaseCarousel {...props} />
}
```

```tsx
// app/page.tsx (Server Component)
import { Carousel } from '@/components/Carousel'

export default async function Page() {
  const items = await fetchItems()

  return (
    <div>
      <Carousel items={items} />
    </div>
  )
}
```

**Pattern for multiple components:**

```tsx
// components/ui/index.tsx
'use client'

// Re-export all client components from one file
export { Carousel } from 'some-carousel-library'
export { DatePicker } from 'some-datepicker'
export { Select, Dropdown } from 'some-ui-library'
```

**Check if library supports Server Components:**

Some modern libraries export separate client/server entry points:

```tsx
// Some libraries have RSC support
import { ServerSafeComponent } from 'modern-library' // Works in Server Components
import { ClientComponent } from 'modern-library/client' // Needs 'use client'
```

Always check the library's documentation for Next.js App Router compatibility.
