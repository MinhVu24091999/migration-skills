---
title: @HostBinding/@HostListener to Event Handlers
impact: MEDIUM
impactDescription: Host element interaction patterns
tags: components, hostbinding, hostlistener, events
---

## @HostBinding/@HostListener to Event Handlers

Angular uses `@HostBinding` and `@HostListener` to interact with the host element. React handles this through wrapper elements and event handlers.

**Angular Host Decorators (before):**

```typescript
// tooltip.directive.ts
import { Directive, HostBinding, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appTooltip]'
})
export class TooltipDirective {
  @Input('appTooltip') tooltipText = '';

  @HostBinding('class.has-tooltip') hasTooltip = true;
  @HostBinding('attr.data-tooltip') get tooltip() {
    return this.tooltipText;
  }
  @HostBinding('style.position') position = 'relative';

  @HostListener('mouseenter') onMouseEnter() {
    this.showTooltip();
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.hideTooltip();
  }

  @HostListener('window:resize', ['$event'])
  onResize(event: Event) {
    this.repositionTooltip();
  }

  private showTooltip() { /* ... */ }
  private hideTooltip() { /* ... */ }
  private repositionTooltip() { /* ... */ }
}

// button.component.ts
@Component({
  selector: 'app-button',
  template: `<ng-content></ng-content>`
})
export class ButtonComponent {
  @HostBinding('class.disabled') @Input() disabled = false;
  @HostBinding('attr.role') role = 'button';
  @HostBinding('tabIndex') tabIndex = 0;

  @HostListener('click', ['$event'])
  onClick(event: MouseEvent) {
    if (this.disabled) {
      event.preventDefault();
      event.stopPropagation();
    }
  }

  @HostListener('keydown.enter')
  @HostListener('keydown.space')
  onKeyDown() {
    this.handleActivation();
  }
}
```

**Next.js Patterns (after):**

**Pattern 1: Wrapper element approach**

```tsx
// components/Button.tsx
'use client'

import { KeyboardEvent, MouseEvent, ReactNode } from 'react'
import styles from './Button.module.css'
import clsx from 'clsx'

interface ButtonProps {
  disabled?: boolean
  children: ReactNode
  onClick?: () => void
}

export default function Button({
  disabled = false,
  children,
  onClick
}: ButtonProps) {
  const handleClick = (e: MouseEvent) => {
    if (disabled) {
      e.preventDefault()
      e.stopPropagation()
      return
    }
    onClick?.()
  }

  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Enter' || e.key === ' ') {
      onClick?.()
    }
  }

  return (
    <div
      className={clsx(styles.button, disabled && styles.disabled)}
      role="button"
      tabIndex={disabled ? -1 : 0}
      onClick={handleClick}
      onKeyDown={handleKeyDown}
    >
      {children}
    </div>
  )
}
```

**Pattern 2: Custom hook for tooltip (replacing directive)**

```tsx
// hooks/useTooltip.ts
'use client'

import { useState, useCallback, useEffect } from 'react'

export function useTooltip(text: string) {
  const [isVisible, setIsVisible] = useState(false)

  const onMouseEnter = useCallback(() => setIsVisible(true), [])
  const onMouseLeave = useCallback(() => setIsVisible(false), [])

  // Window resize listener
  useEffect(() => {
    const handleResize = () => {
      // Reposition logic
    }

    window.addEventListener('resize', handleResize)
    return () => window.removeEventListener('resize', handleResize)
  }, [])

  const tooltipProps = {
    onMouseEnter,
    onMouseLeave,
    'data-tooltip': text,
    className: 'has-tooltip',
    style: { position: 'relative' as const }
  }

  return { tooltipProps, isVisible }
}

// Usage
function MyComponent() {
  const { tooltipProps, isVisible } = useTooltip('Helpful text')

  return (
    <div {...tooltipProps}>
      Hover me
      {isVisible && <div className="tooltip">Helpful text</div>}
    </div>
  )
}
```

**Pattern 3: Higher-order component**

```tsx
// components/withTooltip.tsx
import { ComponentType } from 'react'

interface WithTooltipProps {
  tooltip: string
}

export function withTooltip<P extends object>(
  WrappedComponent: ComponentType<P>
) {
  return function WithTooltip(props: P & WithTooltipProps) {
    const { tooltip, ...rest } = props

    return (
      <div className="tooltip-wrapper" data-tooltip={tooltip}>
        <WrappedComponent {...(rest as P)} />
      </div>
    )
  }
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `@HostBinding('class.x')` | `className={clsx(condition && 'x')}` |
| `@HostBinding('attr.x')` | Direct attribute: `x={value}` |
| `@HostBinding('style.x')` | `style={{ x: value }}` |
| `@HostListener('click')` | `onClick={handler}` |
| `@HostListener('window:x')` | `useEffect` with `addEventListener` |
| Directive on host | Custom hook or wrapper |
