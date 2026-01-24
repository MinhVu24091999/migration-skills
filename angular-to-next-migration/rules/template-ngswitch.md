---
title: "*ngSwitch to switch/conditional"
impact: MEDIUM
impactDescription: Multi-branch conditional rendering
tags: template, ngswitch, switch, conditional
---

## *ngSwitch to switch/conditional

Angular uses `*ngSwitch` directive. JSX uses JavaScript switch statements or object lookup patterns.

**Angular *ngSwitch (before):**

```html
<!-- Basic switch -->
<div [ngSwitch]="status">
  <p *ngSwitchCase="'loading'">Loading...</p>
  <p *ngSwitchCase="'success'">Data loaded!</p>
  <p *ngSwitchCase="'error'">An error occurred</p>
  <p *ngSwitchDefault>Unknown status</p>
</div>

<!-- With complex types -->
<div [ngSwitch]="user.role">
  <app-admin-dashboard *ngSwitchCase="'admin'"></app-admin-dashboard>
  <app-user-dashboard *ngSwitchCase="'user'"></app-user-dashboard>
  <app-guest-dashboard *ngSwitchDefault></app-guest-dashboard>
</div>

<!-- Multiple cases for same output -->
<div [ngSwitch]="day">
  <span *ngSwitchCase="'saturday'">Weekend!</span>
  <span *ngSwitchCase="'sunday'">Weekend!</span>
  <span *ngSwitchDefault>Weekday</span>
</div>

<!-- With enums -->
<div [ngSwitch]="status">
  <div *ngSwitchCase="Status.Pending">Pending review</div>
  <div *ngSwitchCase="Status.Approved">Approved</div>
  <div *ngSwitchCase="Status.Rejected">Rejected</div>
</div>
```

**Next.js JSX (after):**

**Pattern 1: Ternary chain (for 2-3 cases)**

```tsx
<div>
  {status === 'loading' ? (
    <p>Loading...</p>
  ) : status === 'success' ? (
    <p>Data loaded!</p>
  ) : status === 'error' ? (
    <p>An error occurred</p>
  ) : (
    <p>Unknown status</p>
  )}
</div>
```

**Pattern 2: Early return (cleaner for components)**

```tsx
function StatusMessage({ status }: { status: string }) {
  if (status === 'loading') return <p>Loading...</p>
  if (status === 'success') return <p>Data loaded!</p>
  if (status === 'error') return <p>An error occurred</p>
  return <p>Unknown status</p>
}

// Usage
<StatusMessage status={status} />
```

**Pattern 3: Object lookup (best for many cases)**

```tsx
const dashboardComponents = {
  admin: AdminDashboard,
  user: UserDashboard,
  guest: GuestDashboard,
} as const

function Dashboard({ role }: { role: string }) {
  const Component = dashboardComponents[role] || GuestDashboard
  return <Component />
}
```

**Pattern 4: Switch statement in function**

```tsx
function getStatusMessage(status: string) {
  switch (status) {
    case 'loading':
      return <p>Loading...</p>
    case 'success':
      return <p>Data loaded!</p>
    case 'error':
      return <p>An error occurred</p>
    default:
      return <p>Unknown status</p>
  }
}

// Usage
<div>{getStatusMessage(status)}</div>
```

**Pattern 5: Multiple cases for same output**

```tsx
function DayType({ day }: { day: string }) {
  const isWeekend = day === 'saturday' || day === 'sunday'
  return <span>{isWeekend ? 'Weekend!' : 'Weekday'}</span>
}

// Or with array
function DayType({ day }: { day: string }) {
  const weekends = ['saturday', 'sunday']
  return <span>{weekends.includes(day) ? 'Weekend!' : 'Weekday'}</span>
}
```

**Pattern 6: With TypeScript enums**

```tsx
enum Status {
  Pending = 'pending',
  Approved = 'approved',
  Rejected = 'rejected',
}

const statusMessages: Record<Status, string> = {
  [Status.Pending]: 'Pending review',
  [Status.Approved]: 'Approved',
  [Status.Rejected]: 'Rejected',
}

function StatusBadge({ status }: { status: Status }) {
  return <div>{statusMessages[status]}</div>
}
```

**Mapping:**

| Angular | JSX Pattern |
|---------|-------------|
| `[ngSwitch]="x"` | Switch on `x` value |
| `*ngSwitchCase="'a'"` | `case 'a':` or `x === 'a'` |
| `*ngSwitchDefault` | `default:` or final `else` |
| Multiple `*ngSwitchCase` | `includes()` or `\|\|` |
