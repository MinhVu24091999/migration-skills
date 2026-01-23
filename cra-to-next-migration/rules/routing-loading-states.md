---
title: Add loading.tsx for Suspense
impact: HIGH
impactDescription: Built-in loading UI support
tags: routing, loading, suspense
---

## Add loading.tsx for Suspense

CRA requires manual loading states. Next.js provides automatic loading UI via `loading.tsx` files.

**CRA Manual Loading (before):**

```tsx
// src/pages/Dashboard.tsx
import { useState, useEffect } from 'react'

export default function Dashboard() {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetchDashboardData()
      .then(setData)
      .finally(() => setLoading(false))
  }, [])

  if (loading) {
    return <LoadingSpinner />
  }

  return <DashboardContent data={data} />
}
```

**Next.js App Router (after):**

```
app/dashboard/
├── layout.tsx
├── loading.tsx    # Automatic loading UI
└── page.tsx
```

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <LoadingSpinner />
}

// app/dashboard/page.tsx
// Server Component - can be async!
export default async function Dashboard() {
  const data = await fetchDashboardData() // No loading state needed
  return <DashboardContent data={data} />
}
```

**How it works:**
- `loading.tsx` creates a Suspense boundary
- Shown automatically while `page.tsx` loads
- Can be placed at any level for different loading UIs

**With Suspense for partial loading:**

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<ChartSkeleton />}>
        <Charts />
      </Suspense>
      <Suspense fallback={<TableSkeleton />}>
        <DataTable />
      </Suspense>
    </div>
  )
}
```
