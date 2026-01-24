---
title: ?. Operator (Same in Both)
impact: LOW
impactDescription: Optional chaining works identically
tags: template, safe-navigation, optional-chaining
---

## ?. Operator (Same in Both)

Both Angular and TypeScript/JavaScript use the optional chaining operator (`?.`). No migration needed for this syntax.

**Angular Safe Navigation (before):**

```html
<!-- Property access -->
<p>{{ user?.name }}</p>
<p>{{ user?.address?.city }}</p>

<!-- Method call -->
<p>{{ user?.getName?.() }}</p>

<!-- Array access -->
<p>{{ users?.[0]?.name }}</p>

<!-- In bindings -->
<img [src]="user?.avatar">
<div [style.color]="config?.theme?.primaryColor"></div>

<!-- Complex chains -->
<p>{{ company?.employees?.[0]?.department?.manager?.name }}</p>
```

**Next.js JSX (after - identical!):**

```tsx
// Property access - same syntax
<p>{user?.name}</p>
<p>{user?.address?.city}</p>

// Method call - same syntax
<p>{user?.getName?.()}</p>

// Array access - same syntax
<p>{users?.[0]?.name}</p>

// In bindings - same syntax
<img src={user?.avatar} />
<div style={{ color: config?.theme?.primaryColor }} />

// Complex chains - same syntax
<p>{company?.employees?.[0]?.department?.manager?.name}</p>
```

**Combining with nullish coalescing:**

```tsx
// Angular and React both support ??
// Provide default value if null/undefined

// Angular
// {{ user?.name ?? 'Anonymous' }}

// React - identical
{user?.name ?? 'Anonymous'}

// With defaults
<p>{user?.profile?.bio ?? 'No bio provided'}</p>
<img src={user?.avatar ?? '/default-avatar.png'} />
```

**In conditional rendering:**

```tsx
// This pattern works the same in both
{user?.isVerified && <Badge>Verified</Badge>}

// With optional method
{user?.hasPermission?.('admin') && <AdminPanel />}
```

**In function components:**

```tsx
interface UserCardProps {
  user?: {
    name?: string
    email?: string
    address?: {
      city?: string
    }
  }
}

export default function UserCard({ user }: UserCardProps) {
  return (
    <div>
      <h2>{user?.name ?? 'Unknown'}</h2>
      <p>{user?.email}</p>
      <p>{user?.address?.city}</p>
    </div>
  )
}
```

**Key points:**

| Feature | Angular | React/JSX |
|---------|---------|-----------|
| `?.` operator | ✓ Supported | ✓ Supported |
| `??` operator | ✓ Supported | ✓ Supported |
| `?.()` method call | ✓ Supported | ✓ Supported |
| `?.[0]` array access | ✓ Supported | ✓ Supported |

**No migration needed!** The optional chaining (`?.`) and nullish coalescing (`??`) operators work identically in Angular templates and JSX because they're standard JavaScript/TypeScript features.

The only difference is the interpolation wrapper:
- Angular: `{{ user?.name }}`
- JSX: `{user?.name}`
