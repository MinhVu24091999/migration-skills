---
title: Loading observables to loading.tsx
impact: HIGH
impactDescription: Loading state management transformation
tags: data-fetching, loading, suspense, async
---

## Loading observables to loading.tsx

Angular typically manages loading states through component properties and BehaviorSubjects. Next.js leverages React's Suspense with special `loading.tsx` files for automatic loading UI, providing a more declarative approach to loading states.

**Angular loading observables (before):**

```typescript
// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  private loadingSubject = new BehaviorSubject<boolean>(false);
  loading$ = this.loadingSubject.asObservable();

  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    this.loadingSubject.next(true);
    return this.http.get<User[]>('/api/users').pipe(
      finalize(() => this.loadingSubject.next(false))
    );
  }
}

// loading.service.ts - Global loading state
@Injectable({ providedIn: 'root' })
export class LoadingService {
  private loadingCount = 0;
  private loadingSubject = new BehaviorSubject<boolean>(false);
  loading$ = this.loadingSubject.asObservable();

  show(): void {
    this.loadingCount++;
    this.loadingSubject.next(true);
  }

  hide(): void {
    this.loadingCount = Math.max(0, this.loadingCount - 1);
    if (this.loadingCount === 0) {
      this.loadingSubject.next(false);
    }
  }
}

// loading.interceptor.ts
@Injectable()
export class LoadingInterceptor implements HttpInterceptor {
  constructor(private loadingService: LoadingService) {}

  intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    this.loadingService.show();
    return next.handle(request).pipe(
      finalize(() => this.loadingService.hide())
    );
  }
}

// user-list.component.ts
@Component({
  selector: 'app-user-list',
  template: `
    <div *ngIf="loading" class="loading-spinner">
      <mat-spinner></mat-spinner>
      <p>Loading users...</p>
    </div>

    <div *ngIf="!loading && users.length === 0" class="empty-state">
      <p>No users found</p>
    </div>

    <ul *ngIf="!loading && users.length > 0">
      <li *ngFor="let user of users">{{ user.name }}</li>
    </ul>
  `
})
export class UserListComponent implements OnInit, OnDestroy {
  users: User[] = [];
  loading = true;
  private subscription = new Subscription();

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.subscription.add(
      this.userService.getUsers().subscribe({
        next: (users) => {
          this.users = users;
          this.loading = false;
        },
        error: () => {
          this.loading = false;
        }
      })
    );
  }

  ngOnDestroy(): void {
    this.subscription.unsubscribe();
  }
}

// app.component.ts - Global loading indicator
@Component({
  selector: 'app-root',
  template: `
    <div *ngIf="loading$ | async" class="global-loading">
      <div class="loading-overlay"></div>
      <mat-spinner></mat-spinner>
    </div>
    <router-outlet></router-outlet>
  `
})
export class AppComponent {
  loading$: Observable<boolean>;

  constructor(private loadingService: LoadingService) {
    this.loading$ = this.loadingService.loading$;
  }
}

// dashboard.component.ts - Multiple loading states
@Component({
  selector: 'app-dashboard',
  template: `
    <div class="dashboard">
      <section class="stats">
        <div *ngIf="statsLoading" class="skeleton stats-skeleton"></div>
        <app-stats *ngIf="!statsLoading" [data]="stats"></app-stats>
      </section>

      <section class="users">
        <div *ngIf="usersLoading" class="skeleton users-skeleton"></div>
        <app-user-list *ngIf="!usersLoading" [users]="users"></app-user-list>
      </section>

      <section class="activity">
        <div *ngIf="activityLoading" class="skeleton activity-skeleton"></div>
        <app-activity *ngIf="!activityLoading" [items]="activity"></app-activity>
      </section>
    </div>
  `
})
export class DashboardComponent implements OnInit {
  stats: Stats | null = null;
  users: User[] = [];
  activity: Activity[] = [];

  statsLoading = true;
  usersLoading = true;
  activityLoading = true;

  constructor(private dashboardService: DashboardService) {}

  ngOnInit(): void {
    this.dashboardService.getStats().subscribe(stats => {
      this.stats = stats;
      this.statsLoading = false;
    });

    this.dashboardService.getUsers().subscribe(users => {
      this.users = users;
      this.usersLoading = false;
    });

    this.dashboardService.getActivity().subscribe(activity => {
      this.activity = activity;
      this.activityLoading = false;
    });
  }
}
```

**Next.js loading.tsx (after):**

```tsx
// app/users/loading.tsx - Route-level loading state
export default function UsersLoading() {
  return (
    <div className="loading-spinner">
      <div className="spinner" />
      <p>Loading users...</p>
    </div>
  );
}

// app/users/page.tsx - Server Component (automatic Suspense)
import { getUsers } from '@/lib/users';

export default async function UsersPage() {
  // This triggers loading.tsx while fetching
  const users = await getUsers();

  if (users.length === 0) {
    return (
      <div className="empty-state">
        <p>No users found</p>
      </div>
    );
  }

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

```tsx
// app/layout.tsx - Global loading with NavigationProgress
import { NavigationProgress } from '@/components/NavigationProgress';

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>
        <NavigationProgress />
        {children}
      </body>
    </html>
  );
}
```

```tsx
// components/NavigationProgress.tsx
'use client'

