---
title: Template-Driven Forms to Controlled Components
impact: HIGH
impactDescription: Simple form migration
tags: forms, template-driven, controlled, state
---

## Template-Driven Forms to Controlled Components

Angular template-driven forms use ngModel. React uses controlled components with useState.

**Angular Template-Driven (before):**

```typescript
// contact-form.component.ts
@Component({
  selector: 'app-contact-form',
  template: `
    <form #contactForm="ngForm" (ngSubmit)="onSubmit(contactForm)">
      <div>
        <label for="name">Name</label>
        <input id="name"
               name="name"
               [(ngModel)]="contact.name"
               required
               minlength="2"
               #nameInput="ngModel">
        <span *ngIf="nameInput.invalid && nameInput.touched">
          Name is required (min 2 chars)
        </span>
      </div>

      <div>
        <label for="email">Email</label>
        <input id="email"
               name="email"
               type="email"
               [(ngModel)]="contact.email"
               required
               email
               #emailInput="ngModel">
        <span *ngIf="emailInput.errors?.['email']">
          Invalid email
        </span>
      </div>

      <div>
        <label for="message">Message</label>
        <textarea id="message"
                  name="message"
                  [(ngModel)]="contact.message"
                  required>
        </textarea>
      </div>

      <button type="submit" [disabled]="contactForm.invalid">
        Send
      </button>
    </form>
  `
})
export class ContactFormComponent {
  contact = {
    name: '',
    email: '',
    message: ''
  };

  onSubmit(form: NgForm): void {
    if (form.valid) {
      console.log(this.contact);
      form.reset();
    }
  }
}
```

**Next.js Controlled Components (after):**

```tsx
// components/ContactForm.tsx
'use client'

import { useState, FormEvent } from 'react'

interface Contact {
  name: string
  email: string
  message: string
}

interface FormErrors {
  name?: string
  email?: string
  message?: string
}

export default function ContactForm() {
  const [contact, setContact] = useState<Contact>({
    name: '',
    email: '',
    message: '',
  })
  const [errors, setErrors] = useState<FormErrors>({})
  const [touched, setTouched] = useState<Record<string, boolean>>({})

  const validate = (): boolean => {
    const newErrors: FormErrors = {}

    if (!contact.name || contact.name.length < 2) {
      newErrors.name = 'Name is required (min 2 chars)'
    }

    if (!contact.email || !/\S+@\S+\.\S+/.test(contact.email)) {
      newErrors.email = 'Invalid email'
    }

    if (!contact.message) {
      newErrors.message = 'Message is required'
    }

    setErrors(newErrors)
    return Object.keys(newErrors).length === 0
  }

  const handleChange = (
    e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>
  ) => {
    const { name, value } = e.target
    setContact(prev => ({ ...prev, [name]: value }))
  }

  const handleBlur = (
    e: React.FocusEvent<HTMLInputElement | HTMLTextAreaElement>
  ) => {
    setTouched(prev => ({ ...prev, [e.target.name]: true }))
    validate()
  }

  const handleSubmit = (e: FormEvent) => {
    e.preventDefault()
    setTouched({ name: true, email: true, message: true })

    if (validate()) {
      console.log(contact)
      setContact({ name: '', email: '', message: '' })
      setTouched({})
    }
  }

  const isValid = !errors.name && !errors.email && !errors.message &&
                  contact.name && contact.email && contact.message

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="name">Name</label>
        <input
          id="name"
          name="name"
          value={contact.name}
          onChange={handleChange}
          onBlur={handleBlur}
        />
        {errors.name && touched.name && <span>{errors.name}</span>}
      </div>

      <div>
        <label htmlFor="email">Email</label>
        <input
          id="email"
          name="email"
          type="email"
          value={contact.email}
          onChange={handleChange}
          onBlur={handleBlur}
        />
        {errors.email && touched.email && <span>{errors.email}</span>}
      </div>

      <div>
        <label htmlFor="message">Message</label>
        <textarea
          id="message"
          name="message"
          value={contact.message}
          onChange={handleChange}
          onBlur={handleBlur}
        />
        {errors.message && touched.message && <span>{errors.message}</span>}
      </div>

      <button type="submit" disabled={!isValid}>Send</button>
    </form>
  )
}
```

**With React Hook Form (simpler):**

```tsx
'use client'

import { useForm } from 'react-hook-form'

export default function ContactForm() {
  const { register, handleSubmit, reset, formState: { errors, isValid } } = useForm({
    mode: 'onTouched',
  })

  const onSubmit = (data: any) => {
    console.log(data)
    reset()
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name', { required: true, minLength: 2 })} />
      {errors.name && <span>Name is required</span>}

      <input type="email" {...register('email', { required: true, pattern: /\S+@\S+\.\S+/ })} />
      {errors.email && <span>Invalid email</span>}

      <textarea {...register('message', { required: true })} />
      {errors.message && <span>Message is required</span>}

      <button type="submit" disabled={!isValid}>Send</button>
    </form>
  )
}
```

**Mapping:**

| Angular Template-Driven | React |
|------------------------|-------|
| `[(ngModel)]="x"` | `value={x} onChange={...}` |
| `#input="ngModel"` | State variable |
| `input.invalid` | Check error state |
| `input.touched` | Track touched state |
| `form.reset()` | Reset state or `reset()` |
| `required` attribute | Validation function |
