---
title: ViewChildren Querying Patterns
impact: MEDIUM
impactDescription: DOM query patterns work differently
tags: gotchas, viewchildren, queries, dom
---

## ViewChildren Querying Patterns

Angular's @ViewChildren provides reactive queries with QueryList. React uses refs with arrays or Maps for multiple element access.

**Angular ViewChildren (before):**

```typescript
// Angular - ViewChildren with QueryList
@Component({
  selector: 'app-item-list',
  template: `
    <div *ngFor="let item of items">
      <input #itemInput [value]="item.name" />
      <app-item-card #itemCard [item]="item"></app-item-card>
    </div>

    <button (click)="focusFirst()">Focus First</button>
    <button (click)="expandAll()">Expand All</button>
  `
})
export class ItemListComponent implements AfterViewInit {
  @ViewChildren('itemInput') itemInputs!: QueryList<ElementRef<HTMLInputElement>>;
  @ViewChildren('itemCard') itemCards!: QueryList<ItemCardComponent>;
  @ViewChildren(ItemCardComponent) cardsByType!: QueryList<ItemCardComponent>;

  items = [
    { id: 1, name: 'Item 1' },
    { id: 2, name: 'Item 2' },
    { id: 3, name: 'Item 3' },
  ];

  ngAfterViewInit() {
    // QueryList is reactive - updates when DOM changes
    this.itemInputs.changes.subscribe((inputs: QueryList<ElementRef>) => {
      console.log('Input count changed:', inputs.length);
    });

    // Access all inputs
    this.itemInputs.forEach((input, index) => {
      console.log(`Input ${index}:`, input.nativeElement.value);
    });
  }

  focusFirst() {
    this.itemInputs.first?.nativeElement.focus();
  }

  focusLast() {
    this.itemInputs.last?.nativeElement.focus();
  }

  expandAll() {
    this.itemCards.forEach(card => card.expand());
  }

  getCardAtIndex(index: number) {
    return this.itemCards.toArray()[index];
  }
}

// ContentChildren for projected content
@Component({
  selector: 'app-tabs',
  template: `<ng-content></ng-content>`
})
export class TabsComponent implements AfterContentInit {
  @ContentChildren(TabComponent) tabs!: QueryList<TabComponent>;

  ngAfterContentInit() {
    this.tabs.first?.activate();
  }
}
```

**React Multiple Refs (after):**

```tsx
// React - Array of refs
'use client'

import { useRef, useEffect, forwardRef, useImperativeHandle } from 'react';

interface Item {
  id: number;
  name: string;
}

export function ItemList() {
  const itemInputRefs = useRef<(HTMLInputElement | null)[]>([]);
  const itemCardRefs = useRef<(ItemCardHandle | null)[]>([]);

  const [items, setItems] = useState<Item[]>([
    { id: 1, name: 'Item 1' },
    { id: 2, name: 'Item 2' },
    { id: 3, name: 'Item 3' },
  ]);

  // Update refs array when items change
  useEffect(() => {
    itemInputRefs.current = itemInputRefs.current.slice(0, items.length);
    itemCardRefs.current = itemCardRefs.current.slice(0, items.length);
  }, [items.length]);

  const focusFirst = () => {
    itemInputRefs.current[0]?.focus();
  };

  const focusLast = () => {
    itemInputRefs.current[items.length - 1]?.focus();
  };

  const expandAll = () => {
    itemCardRefs.current.forEach(card => card?.expand());
  };

  return (
    <>
      {items.map((item, index) => (
        <div key={item.id}>
          <input
            ref={el => { itemInputRefs.current[index] = el; }}
            defaultValue={item.name}
          />
          <ItemCard
            ref={el => { itemCardRefs.current[index] = el; }}
            item={item}
          />
        </div>
      ))}

      <button onClick={focusFirst}>Focus First</button>
      <button onClick={expandAll}>Expand All</button>
    </>
  );
}

// Component with imperative handle
interface ItemCardHandle {
  expand: () => void;
  collapse: () => void;
}

const ItemCard = forwardRef<ItemCardHandle, { item: Item }>(
  function ItemCard({ item }, ref) {
    const [expanded, setExpanded] = useState(false);

    useImperativeHandle(ref, () => ({
      expand: () => setExpanded(true),
      collapse: () => setExpanded(false),
    }));

    return (
      <div className={expanded ? 'expanded' : ''}>
        {item.name}
      </div>
    );
  }
);
```

**Using Map for refs (better for dynamic lists):**

```tsx
// Map-based refs for dynamic items with non-sequential keys
function DynamicItemList() {
  const inputRefs = useRef<Map<number, HTMLInputElement>>(new Map());
  const [items, setItems] = useState<Item[]>([...]);

  const setInputRef = (id: number) => (el: HTMLInputElement | null) => {
    if (el) {
      inputRefs.current.set(id, el);
    } else {
      inputRefs.current.delete(id);
    }
  };

  const focusItem = (id: number) => {
    inputRefs.current.get(id)?.focus();
  };

  const getAllInputValues = () => {
    const values: Record<number, string> = {};
    inputRefs.current.forEach((input, id) => {
      values[id] = input.value;
    });
    return values;
  };

  return (
    <>
      {items.map(item => (
        <input
          key={item.id}
          ref={setInputRef(item.id)}
          defaultValue={item.name}
        />
      ))}
    </>
  );
}
```

**Custom hook for multiple refs:**

```tsx
// useMultipleRefs hook
function useMultipleRefs<T>() {
  const refs = useRef<Map<string | number, T>>(new Map());

  const setRef = (key: string | number) => (el: T | null) => {
    if (el) {
      refs.current.set(key, el);
    } else {
      refs.current.delete(key);
    }
  };

  const getRef = (key: string | number) => refs.current.get(key);
  const getAllRefs = () => Array.from(refs.current.values());
  const getRefCount = () => refs.current.size;

  return { setRef, getRef, getAllRefs, getRefCount };
}

// Usage
function ItemList() {
  const { setRef, getRef, getAllRefs } = useMultipleRefs<HTMLInputElement>();

  return (
    <>
      {items.map(item => (
        <input key={item.id} ref={setRef(item.id)} />
      ))}
      <button onClick={() => getRef(items[0].id)?.focus()}>
        Focus First
      </button>
    </>
  );
}
```

**Comparison:**

| Angular QueryList | React Pattern |
|------------------|---------------|
| `@ViewChildren('ref')` | `useRef<T[]>([])` with callback ref |
| `queryList.changes` | useEffect with length dependency |
| `queryList.first` | `refs.current[0]` |
| `queryList.last` | `refs.current[refs.length - 1]` |
| `queryList.forEach()` | `refs.current.forEach()` |
| `queryList.toArray()` | `refs.current` (already array) |
| `@ContentChildren` | Children as render props |
