---
title: Migrate CanDeactivate Guards to beforeunload/State
impact: MEDIUM
impactDescription: Unsaved changes confirmation pattern
tags: guards, forms, navigation, state
---

## Migrate CanDeactivate Guards to beforeunload/State

Convert Angular's CanDeactivate guards that prevent navigation with unsaved changes to React patterns using beforeunload events and navigation blocking.

**Angular Pattern (before):**

```typescript
// can-deactivate.guard.ts
import { Injectable } from '@angular/core';
import { CanDeactivate } from '@angular/router';
import { Observable } from 'rxjs';

export interface CanComponentDeactivate {
  canDeactivate: () => Observable<boolean> | Promise<boolean> | boolean;
}

@Injectable({ providedIn: 'root' })
export class CanDeactivateGuard implements CanDeactivate<CanComponentDeactivate> {
  canDeactivate(
    component: CanComponentDeactivate
  ): Observable<boolean> | Promise<boolean> | boolean {
    return component.canDeactivate ? component.canDeactivate() : true;
  }
}

// edit-form.component.ts
@Component({
  selector: 'app-edit-form',
  template: `
    <form [formGroup]="form">
      <input formControlName="name" />
      <button type="submit">Save</button>
    </form>
  `
})
export class EditFormComponent implements CanComponentDeactivate {
  form = this.fb.group({
    name: ['', Validators.required]
  });

  constructor(private fb: FormBuilder) {}

  canDeactivate(): boolean {
    if (this.form.dirty) {
      return confirm('You have unsaved changes. Leave anyway?');
    }
    return true;
  }
}

// app-routing.module.ts
{
  path: 'edit/:id',
  component: EditFormComponent,
  canDeactivate: [CanDeactivateGuard]
}
```

**Next.js Pattern (after) - useBeforeUnload Hook:**

```typescript
// hooks/useBeforeUnload.ts
'use client';

import { useEffect, useCallback } from 'react';

export function useBeforeUnload(
  isDirty: boolean,
  message = 'You have unsaved changes. Leave anyway?'
) {
  const handleBeforeUnload = useCallback(
    (event: BeforeUnloadEvent) => {
      if (isDirty) {
        event.preventDefault();
        event.returnValue = message; // For older browsers
        return message;
      }
    },
    [isDirty, message]
  );

  useEffect(() => {
    window.addEventListener('beforeunload', handleBeforeUnload);
    return () => {
      window.removeEventListener('beforeunload', handleBeforeUnload);
    };
  }, [handleBeforeUnload]);
}

// Usage in component
'use client';

import { useState } from 'react';
import { useBeforeUnload } from '@/hooks/useBeforeUnload';

export function EditForm() {
  const [formData, setFormData] = useState({ name: '' });
  const [isDirty, setIsDirty] = useState(false);

  useBeforeUnload(isDirty);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
    setIsDirty(true);
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await saveData(formData);
    setIsDirty(false);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" value={formData.name} onChange={handleChange} />
      <button type="submit">Save</button>
    </form>
  );
}
```

**Using Next.js Router events:**

```typescript
// hooks/useNavigationGuard.ts
'use client';

import { useEffect, useCallback, useRef } from 'react';
import { useRouter, usePathname } from 'next/navigation';

export function useNavigationGuard(
  shouldBlock: boolean,
  onBlock?: () => boolean // Return true to allow navigation
) {
  const router = useRouter();
  const pathname = usePathname();
  const shouldBlockRef = useRef(shouldBlock);

  // Keep ref updated
  useEffect(() => {
    shouldBlockRef.current = shouldBlock;
  }, [shouldBlock]);

  // Handle browser back/forward
  useEffect(() => {
    const handleBeforeUnload = (e: BeforeUnloadEvent) => {
      if (shouldBlockRef.current) {
        e.preventDefault();
        e.returnValue = '';
      }
    };

    window.addEventListener('beforeunload', handleBeforeUnload);
    return () => window.removeEventListener('beforeunload', handleBeforeUnload);
  }, []);

  // Handle popstate (back/forward buttons)
  useEffect(() => {
    const handlePopState = (e: PopStateEvent) => {
      if (shouldBlockRef.current) {
        const confirmLeave = onBlock?.() ?? confirm('You have unsaved changes. Leave?');
        if (!confirmLeave) {
          // Push current state back
          window.history.pushState(null, '', pathname);
        }
      }
    };

    window.addEventListener('popstate', handlePopState);
    return () => window.removeEventListener('popstate', handlePopState);
  }, [pathname, onBlock]);

  // Wrap router.push for programmatic navigation
  const guardedPush = useCallback(
    (href: string) => {
      if (shouldBlockRef.current) {
        const confirmLeave = onBlock?.() ?? confirm('You have unsaved changes. Leave?');
        if (!confirmLeave) return;
      }
      router.push(href);
    },
    [router, onBlock]
  );

  return { guardedPush };
}
```

