---
title: Convert *ngFor with first/last/index to map Parameters
impact: MEDIUM
impactDescription: List iteration transformation
tags: directives, ngfor, iteration, map
---

## Convert *ngFor with first/last/index to map Parameters

Replace Angular's `*ngFor` local variables with JavaScript's `map()` function parameters.

**Angular *ngFor with variables (before):**

```html
<!-- item-list.component.html -->
<ul>
  <li *ngFor="let item of items; let i = index; let first = first; let last = last; let even = even; let odd = odd"
      [class.first-item]="first"
      [class.last-item]="last"
      [class.even-row]="even"
      [class.odd-row]="odd">
    {{ i + 1 }}. {{ item.name }}
  </li>
</ul>
```

```typescript
// item-list.component.ts
@Component({
  selector: 'app-item-list',
  templateUrl: './item-list.component.html'
})
export class ItemListComponent {
  items: Item[] = [];
}
```

**Next.js/React Pattern (after):**

```tsx
// components/ItemList.tsx
interface Item {
  id: string
  name: string
}

export function ItemList({ items }: { items: Item[] }) {
  return (
    <ul>
      {items.map((item, index, array) => {
        const isFirst = index === 0
        const isLast = index === array.length - 1
        const isEven = index % 2 === 0
        const isOdd = index % 2 === 1

        return (
          <li
            key={item.id}
            className={`
              ${isFirst ? 'first-item' : ''}
              ${isLast ? 'last-item' : ''}
              ${isEven ? 'even-row' : ''}
              ${isOdd ? 'odd-row' : ''}
            `.trim()}
          >
            {index + 1}. {item.name}
          </li>
        )
      })}
    </ul>
  )
}
```

**With clsx for cleaner class handling:**

```tsx
// components/ItemList.tsx
import clsx from 'clsx'

export function ItemList({ items }: { items: Item[] }) {
  return (
    <ul>
      {items.map((item, index, array) => (
        <li
          key={item.id}
          className={clsx({
            'first-item': index === 0,
            'last-item': index === array.length - 1,
            'even-row': index % 2 === 0,
            'odd-row': index % 2 === 1,
          })}
        >
          {index + 1}. {item.name}
        </li>
      ))}
    </ul>
  )
}
```

**Angular to React variable mapping:**

| Angular Variable | React Equivalent |
|------------------|------------------|
| `let i = index` | `index` (2nd param of map) |
| `let first = first` | `index === 0` |
| `let last = last` | `index === array.length - 1` |
| `let even = even` | `index % 2 === 0` |
| `let odd = odd` | `index % 2 === 1` |
| `let count = count` | `array.length` |

**trackBy to key conversion:**

```html
<!-- Angular -->
<div *ngFor="let item of items; trackBy: trackByFn">
  {{ item.name }}
</div>
```

```typescript
trackByFn(index: number, item: Item): string {
  return item.id;
}
```

```tsx
// React - key prop serves same purpose
{items.map((item) => (
  <div key={item.id}>{item.name}</div>
))}
```

**Nested *ngFor conversion:**

```html
<!-- Angular -->
<div *ngFor="let group of groups">
  <h2>{{ group.name }}</h2>
  <ul>
    <li *ngFor="let item of group.items">{{ item.name }}</li>
  </ul>
</div>
```

```tsx
// React
{groups.map((group) => (
  <div key={group.id}>
    <h2>{group.name}</h2>
    <ul>
      {group.items.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  </div>
))}
```
