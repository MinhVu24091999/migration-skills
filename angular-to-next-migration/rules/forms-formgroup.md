---
title: FormGroup to useForm Hook
impact: HIGH
impactDescription: Form group management
tags: forms, formgroup, useform, validation
---

## FormGroup to useForm Hook

Angular's FormGroup organizes form controls. React Hook Form's useForm provides similar grouping.

**Angular FormGroup (before):**

```typescript
@Component({
  template: `
    <form [formGroup]="profileForm" (ngSubmit)="onSubmit()">
      <div formGroupName="personal">
        <input formControlName="firstName">
        <input formControlName="lastName">
      </div>

      <div formGroupName="address">
        <input formControlName="street">
        <input formControlName="city">
        <input formControlName="zipCode">
      </div>

      <div formGroupName="preferences">
        <input type="checkbox" formControlName="newsletter">
        <select formControlName="language">
          <option value="en">English</option>
          <option value="es">Spanish</option>
        </select>
      </div>

      <button type="submit">Save</button>
    </form>
  `
})
export class ProfileFormComponent implements OnInit {
  profileForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.profileForm = this.fb.group({
      personal: this.fb.group({
        firstName: ['', Validators.required],
        lastName: ['', Validators.required],
      }),
      address: this.fb.group({
        street: [''],
        city: [''],
        zipCode: ['', Validators.pattern(/^\d{5}$/)],
      }),
      preferences: this.fb.group({
        newsletter: [false],
        language: ['en'],
      }),
    });
  }

  onSubmit(): void {
    console.log(this.profileForm.value);
    // { personal: {...}, address: {...}, preferences: {...} }
  }

  // Accessing nested controls
  get firstName() {
    return this.profileForm.get('personal.firstName');
  }
}
```

**Next.js React Hook Form (after):**

```tsx
// components/ProfileForm.tsx
'use client'

import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const profileSchema = z.object({
  personal: z.object({
    firstName: z.string().min(1, 'First name is required'),
    lastName: z.string().min(1, 'Last name is required'),
  }),
  address: z.object({
    street: z.string().optional(),
    city: z.string().optional(),
    zipCode: z.string().regex(/^\d{5}$/, 'Invalid zip code').optional().or(z.literal('')),
  }),
  preferences: z.object({
    newsletter: z.boolean(),
    language: z.enum(['en', 'es']),
  }),
})

type ProfileFormData = z.infer<typeof profileSchema>

export default function ProfileForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<ProfileFormData>({
    resolver: zodResolver(profileSchema),
    defaultValues: {
      personal: { firstName: '', lastName: '' },
      address: { street: '', city: '', zipCode: '' },
      preferences: { newsletter: false, language: 'en' },
    },
  })

  const onSubmit = (data: ProfileFormData) => {
    console.log(data)
    // { personal: {...}, address: {...}, preferences: {...} }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* Personal section */}
      <fieldset>
        <legend>Personal</legend>
        <input
          {...register('personal.firstName')}
          placeholder="First Name"
        />
        {errors.personal?.firstName && (
          <span>{errors.personal.firstName.message}</span>
        )}

        <input
          {...register('personal.lastName')}
          placeholder="Last Name"
        />
        {errors.personal?.lastName && (
          <span>{errors.personal.lastName.message}</span>
        )}
      </fieldset>

      {/* Address section */}
      <fieldset>
        <legend>Address</legend>
        <input {...register('address.street')} placeholder="Street" />
        <input {...register('address.city')} placeholder="City" />
        <input {...register('address.zipCode')} placeholder="Zip Code" />
        {errors.address?.zipCode && (
          <span>{errors.address.zipCode.message}</span>
        )}
      </fieldset>

      {/* Preferences section */}
      <fieldset>
        <legend>Preferences</legend>
        <label>
          <input type="checkbox" {...register('preferences.newsletter')} />
          Newsletter
        </label>

        <select {...register('preferences.language')}>
          <option value="en">English</option>
          <option value="es">Spanish</option>
        </select>
      </fieldset>

      <button type="submit">Save</button>
    </form>
  )
}
```

**Programmatic access:**

```tsx
import { useForm, useWatch } from 'react-hook-form'

function ProfileForm() {
  const { register, control, setValue, getValues } = useForm<ProfileFormData>()

  // Watch specific field (like valueChanges)
  const firstName = useWatch({ control, name: 'personal.firstName' })

  // Set value programmatically
  const handleAutofill = () => {
    setValue('address.city', 'New York')
    setValue('address.zipCode', '10001')
  }

  // Get current values
  const handleCheck = () => {
    const values = getValues()
    console.log(values.personal.firstName)
  }

  return <form>...</form>
}
```

**Mapping:**

| Angular FormGroup | React Hook Form |
|------------------|-----------------|
| `fb.group({...})` | `useForm({ defaultValues })` |
| `formGroupName="x"` | Dot notation: `'x.field'` |
| `formControlName="y"` | `register('x.y')` |
| `form.get('x.y')` | `getValues('x.y')` |
| `form.patchValue()` | `setValue()` |
| Nested FormGroup | Nested object in schema |
| `form.value` | `getValues()` |
