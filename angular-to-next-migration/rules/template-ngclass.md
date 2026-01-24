---
title: "[ngClass] to className Logic"
impact: HIGH
impactDescription: Dynamic CSS class application
tags: template, ngclass, classname, css
---

## [ngClass] to className Logic

Angular uses `[ngClass]` for dynamic classes. React uses `className` with JavaScript expressions, often with the `clsx` utility.

**Angular [ngClass] (before):**

```html
<!-- String -->
<div [ngClass]="'active'">Static class</div>

<!-- Variable -->
<div [ngClass]="currentClass">{{ currentClass }}</div>

<!-- Object syntax -->
<div [ngClass]="{
  'active': isActive,
  'disabled': isDisabled,
  'highlighted': isHighlighted
}">Content</div>

<!-- Array syntax -->
<div [ngClass]="['btn', 'btn-primary']">Button</div>

<!-- Mixed array -->
<div [ngClass]="['btn', { 'active': isActive }]">Button</div>

<!-- With method -->
<div [ngClass]="getClasses()">Content</div>

<!-- Combined with class attribute -->
<div class="base-class" [ngClass]="{ 'extra': hasExtra }">
  Content
</div>

<!-- Complex conditions -->
<div [ngClass]="{
  'status-pending': status === 'pending',
  'status-approved': status === 'approved',
  'status-rejected': status === 'rejected'
}">{{ status }}</div>
```

**Next.js JSX (after):**

First, install `clsx`:

```bash
npm install clsx
```

```tsx
import clsx from 'clsx'

// String (static)
<div className="active">Static class</div>

// Variable
<div className={currentClass}>{currentClass}</div>

// Conditional classes with clsx
<div className={clsx(
  isActive && 'active',
  isDisabled && 'disabled',
  isHighlighted && 'highlighted'
)}>Content</div>

// Or object syntax (like ngClass)
<div className={clsx({
  'active': isActive,
  'disabled': isDisabled,
  'highlighted': isHighlighted
})}>Content</div>

// Array of classes
<div className={clsx('btn', 'btn-primary')}>Button</div>

// Mixed
<div className={clsx('btn', isActive && 'active')}>Button</div>

// With function
<div className={getClasses()}>Content</div>

// Combined static and dynamic
<div className={clsx('base-class', hasExtra && 'extra')}>
  Content
</div>

// Complex conditions
<div className={clsx({
  'status-pending': status === 'pending',
  'status-approved': status === 'approved',
  'status-rejected': status === 'rejected'
})}>{status}</div>
```

**Without clsx (vanilla approach):**

```tsx
// Simple conditional
<div className={isActive ? 'active' : ''}>Content</div>

// Multiple classes
<div className={`base ${isActive ? 'active' : ''} ${isDisabled ? 'disabled' : ''}`}>
  Content
</div>

// Array join
<div className={['btn', 'btn-primary', isActive && 'active'].filter(Boolean).join(' ')}>
  Button
</div>
```

**With CSS Modules:**

```tsx
import styles from './Component.module.css'
import clsx from 'clsx'

<div className={clsx(
  styles.base,
  isActive && styles.active,
  isDisabled && styles.disabled
)}>Content</div>

// Object syntax with CSS Modules
<div className={clsx({
  [styles.base]: true,
  [styles.active]: isActive,
  [styles.disabled]: isDisabled
})}>Content</div>
```

**Mapping:**

| Angular | React + clsx |
|---------|--------------|
| `[ngClass]="'class'"` | `className="class"` |
| `[ngClass]="variable"` | `className={variable}` |
| `[ngClass]="{ 'a': x }"` | `className={clsx({ 'a': x })}` |
| `[ngClass]="['a', 'b']"` | `className={clsx('a', 'b')}` |
| `class="a" [ngClass]="..."` | `className={clsx('a', ...)}` |
| `[ngClass]="getClasses()"` | `className={getClasses()}` |
