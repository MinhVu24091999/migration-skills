---
title: formErrors to formState.errors
impact: MEDIUM
impactDescription: Error display patterns
tags: forms, errors, validation, display
---

## formErrors to formState.errors

Angular accesses errors through control.errors. React Hook Form provides errors through formState.

**Angular Form Errors (before):**

```html
<!-- Template -->
<form [formGroup]="userForm">
  <div>
    <input formControlName="email">
    <div *ngIf="userForm.get('email')?.errors && userForm.get('email')?.touched">
      <span *ngIf="userForm.get('email')?.errors?.['required']">
        Email is required
      </span>
      <span *ngIf="userForm.get('email')?.errors?.['email']">
        Invalid email format
      </span>
    </div>
  </div>

  <div>
    <input formControlName="password" type="password">
    <div *ngIf="userForm.get('password')?.errors && userForm.get('password')?.touched">
      <span *ngIf="userForm.get('password')?.errors?.['required']">
        Password is required
      </span>
      <span *ngIf="userForm.get('password')?.errors?.['minlength']">
        Password must be at least
        {{ userForm.get('password')?.errors?.['minlength'].requiredLength }} characters
      </span>
      <span *ngIf="userForm.get('password')?.errors?.['pattern']">
        Password must contain a number
      </span>
    </div>
  </div>

  <!-- Form-level errors -->
  <div *ngIf="userForm.errors?.['passwordMismatch']">
    Passwords do not match
  </div>
</form>
```

```typescript
@Component({ ... })
export class FormComponent {
  userForm = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    password: ['', [
      Validators.required,
      Validators.minLength(8),
      Validators.pattern(/\d/)
    ]],
    confirmPassword: ['', Validators.required],
  }, {
    validators: this.passwordMatchValidator
  });

  // Helper method for cleaner template
  getError(field: string, error: string): boolean {
    return this.userForm.get(field)?.errors?.[error] &&
           this.userForm.get(field)?.touched;
  }
}
```

**Next.js formState.errors (after):**

```tsx
'use client'

import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string()
    .min(1, 'Email is required')
    .email('Invalid email format'),
  password: z.string()
    .min(1, 'Password is required')
    .min(8, 'Password must be at least 8 characters')
    .regex(/\d/, 'Password must contain a number'),
  confirmPassword: z.string()
    .min(1, 'Please confirm password'),
}).refine((data) => data.password === data.confirmPassword, {
  message: 'Passwords do not match',
  path: ['confirmPassword'], // or use 'root' for form-level
})

type FormData = z.infer<typeof schema>

export default function UserForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, touchedFields },
  } = useForm<FormData>({
    resolver: zodResolver(schema),
    mode: 'onTouched',
  })

  return (
    <form onSubmit={handleSubmit(console.log)}>
      <div>
        <input {...register('email')} />
        {errors.email && touchedFields.email && (
          <span className="error">{errors.email.message}</span>
        )}
      </div>

      <div>
        <input type="password" {...register('password')} />
        {errors.password && touchedFields.password && (
          <span className="error">{errors.password.message}</span>
        )}
      </div>

      <div>
        <input type="password" {...register('confirmPassword')} />
        {errors.confirmPassword && (
          <span className="error">{errors.confirmPassword.message}</span>
        )}
      </div>

      {/* Form-level errors (root) */}
      {errors.root && (
        <div className="form-error">{errors.root.message}</div>
      )}

      <button type="submit">Submit</button>
    </form>
  )
}
```

**Reusable error component:**

```tsx
// components/FormField.tsx
import { FieldError } from 'react-hook-form'

interface FormFieldProps {
  label: string
  error?: FieldError
  touched?: boolean
  children: React.ReactNode
}

export function FormField({ label, error, touched, children }: FormFieldProps) {
  const showError = error && touched

  return (
    <div className={`form-field ${showError ? 'has-error' : ''}`}>
      <label>{label}</label>
      {children}
      {showError && (
        <span className="error-message">{error.message}</span>
      )}
    </div>
  )
}

// Usage
<FormField
  label="Email"
  error={errors.email}
  touched={touchedFields.email}
>
  <input {...register('email')} />
</FormField>
```

**Error summary component:**

```tsx
function ErrorSummary({ errors }: { errors: Record<string, FieldError> }) {
  const errorList = Object.entries(errors)

  if (errorList.length === 0) return null

  return (
    <div className="error-summary">
      <h4>Please fix the following errors:</h4>
      <ul>
        {errorList.map(([field, error]) => (
          <li key={field}>{error.message}</li>
        ))}
      </ul>
    </div>
  )
}
```

**Mapping:**

| Angular | React Hook Form |
|---------|-----------------|
| `control.errors` | `errors.fieldName` |
| `control.errors?.['required']` | `errors.fieldName?.message` |
| `control.touched` | `touchedFields.fieldName` |
| `errors?.['minlength'].requiredLength` | Message includes value in Zod |
| Form-level errors | `errors.root` or custom path |
| `control.invalid` | `!!errors.fieldName` |
| `form.errors` | `errors.root` |
