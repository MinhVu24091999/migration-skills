---
title: http.post() to Server Actions
impact: HIGH
impactDescription: Form submission and mutation pattern change
tags: data-fetching, post, server-actions, mutations
---

## http.post() to Server Actions

Angular's `http.post()` is typically used for form submissions and data mutations. In Next.js, Server Actions provide a more integrated approach for mutations, with built-in form handling, progressive enhancement, and automatic revalidation.

**Angular http.post() (before):**

```typescript
// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  createUser(userData: CreateUserDto): Observable<User> {
    return this.http.post<User>('/api/users', userData);
  }

  submitForm(formData: FormData): Observable<FormResponse> {
    return this.http.post<FormResponse>('/api/submit', formData);
  }

  login(credentials: LoginCredentials): Observable<AuthResponse> {
    return this.http.post<AuthResponse>('/api/auth/login', credentials);
  }
}

// create-user.component.ts
@Component({
  selector: 'app-create-user',
  template: `
    <form [formGroup]="userForm" (ngSubmit)="onSubmit()">
      <input formControlName="name" placeholder="Name">
      <input formControlName="email" type="email" placeholder="Email">
      <button type="submit" [disabled]="loading">
        {{ loading ? 'Creating...' : 'Create User' }}
      </button>
      <div *ngIf="error" class="error">{{ error }}</div>
    </form>
  `
})
export class CreateUserComponent {
  userForm = new FormGroup({
    name: new FormControl('', Validators.required),
    email: new FormControl('', [Validators.required, Validators.email])
  });
  loading = false;
  error: string | null = null;

  constructor(
    private userService: UserService,
    private router: Router
  ) {}

  onSubmit(): void {
    if (this.userForm.invalid) return;

    this.loading = true;
    this.error = null;

    this.userService.createUser(this.userForm.value).subscribe({
      next: (user) => {
        this.loading = false;
        this.router.navigate(['/users', user.id]);
      },
      error: (err) => {
        this.loading = false;
        this.error = err.message;
      }
    });
  }
}

// login.component.ts
@Component({
  selector: 'app-login',
  template: `
    <form [formGroup]="loginForm" (ngSubmit)="onLogin()">
      <input formControlName="email" type="email" placeholder="Email">
      <input formControlName="password" type="password" placeholder="Password">
      <button type="submit" [disabled]="loading">Login</button>
      <div *ngIf="error" class="error">{{ error }}</div>
    </form>
  `
})
export class LoginComponent {
  loginForm = new FormGroup({
    email: new FormControl(''),
    password: new FormControl('')
  });
  loading = false;
  error: string | null = null;

  constructor(
    private userService: UserService,
    private router: Router
  ) {}

  onLogin(): void {
    this.loading = true;
    this.userService.login(this.loginForm.value).subscribe({
      next: () => this.router.navigate(['/dashboard']),
      error: (err) => {
        this.loading = false;
        this.error = err.message;
      }
    });
  }
}
```

**Next.js Server Actions (after):**

```typescript
// app/actions/user-actions.ts
'use server'

import { revalidatePath, revalidateTag } from 'next/cache';
import { redirect } from 'next/navigation';
import { z } from 'zod';

const CreateUserSchema = z.object({
  name: z.string().min(1, 'Name is required'),
  email: z.string().email('Invalid email address'),
});

export type CreateUserState = {
  errors?: {
    name?: string[];
    email?: string[];
  };
  message?: string;
} | null;

export async function createUser(
  prevState: CreateUserState,
  formData: FormData
): Promise<CreateUserState> {
  // Validate form data
  const validatedFields = CreateUserSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
  });

  if (!validatedFields.success) {
    return {
      errors: validatedFields.error.flatten().fieldErrors,
      message: 'Validation failed',
    };
  }

  try {
    const response = await fetch(`${process.env.API_URL}/api/users`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(validatedFields.data),
    });

    if (!response.ok) {
      return { message: 'Failed to create user' };
    }

    const user = await response.json();

    // Revalidate the users list
    revalidatePath('/users');
    revalidateTag('users');

    // Redirect to the new user page
    redirect(`/users/${user.id}`);
  } catch (error) {
    return { message: 'An error occurred' };
  }
}
```

