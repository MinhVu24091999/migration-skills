---
title: catchError to try-catch/error.tsx
impact: HIGH
impactDescription: Error handling pattern transformation
tags: data-fetching, error-handling, catchError, error-boundary
---

## catchError to try-catch/error.tsx

Angular uses RxJS `catchError` operator for handling HTTP errors in Observable streams. Next.js uses a combination of try-catch blocks, error.tsx boundaries, and the `notFound()` function for comprehensive error handling at different levels.

**Angular catchError (before):**

```typescript
// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users').pipe(
      catchError(this.handleError<User[]>('getUsers', []))
    );
  }

  getUserById(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 404) {
          return throwError(() => new Error('User not found'));
        }
        return throwError(() => new Error('Failed to fetch user'));
      })
    );
  }

  createUser(user: Partial<User>): Observable<User> {
    return this.http.post<User>('/api/users', user).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 400) {
          return throwError(() => new Error(error.error.message));
        }
        if (error.status === 409) {
          return throwError(() => new Error('User already exists'));
        }
        return throwError(() => new Error('Failed to create user'));
      })
    );
  }

  private handleError<T>(operation = 'operation', result?: T) {
    return (error: HttpErrorResponse): Observable<T> => {
      console.error(`${operation} failed:`, error);

      // Return safe default value
      return of(result as T);
    };
  }
}

// user-list.component.ts
@Component({
  selector: 'app-user-list',
  template: `
    <div *ngIf="error" class="error-banner">
      <p>{{ error }}</p>
      <button (click)="retry()">Retry</button>
    </div>
    <ul *ngIf="!error">
      <li *ngFor="let user of users">{{ user.name }}</li>
    </ul>
  `
})
export class UserListComponent implements OnInit {
  users: User[] = [];
  error: string | null = null;

  constructor(private userService: UserService) {}

  ngOnInit(): void {
    this.loadUsers();
  }

  loadUsers(): void {
    this.error = null;
    this.userService.getUsers().subscribe({
      next: (users) => this.users = users,
      error: (err) => this.error = err.message
    });
  }

  retry(): void {
    this.loadUsers();
  }
}

// HTTP Interceptor for global error handling
@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  constructor(private router: Router) {}

  intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(request).pipe(
      catchError((error: HttpErrorResponse) => {
        if (error.status === 401) {
          this.router.navigate(['/login']);
        }
        if (error.status === 403) {
          this.router.navigate(['/forbidden']);
        }
        if (error.status >= 500) {
          // Log to error service
          console.error('Server error:', error);
        }
        return throwError(() => error);
      })
    );
  }
}
```

**Next.js try-catch/error.tsx (after):**

```tsx
// app/users/error.tsx - Route-level error boundary
'use client'

import { useEffect } from 'react';

interface Props {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function UsersError({ error, reset }: Props) {
  useEffect(() => {
    // Log error to error reporting service
    console.error('Users page error:', error);
  }, [error]);

  return (
    <div className="error-banner">
      <h2>Something went wrong!</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

```tsx
// app/global-error.tsx - Global error boundary
'use client'

interface Props {
  error: Error & { digest?: string };
  reset: () => void;
}

export default function GlobalError({ error, reset }: Props) {
  return (
    <html>
      <body>
        <div className="error-page">
          <h1>Something went wrong!</h1>
          <p>An unexpected error occurred.</p>
          <button onClick={reset}>Try again</button>
        </div>
      </body>
    </html>
  );
}
```

```typescript
// lib/api-error.ts - Custom error class
export class ApiError extends Error {
  constructor(
    message: string,
    public status: number,
    public code?: string
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

// lib/users.ts - Data fetching with error handling
export async function getUsers(): Promise<User[]> {
  const response = await fetch(`${process.env.API_URL}/api/users`, {
    next: { revalidate: 60 },
  });

  if (!response.ok) {
    if (response.status === 401) {
      throw new ApiError('Unauthorized', 401);
    }
    if (response.status >= 500) {
      throw new ApiError('Server error', response.status);
    }
    throw new ApiError('Failed to fetch users', response.status);
  }

  return response.json();
}

export async function getUserById(id: string): Promise<User | null> {
  const response = await fetch(`${process.env.API_URL}/api/users/${id}`);

  if (!response.ok) {
    if (response.status === 404) {
      return null; // Return null for not found
    }
    throw new ApiError('Failed to fetch user', response.status);
  }

  return response.json();
}

export async function createUser(user: Partial<User>): Promise<User> {
  const response = await fetch(`${process.env.API_URL}/api/users`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user),
  });

