---
title: Async Validators to Schema Validation
impact: MEDIUM
impactDescription: Server-side validation checks
tags: forms, async-validators, validation, server
---

## Async Validators to Schema Validation

Angular async validators check values against a server. React Hook Form supports async validation through Zod or custom logic.

**Angular Async Validators (before):**

```typescript
// Async validator function
function uniqueEmailValidator(userService: UserService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    if (!control.value) {
      return of(null);
    }

    return userService.checkEmailExists(control.value).pipe(
      map(exists => exists ? { emailTaken: true } : null),
      catchError(() => of(null))
    );
  };
}

// Async username validator with debounce
function usernameValidator(userService: UserService): AsyncValidatorFn {
  return (control: AbstractControl): Observable<ValidationErrors | null> => {
    return timer(500).pipe(
      switchMap(() => userService.checkUsername(control.value)),
      map(available => available ? null : { usernameTaken: true }),
      catchError(() => of(null))
    );
  };
}

// Usage in form
@Component({ ... })
export class RegisterComponent implements OnInit {
  form!: FormGroup;

  constructor(
    private fb: FormBuilder,
    private userService: UserService
  ) {}

  ngOnInit(): void {
    this.form = this.fb.group({
      email: ['',
        [Validators.required, Validators.email],
        [uniqueEmailValidator(this.userService)]  // Async validator
      ],
      username: ['',
        [Validators.required],
        [usernameValidator(this.userService)]
      ]
    });
  }
}

// Template
// <input formControlName="email">
// <span *ngIf="form.get('email')?.pending">Checking...</span>
// <span *ngIf="form.get('email')?.errors?.['emailTaken']">Email already registered</span>
```

**Next.js Async Validation (after):**

**Pattern 1: Zod async refine**

```tsx
// lib/schemas/register-schema.ts
import { z } from 'zod'
import { checkEmailExists, checkUsernameAvailable } from '@/lib/user-service'

export const registerSchema = z.object({
  email: z.string()
    .email('Invalid email')
    .refine(async (email) => {
      const exists = await checkEmailExists(email)
      return !exists
    }, { message: 'Email already registered' }),

  username: z.string()
    .min(3, 'Username must be at least 3 characters')
    .refine(async (username) => {
      const available = await checkUsernameAvailable(username)
      return available
    }, { message: 'Username is taken' }),

  password: z.string().min(8),
})
```

**Pattern 2: Manual async validation with useForm**

```tsx
// components/RegisterForm.tsx
'use client'

import { useState } from 'react'
import { useForm } from 'react-hook-form'
import { useDebounce } from '@/hooks/useDebounce'
import { checkEmailExists, checkUsernameAvailable } from '@/lib/user-service'

interface RegisterData {
  email: string
  username: string
  password: string
}

export default function RegisterForm() {
  const [emailChecking, setEmailChecking] = useState(false)
  const [usernameChecking, setUsernameChecking] = useState(false)

  const {
    register,
    handleSubmit,
    setError,
    clearErrors,
    watch,
    formState: { errors, isSubmitting },
  } = useForm<RegisterData>()

  const email = watch('email')
  const username = watch('username')

  const debouncedEmail = useDebounce(email, 500)
  const debouncedUsername = useDebounce(username, 500)

  // Async email validation
  useEffect(() => {
    if (!debouncedEmail || !/\S+@\S+\.\S+/.test(debouncedEmail)) {
      return
    }

    let cancelled = false
    setEmailChecking(true)

    checkEmailExists(debouncedEmail)
      .then(exists => {
        if (cancelled) return
        if (exists) {
          setError('email', { message: 'Email already registered' })
        } else {
          clearErrors('email')
        }
      })
      .finally(() => {
        if (!cancelled) setEmailChecking(false)
      })

    return () => { cancelled = true }
  }, [debouncedEmail, setError, clearErrors])

  // Async username validation
  useEffect(() => {
    if (!debouncedUsername || debouncedUsername.length < 3) {
      return
    }

    let cancelled = false
    setUsernameChecking(true)

    checkUsernameAvailable(debouncedUsername)
      .then(available => {
        if (cancelled) return
        if (!available) {
          setError('username', { message: 'Username is taken' })
        } else {
          clearErrors('username')
        }
      })
      .finally(() => {
        if (!cancelled) setUsernameChecking(false)
      })

    return () => { cancelled = true }
  }, [debouncedUsername, setError, clearErrors])

  const onSubmit = async (data: RegisterData) => {
    // Final validation before submit
    const [emailExists, usernameAvailable] = await Promise.all([
      checkEmailExists(data.email),
      checkUsernameAvailable(data.username),
    ])

    if (emailExists) {
      setError('email', { message: 'Email already registered' })
      return
    }

    if (!usernameAvailable) {
      setError('username', { message: 'Username is taken' })
      return
    }

    // Submit
    console.log(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input
          type="email"
          {...register('email', { required: 'Email is required' })}
        />
        {emailChecking && <span>Checking...</span>}
        {errors.email && <span>{errors.email.message}</span>}
      </div>

      <div>
        <input
          {...register('username', { required: 'Username is required', minLength: 3 })}
        />
        {usernameChecking && <span>Checking...</span>}
        {errors.username && <span>{errors.username.message}</span>}
      </div>

      <div>
        <input
          type="password"
          {...register('password', { required: true, minLength: 8 })}
        />
      </div>

      <button type="submit" disabled={isSubmitting}>
        Register
      </button>
    </form>
  )
}
```

**Mapping:**

| Angular | React Hook Form |
|---------|-----------------|
| AsyncValidatorFn | Zod `.refine(async)` or manual |
| `control.pending` | Custom `checking` state |
| `timer().pipe(...)` | `useDebounce` hook |
| `catchError(() => of(null))` | try-catch in async |
| Return Observable | Return Promise |
| Third param in FormControl | `useEffect` + `setError` |
