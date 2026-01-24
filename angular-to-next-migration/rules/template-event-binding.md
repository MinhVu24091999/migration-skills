---
title: "(click) to onClick"
impact: CRITICAL
impactDescription: Event handling syntax
tags: template, events, binding, handlers
---

## (click) to onClick

Angular uses `(event)` syntax for event binding. React uses `onEvent` props with camelCase naming.

**Angular Event Binding (before):**

```html
<!-- Click events -->
<button (click)="handleClick()">Click me</button>
<button (click)="handleClick($event)">With event</button>
<button (click)="handleClick(item)">With argument</button>

<!-- Other events -->
<input (input)="onInput($event)">
<input (change)="onChange($event)">
<input (focus)="onFocus()">
<input (blur)="onBlur()">
<form (submit)="onSubmit($event)">
<div (mouseenter)="onMouseEnter()">
<div (mouseleave)="onMouseLeave()">
<div (scroll)="onScroll($event)">

<!-- Keyboard events -->
<input (keydown)="onKeyDown($event)">
<input (keyup)="onKeyUp($event)">
<input (keyup.enter)="onEnter()">
<input (keydown.escape)="onEscape()">
<input (keydown.ctrl.s)="onSave($event)">

<!-- Multiple events -->
<input (focus)="onFocus()" (blur)="onBlur()">

<!-- Stop propagation / prevent default -->
<a href="#" (click)="onClick($event); $event.preventDefault()">Link</a>
<div (click)="onClick(); $event.stopPropagation()">Nested</div>

<!-- Custom component events -->
<app-modal (closed)="onModalClosed()"></app-modal>
<app-form (submitted)="onFormSubmitted($event)"></app-form>
```

**Next.js JSX (after):**

```tsx
'use client'

// Click events
<button onClick={handleClick}>Click me</button>
<button onClick={(e) => handleClick(e)}>With event</button>
<button onClick={() => handleClick(item)}>With argument</button>

// Other events
<input onInput={(e) => onInput(e)} />
<input onChange={(e) => onChange(e)} />
<input onFocus={onFocus} />
<input onBlur={onBlur} />
<form onSubmit={(e) => onSubmit(e)}>
<div onMouseEnter={onMouseEnter}>
<div onMouseLeave={onMouseLeave}>
<div onScroll={(e) => onScroll(e)}>

// Keyboard events
<input onKeyDown={(e) => onKeyDown(e)} />
<input onKeyUp={(e) => onKeyUp(e)} />
<input onKeyUp={(e) => e.key === 'Enter' && onEnter()} />
<input onKeyDown={(e) => e.key === 'Escape' && onEscape()} />
<input onKeyDown={(e) => {
  if (e.ctrlKey && e.key === 's') {
    e.preventDefault()
    onSave(e)
  }
}} />

// Multiple events
<input onFocus={onFocus} onBlur={onBlur} />

// Stop propagation / prevent default
<a
  href="#"
  onClick={(e) => {
    e.preventDefault()
    onClick()
  }}
>Link</a>

<div onClick={(e) => {
  e.stopPropagation()
  onClick()
}}>Nested</div>

// Custom component events (callback props)
<Modal onClose={onModalClosed} />
<Form onSubmit={(data) => onFormSubmitted(data)} />
```

**Event handler types:**

```tsx
'use client'

import { MouseEvent, KeyboardEvent, ChangeEvent, FormEvent } from 'react'

function EventExamples() {
  const handleClick = (e: MouseEvent<HTMLButtonElement>) => {
    console.log('Clicked at:', e.clientX, e.clientY)
  }

  const handleKeyDown = (e: KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Enter') {
      console.log('Enter pressed')
    }
  }

  const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
    console.log('Value:', e.target.value)
  }

  const handleSubmit = (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault()
    console.log('Form submitted')
  }

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} onKeyDown={handleKeyDown} />
      <button onClick={handleClick}>Submit</button>
    </form>
  )
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `(click)` | `onClick` |
| `(input)` | `onInput` |
| `(change)` | `onChange` |
| `(submit)` | `onSubmit` |
| `(keydown)` | `onKeyDown` |
| `(keyup)` | `onKeyUp` |
| `(keyup.enter)` | `onKeyUp` + check `e.key` |
| `(mouseenter)` | `onMouseEnter` |
| `(mouseleave)` | `onMouseLeave` |
| `$event` | Event parameter `(e)` |
| `$event.preventDefault()` | `e.preventDefault()` |
| `(customEvent)` | `onCustomEvent` callback prop |
