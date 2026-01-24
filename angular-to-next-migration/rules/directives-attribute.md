---
title: Convert Attribute Directives to Props/Hooks
impact: MEDIUM
impactDescription: Attribute behavior transformation
tags: directives, attribute, props, hooks
---

## Convert Attribute Directives to Props/Hooks

Replace Angular attribute directives with React props or custom hooks for reusable behavior.

**Angular Attribute Directive (before):**

```typescript
// highlight.directive.ts
import { Directive, ElementRef, HostListener, Input } from '@angular/core';

@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective {
  @Input() appHighlight = 'yellow';
  @Input() defaultColor = '';

  constructor(private el: ElementRef) {}

  @HostListener('mouseenter') onMouseEnter() {
    this.highlight(this.appHighlight || this.defaultColor || 'yellow');
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.highlight('');
  }

  private highlight(color: string) {
    this.el.nativeElement.style.backgroundColor = color;
  }
}
```

```html
<!-- usage.component.html -->
<p appHighlight="cyan">Hover to highlight cyan</p>
<p appHighlight defaultColor="pink">Hover to highlight pink</p>
```

**Next.js/React Pattern (after) - Custom Hook:**

```tsx
// hooks/useHighlight.ts
import { useState, useCallback } from 'react'

interface UseHighlightOptions {
  color?: string
  defaultColor?: string
}

export function useHighlight({
  color = 'yellow',
  defaultColor = ''
}: UseHighlightOptions = {}) {
  const [isHighlighted, setIsHighlighted] = useState(false)

  const highlightColor = color || defaultColor || 'yellow'

  const handlers = {
    onMouseEnter: useCallback(() => setIsHighlighted(true), []),
    onMouseLeave: useCallback(() => setIsHighlighted(false), []),
  }

  const style = {
    backgroundColor: isHighlighted ? highlightColor : undefined,
  }

  return { handlers, style, isHighlighted }
}
```

```tsx
// components/HighlightText.tsx
'use client'

import { useHighlight } from '@/hooks/useHighlight'

export function HighlightText() {
  const cyan = useHighlight({ color: 'cyan' })
  const pink = useHighlight({ defaultColor: 'pink' })

  return (
    <>
      <p {...cyan.handlers} style={cyan.style}>
        Hover to highlight cyan
      </p>
      <p {...pink.handlers} style={pink.style}>
        Hover to highlight pink
      </p>
    </>
  )
}
```

**Alternative: Higher-Order Component pattern:**

```tsx
// hoc/withHighlight.tsx
import { ComponentType, useState } from 'react'

interface WithHighlightProps {
  highlightColor?: string
}

export function withHighlight<P extends object>(
  WrappedComponent: ComponentType<P & { style?: React.CSSProperties }>
) {
  return function WithHighlightComponent({
    highlightColor = 'yellow',
    ...props
  }: P & WithHighlightProps) {
    const [isHovered, setIsHovered] = useState(false)

    return (
      <div
        onMouseEnter={() => setIsHovered(true)}
        onMouseLeave={() => setIsHovered(false)}
      >
        <WrappedComponent
          {...(props as P)}
          style={{ backgroundColor: isHovered ? highlightColor : undefined }}
        />
      </div>
    )
  }
}
```

**Directive to React pattern mapping:**

| Angular Directive Feature | React Equivalent |
|---------------------------|------------------|
| `@Input()` | Props or hook parameters |
| `@HostListener()` | Event handler props |
| `@HostBinding()` | Style/className props |
| `ElementRef` | `useRef()` hook |
| `Renderer2` | Direct DOM manipulation (rarely needed) |
| Constructor injection | Hook composition |

**Common attribute directive conversions:**

```tsx
// Tooltip directive -> Tooltip component/hook
// Angular: <button appTooltip="Help text">
// React:
<Tooltip content="Help text">
  <button>Help</button>
</Tooltip>

// Or with hook:
const { tooltipProps, Tooltip } = useTooltip('Help text')
<button {...tooltipProps}>Help</button>

// Copy directive -> useCopyToClipboard hook
// Angular: <button appCopyToClipboard="text">
// React:
const { copy, copied } = useCopyToClipboard()
<button onClick={() => copy('text')}>
  {copied ? 'Copied!' : 'Copy'}
</button>
```
