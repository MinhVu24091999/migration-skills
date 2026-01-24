---
title: forkJoin to Promise.all
impact: MEDIUM
impactDescription: Parallel request execution pattern
tags: data-fetching, forkjoin, parallel, promise-all
---

## forkJoin to Promise.all

Angular uses RxJS `forkJoin` to execute multiple HTTP requests in parallel and wait for all to complete. In Next.js, we use JavaScript's native `Promise.all` for the same purpose, often combined with React's Suspense for streaming.

**Angular forkJoin (before):**

```typescript
// dashboard.service.ts
@Injectable({ providedIn: 'root' })
export class DashboardService {
  constructor(private http: HttpClient) {}

  // forkJoin waits for all observables to complete
  getDashboardData(): Observable<DashboardData> {
    return forkJoin({
      users: this.http.get<User[]>('/api/users'),
      stats: this.http.get<Stats>('/api/stats'),
      recentOrders: this.http.get<Order[]>('/api/orders/recent'),
      notifications: this.http.get<Notification[]>('/api/notifications'),
    });
  }

  // With error handling for individual requests
  getDashboardDataSafe(): Observable<Partial<DashboardData>> {
    return forkJoin({
      users: this.http.get<User[]>('/api/users').pipe(
        catchError(() => of([]))
      ),
      stats: this.http.get<Stats>('/api/stats').pipe(
        catchError(() => of(null))
      ),
      recentOrders: this.http.get<Order[]>('/api/orders/recent').pipe(
        catchError(() => of([]))
      ),
    });
  }

  // Sequential requests with concatMap
  getSequentialData(): Observable<CombinedData> {
    return this.http.get<User>('/api/user').pipe(
      concatMap(user =>
        forkJoin({
          user: of(user),
          orders: this.http.get<Order[]>(`/api/users/${user.id}/orders`),
          preferences: this.http.get<Preferences>(`/api/users/${user.id}/preferences`),
        })
      )
    );
  }
}

// dashboard.component.ts
@Component({
  selector: 'app-dashboard',
  template: `
    <div *ngIf="loading" class="loading">Loading dashboard...</div>
    <div *ngIf="!loading && data" class="dashboard">
      <app-stats [stats]="data.stats"></app-stats>
      <app-user-list [users]="data.users"></app-user-list>
      <app-orders [orders]="data.recentOrders"></app-orders>
      <app-notifications [items]="data.notifications"></app-notifications>
    </div>
  `
})
export class DashboardComponent implements OnInit {
  data: DashboardData | null = null;
  loading = true;

  constructor(private dashboardService: DashboardService) {}

  ngOnInit(): void {
    this.dashboardService.getDashboardData().subscribe({
      next: (data) => {
        this.data = data;
        this.loading = false;
      },
      error: (err) => {
        console.error('Failed to load dashboard:', err);
        this.loading = false;
      }
    });
  }
}

// comparison.component.ts - Comparing multiple items
@Component({
  selector: 'app-comparison',
  template: `
    <div *ngIf="products">
      <app-product-card
        *ngFor="let product of products"
        [product]="product">
      </app-product-card>
    </div>
  `
})
export class ComparisonComponent implements OnInit {
  products: Product[] = [];

  constructor(
    private route: ActivatedRoute,
    private productService: ProductService
  ) {}

  ngOnInit(): void {
    const ids = this.route.snapshot.queryParams['ids'].split(',');

    forkJoin(
      ids.map(id => this.productService.getProduct(id))
    ).subscribe(products => {
      this.products = products;
    });
  }
}
```

**Next.js Promise.all (after):**

```typescript
// lib/dashboard.ts
interface DashboardData {
  users: User[];
  stats: Stats;
  recentOrders: Order[];
  notifications: Notification[];
}

// Promise.all for parallel fetching
export async function getDashboardData(): Promise<DashboardData> {
  const [users, stats, recentOrders, notifications] = await Promise.all([
    fetch(`${process.env.API_URL}/api/users`).then(r => r.json()),
    fetch(`${process.env.API_URL}/api/stats`).then(r => r.json()),
    fetch(`${process.env.API_URL}/api/orders/recent`).then(r => r.json()),
    fetch(`${process.env.API_URL}/api/notifications`).then(r => r.json()),
  ]);

  return { users, stats, recentOrders, notifications };
}

// With error handling for individual requests
export async function getDashboardDataSafe(): Promise<Partial<DashboardData>> {
  const results = await Promise.allSettled([
    fetch(`${process.env.API_URL}/api/users`).then(r => r.json()),
    fetch(`${process.env.API_URL}/api/stats`).then(r => r.json()),
    fetch(`${process.env.API_URL}/api/orders/recent`).then(r => r.json()),
  ]);

  return {
    users: results[0].status === 'fulfilled' ? results[0].value : [],
    stats: results[1].status === 'fulfilled' ? results[1].value : null,
    recentOrders: results[2].status === 'fulfilled' ? results[2].value : [],
  };
}

// Named parallel fetching (object style like forkJoin)
export async function getDashboardDataNamed(): Promise<DashboardData> {
  const fetchMap = {
    users: fetch(`${process.env.API_URL}/api/users`).then(r => r.json()),
    stats: fetch(`${process.env.API_URL}/api/stats`).then(r => r.json()),
    recentOrders: fetch(`${process.env.API_URL}/api/orders/recent`).then(r => r.json()),
    notifications: fetch(`${process.env.API_URL}/api/notifications`).then(r => r.json()),
  };

  const entries = Object.entries(fetchMap);
  const results = await Promise.all(entries.map(([_, promise]) => promise));

  return Object.fromEntries(
    entries.map(([key], index) => [key, results[index]])
  ) as DashboardData;
}

// Sequential with dependency (like concatMap)
export async function getSequentialData(): Promise<CombinedData> {
  const user = await fetch(`${process.env.API_URL}/api/user`).then(r => r.json());

  const [orders, preferences] = await Promise.all([
    fetch(`${process.env.API_URL}/api/users/${user.id}/orders`).then(r => r.json()),
    fetch(`${process.env.API_URL}/api/users/${user.id}/preferences`).then(r => r.json()),
  ]);

  return { user, orders, preferences };
}
```

