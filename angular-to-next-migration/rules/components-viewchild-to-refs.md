---
title: @ViewChild to useRef
impact: HIGH
impactDescription: DOM element and component references
tags: components, viewchild, refs, dom
---

## @ViewChild to useRef

Angular uses `@ViewChild` to get references to child elements or components. React uses `useRef` for DOM elements and lifting state for component communication.

**Angular @ViewChild (before):**

```typescript
// form.component.ts
import { Component, ViewChild, ElementRef, AfterViewInit } from '@angular/core';
import { NgForm } from '@angular/forms';

@Component({
  selector: 'app-form',
  template: `
    <form #myForm="ngForm" (ngSubmit)="onSubmit()">
      <input #nameInput type="text" name="name" ngModel required>
      <input #emailInput type="email" name="email" ngModel required>
      <button type="submit">Submit</button>
    </form>
    <video #videoPlayer src="video.mp4"></video>
    <app-modal #modal></app-modal>
  `
})
export class FormComponent implements AfterViewInit {
  @ViewChild('myForm') form!: NgForm;
  @ViewChild('nameInput') nameInput!: ElementRef<HTMLInputElement>;
  @ViewChild('emailInput') emailInput!: ElementRef<HTMLInputElement>;
  @ViewChild('videoPlayer') video!: ElementRef<HTMLVideoElement>;
  @ViewChild('modal') modal!: ModalComponent;

  ngAfterViewInit(): void {
    // Focus the name input on load
    this.nameInput.nativeElement.focus();
  }

  onSubmit(): void {
    if (this.form.valid) {
      console.log(this.form.value);
    }
  }

  playVideo(): void {
    this.video.nativeElement.play();
  }

  openModal(): void {
    this.modal.open();
  }
}
```

**Next.js useRef (after):**

```tsx
// components/Form.tsx
'use client'

import { useRef, useEffect, useState } from 'react'
import { useForm } from 'react-hook-form'
import Modal, { ModalHandle } from './Modal'

interface FormData {
  name: string
  email: string
}

export default function Form() {
  const nameInputRef = useRef<HTMLInputElement>(null)
  const emailInputRef = useRef<HTMLInputElement>(null)
  const videoRef = useRef<HTMLVideoElement>(null)
  const modalRef = useRef<ModalHandle>(null)

  const { register, handleSubmit, formState: { errors } } = useForm<FormData>()

  // Focus on mount (replaces ngAfterViewInit)
  useEffect(() => {
    nameInputRef.current?.focus()
  }, [])

  const onSubmit = (data: FormData) => {
    console.log(data)
  }

  const playVideo = () => {
    videoRef.current?.play()
  }

  const openModal = () => {
    modalRef.current?.open()
  }

  return (
    <>
      <form onSubmit={handleSubmit(onSubmit)}>
        <input
          {...register('name', { required: true })}
          ref={nameInputRef}
          type="text"
        />
        <input
          {...register('email', { required: true })}
          ref={emailInputRef}
          type="email"
        />
        <button type="submit">Submit</button>
      </form>

      <video ref={videoRef} src="video.mp4" />

      <Modal ref={modalRef} />
      <button onClick={openModal}>Open Modal</button>
    </>
  )
}
```

**Component ref with useImperativeHandle:**

```tsx
// components/Modal.tsx
'use client'

import { forwardRef, useImperativeHandle, useState } from 'react'

export interface ModalHandle {
  open: () => void
  close: () => void
}

interface ModalProps {
  children?: React.ReactNode
}

const Modal = forwardRef<ModalHandle, ModalProps>(({ children }, ref) => {
  const [isOpen, setIsOpen] = useState(false)

  useImperativeHandle(ref, () => ({
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
  }))

  if (!isOpen) return null

  return (
    <div className="modal-overlay">
      <div className="modal">
        {children}
        <button onClick={() => setIsOpen(false)}>Close</button>
      </div>
    </div>
  )
})

Modal.displayName = 'Modal'
export default Modal
```

**Mapping:**

| Angular | React |
|---------|-------|
| `@ViewChild('ref')` | `useRef()` |
| `ElementRef<T>` | `RefObject<T>` |
| `nativeElement` | `.current` |
| `ngAfterViewInit` | `useEffect(() => {}, [])` |
| Child component ref | `forwardRef` + `useImperativeHandle` |
