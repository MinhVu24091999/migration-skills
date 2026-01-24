---
title: Validators to Yup/Zod Schemas
impact: HIGH
impactDescription: Form validation patterns
tags: forms, validators, zod, yup, validation
---

## Validators to Yup/Zod Schemas

Angular uses built-in Validators. React Hook Form integrates with Zod or Yup for validation.

**Angular Validators (before):**

```typescript
// Built-in validators
this.form = this.fb.group({
  name: ['', [Validators.required, Validators.minLength(2), Validators.maxLength(50)]],
  email: ['', [Validators.required, Validators.email]],
  age: [null, [Validators.required, Validators.min(18), Validators.max(120)]],
  website: ['', Validators.pattern(/^https?:\/\//)],
  password: ['', [Validators.required, Validators.minLength(8)]],
  confirmPassword: ['', Validators.required],
}, { validators: this.passwordMatchValidator });

// Custom validator function
passwordMatchValidator(group: FormGroup): ValidationErrors | null {
  const password = group.get('password')?.value;
  const confirm = group.get('confirmPassword')?.value;
  return password === confirm ? null : { passwordMismatch: true };
}

// Custom validator with parameters
function forbiddenNameValidator(forbiddenName: string): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null => {
    const forbidden = control.value === forbiddenName;
    return forbidden ? { forbiddenName: { value: control.value } } : null;
  };
}

// Usage
name: ['', [Validators.required, forbiddenNameValidator('admin')]]

// Conditional validation
this.form.get('type')?.valueChanges.subscribe(type => {
  if (type === 'business') {
    this.form.get('companyName')?.setValidators([Validators.required]);
  } else {
    this.form.get('companyName')?.clearValidators();
  }
  this.form.get('companyName')?.updateValueAndValidity();
});
```

**Next.js Zod Schemas (after):**

```tsx
// lib/schemas/user-schema.ts
import { z } from 'zod'

export const userSchema = z.object({
  // Required string with length constraints
  name: z.string()
    .min(2, 'Name must be at least 2 characters')
    .max(50, 'Name cannot exceed 50 characters'),

  // Email validation
  email: z.string()
    .email('Invalid email address'),

  // Number with range
  age: z.number()
    .min(18, 'Must be at least 18')
    .max(120, 'Invalid age'),

  // Pattern matching
  website: z.string()
    .regex(/^https?:\/\//, 'Must start with http:// or https://')
    .optional(),

  // Password with multiple rules
  password: z.string()
    .min(8, 'Password must be at least 8 characters')
    .regex(/[A-Z]/, 'Must contain uppercase letter')
    .regex(/[0-9]/, 'Must contain a number'),

  confirmPassword: z.string(),
})
// Cross-field validation (password match)
.refine((data) => data.password === data.confirmPassword, {
  message: "Passwords don't match",
  path: ['confirmPassword'],
})

export type UserFormData = z.infer<typeof userSchema>
```

```tsx
// components/UserForm.tsx
'use client'

import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { userSchema, UserFormData } from '@/lib/schemas/user-schema'

export default function UserForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<UserFormData>({
    resolver: zodResolver(userSchema),
  })

  return (
    <form onSubmit={handleSubmit(console.log)}>
      <input {...register('name')} />
      {errors.name && <span>{errors.name.message}</span>}

      <input type="email" {...register('email')} />
      {errors.email && <span>{errors.email.message}</span>}

      <input type="number" {...register('age', { valueAsNumber: true })} />
      {errors.age && <span>{errors.age.message}</span>}

      <input {...register('website')} />
      {errors.website && <span>{errors.website.message}</span>}

      <input type="password" {...register('password')} />
      {errors.password && <span>{errors.password.message}</span>}

      <input type="password" {...register('confirmPassword')} />
      {errors.confirmPassword && <span>{errors.confirmPassword.message}</span>}

      <button type="submit">Submit</button>
    </form>
  )
}
```

**Custom validators in Zod:**

```typescript
// Forbidden name validator
const nameSchema = z.string()
  .refine(val => val !== 'admin', {
    message: 'This name is not allowed',
  })

// Custom async validation
const uniqueEmailSchema = z.string()
  .email()
  .refine(async (email) => {
    const exists = await checkEmailExists(email)
    return !exists
  }, { message: 'Email already registered' })

// Conditional validation with discriminated unions
const accountSchema = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('personal'),
    name: z.string().min(1),
  }),
  z.object({
    type: z.literal('business'),
    name: z.string().min(1),
    companyName: z.string().min(1, 'Company name is required for business accounts'),
  }),
])
```

**Mapping:**

| Angular Validators | Zod |
|-------------------|-----|
| `Validators.required` | `z.string()` (non-optional) |
| `Validators.minLength(n)` | `z.string().min(n)` |
| `Validators.maxLength(n)` | `z.string().max(n)` |
| `Validators.min(n)` | `z.number().min(n)` |
| `Validators.max(n)` | `z.number().max(n)` |
| `Validators.email` | `z.string().email()` |
| `Validators.pattern(regex)` | `z.string().regex(regex)` |
| Custom ValidatorFn | `.refine()` |
| Cross-field validator | `.refine()` on object |
| Async validator | `.refine(async () => ...)` |
