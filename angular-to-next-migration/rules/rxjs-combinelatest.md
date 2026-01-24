---
title: combineLatest to Promise.all
impact: HIGH
impactDescription: Parallel async operations
tags: rxjs, combinelatest, promise-all, parallel
---

## combineLatest to Promise.all

RxJS `combineLatest` combines multiple streams. For one-time parallel fetches, use `Promise.all`.

**Angular combineLatest (before):**

```typescript
// Combining multiple observables
@Component({ ... })
export class DashboardComponent implements OnInit {
  vm$: Observable<DashboardViewModel>;

  constructor(
    private userService: UserService,
    private orderService: OrderService,
    private statsService: StatsService
  ) {}

  ngOnInit(): void {
    this.vm$ = combineLatest([
      this.userService.getCurrentUser(),
      this.orderService.getRecentOrders(),
      this.statsService.getDashboardStats()
    ]).pipe(
      map(([user, orders, stats]) => ({
        user,
        orders,
        stats,
        totalRevenue: orders.reduce((sum, o) => sum + o.total, 0)
      }))
    );
  }
}

// Template
// <div *ngIf="vm$ | async as vm">
//   <h1>Welcome, {{ vm.user.name }}</h1>
//   <p>Orders: {{ vm.orders.length }}</p>
//   <p>Revenue: {{ vm.totalRevenue }}</p>
// </div>

// With loading state
@Component({ ... })
export class DataComponent implements OnInit {
  loading$ = new BehaviorSubject<boolean>(true);
  data$: Observable<CombinedData>;

  ngOnInit(): void {
    this.data$ = combineLatest([
      this.serviceA.getData(),
      this.serviceB.getData(),
      this.serviceC.getData()
    ]).pipe(
      tap(() => this.loading$.next(false)),
      map(([a, b, c]) => ({ a, b, c })),
      catchError(err => {
        this.loading$.next(false);
        return throwError(err);
      })
    );
  }
}
```

**Next.js Promise.all (after):**

**Server Component (parallel await):**

```tsx
// app/dashboard/page.tsx
import { getCurrentUser } from '@/lib/user-service'
import { getRecentOrders } from '@/lib/order-service'
import { getDashboardStats } from '@/lib/stats-service'

export default async function DashboardPage() {
  // Parallel fetch with Promise.all
  const [user, orders, stats] = await Promise.all([
    getCurrentUser(),
    getRecentOrders(),
    getDashboardStats(),
  ])

  const totalRevenue = orders.reduce((sum, o) => sum + o.total, 0)

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <p>Orders: {orders.length}</p>
      <p>Revenue: ${totalRevenue}</p>
      <StatsDisplay stats={stats} />
    </div>
  )
}
```

**Client Component:**

```tsx
// components/Dashboard.tsx
'use client'

import { useState, useEffect } from 'react'
import { getCurrentUser } from '@/lib/user-service'
import { getRecentOrders } from '@/lib/order-service'
import { getDashboardStats } from '@/lib/stats-service'

interface DashboardData {
  user: User
  orders: Order[]
  stats: Stats
}

export default function Dashboard() {
  const [data, setData] = useState<DashboardData | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    async function fetchDashboardData() {
      try {
        const [user, orders, stats] = await Promise.all([
          getCurrentUser(),
          getRecentOrders(),
          getDashboardStats(),
        ])

        setData({ user, orders, stats })
      } catch (err) {
        setError(err as Error)
      } finally {
        setLoading(false)
      }
    }

    fetchDashboardData()
  }, [])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error.message}</div>
  if (!data) return null

  const totalRevenue = data.orders.reduce((sum, o) => sum + o.total, 0)

  return (
    <div>
      <h1>Welcome, {data.user.name}</h1>
      <p>Orders: {data.orders.length}</p>
      <p>Revenue: ${totalRevenue}</p>
    </div>
  )
}
```

**With Suspense for streaming:**

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'

export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<UserSkeleton />}>
        <UserSection />
      </Suspense>
      <Suspense fallback={<OrdersSkeleton />}>
        <OrdersSection />
      </Suspense>
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>
    </div>
  )
}

async function UserSection() {
  const user = await getCurrentUser()
  return <div>Welcome, {user.name}</div>
}

async function OrdersSection() {
  const orders = await getRecentOrders()
  return <div>Orders: {orders.length}</div>
}
```

**Promise.allSettled for partial failures:**

```typescript
// When some requests can fail without breaking others
async function fetchWithPartialFailures() {
  const results = await Promise.allSettled([
    getUsers(),
    getOrders(),
    getStats(),
  ])

  return {
    users: results[0].status === 'fulfilled' ? results[0].value : [],
    orders: results[1].status === 'fulfilled' ? results[1].value : [],
    stats: results[2].status === 'fulfilled' ? results[2].value : null,
  }
}
```

**Mapping:**

| RxJS | JavaScript |
|------|------------|
| `combineLatest([a$, b$])` | `Promise.all([a(), b()])` |
| `forkJoin([a$, b$])` | `Promise.all([a(), b()])` |
| Continuous updates | One-time fetch (refetch to update) |
| `catchError` | `try/catch` or `Promise.allSettled` |
| `map(([a,b]) => ...)` | Destructure result array |
