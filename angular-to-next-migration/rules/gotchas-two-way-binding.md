---
title: No Two-Way Binding in React
impact: HIGH
impactDescription: Data flow model is fundamentally different
tags: gotchas, two-way-binding, state, forms
---

## No Two-Way Binding in React

Angular's [(ngModel)] provides two-way binding. React uses one-way data flow with explicit state updates.

**Angular Two-Way Binding (before):**

```typescript
// Angular - Two-way binding with [(ngModel)]
@Component({
  selector: 'app-user-form',
  template: `
    <!-- Two-way binding: model updates view, view updates model -->
    <input [(ngModel)]="user.name" />
    <input [(ngModel)]="user.email" />

    <!-- Expanded syntax -->
    <input [ngModel]="user.name" (ngModelChange)="user.name = $event" />

    <!-- Two-way on custom component -->
    <app-rating [(value)]="product.rating"></app-rating>

    <p>Name: {{ user.name }}</p>
  `
})
export class UserFormComponent {
  user = { name: '', email: '' };
}

// Custom component with two-way binding
@Component({
  selector: 'app-rating',
  template: `
    <button *ngFor="let star of stars" (click)="setValue(star)">
      {{ star <= value ? '★' : '☆' }}
    </button>
  `
})
export class RatingComponent {
  @Input() value = 0;
  @Output() valueChange = new EventEmitter<number>();
  stars = [1, 2, 3, 4, 5];

  setValue(rating: number) {
    this.value = rating;
    this.valueChange.emit(rating);
  }
}
```

**React One-Way Data Flow (after):**

```tsx
// React - One-way data flow with explicit updates
'use client'

import { useState } from 'react';

export function UserForm() {
  const [user, setUser] = useState({ name: '', email: '' });

  // Explicit update handlers
  const handleNameChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setUser(prev => ({ ...prev, name: e.target.value }));
  };

  const handleEmailChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setUser(prev => ({ ...prev, email: e.target.value }));
  };

  return (
    <>
      {/* Controlled inputs: value + onChange */}
      <input value={user.name} onChange={handleNameChange} />
      <input value={user.email} onChange={handleEmailChange} />

      <p>Name: {user.name}</p>
    </>
  );
}

// Generic handler for multiple fields
export function UserFormGeneric() {
  const [user, setUser] = useState({ name: '', email: '' });

  const handleChange = (field: keyof typeof user) => (
    e: React.ChangeEvent<HTMLInputElement>
  ) => {
    setUser(prev => ({ ...prev, [field]: e.target.value }));
  };

  return (
    <>
      <input value={user.name} onChange={handleChange('name')} />
      <input value={user.email} onChange={handleChange('email')} />
    </>
  );
}
```

**Custom component "two-way binding" pattern:**

```tsx
// Rating component with controlled value
interface RatingProps {
  value: number;
  onChange: (value: number) => void;
}

export function Rating({ value, onChange }: RatingProps) {
  const stars = [1, 2, 3, 4, 5];

  return (
    <div>
      {stars.map(star => (
        <button key={star} onClick={() => onChange(star)}>
          {star <= value ? '★' : '☆'}
        </button>
      ))}
    </div>
  );
}

// Usage - parent manages state
export function ProductForm() {
  const [rating, setRating] = useState(0);

  return (
    <Rating value={rating} onChange={setRating} />
  );
}
```

**Using React Hook Form (recommended for forms):**

```tsx
// Simpler form handling with react-hook-form
'use client'

import { useForm } from 'react-hook-form';

interface FormData {
  name: string;
  email: string;
}

export function UserFormHookForm() {
  const { register, handleSubmit, watch } = useForm<FormData>();

  const onSubmit = (data: FormData) => {
    console.log(data);
  };

  // watch() provides current values (like two-way binding)
  const name = watch('name');

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* register() handles value + onChange automatically */}
      <input {...register('name')} />
      <input {...register('email')} />

      <p>Name: {name}</p>

      <button type="submit">Submit</button>
    </form>
  );
}
```

**Comparison of patterns:**

| Angular | React |
|---------|-------|
| `[(ngModel)]="value"` | `value={value} onChange={handleChange}` |
| `[value]="x" (valueChange)="x = $event"` | `value={x} onChange={(v) => setX(v)}` |
| Automatic model sync | Explicit setState |
| Mutable state | Immutable state updates |
| Template-driven forms | Controlled components |
| FormsModule | react-hook-form (recommended) |

**Uncontrolled components (alternative):**

```tsx
// Uncontrolled - DOM owns the state
import { useRef } from 'react';

export function UncontrolledForm() {
  const nameRef = useRef<HTMLInputElement>(null);
  const emailRef = useRef<HTMLInputElement>(null);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log({
      name: nameRef.current?.value,
      email: emailRef.current?.value,
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} defaultValue="" />
      <input ref={emailRef} defaultValue="" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

**Benefits of one-way data flow:**

1. **Predictable**: State changes are explicit
2. **Debuggable**: Easy to trace data flow
3. **Testable**: State is external and injectable
4. **Flexible**: Parent controls all state
5. **No surprises**: No hidden mutations

**When to use which:**

| Scenario | Approach |
|----------|----------|
| Simple forms | Controlled + useState |
| Complex forms | react-hook-form |
| Rich text editor | Uncontrolled + ref |
| Third-party component | Uncontrolled if needed |
| Real-time preview | Controlled (like two-way) |
