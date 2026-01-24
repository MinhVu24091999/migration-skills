---
title: Template Refs Work Differently
impact: MEDIUM
impactDescription: DOM access patterns differ between frameworks
tags: gotchas, refs, dom, templates
---

## Template Refs Work Differently

Angular uses template reference variables (#ref) and @ViewChild. React uses useRef hook with ref prop.

**Angular Template Refs (before):**

```typescript
// Angular template reference variables
@Component({
  selector: 'app-form',
  template: `
    <!-- Template reference variable -->
    <input #nameInput type="text" />
    <button (click)="focusInput()">Focus</button>

    <!-- Ref to component -->
    <app-modal #modal></app-modal>
    <button (click)="modal.open()">Open Modal</button>

    <!-- Multiple refs with QueryList -->
    <div *ngFor="let item of items">
      <input #itemInputs />
    </div>

    <!-- Ref with ngIf -->
    <div *ngIf="showPanel" #panel>Panel Content</div>
  `
})
export class FormComponent implements AfterViewInit {
  @ViewChild('nameInput') nameInput!: ElementRef<HTMLInputElement>;
  @ViewChild('modal') modal!: ModalComponent;
  @ViewChild('panel') panel?: ElementRef<HTMLDivElement>;
  @ViewChildren('itemInputs') itemInputs!: QueryList<ElementRef<HTMLInputElement>>;

  showPanel = false;
  items = ['a', 'b', 'c'];

  ngAfterViewInit() {
    // Refs available here
    this.nameInput.nativeElement.focus();

    // QueryList changes subscription
    this.itemInputs.changes.subscribe(inputs => {
      console.log('Input count:', inputs.length);
    });
  }

  focusInput() {
    this.nameInput.nativeElement.focus();
  }

  focusAllInputs() {
    this.itemInputs.forEach(input => {
      input.nativeElement.style.backgroundColor = 'yellow';
    });
  }
}
```

**React Refs (after):**

```tsx
// React useRef hook
'use client'

import { useRef, useEffect, forwardRef, useImperativeHandle } from 'react';

export function FormComponent() {
  const nameInputRef = useRef<HTMLInputElement>(null);
  const modalRef = useRef<ModalHandle>(null);
  const panelRef = useRef<HTMLDivElement>(null);
  const itemInputRefs = useRef<(HTMLInputElement | null)[]>([]);

  const [showPanel, setShowPanel] = useState(false);
  const items = ['a', 'b', 'c'];

  useEffect(() => {
    // Ref available after render
    nameInputRef.current?.focus();
  }, []);

  const focusInput = () => {
    nameInputRef.current?.focus();
  };

  const openModal = () => {
    modalRef.current?.open();
  };

  const focusAllInputs = () => {
    itemInputRefs.current.forEach(input => {
      if (input) {
        input.style.backgroundColor = 'yellow';
      }
    });
  };

  return (
    <>
      {/* Basic ref */}
      <input ref={nameInputRef} type="text" />
      <button onClick={focusInput}>Focus</button>

      {/* Ref to component with imperative handle */}
      <Modal ref={modalRef} />
      <button onClick={openModal}>Open Modal</button>

      {/* Multiple refs with callback pattern */}
      {items.map((item, index) => (
        <div key={item}>
          <input
            ref={el => { itemInputRefs.current[index] = el; }}
          />
        </div>
      ))}

      {/* Conditional ref */}
      {showPanel && <div ref={panelRef}>Panel Content</div>}
    </>
  );
}

// Component that exposes imperative methods
interface ModalHandle {
  open: () => void;
  close: () => void;
}

const Modal = forwardRef<ModalHandle, {}>(function Modal(props, ref) {
  const [isOpen, setIsOpen] = useState(false);

  // Expose methods to parent
  useImperativeHandle(ref, () => ({
    open: () => setIsOpen(true),
    close: () => setIsOpen(false),
  }));

  if (!isOpen) return null;

  return (
    <div className="modal">
      <button onClick={() => setIsOpen(false)}>Close</button>
    </div>
  );
});
```

**Ref patterns comparison:**

| Angular | React |
|---------|-------|
| `#ref` in template | `ref={refVariable}` |
| `@ViewChild('ref')` | `useRef()` |
| `@ViewChildren('ref')` | Array of refs or callback refs |
| `ElementRef.nativeElement` | `ref.current` |
| Component ref | `forwardRef` + `useImperativeHandle` |
| `AfterViewInit` | `useEffect` |
| `QueryList.changes` | Re-render with new array |

**Callback refs for dynamic elements:**

```tsx
// Managing refs for dynamic lists
function DynamicList({ items }: { items: string[] }) {
  const itemRefs = useRef<Map<string, HTMLDivElement>>(new Map());

  const setRef = (id: string) => (el: HTMLDivElement | null) => {
    if (el) {
      itemRefs.current.set(id, el);
    } else {
      itemRefs.current.delete(id);
    }
  };

  const scrollToItem = (id: string) => {
    itemRefs.current.get(id)?.scrollIntoView({ behavior: 'smooth' });
  };

  return (
    <div>
      {items.map(item => (
        <div key={item} ref={setRef(item)}>
          {item}
        </div>
      ))}
    </div>
  );
}
```

**Forwarding refs through components:**

```tsx
// Forward ref to child element
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary';
}

const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  function Button({ variant = 'primary', children, ...props }, ref) {
    return (
      <button ref={ref} className={variant} {...props}>
        {children}
      </button>
    );
  }
);

// Usage
function Parent() {
  const buttonRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    buttonRef.current?.focus();
  }, []);

  return <Button ref={buttonRef}>Click me</Button>;
}
```

**When to use refs:**

- Focus management
- Text selection
- Media playback
- Integration with third-party DOM libraries
- Measuring element dimensions
- Imperative animations

**When NOT to use refs:**

- Storing data that should trigger re-render (use state)
- Replacing props/state patterns
- Manipulating child component internals (use composition)
