---
title: Convert Module Imports to ES Modules
impact: HIGH
impactDescription: Simplifies import patterns
tags: modules, imports, esm, migration
---

## Convert Module Imports to ES Modules

Angular NgModule imports are different from ES module imports. Convert Angular module imports to standard ES imports.

**Angular Module Imports (before):**

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { CommonModule } from '@angular/common';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';

// Feature modules
import { SharedModule } from './shared/shared.module';
import { UsersModule } from './users/users.module';

@NgModule({
  imports: [
    BrowserModule,      // Platform module
    CommonModule,       // *ngIf, *ngFor, pipes
    FormsModule,        // Template-driven forms
    ReactiveFormsModule, // Reactive forms
    HttpClientModule,   // HTTP client
    SharedModule,       // Custom shared module
    UsersModule         // Feature module
  ]
})
export class AppModule { }
```

**Next.js ES Imports (after):**

```tsx
// No module registration needed
// Just import what you use directly in components

// components/UserList.tsx
import { useState } from 'react'           // React hooks
import Link from 'next/link'               // Routing
import Image from 'next/image'             // Images
import { useForm } from 'react-hook-form'  // Forms

// Direct component imports
import Button from '@/components/ui/Button'
import Card from '@/components/ui/Card'

// Utility imports
import { formatDate } from '@/lib/utils'
import { getUsers } from '@/lib/api'
```

**Angular module to ES import mapping:**

| Angular Module | ES Import Equivalent |
|---------------|---------------------|
| `CommonModule` | Not needed - JSX handles conditionals/loops |
| `FormsModule` | `react-hook-form` or controlled components |
| `ReactiveFormsModule` | `react-hook-form` |
| `HttpClientModule` | Native `fetch` or libraries |
| `RouterModule` | `next/link`, `next/navigation` |
| `BrowserModule` | Not needed |
| Custom `SharedModule` | Direct component imports |
| Feature modules | Direct imports from feature folders |

**Importing utilities (replacing CommonModule features):**

```tsx
// CommonModule provided pipes - use functions instead
import { format } from 'date-fns'        // DatePipe
import { formatCurrency } from '@/lib/format' // CurrencyPipe

// CommonModule provided directives - use JSX
// *ngIf -> conditional rendering
// *ngFor -> .map()
// No import needed - it's just JavaScript!
```

**Key insight:** Angular modules bundle functionality that must be imported together. ES modules let you import exactly what you need, where you need it.
