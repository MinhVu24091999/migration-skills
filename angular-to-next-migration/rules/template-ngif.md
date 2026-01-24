---
title: "*ngIf to Conditional Rendering"
impact: CRITICAL
impactDescription: Conditional display logic
tags: template, ngif, conditional, jsx
---

## *ngIf to Conditional Rendering

Angular uses `*ngIf` structural directive. JSX uses JavaScript conditional expressions.

**Angular *ngIf (before):**

```html
<!-- Basic condition -->
<div *ngIf="isVisible">Content</div>

<!-- With else -->
<div *ngIf="isLoggedIn; else loginTemplate">
  Welcome, {{ user.name }}!
</div>
<ng-template #loginTemplate>
  <a routerLink="/login">Please log in</a>
</ng-template>

<!-- With then and else -->
<div *ngIf="isLoading; then loadingTemplate; else contentTemplate"></div>
<ng-template #loadingTemplate>Loading...</ng-template>
<ng-template #contentTemplate>
  <div>Content loaded</div>
</ng-template>

<!-- Assigning to variable -->
<div *ngIf="user$ | async as user">
  {{ user.name }}
</div>

<!-- Multiple conditions -->
<div *ngIf="isAdmin && hasPermission">Admin Panel</div>

<!-- Negation -->
<div *ngIf="!isLoading">Content</div>

<!-- Nested ngIf -->
<div *ngIf="user">
  <div *ngIf="user.isVerified">Verified User</div>
</div>
```

**Next.js JSX (after):**

```tsx
// Basic condition (logical AND)
{isVisible && <div>Content</div>}

// With else (ternary)
{isLoggedIn ? (
  <div>Welcome, {user.name}!</div>
) : (
  <Link href="/login">Please log in</Link>
)}

// Loading state (ternary)
{isLoading ? (
  <div>Loading...</div>
) : (
  <div>Content loaded</div>
)}

// With async data (Server Component)
async function UserProfile() {
  const user = await getUser()
  return user && <div>{user.name}</div>
}

// Client-side with state
function UserProfile() {
  const [user, setUser] = useState<User | null>(null)

  if (!user) return null
  return <div>{user.name}</div>
}

// Multiple conditions
{isAdmin && hasPermission && <div>Admin Panel</div>}

// Negation
{!isLoading && <div>Content</div>}

// Nested conditions
{user && (
  <div>
    {user.isVerified && <div>Verified User</div>}
  </div>
)}
```

**Early return pattern:**

```tsx
// Often cleaner than inline conditionals
export default function UserCard({ user }: { user: User | null }) {
  if (!user) {
    return <div>No user found</div>
  }

  if (!user.isVerified) {
    return <div>Please verify your account</div>
  }

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Avoiding falsy value gotcha:**

```tsx
// WRONG - renders "0" when count is 0
{count && <span>{count} items</span>}

// CORRECT - explicit boolean check
{count > 0 && <span>{count} items</span>}
// OR
{count !== 0 && <span>{count} items</span>}
// OR
{Boolean(count) && <span>{count} items</span>}
```

**Mapping:**

| Angular | JSX |
|---------|-----|
| `*ngIf="x"` | `{x && <El />}` |
| `*ngIf="x; else y"` | `{x ? <El /> : <Other />}` |
| `*ngIf="x as val"` | Variable before return |
| `*ngIf="!x"` | `{!x && <El />}` |
| `<ng-template>` | Inline JSX or component |
