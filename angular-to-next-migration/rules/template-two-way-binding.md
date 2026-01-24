---
title: "[(ngModel)] to Controlled Inputs"
impact: CRITICAL
impactDescription: Two-way data binding replacement
tags: template, ngmodel, two-way-binding, forms
---

## [(ngModel)] to Controlled Inputs

Angular uses `[(ngModel)]` for two-way binding. React uses controlled components with value and onChange.

**Angular Two-Way Binding (before):**

```html
<!-- Basic two-way binding -->
<input [(ngModel)]="name">
<p>Hello, {{ name }}!</p>

<!-- With form control name -->
<form>
  <input name="email" [(ngModel)]="email">
  <input name="password" [(ngModel)]="password" type="password">
</form>

<!-- Expanded syntax (equivalent) -->
<input [ngModel]="name" (ngModelChange)="name = $event">

<!-- Different input types -->
<input type="text" [(ngModel)]="text">
<input type="number" [(ngModel)]="count">
<input type="checkbox" [(ngModel)]="isChecked">
<input type="radio" [(ngModel)]="selectedOption" value="a">
<input type="radio" [(ngModel)]="selectedOption" value="b">
<textarea [(ngModel)]="description"></textarea>
<select [(ngModel)]="selectedValue">
  <option *ngFor="let opt of options" [value]="opt.id">
    {{ opt.name }}
  </option>
</select>

<!-- Custom component with two-way binding -->
<app-counter [(count)]="count"></app-counter>

<!-- Component implementation -->
@Component({
  selector: 'app-counter',
  template: `<button (click)="increment()">{{ count }}</button>`
})
export class CounterComponent {
  @Input() count = 0;
  @Output() countChange = new EventEmitter<number>();

  increment(): void {
    this.count++;
    this.countChange.emit(this.count);
  }
}
```

**Next.js Controlled Components (after):**

```tsx
'use client'

import { useState, ChangeEvent } from 'react'

export default function Form() {
  const [name, setName] = useState('')
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [count, setCount] = useState(0)
  const [isChecked, setIsChecked] = useState(false)
  const [selectedOption, setSelectedOption] = useState('a')
  const [description, setDescription] = useState('')
  const [selectedValue, setSelectedValue] = useState('')

  return (
    <div>
      {/* Basic controlled input */}
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <p>Hello, {name}!</p>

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

      {/* Number input */}
      <input
        type="number"
        value={count}
        onChange={(e) => setCount(parseInt(e.target.value) || 0)}
      />

      {/* Checkbox */}
      <input
        type="checkbox"
        checked={isChecked}
        onChange={(e) => setIsChecked(e.target.checked)}
      />

      {/* Radio buttons */}
      <input
        type="radio"
        value="a"
        checked={selectedOption === 'a'}
        onChange={(e) => setSelectedOption(e.target.value)}
      />
      <input
        type="radio"
        value="b"
        checked={selectedOption === 'b'}
        onChange={(e) => setSelectedOption(e.target.value)}
      />

      {/* Textarea */}
      <textarea
        value={description}
        onChange={(e) => setDescription(e.target.value)}
      />

      {/* Select */}
      <select
        value={selectedValue}
        onChange={(e) => setSelectedValue(e.target.value)}
      >
        {options.map(opt => (
          <option key={opt.id} value={opt.id}>
            {opt.name}
          </option>
        ))}
      </select>
    </div>
  )
}
```

**Custom component with "two-way" binding:**

```tsx
// components/Counter.tsx
interface CounterProps {
  count: number
  onCountChange: (count: number) => void
}

export default function Counter({ count, onCountChange }: CounterProps) {
  const increment = () => {
    onCountChange(count + 1)
  }

  return <button onClick={increment}>{count}</button>
}

// Usage
function Parent() {
  const [count, setCount] = useState(0)

  return (
    <Counter
      count={count}
      onCountChange={setCount}
    />
  )
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `[(ngModel)]="x"` | `value={x} onChange={e => setX(e.target.value)}` |
| `[(ngModel)]` checkbox | `checked={x} onChange={e => setX(e.target.checked)}` |
| `@Input() + @Output()Change` | Props: `value` + `onChange` callback |
| ngModel automatic sync | Manual state update in onChange |