```tsx
// app/users/create/page.tsx
'use client'

import { useActionState } from 'react';
import { createUser, CreateUserState } from '@/app/actions/user-actions';

export default function CreateUserPage() {
  const [state, formAction, isPending] = useActionState<CreateUserState, FormData>(
    createUser,
    null
  );

  return (
    <form action={formAction}>
      <div>
        <input
          name="name"
          placeholder="Name"
          aria-describedby="name-error"
        />
        {state?.errors?.name && (
          <p id="name-error" className="error">
            {state.errors.name[0]}
          </p>
        )}
      </div>

      <div>
        <input
          name="email"
          type="email"
          placeholder="Email"
          aria-describedby="email-error"
        />
        {state?.errors?.email && (
          <p id="email-error" className="error">
            {state.errors.email[0]}
          </p>
        )}
      </div>

      <button type="submit" disabled={isPending}>
        {isPending ? 'Creating...' : 'Create User'}
      </button>

      {state?.message && (
        <p className="error">{state.message}</p>
      )}
    </form>
  );
}
```

**Server Action for login:**

```typescript
// app/actions/auth-actions.ts
'use server'

import { cookies } from 'next/headers';
import { redirect } from 'next/navigation';

export type LoginState = {
  error?: string;
} | null;

export async function login(
  prevState: LoginState,
  formData: FormData
): Promise<LoginState> {
  const email = formData.get('email') as string;
  const password = formData.get('password') as string;

  try {
    const response = await fetch(`${process.env.API_URL}/api/auth/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password }),
    });

    if (!response.ok) {
      return { error: 'Invalid credentials' };
    }

    const { token } = await response.json();

    // Set the auth cookie
    const cookieStore = await cookies();
    cookieStore.set('auth-token', token, {
      httpOnly: true,
      secure: process.env.NODE_ENV === 'production',
      sameSite: 'lax',
      maxAge: 60 * 60 * 24 * 7, // 1 week
    });

    redirect('/dashboard');
  } catch (error) {
    return { error: 'An error occurred' };
  }
}
```

```tsx
// app/login/page.tsx
'use client'

import { useActionState } from 'react';
import { login, LoginState } from '@/app/actions/auth-actions';

export default function LoginPage() {
  const [state, formAction, isPending] = useActionState<LoginState, FormData>(
    login,
    null
  );

  return (
    <form action={formAction}>
      <input name="email" type="email" placeholder="Email" />
      <input name="password" type="password" placeholder="Password" />

      <button type="submit" disabled={isPending}>
        {isPending ? 'Logging in...' : 'Login'}
      </button>

      {state?.error && (
        <p className="error">{state.error}</p>
      )}
    </form>
  );
}
```

**Direct Server Action call (without form):**

```tsx
// components/AddToCartButton.tsx
'use client'

import { useTransition } from 'react';
import { addToCart } from '@/app/actions/cart-actions';

export function AddToCartButton({ productId }: { productId: string }) {
  const [isPending, startTransition] = useTransition();

  const handleClick = () => {
    startTransition(async () => {
      await addToCart(productId);
    });
  };

  return (
    <button onClick={handleClick} disabled={isPending}>
      {isPending ? 'Adding...' : 'Add to Cart'}
    </button>
  );
}
```

```typescript
// app/actions/cart-actions.ts
'use server'

import { revalidateTag } from 'next/cache';

export async function addToCart(productId: string) {
  const response = await fetch(`${process.env.API_URL}/api/cart`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ productId }),
  });

  if (!response.ok) {
    throw new Error('Failed to add to cart');
  }

  revalidateTag('cart');
  return response.json();
}
```

**Mapping:**

| Angular http.post() | Next.js Server Actions |
|--------------------|----------------------|
| `http.post<T>(url, body)` | `'use server'` function |
| Service method | Server Action function |
| `(ngSubmit)="onSubmit()"` | `action={formAction}` |
| `FormGroup` values | `FormData` parameter |
| `.subscribe()` loading state | `useActionState` / `useTransition` |
| `Validators` | Zod schema validation |
| `router.navigate()` | `redirect()` |
| Manual cache invalidation | `revalidatePath()` / `revalidateTag()` |
| Error in subscribe | Return error state or throw |
| `[disabled]="loading"` | `disabled={isPending}` |