import { useEffect, useState } from 'react';
import { usePathname, useSearchParams } from 'next/navigation';

export function NavigationProgress() {
  const pathname = usePathname();
  const searchParams = useSearchParams();
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    setLoading(false);
  }, [pathname, searchParams]);

  // Note: Detecting navigation start requires additional setup
  // Consider using nprogress or a similar library

  if (!loading) return null;

  return (
    <div className="global-loading">
      <div className="loading-overlay" />
      <div className="spinner" />
    </div>
  );
}
```

**Streaming with Suspense boundaries:**

```tsx
// app/dashboard/page.tsx - Multiple independent loading states
import { Suspense } from 'react';
import { StatsSection } from '@/components/StatsSection';
import { UsersSection } from '@/components/UsersSection';
import { ActivitySection } from '@/components/ActivitySection';
import { StatsSkeleton, UsersSkeleton, ActivitySkeleton } from '@/components/Skeletons';

export default function DashboardPage() {
  return (
    <div className="dashboard">
      <section className="stats">
        <Suspense fallback={<StatsSkeleton />}>
          <StatsSection />
        </Suspense>
      </section>

      <section className="users">
        <Suspense fallback={<UsersSkeleton />}>
          <UsersSection />
        </Suspense>
      </section>

      <section className="activity">
        <Suspense fallback={<ActivitySkeleton />}>
          <ActivitySection />
        </Suspense>
      </section>
    </div>
  );
}
```

```tsx
// components/StatsSection.tsx - Async Server Component
import { getStats } from '@/lib/dashboard';

export async function StatsSection() {
  const stats = await getStats();
  return <StatsCard data={stats} />;
}

// components/UsersSection.tsx
import { getUsers } from '@/lib/users';

export async function UsersSection() {
  const users = await getUsers();
  return <UserList users={users} />;
}

// components/ActivitySection.tsx
import { getActivity } from '@/lib/activity';

export async function ActivitySection() {
  const activity = await getActivity();
  return <ActivityFeed items={activity} />;
}
```

```tsx
// components/Skeletons.tsx
export function StatsSkeleton() {
  return (
    <div className="skeleton stats-skeleton">
      <div className="skeleton-line w-1/2" />
      <div className="skeleton-line w-3/4" />
    </div>
  );
}

export function UsersSkeleton() {
  return (
    <div className="skeleton users-skeleton">
      {[1, 2, 3].map(i => (
        <div key={i} className="skeleton-item">
          <div className="skeleton-avatar" />
          <div className="skeleton-line" />
        </div>
      ))}
    </div>
  );
}

export function ActivitySkeleton() {
  return (
    <div className="skeleton activity-skeleton">
      {[1, 2, 3, 4, 5].map(i => (
        <div key={i} className="skeleton-line" />
      ))}
    </div>
  );
}
```

**Client Component loading states:**

```tsx
// components/SearchResults.tsx
'use client'

import { useState, useTransition } from 'react';
import { searchUsers } from '@/app/actions/search-actions';

export function SearchResults() {
  const [results, setResults] = useState<User[]>([]);
  const [isPending, startTransition] = useTransition();

  const handleSearch = (query: string) => {
    startTransition(async () => {
      const users = await searchUsers(query);
      setResults(users);
    });
  };

  return (
    <div>
      <input
        type="search"
        onChange={(e) => handleSearch(e.target.value)}
        placeholder="Search users..."
      />

      {isPending ? (
        <div className="loading-spinner">Searching...</div>
      ) : (
        <ul>
          {results.map(user => (
            <li key={user.id}>{user.name}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

**Loading states with useActionState:**

```tsx
// components/CreateUserForm.tsx
'use client'

import { useActionState } from 'react';
import { createUser } from '@/app/actions/user-actions';

export function CreateUserForm() {
  const [state, formAction, isPending] = useActionState(createUser, null);

  return (
    <form action={formAction}>
      <input name="name" placeholder="Name" disabled={isPending} />
      <input name="email" type="email" placeholder="Email" disabled={isPending} />

      <button type="submit" disabled={isPending}>
        {isPending ? (
          <>
            <span className="spinner" />
            Creating...
          </>
        ) : (
          'Create User'
        )}
      </button>
    </form>
  );
}
```

**Mapping:**

| Angular Loading | Next.js Loading |
|----------------|-----------------|
| `loading = true` property | `loading.tsx` file |
| `BehaviorSubject<boolean>` | `Suspense` boundary |
| `loading$ \| async` | `<Suspense fallback={...}>` |
| `finalize()` operator | Automatic with async component |
| Loading interceptor | `loading.tsx` for routes |
| `*ngIf="loading"` | Suspense fallback |
| `*ngIf="!loading"` | Async component content |
| Multiple loading flags | Multiple Suspense boundaries |
| Skeleton components | Same pattern, in fallback |
| Button loading state | `useTransition` / `useActionState` |
