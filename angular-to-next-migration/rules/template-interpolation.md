---
title: "{{ expression }} to {expression}"
impact: CRITICAL
impactDescription: Basic data binding syntax
tags: template, interpolation, binding, jsx
---

## {{ expression }} to {expression}

Angular uses double curly braces for interpolation. JSX uses single curly braces.

**Angular Interpolation (before):**

```html
<!-- Basic interpolation -->
<h1>{{ title }}</h1>
<p>Hello, {{ user.name }}!</p>

<!-- Expressions -->
<span>{{ 1 + 1 }}</span>
<span>{{ isActive ? 'Active' : 'Inactive' }}</span>
<span>{{ user.firstName + ' ' + user.lastName }}</span>

<!-- Method calls -->
<p>{{ formatDate(user.createdAt) }}</p>
<p>{{ user.getFullName() }}</p>

<!-- With pipes -->
<p>{{ price | currency }}</p>
<p>{{ date | date:'short' }}</p>

<!-- Nested properties -->
<span>{{ user?.address?.city }}</span>

<!-- In attributes (must use property binding for non-string) -->
<img src="{{ imageUrl }}" alt="{{ imageAlt }}">
<div title="{{ tooltipText }}">Hover me</div>
```

**Next.js JSX (after):**

```tsx
// Basic interpolation
<h1>{title}</h1>
<p>Hello, {user.name}!</p>

// Expressions
<span>{1 + 1}</span>
<span>{isActive ? 'Active' : 'Inactive'}</span>
<span>{user.firstName + ' ' + user.lastName}</span>
// Or with template literal
<span>{`${user.firstName} ${user.lastName}`}</span>

// Function calls
<p>{formatDate(user.createdAt)}</p>
<p>{user.getFullName()}</p>

// No pipes - use functions
<p>{formatCurrency(price)}</p>
<p>{formatDate(date, 'short')}</p>

// Optional chaining (same syntax)
<span>{user?.address?.city}</span>

// In attributes
<img src={imageUrl} alt={imageAlt} />
<div title={tooltipText}>Hover me</div>

// String attributes don't need braces
<img src="/static/logo.png" alt="Logo" />
```

**Complex expressions:**

```tsx
// Angular
// {{ items.length > 0 ? items[0].name : 'No items' }}

// JSX
{items.length > 0 ? items[0].name : 'No items'}

// Multi-line for readability
{items.length > 0
  ? items[0].name
  : 'No items'
}
```

**Escaping HTML:**

```tsx
// Both Angular and React escape by default for security
<p>{userInput}</p>  // Safe - HTML is escaped

// To render HTML (use carefully!)
// Angular: [innerHTML]="htmlContent"
// React:
<div dangerouslySetInnerHTML={{ __html: htmlContent }} />
```

**Key differences:**

| Angular | JSX |
|---------|-----|
| `{{ value }}` | `{value}` |
| `{{ a + b }}` | `{a + b}` |
| `{{ fn() }}` | `{fn()}` |
| `{{ a \| pipe }}` | `{pipeFunction(a)}` |
| `{{ a?.b }}` | `{a?.b}` |
| `attr="{{ value }}"` | `attr={value}` |
| `attr="static"` | `attr="static"` |
