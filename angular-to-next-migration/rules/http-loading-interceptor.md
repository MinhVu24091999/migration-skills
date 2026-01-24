---
title: Migrate Loading Interceptor to React Patterns
impact: MEDIUM
impactDescription: Request-based loading state management
tags: http, interceptors, loading, ui-state
---

## Migrate Loading Interceptor to React Patterns

Convert Angular's loading interceptor that shows/hides a loader during HTTP requests to React state management patterns.

**Angular Pattern (before):**

```typescript
// loading.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class LoadingService {
  private loadingSubject = new BehaviorSubject<boolean>(false);
  private requestCount = 0;

  loading$ = this.loadingSubject.asObservable();

  show() {
    this.requestCount++;
    this.loadingSubject.next(true);
  }

  hide() {
    this.requestCount--;
    if (this.requestCount <= 0) {
      this.requestCount = 0;
      this.loadingSubject.next(false);
    }
  }
}

// loading.interceptor.ts
import { Injectable } from '@angular/core';
import {
  HttpInterceptor,
  HttpRequest,
  HttpHandler,
  HttpEvent
} from '@angular/common/http';
import { Observable } from 'rxjs';
import { finalize } from 'rxjs/operators';
import { LoadingService } from './loading.service';

@Injectable()
export class LoadingInterceptor implements HttpInterceptor {
  constructor(private loadingService: LoadingService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    // Skip loading indicator for specific requests
    if (req.headers.has('X-Skip-Loading')) {
      return next.handle(req);
    }

    this.loadingService.show();

    return next.handle(req).pipe(
      finalize(() => this.loadingService.hide())
    );
  }
}

// app.component.ts
@Component({
  template: `
    <app-loading-spinner *ngIf="loading$ | async"></app-loading-spinner>
    <router-outlet></router-outlet>
  `
})
export class AppComponent {
  loading$ = this.loadingService.loading$;
  constructor(private loadingService: LoadingService) {}
}
```

**Next.js Pattern (after):**

```typescript
// lib/stores/loadingStore.ts
import { create } from 'zustand';

interface LoadingState {
  requestCount: number;
  isLoading: boolean;
  show: () => void;
  hide: () => void;
}

export const useLoadingStore = create<LoadingState>((set, get) => ({
  requestCount: 0,
  isLoading: false,
  show: () => {
    const count = get().requestCount + 1;
    set({ requestCount: count, isLoading: true });
  },
  hide: () => {
    const count = Math.max(0, get().requestCount - 1);
    set({ requestCount: count, isLoading: count > 0 });
  },
}));

// lib/fetch/interceptors/loading.ts
import { useLoadingStore } from '@/lib/stores/loadingStore';

type FetchConfig = RequestInit & {
  skipLoading?: boolean;
};

export const loadingInterceptor = {
  request: (config: FetchConfig): FetchConfig => {
    if (!config.skipLoading && typeof window !== 'undefined') {
      useLoadingStore.getState().show();
    }
    return config;
  },

  response: (response: Response): Response => {
    if (typeof window !== 'undefined') {
      useLoadingStore.getState().hide();
    }
    return response;
  },

  error: (error: Error): never => {
    if (typeof window !== 'undefined') {
      useLoadingStore.getState().hide();
    }
    throw error;
  },
};
```

**Global loading indicator component:**

```typescript
// components/GlobalLoading.tsx
'use client';

import { useLoadingStore } from '@/lib/stores/loadingStore';

export function GlobalLoading() {
  const isLoading = useLoadingStore((state) => state.isLoading);

  if (!isLoading) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/20">
      <div className="animate-spin rounded-full h-12 w-12 border-4 border-blue-500 border-t-transparent" />
    </div>
  );
}

// Using NProgress for route-based loading
// components/NavigationProgress.tsx
'use client';

import { useEffect } from 'react';
import { usePathname, useSearchParams } from 'next/navigation';
import NProgress from 'nprogress';
import 'nprogress/nprogress.css';

export function NavigationProgress() {
  const pathname = usePathname();
  const searchParams = useSearchParams();

  useEffect(() => {
    NProgress.done();
  }, [pathname, searchParams]);

  return null;
}
```

**React Query loading patterns:**

```typescript
// hooks/useLoadingQuery.ts
'use client';

import { useQuery, UseQueryOptions } from '@tanstack/react-query';
import { useEffect } from 'react';
import { useLoadingStore } from '@/lib/stores/loadingStore';

export function useLoadingQuery<T>(
  key: string[],
  fetcher: () => Promise<T>,
  options?: UseQueryOptions<T> & { skipLoading?: boolean }
) {
  const { show, hide } = useLoadingStore();

  const query = useQuery({
    queryKey: key,
    queryFn: fetcher,
    ...options,
  });

  useEffect(() => {
    if (options?.skipLoading) return;

    if (query.isFetching) {
      show();
    } else {
      hide();
    }
  }, [query.isFetching, show, hide, options?.skipLoading]);

  return query;
}

// Usage
function UserProfile({ userId }: { userId: string }) {
  const { data, isLoading } = useLoadingQuery(
    ['user', userId],
    () => apiClient.fetch(`/users/${userId}`),
    { skipLoading: false }
  );

  // Local loading state still available
  if (isLoading) return <Skeleton />;

  return <div>{data?.name}</div>;
}
```

**Using React Suspense for loading:**

```typescript
// app/users/page.tsx
import { Suspense } from 'react';
import { UserList } from '@/components/UserList';
import { LoadingSpinner } from '@/components/LoadingSpinner';

export default function UsersPage() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <UserList />
    </Suspense>
  );
}

// components/UserList.tsx
async function UserList() {
  const users = await fetch('/api/users').then(r => r.json());
  return (
    <ul>
      {users.map((user: User) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

**Next.js loading.tsx convention:**

```typescript
// app/users/loading.tsx
export default function Loading() {
  return (
    <div className="flex items-center justify-center min-h-screen">
      <div className="animate-pulse space-y-4">
        <div className="h-8 bg-gray-200 rounded w-48" />
        <div className="h-4 bg-gray-200 rounded w-64" />
        <div className="h-4 bg-gray-200 rounded w-56" />
      </div>
    </div>
  );
}
```

**Integration in layout:**

```typescript
// app/layout.tsx
import { GlobalLoading } from '@/components/GlobalLoading';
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
        <GlobalLoading />
        {children}
      </body>
    </html>
  );
}
```

| Angular | Next.js |
|---------|---------|
| `LoadingService` | Zustand store |
| `BehaviorSubject` | Zustand state |
| `LoadingInterceptor` | `loadingInterceptor` object |
| `loading$ \| async` | `useLoadingStore` hook |
| `finalize` operator | response/error callbacks |
| `*ngIf` | Conditional rendering |
| Request counting | Request counting in store |
| `X-Skip-Loading` header | `skipLoading` config option |
