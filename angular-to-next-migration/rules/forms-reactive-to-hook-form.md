---
title: Reactive Forms to React Hook Form
impact: HIGH
impactDescription: Form handling architecture change
tags: forms, reactive-forms, react-hook-form
---

## Reactive Forms to React Hook Form

Angular Reactive Forms use FormGroup/FormControl. React Hook Form provides similar functionality with less boilerplate.

**Angular Reactive Forms (before):**

```typescript
// user-form.component.ts
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-user-form',
  template: `
    <form [formGroup]="userForm" (ngSubmit)="onSubmit()">
      <div>
        <label for="name">Name</label>
        <input id="name" formControlName="name">
        <span *ngIf="userForm.get('name')?.errors?.['required'] &&
                     userForm.get('name')?.touched">
          Name is required
        </span>
      </div>

      <div>
        <label for="email">Email</label>
        <input id="email" formControlName="email" type="email">
        <span *ngIf="userForm.get('email')?.errors?.['email']">
          Invalid email format
        </span>
      </div>

      <div>
        <label for="age">Age</label>
        <input id="age" formControlName="age" type="number">
        <span *ngIf="userForm.get('age')?.errors?.['min']">
          Must be at least 18
        </span>
      </div>

      <button type="submit" [disabled]="userForm.invalid">Submit</button>
    </form>
  `
})
export class UserFormComponent implements OnInit {
  userForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.userForm = this.fb.group({
      name: ['', [Validators.required, Validators.minLength(2)]],
      email: ['', [Validators.required, Validators.email]],
      age: [null, [Validators.required, Validators.min(18)]]
    });
  }

  onSubmit(): void {
    if (this.userForm.valid) {
      console.log(this.userForm.value);
    }
  }
}
```

**Next.js React Hook Form (after):**

```tsx
// components/UserForm.tsx
'use client'

import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const userSchema = z.object({
  name: z.string().min(2, 'Name must be at least 2 characters'),
  email: z.string().email('Invalid email format'),
  age: z.number().min(18, 'Must be at least 18'),
})

type UserFormData = z.infer<typeof userSchema>

export default function UserForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isValid, touchedFields },
  } = useForm<UserFormData>({
    resolver: zodResolver(userSchema),
    mode: 'onTouched',
  })

  const onSubmit = (data: UserFormData) => {
    console.log(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <label htmlFor="name">Name</label>
        <input id="name" {...register('name')} />
        {errors.name && touchedFields.name && (
          <span>{errors.name.message}</span>
        )}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input id="email" type="email" {...register('email')} />
        {errors.email && <span>{errors.email.message}</span>}
      </div>

      <div>
        <label htmlFor="age">Age</label>
        <input
          id="age"
          type="number"
          {...register('age', { valueAsNumber: true })}
        />
        {errors.age && <span>{errors.age.message}</span>}
      </div>

      <button type="submit" disabled={!isValid}>Submit</button>
    </form>
  )
}
```

**Installation:**

```bash
npm install react-hook-form @hookform/resolvers zod
```

**Mapping:**

| Angular Reactive Forms | React Hook Form |
|-----------------------|-----------------|
| `FormBuilder` | `useForm()` hook |
| `FormGroup` | Form state object |
| `formControlName="x"` | `{...register('x')}` |
| `Validators.required` | Zod: `z.string()` (non-optional) |
| `Validators.email` | Zod: `z.string().email()` |
| `Validators.min(n)` | Zod: `z.number().min(n)` |
| `form.get('x')?.errors` | `errors.x` |
| `form.get('x')?.touched` | `touchedFields.x` |
| `form.valid` | `isValid` or `!Object.keys(errors).length` |
| `[formGroup]` | `handleSubmit(onSubmit)` |
