---
title: Convert Custom Attribute Directives to Custom Hooks
impact: MEDIUM
impactDescription: Reusable behavior extraction
tags: directives, attribute, hooks, custom
---

## Convert Custom Attribute Directives to Custom Hooks

Replace Angular custom attribute directives with React custom hooks for reusable behavior.

**Angular Custom Attribute Directive (before):**

```typescript
// click-outside.directive.ts
import { Directive, ElementRef, EventEmitter, HostListener, Output } from '@angular/core';

@Directive({
  selector: '[appClickOutside]'
})
export class ClickOutsideDirective {
  @Output() appClickOutside = new EventEmitter<MouseEvent>();

  constructor(private elementRef: ElementRef) {}

  @HostListener('document:click', ['$event'])
  onClick(event: MouseEvent): void {
    const clickedInside = this.elementRef.nativeElement.contains(event.target);
    if (!clickedInside) {
      this.appClickOutside.emit(event);
    }
  }
}
```

```html
<!-- dropdown.component.html -->
<div class="dropdown" (appClickOutside)="closeDropdown()">
  <button (click)="toggleDropdown()">Menu</button>
  <ul *ngIf="isOpen">
    <li>Option 1</li>
    <li>Option 2</li>
  </ul>
</div>
```

**Next.js/React Pattern (after) - Custom Hook:**

```tsx
// hooks/useClickOutside.ts
import { useEffect, useRef, RefObject } from 'react'

export function useClickOutside<T extends HTMLElement>(
  callback: (event: MouseEvent) => void
): RefObject<T> {
  const ref = useRef<T>(null)

  useEffect(() => {
    function handleClick(event: MouseEvent) {
      if (ref.current && !ref.current.contains(event.target as Node)) {
        callback(event)
      }
    }

    document.addEventListener('click', handleClick)
    return () => document.removeEventListener('click', handleClick)
  }, [callback])

  return ref
}
```

```tsx
// components/Dropdown.tsx
'use client'

import { useState, useCallback } from 'react'
import { useClickOutside } from '@/hooks/useClickOutside'

export function Dropdown() {
  const [isOpen, setIsOpen] = useState(false)

  const closeDropdown = useCallback(() => setIsOpen(false), [])
  const ref = useClickOutside<HTMLDivElement>(closeDropdown)

  return (
    <div className="dropdown" ref={ref}>
      <button onClick={() => setIsOpen(!isOpen)}>Menu</button>
      {isOpen && (
        <ul>
          <li>Option 1</li>
          <li>Option 2</li>
        </ul>
      )}
    </div>
  )
}
```

**Debounce input directive to hook:**

```typescript
// Angular - debounce.directive.ts
@Directive({
  selector: '[appDebounce]'
})
export class DebounceDirective implements OnDestroy {
  @Input() debounceTime = 300;
  @Output() debounced = new EventEmitter<string>();

  private subject = new Subject<string>();
  private subscription: Subscription;

  constructor() {
    this.subscription = this.subject.pipe(
      debounceTime(this.debounceTime),
      distinctUntilChanged()
    ).subscribe(value => this.debounced.emit(value));
  }

  @HostListener('input', ['$event.target.value'])
  onInput(value: string) {
    this.subject.next(value);
  }

  ngOnDestroy() {
    this.subscription.unsubscribe();
  }
}
```

```tsx
// hooks/useDebounce.ts
import { useState, useEffect } from 'react'

export function useDebounce<T>(value: T, delay: number = 300): T {
  const [debouncedValue, setDebouncedValue] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay)
    return () => clearTimeout(timer)
  }, [value, delay])

  return debouncedValue
}

// Usage
function SearchInput() {
  const [query, setQuery] = useState('')
  const debouncedQuery = useDebounce(query, 300)

  useEffect(() => {
    if (debouncedQuery) {
      // Perform search
      searchApi(debouncedQuery)
    }
  }, [debouncedQuery])

  return (
    <input
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      placeholder="Search..."
    />
  )
}
```

**Directive feature to hook mapping:**

| Angular Directive Feature | React Hook Equivalent |
|---------------------------|----------------------|
| `ElementRef` | `useRef()` |
| `@HostListener()` | `useEffect()` with event listeners |
| `@Output() EventEmitter` | Callback parameter |
| `@Input()` | Hook parameters |
| `ngOnDestroy` | `useEffect()` cleanup function |
| `Renderer2` | Direct ref manipulation |

**Intersection Observer directive to hook:**

```typescript
// Angular
@Directive({ selector: '[appIntersection]' })
export class IntersectionDirective implements OnInit, OnDestroy {
  @Output() visible = new EventEmitter<boolean>();
  private observer: IntersectionObserver;

  constructor(private el: ElementRef) {}

  ngOnInit() {
    this.observer = new IntersectionObserver(([entry]) => {
      this.visible.emit(entry.isIntersecting);
    });
    this.observer.observe(this.el.nativeElement);
  }

  ngOnDestroy() {
    this.observer.disconnect();
  }
}
```

```tsx
// hooks/useIntersection.ts
import { useEffect, useRef, useState, RefObject } from 'react'

interface UseIntersectionOptions extends IntersectionObserverInit {}

export function useIntersection<T extends HTMLElement>(
  options?: UseIntersectionOptions
): [RefObject<T>, boolean] {
  const ref = useRef<T>(null)
  const [isVisible, setIsVisible] = useState(false)

  useEffect(() => {
    const element = ref.current
    if (!element) return

    const observer = new IntersectionObserver(([entry]) => {
      setIsVisible(entry.isIntersecting)
    }, options)

    observer.observe(element)
    return () => observer.disconnect()
  }, [options])

  return [ref, isVisible]
}

// Usage
function LazyImage({ src, alt }) {
  const [ref, isVisible] = useIntersection<HTMLDivElement>({ threshold: 0.1 })

  return (
    <div ref={ref}>
      {isVisible && <img src={src} alt={alt} />}
    </div>
  )
}
```