```tsx
// app/dashboard/page.tsx - All data at once
import { getDashboardData } from '@/lib/dashboard';

export default async function DashboardPage() {
  // Fetch all data in parallel
  const { users, stats, recentOrders, notifications } = await getDashboardData();

  return (
    <div className="dashboard">
      <StatsCard stats={stats} />
      <UserList users={users} />
      <OrderList orders={recentOrders} />
      <NotificationList items={notifications} />
    </div>
  );
}
```

**Streaming with independent Suspense boundaries:**

```tsx
// app/dashboard/page.tsx - Progressive loading
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <div className="dashboard">
      {/* Each section loads independently */}
      <Suspense fallback={<StatsSkeleton />}>
        <StatsSection />
      </Suspense>

      <Suspense fallback={<UsersSkeleton />}>
        <UsersSection />
      </Suspense>

      <Suspense fallback={<OrdersSkeleton />}>
        <OrdersSection />
      </Suspense>

      <Suspense fallback={<NotificationsSkeleton />}>
        <NotificationsSection />
      </Suspense>
    </div>
  );
}

// Each section fetches its own data
async function StatsSection() {
  const stats = await getStats();
  return <StatsCard stats={stats} />;
}

async function UsersSection() {
  const users = await getUsers();
  return <UserList users={users} />;
}

async function OrdersSection() {
  const orders = await getRecentOrders();
  return <OrderList orders={orders} />;
}

async function NotificationsSection() {
  const notifications = await getNotifications();
  return <NotificationList items={notifications} />;
}
```

**Comparison page with dynamic parallel requests:**

```tsx
// app/compare/page.tsx
import { getProduct } from '@/lib/products';

interface Props {
  searchParams: Promise<{ ids?: string }>;
}

export default async function ComparePage({ searchParams }: Props) {
  const { ids } = await searchParams;
  const productIds = ids?.split(',') || [];

  // Parallel fetch all products
  const products = await Promise.all(
    productIds.map(id => getProduct(id))
  );

  return (
    <div className="comparison-grid">
      {products.map(product => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
```

**Client Component with parallel requests:**

```tsx
// components/Dashboard.tsx
'use client'

import { useState, useEffect } from 'react';

interface DashboardData {
  users: User[];
  stats: Stats;
  orders: Order[];
}

export function Dashboard() {
  const [data, setData] = useState<DashboardData | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    async function fetchDashboard() {
      try {
        const [users, stats, orders] = await Promise.all([
          fetch('/api/users').then(r => r.json()),
          fetch('/api/stats').then(r => r.json()),
          fetch('/api/orders/recent').then(r => r.json()),
        ]);

        setData({ users, stats, orders });
      } catch (err) {
        setError(err as Error);
      } finally {
        setLoading(false);
      }
    }

    fetchDashboard();
  }, []);

  if (loading) return <div>Loading dashboard...</div>;
  if (error) return <div>Error: {error.message}</div>;
  if (!data) return null;

  return (
    <div className="dashboard">
      <StatsCard stats={data.stats} />
      <UserList users={data.users} />
      <OrderList orders={data.orders} />
    </div>
  );
}
```

**Using React Query for parallel queries:**

```tsx
// components/Dashboard.tsx
'use client'

import { useQueries } from '@tanstack/react-query';

export function Dashboard() {
  const results = useQueries({
    queries: [
      {
        queryKey: ['users'],
        queryFn: () => fetch('/api/users').then(r => r.json()),
      },
      {
        queryKey: ['stats'],
        queryFn: () => fetch('/api/stats').then(r => r.json()),
      },
      {
        queryKey: ['orders'],
        queryFn: () => fetch('/api/orders/recent').then(r => r.json()),
      },
    ],
  });

  const isLoading = results.some(r => r.isLoading);
  const isError = results.some(r => r.isError);

  if (isLoading) return <div>Loading...</div>;
  if (isError) return <div>Error loading data</div>;

  const [usersResult, statsResult, ordersResult] = results;

  return (
    <div className="dashboard">
      <StatsCard stats={statsResult.data} />
      <UserList users={usersResult.data} />
      <OrderList orders={ordersResult.data} />
    </div>
  );
}
```

**Mapping:**

| RxJS forkJoin | JavaScript Promise.all |
|---------------|----------------------|
| `forkJoin([obs1, obs2])` | `Promise.all([p1, p2])` |
| `forkJoin({ a: obs1, b: obs2 })` | Object destructuring pattern |
| `catchError(() => of(default))` | `Promise.allSettled()` |
| `concatMap` for sequential | `await` then `Promise.all` |
| `combineLatest` | Multiple Suspense boundaries |
| Single subscription | Single await |
| Error fails all | Error fails all (use allSettled) |
| `shareReplay` for caching | Fetch deduplication |
