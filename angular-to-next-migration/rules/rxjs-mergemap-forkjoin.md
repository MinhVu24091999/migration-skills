---
title: mergeMap/forkJoin to Parallel Fetches
impact: MEDIUM
impactDescription: Concurrent request patterns
tags: rxjs, mergemap, forkjoin, parallel
---

## mergeMap/forkJoin to Parallel Fetches

RxJS `mergeMap` and `forkJoin` handle parallel operations. Use `Promise.all` or `Promise.allSettled` in JavaScript.

**Angular mergeMap/forkJoin (before):**

```typescript
// forkJoin - wait for all to complete
@Component({ ... })
export class ReportComponent implements OnInit {
  report: Report | null = null;

  constructor(private reportService: ReportService) {}

  ngOnInit(): void {
    forkJoin({
      sales: this.reportService.getSalesData(),
      inventory: this.reportService.getInventoryData(),
      customers: this.reportService.getCustomerData()
    }).subscribe(({ sales, inventory, customers }) => {
      this.report = this.buildReport(sales, inventory, customers);
    });
  }
}

// mergeMap - process items in parallel
@Component({ ... })
export class BatchProcessComponent {
  processItems(ids: string[]): Observable<ProcessedItem[]> {
    return from(ids).pipe(
      mergeMap(id => this.processItem(id), 5), // Max 5 concurrent
      toArray()
    );
  }

  processItem(id: string): Observable<ProcessedItem> {
    return this.http.post<ProcessedItem>(`/api/process/${id}`, {});
  }
}

// Nested parallel requests
getOrdersWithDetails(orderIds: string[]): Observable<OrderWithDetails[]> {
  return forkJoin(
    orderIds.map(id =>
      this.getOrder(id).pipe(
        switchMap(order =>
          forkJoin({
            items: this.getOrderItems(id),
            shipping: this.getShippingInfo(id)
          }).pipe(
            map(({ items, shipping }) => ({ ...order, items, shipping }))
          )
        )
      )
    )
  );
}
```

**Next.js Parallel Fetches (after):**

**forkJoin equivalent with Promise.all:**

```tsx
// app/report/page.tsx
import {
  getSalesData,
  getInventoryData,
  getCustomerData,
} from '@/lib/report-service'

export default async function ReportPage() {
  // forkJoin equivalent - all complete together
  const [sales, inventory, customers] = await Promise.all([
    getSalesData(),
    getInventoryData(),
    getCustomerData(),
  ])

  const report = buildReport(sales, inventory, customers)

  return <ReportDisplay report={report} />
}
```

**mergeMap equivalent - parallel processing:**

```typescript
// lib/batch-processor.ts

// Process all items in parallel
export async function processAllItems(ids: string[]): Promise<ProcessedItem[]> {
  return Promise.all(ids.map(id => processItem(id)))
}

// With concurrency limit
export async function processWithLimit(
  ids: string[],
  concurrency = 5
): Promise<ProcessedItem[]> {
  const results: ProcessedItem[] = []

  // Process in batches
  for (let i = 0; i < ids.length; i += concurrency) {
    const batch = ids.slice(i, i + concurrency)
    const batchResults = await Promise.all(
      batch.map(id => processItem(id))
    )
    results.push(...batchResults)
  }

  return results
}

async function processItem(id: string): Promise<ProcessedItem> {
  const response = await fetch(`/api/process/${id}`, { method: 'POST' })
  return response.json()
}
```

**Using p-map for concurrency control:**

```typescript
// npm install p-map
import pMap from 'p-map'

export async function processWithConcurrency(
  ids: string[]
): Promise<ProcessedItem[]> {
  return pMap(ids, processItem, { concurrency: 5 })
}
```

**Nested parallel requests:**

```typescript
// lib/order-service.ts
export async function getOrdersWithDetails(
  orderIds: string[]
): Promise<OrderWithDetails[]> {
  return Promise.all(
    orderIds.map(async (id) => {
      const order = await getOrder(id)

      // Nested parallel requests
      const [items, shipping] = await Promise.all([
        getOrderItems(id),
        getShippingInfo(id),
      ])

      return { ...order, items, shipping }
    })
  )
}
```

**Component usage:**

```tsx
// app/orders/page.tsx
import { getOrdersWithDetails } from '@/lib/order-service'

export default async function OrdersPage() {
  const orderIds = ['1', '2', '3', '4', '5']
  const orders = await getOrdersWithDetails(orderIds)

  return (
    <div>
      {orders.map(order => (
        <OrderCard key={order.id} order={order} />
      ))}
    </div>
  )
}
```

**With error handling:**

```typescript
// Handle partial failures
export async function getOrdersSafe(
  orderIds: string[]
): Promise<(OrderWithDetails | null)[]> {
  const results = await Promise.allSettled(
    orderIds.map(id => getOrderWithDetails(id))
  )

  return results.map(result =>
    result.status === 'fulfilled' ? result.value : null
  )
}
```

**Mapping:**

| RxJS | JavaScript |
|------|------------|
| `forkJoin([a$, b$])` | `Promise.all([a(), b()])` |
| `forkJoin({ a: a$, b: b$ })` | Destructure from `Promise.all` |
| `mergeMap(fn, n)` | `p-map` with concurrency or batching |
| `from(arr).pipe(mergeMap(...))` | `Promise.all(arr.map(...))` |
| Inner `forkJoin` | Nested `Promise.all` |
| Error in any = all fail | Same with `Promise.all` |
| Partial success | `Promise.allSettled` |
