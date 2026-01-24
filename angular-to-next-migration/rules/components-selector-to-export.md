---
title: Component Selector to Named Export
impact: HIGH
impactDescription: Changes how components are referenced
tags: components, selector, export, naming
---

## Component Selector to Named Export

Angular uses `selector` to define how a component is used in templates. React uses the export name directly as the JSX tag.

**Angular Selector (before):**

```typescript
// header.component.ts
@Component({
  selector: 'app-header',  // Used as <app-header></app-header>
  template: `<header>{{ title }}</header>`
})
export class HeaderComponent {
  @Input() title = 'My App';
}

// user-card.component.ts
@Component({
  selector: 'app-user-card',  // Used as <app-user-card>
  template: `...`
})
export class UserCardComponent {
  @Input() user!: User;
}

// usage in template
// <app-header title="Dashboard"></app-header>
// <app-user-card [user]="currentUser"></app-user-card>
```

**Next.js Named Export (after):**

```tsx
// components/Header.tsx
interface HeaderProps {
  title?: string
}

export default function Header({ title = 'My App' }: HeaderProps) {
  return <header>{title}</header>
}

// components/UserCard.tsx
interface UserCardProps {
  user: User
}

export default function UserCard({ user }: UserCardProps) {
  return (
    <div>
      <h3>{user.name}</h3>
      <p>{user.email}</p>
    </div>
  )
}

// Usage in JSX
import Header from '@/components/Header'
import UserCard from '@/components/UserCard'

export default function Dashboard() {
  return (
    <>
      <Header title="Dashboard" />
      <UserCard user={currentUser} />
    </>
  )
}
```

**Naming conventions:**

| Angular Convention | React Convention |
|-------------------|------------------|
| `app-header` selector | `Header` component |
| `app-user-card` selector | `UserCard` component |
| `HeaderComponent` class | `Header` function |
| kebab-case in templates | PascalCase in JSX |

**Selector prefixes:**

Angular uses prefixes like `app-` to avoid conflicts. React doesn't need this because:
- Components are imported explicitly
- No global component registry
- Naming conflicts are resolved at import time

```tsx
// If you have two Header components
import Header from '@/components/Header'
import AdminHeader from '@/components/admin/Header'

// Or use aliases
import { Header as MainHeader } from '@/components/Header'
import { Header as AdminHeader } from '@/components/admin/Header'
```

**Attribute vs Element selectors:**

Angular supports attribute selectors like `[appHighlight]`. In React, this pattern becomes a custom hook or wrapper component:

```typescript
// Angular
@Directive({ selector: '[appHighlight]' })

// React - use a hook or wrapper
function useHighlight(ref: RefObject<HTMLElement>) { ... }
// or
function Highlight({ children }) { ... }
```