**Comprehensive form guard component:**

```typescript
// components/FormGuard.tsx
'use client';

import { useEffect, useRef, ReactNode } from 'react';
import { useRouter, usePathname } from 'next/navigation';

interface FormGuardProps {
  isDirty: boolean;
  message?: string;
  children: ReactNode;
  onConfirm?: () => Promise<boolean> | boolean;
}

export function FormGuard({
  isDirty,
  message = 'You have unsaved changes. Are you sure you want to leave?',
  children,
  onConfirm,
}: FormGuardProps) {
  const router = useRouter();
  const pathname = usePathname();
  const isDirtyRef = useRef(isDirty);

  useEffect(() => {
    isDirtyRef.current = isDirty;
  }, [isDirty]);

  // Browser close/refresh
  useEffect(() => {
    const handler = (e: BeforeUnloadEvent) => {
      if (isDirtyRef.current) {
        e.preventDefault();
        e.returnValue = message;
      }
    };

    window.addEventListener('beforeunload', handler);
    return () => window.removeEventListener('beforeunload', handler);
  }, [message]);

  // Intercept link clicks
  useEffect(() => {
    const handleClick = async (e: MouseEvent) => {
      const target = e.target as HTMLElement;
      const anchor = target.closest('a');

      if (!anchor || !isDirtyRef.current) return;

      const href = anchor.getAttribute('href');
      if (!href || href.startsWith('#') || href === pathname) return;

      e.preventDefault();

      const shouldLeave = onConfirm
        ? await onConfirm()
        : confirm(message);

      if (shouldLeave) {
        router.push(href);
      }
    };

    document.addEventListener('click', handleClick, true);
    return () => document.removeEventListener('click', handleClick, true);
  }, [router, pathname, message, onConfirm]);

  return <>{children}</>;
}

// Usage
'use client';

import { FormGuard } from '@/components/FormGuard';

export function EditPage() {
  const [isDirty, setIsDirty] = useState(false);

  return (
    <FormGuard
      isDirty={isDirty}
      onConfirm={() => confirm('Discard changes?')}
    >
      <form>
        {/* form fields */}
      </form>
    </FormGuard>
  );
}
```

**Using react-hook-form with guard:**

```typescript
// components/GuardedForm.tsx
'use client';

import { useForm, FormProvider } from 'react-hook-form';
import { useBeforeUnload } from '@/hooks/useBeforeUnload';

interface GuardedFormProps<T> {
  defaultValues: T;
  onSubmit: (data: T) => Promise<void>;
  children: React.ReactNode;
}

export function GuardedForm<T extends Record<string, any>>({
  defaultValues,
  onSubmit,
  children,
}: GuardedFormProps<T>) {
  const methods = useForm<T>({ defaultValues });
  const { formState: { isDirty }, reset } = methods;

  useBeforeUnload(isDirty);

  const handleSubmit = async (data: T) => {
    await onSubmit(data);
    reset(data); // Reset dirty state after successful save
  };

  return (
    <FormProvider {...methods}>
      <form onSubmit={methods.handleSubmit(handleSubmit)}>
        {children}
      </form>
    </FormProvider>
  );
}
```

**Dialog-based confirmation:**

```typescript
// components/UnsavedChangesDialog.tsx
'use client';

import { useEffect, useState } from 'react';
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from '@/components/ui/alert-dialog';

interface Props {
  isDirty: boolean;
  onConfirm: () => void;
  onCancel: () => void;
}

export function UnsavedChangesDialog({ isDirty, onConfirm, onCancel }: Props) {
  const [showDialog, setShowDialog] = useState(false);
  const [pendingNavigation, setPendingNavigation] = useState<string | null>(null);

  // This would be triggered by navigation guard
  const triggerDialog = (href: string) => {
    if (isDirty) {
      setPendingNavigation(href);
      setShowDialog(true);
    }
  };

  return (
    <AlertDialog open={showDialog} onOpenChange={setShowDialog}>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>Unsaved Changes</AlertDialogTitle>
          <AlertDialogDescription>
            You have unsaved changes. Are you sure you want to leave?
            Your changes will be lost.
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel onClick={onCancel}>Stay</AlertDialogCancel>
          <AlertDialogAction onClick={onConfirm}>Leave</AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

| Angular | Next.js |
|---------|---------|
| `CanDeactivate` interface | `useBeforeUnload` hook |
| `canDeactivate()` method | Component state + event handlers |
| Route config `canDeactivate` | Wrapper component or hook |
| `CanComponentDeactivate` | `isDirty` prop/state |
| Observable return | Promise or sync boolean |
| Guard service injection | Hook composition |
| Router navigation events | `beforeunload` + link interception |
| Component interface | Props-based configuration |
