---
title: Shared Modules to Component Libraries
impact: MEDIUM
impactDescription: Reusable component organization
tags: modules, shared, components, organization
---

## Shared Modules to Component Libraries

Angular SharedModules bundle reusable components, directives, and pipes. In Next.js, organize shared components in a `components/` directory with direct exports.

**Angular SharedModule (before):**

```typescript
// shared/shared.module.ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { RouterModule } from '@angular/router';

// Components
import { ButtonComponent } from './components/button/button.component';
import { CardComponent } from './components/card/card.component';
import { ModalComponent } from './components/modal/modal.component';
import { LoadingSpinnerComponent } from './components/loading-spinner/loading-spinner.component';

// Directives
import { HighlightDirective } from './directives/highlight.directive';
import { TooltipDirective } from './directives/tooltip.directive';

// Pipes
import { TruncatePipe } from './pipes/truncate.pipe';
import { TimeAgoPipe } from './pipes/time-ago.pipe';

@NgModule({
  declarations: [
    ButtonComponent,
    CardComponent,
    ModalComponent,
    LoadingSpinnerComponent,
    HighlightDirective,
    TooltipDirective,
    TruncatePipe,
    TimeAgoPipe
  ],
  imports: [
    CommonModule,
    FormsModule,
    RouterModule
  ],
  exports: [
    // Re-export Angular modules
    CommonModule,
    FormsModule,
    // Export components
    ButtonComponent,
    CardComponent,
    ModalComponent,
    LoadingSpinnerComponent,
    HighlightDirective,
    TooltipDirective,
    TruncatePipe,
    TimeAgoPipe
  ]
})
export class SharedModule { }
```

**Next.js Component Library (after):**

```
components/
├── ui/
│   ├── index.ts          # Barrel export
│   ├── Button.tsx
│   ├── Button.module.css
│   ├── Card.tsx
│   ├── Card.module.css
│   ├── Modal.tsx
│   └── LoadingSpinner.tsx
├── hooks/
│   ├── index.ts
│   ├── useTooltip.ts     # Directive -> Hook
│   └── useHighlight.ts
└── utils/
    ├── index.ts
    ├── truncate.ts       # Pipe -> Function
    └── timeAgo.ts
```

**Barrel export file:**

```typescript
// components/ui/index.ts
export { default as Button } from './Button'
export { default as Card } from './Card'
export { default as Modal } from './Modal'
export { default as LoadingSpinner } from './LoadingSpinner'
```

**Usage in components:**

```tsx
// app/users/page.tsx
import { Button, Card, LoadingSpinner } from '@/components/ui'
import { truncate, timeAgo } from '@/lib/utils'
import { useTooltip } from '@/hooks/useTooltip'

export default function UsersPage() {
  return (
    <Card>
      <h1>Users</h1>
      <Button>Add User</Button>
    </Card>
  )
}
```

**Migration mapping:**

| SharedModule Export | Next.js Location |
|--------------------|------------------|
| Components | `components/ui/` |
| Directives | `hooks/` (as custom hooks) |
| Pipes | `lib/utils/` (as functions) |
| Re-exported modules | Not needed |

**Note:** No module registration needed. Just import components directly where used. Tree-shaking handles unused exports.
