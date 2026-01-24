---
title: ngModel to Controlled State
impact: HIGH
impactDescription: Simple two-way binding replacement
tags: forms, ngmodel, controlled, state
---

## ngModel to Controlled State

Angular's ngModel provides two-way binding. React uses controlled components with state.

**Angular ngModel (before):**

```typescript
@Component({
  template: `
    <!-- Basic ngModel -->
    <input [(ngModel)]="username">
    <p>Hello, {{ username }}!</p>

    <!-- With name (in form) -->
    <form #form="ngForm">
      <input name="email" [(ngModel)]="email">
      <input name="password" [(ngModel)]="password" type="password">
    </form>

    <!-- Different input types -->
    <input type="checkbox" [(ngModel)]="isSubscribed">
    <input type="radio" [(ngModel)]="gender" value="male"> Male
    <input type="radio" [(ngModel)]="gender" value="female"> Female
    <textarea [(ngModel)]="bio"></textarea>
    <select [(ngModel)]="country">
      <option *ngFor="let c of countries" [value]="c.code">
        {{ c.name }}
      </option>
    </select>

    <!-- Multiple select -->
    <select multiple [(ngModel)]="selectedSkills">
      <option *ngFor="let s of skills" [value]="s">{{ s }}</option>
    </select>

    <!-- Split binding -->
    <input [ngModel]="name" (ngModelChange)="onNameChange($event)">
  `
})
export class FormComponent {
  username = '';
  email = '';
  password = '';
  isSubscribed = false;
  gender = '';
  bio = '';
  country = '';
  selectedSkills: string[] = [];
  name = '';

  onNameChange(value: string): void {
    this.name = value.toUpperCase();
  }
}
```

**Next.js Controlled Components (after):**

```tsx
'use client'

import { useState, ChangeEvent } from 'react'

export default function FormComponent() {
  const [username, setUsername] = useState('')
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [isSubscribed, setIsSubscribed] = useState(false)
  const [gender, setGender] = useState('')
  const [bio, setBio] = useState('')
  const [country, setCountry] = useState('')
  const [selectedSkills, setSelectedSkills] = useState<string[]>([])
  const [name, setName] = useState('')

  // Custom change handler with transformation
  const onNameChange = (e: ChangeEvent<HTMLInputElement>) => {
    setName(e.target.value.toUpperCase())
  }

  // Multi-select handler
  const onSkillsChange = (e: ChangeEvent<HTMLSelectElement>) => {
    const selected = Array.from(e.target.selectedOptions, option => option.value)
    setSelectedSkills(selected)
  }

  return (
    <div>
      {/* Basic controlled input */}
      <input
        value={username}
        onChange={(e) => setUsername(e.target.value)}
      />
      <p>Hello, {username}!</p>

      {/* Form inputs */}
      <form>
        <input
          name="email"
          value={email}
          onChange={(e) => setEmail(e.target.value)}
        />
        <input
          name="password"
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />
      </form>

      {/* Checkbox */}
      <input
        type="checkbox"
        checked={isSubscribed}
        onChange={(e) => setIsSubscribed(e.target.checked)}
      />

      {/* Radio buttons */}
      <label>
        <input
          type="radio"
          value="male"
          checked={gender === 'male'}
          onChange={(e) => setGender(e.target.value)}
        />
        Male
      </label>
      <label>
        <input
          type="radio"
          value="female"
          checked={gender === 'female'}
          onChange={(e) => setGender(e.target.value)}
        />
        Female
      </label>

      {/* Textarea */}
      <textarea
        value={bio}
        onChange={(e) => setBio(e.target.value)}
      />

      {/* Select */}
      <select
        value={country}
        onChange={(e) => setCountry(e.target.value)}
      >
        {countries.map(c => (
          <option key={c.code} value={c.code}>
            {c.name}
          </option>
        ))}
      </select>

      {/* Multiple select */}
      <select
        multiple
        value={selectedSkills}
        onChange={onSkillsChange}
      >
        {skills.map(s => (
          <option key={s} value={s}>{s}</option>
        ))}
      </select>

      {/* Custom handler */}
      <input value={name} onChange={onNameChange} />
    </div>
  )
}
```

**Using a single state object:**

```tsx
'use client'

import { useState, ChangeEvent } from 'react'

interface FormState {
  username: string
  email: string
  password: string
  isSubscribed: boolean
}

export default function FormComponent() {
  const [form, setForm] = useState<FormState>({
    username: '',
    email: '',
    password: '',
    isSubscribed: false,
  })

  const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
    const { name, value, type, checked } = e.target
    setForm(prev => ({
      ...prev,
      [name]: type === 'checkbox' ? checked : value,
    }))
  }

  return (
    <form>
      <input name="username" value={form.username} onChange={handleChange} />
      <input name="email" value={form.email} onChange={handleChange} />
      <input name="password" type="password" value={form.password} onChange={handleChange} />
      <input name="isSubscribed" type="checkbox" checked={form.isSubscribed} onChange={handleChange} />
    </form>
  )
}
```

**Mapping:**

| Angular ngModel | React |
|-----------------|-------|
| `[(ngModel)]="x"` | `value={x} onChange={e => setX(e.target.value)}` |
| Checkbox `[(ngModel)]` | `checked={x} onChange={e => setX(e.target.checked)}` |
| Radio `[(ngModel)]` | `checked={x === 'value'} onChange={...}` |
| Select `[(ngModel)]` | `value={x} onChange={e => setX(e.target.value)}` |
| Multiple select | `value={arr} onChange={handleMulti}` |
| `[ngModel]` + `(ngModelChange)` | `value` + custom `onChange` |