  if (!response.ok) {
    const errorData = await response.json().catch(() => ({}));

    if (response.status === 400) {
      throw new ApiError(errorData.message || 'Invalid data', 400);
    }
    if (response.status === 409) {
      throw new ApiError('User already exists', 409);
    }
    throw new ApiError('Failed to create user', response.status);
  }

  return response.json();
}
```

```tsx
// app/users/page.tsx - Server Component with error handling
import { getUsers } from '@/lib/users';

export default async function UsersPage() {
  // Errors thrown here are caught by error.tsx
  const users = await getUsers();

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
// app/users/[id]/page.tsx - Using notFound() for 404
import { getUserById } from '@/lib/users';
import { notFound } from 'next/navigation';

interface Props {
  params: Promise<{ id: string }>;
}

export default async function UserPage({ params }: Props) {
  const { id } = await params;
  const user = await getUserById(id);

  if (!user) {
    notFound(); // Renders not-found.tsx
  }

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

```tsx
// app/users/[id]/not-found.tsx - Custom 404 page
export default function UserNotFound() {
  return (
    <div className="not-found">
      <h2>User Not Found</h2>
      <p>The user you are looking for does not exist.</p>
      <a href="/users">Back to Users</a>
    </div>
  );
}
```

**Server Action error handling:**

```typescript
// app/actions/user-actions.ts
'use server'

import { ApiError } from '@/lib/api-error';

export type ActionState = {
  success?: boolean;
  error?: string;
  fieldErrors?: Record<string, string[]>;
} | null;

export async function createUserAction(
  prevState: ActionState,
  formData: FormData
): Promise<ActionState> {
  try {
    const userData = {
      name: formData.get('name') as string,
      email: formData.get('email') as string,
    };

    const user = await createUser(userData);

    return { success: true };
  } catch (error) {
    if (error instanceof ApiError) {
      if (error.status === 400) {
        return {
          error: error.message,
          fieldErrors: { email: ['Invalid email format'] },
        };
      }
      if (error.status === 409) {
        return { error: 'A user with this email already exists' };
      }
    }

    // Log unexpected errors
    console.error('Create user error:', error);
    return { error: 'An unexpected error occurred' };
  }
}
```

**Client Component error handling:**

```tsx
// components/UserList.tsx
'use client'

import { useState, useEffect } from 'react';

export function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  const [error, setError] = useState<string | null>(null);
  const [loading, setLoading] = useState(true);

  const loadUsers = async () => {
    setError(null);
    setLoading(true);

    try {
      const response = await fetch('/api/users');

      if (!response.ok) {
        throw new Error('Failed to fetch users');
      }

      const data = await response.json();
      setUsers(data);
    } catch (err) {
      setError(err instanceof Error ? err.message : 'An error occurred');
    } finally {
      setLoading(false);
    }
  };

  useEffect(() => {
    loadUsers();
  }, []);

  if (loading) return <div>Loading...</div>;

  if (error) {
    return (
      <div className="error-banner">
        <p>{error}</p>
        <button onClick={loadUsers}>Retry</button>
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

**Middleware for authentication errors:**

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token');

  // Redirect to login if not authenticated
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/profile/:path*'],
};
```

**Mapping:**

| Angular catchError | Next.js Error Handling |
|-------------------|----------------------|
| `catchError()` operator | `try-catch` block |
| `throwError()` | `throw new Error()` |
| Error in subscribe | Error thrown to error.tsx |
| `HttpErrorResponse` | Custom `ApiError` class |
| Global error interceptor | `middleware.ts` or `global-error.tsx` |
| Component error state | `error.tsx` boundary |
| `of(defaultValue)` | Return default in catch |
| 404 handling | `notFound()` + `not-found.tsx` |
| `error.status` check | `response.status` check |
| `router.navigate()` on error | `redirect()` or middleware |
