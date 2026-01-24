---
title: Convert Custom Structural Directives to Render Props
impact: MEDIUM
impactDescription: Custom template logic transformation
tags: directives, structural, render-props, children
---

## Convert Custom Structural Directives to Render Props

Replace Angular custom structural directives with React render props or children patterns.

**Angular Custom Structural Directive (before):**

```typescript
// if-permission.directive.ts
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';
import { AuthService } from './auth.service';

@Directive({
  selector: '[appIfPermission]'
})
export class IfPermissionDirective {
  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef,
    private authService: AuthService
  ) {}

  @Input() set appIfPermission(permission: string) {
    if (this.authService.hasPermission(permission)) {
      this.viewContainer.createEmbeddedView(this.templateRef);
    } else {
      this.viewContainer.clear();
    }
  }
}
```

```html
<!-- usage.component.html -->
<button *appIfPermission="'admin'">Delete User</button>

<div *appIfPermission="'editor'">
  <h2>Editor Tools</h2>
  <!-- Complex content -->
</div>
```

**Next.js/React Pattern (after) - Render Props:**

```tsx
// components/IfPermission.tsx
'use client'

import { ReactNode } from 'react'
import { useAuth } from '@/hooks/useAuth'

interface IfPermissionProps {
  permission: string
  children: ReactNode
  fallback?: ReactNode
}

export function IfPermission({
  permission,
  children,
  fallback = null
}: IfPermissionProps) {
  const { hasPermission } = useAuth()

  if (!hasPermission(permission)) {
    return <>{fallback}</>
  }

  return <>{children}</>
}
```

```tsx
// Usage
import { IfPermission } from '@/components/IfPermission'

export function AdminPanel() {
  return (
    <>
      <IfPermission permission="admin">
        <button>Delete User</button>
      </IfPermission>

      <IfPermission permission="editor">
        <div>
          <h2>Editor Tools</h2>
          {/* Complex content */}
        </div>
      </IfPermission>
    </>
  )
}
```

**With render prop for context access:**

```typescript
// Angular - passing context
@Directive({
  selector: '[appRepeat]'
})
export class RepeatDirective {
  @Input() set appRepeat(times: number) {
    this.viewContainer.clear();
    for (let i = 0; i < times; i++) {
      this.viewContainer.createEmbeddedView(this.templateRef, {
        $implicit: i,
        index: i,
        first: i === 0,
        last: i === times - 1
      });
    }
  }
}
```

```html
<!-- Angular usage -->
<ng-container *appRepeat="5; let i; let first = first">
  <span [class.highlight]="first">Item {{ i }}</span>
</ng-container>
```

```tsx
// React - render prop pattern
interface RepeatProps {
  times: number
  children: (context: {
    index: number
    first: boolean
    last: boolean
  }) => ReactNode
}

export function Repeat({ times, children }: RepeatProps) {
  return (
    <>
      {Array.from({ length: times }, (_, index) =>
        children({
          index,
          first: index === 0,
          last: index === times - 1,
        })
      )}
    </>
  )
}

// Usage
<Repeat times={5}>
  {({ index, first }) => (
    <span key={index} className={first ? 'highlight' : ''}>
      Item {index}
    </span>
  )}
</Repeat>
```

**Structural directive to React pattern mapping:**

| Angular Pattern | React Equivalent |
|-----------------|------------------|
| `TemplateRef` | `children` or render prop |
| `ViewContainerRef.createEmbeddedView()` | Conditional rendering |
| `ViewContainerRef.clear()` | Return `null` |
| Template context `$implicit` | Render prop arguments |
| `let-variable` | Destructured render prop params |

**Let directive (async pipe alternative):**

```typescript
// Angular
@Directive({ selector: '[appLet]' })
export class LetDirective<T> {
  @Input() set appLet(value: T) {
    this.viewContainer.clear();
    this.viewContainer.createEmbeddedView(this.templateRef, { appLet: value });
  }
}
```

```tsx
// React - just use the value directly or with a component
interface AwaitProps<T> {
  promise: Promise<T>
  children: (data: T) => ReactNode
  fallback?: ReactNode
}

export function Await<T>({ promise, children, fallback }: AwaitProps<T>) {
  const data = use(promise) // React 19 use() hook
  return <>{children(data)}</>
}

// Or with Suspense
<Suspense fallback={<Loading />}>
  <Await promise={fetchData()}>
    {(data) => <DataDisplay data={data} />}
  </Await>
</Suspense>
```
