---
title: "*ngFor to .map()"
impact: CRITICAL
impactDescription: List rendering
tags: template, ngfor, map, iteration
---

## *ngFor to .map()

Angular uses `*ngFor` structural directive. JSX uses JavaScript's `.map()` method.

**Angular *ngFor (before):**

```html
<!-- Basic iteration -->
<ul>
  <li *ngFor="let item of items">{{ item.name }}</li>
</ul>

<!-- With index -->
<ul>
  <li *ngFor="let item of items; let i = index">
    {{ i + 1 }}. {{ item.name }}
  </li>
</ul>

<!-- With first/last flags -->
<ul>
  <li *ngFor="let item of items; let first = first; let last = last"
      [class.first]="first"
      [class.last]="last">
    {{ item.name }}
  </li>
</ul>

<!-- With even/odd -->
<tr *ngFor="let row of rows; let even = even; let odd = odd"
    [class.even]="even"
    [class.odd]="odd">
  <td>{{ row.data }}</td>
</tr>

<!-- With trackBy -->
<div *ngFor="let user of users; trackBy: trackByUserId">
  {{ user.name }}
</div>

<!-- Nested loops -->
<div *ngFor="let category of categories">
  <h2>{{ category.name }}</h2>
  <ul>
    <li *ngFor="let item of category.items">{{ item.name }}</li>
  </ul>
</div>

<!-- Empty state -->
<ul *ngIf="items.length > 0; else emptyState">
  <li *ngFor="let item of items">{{ item.name }}</li>
</ul>
<ng-template #emptyState>No items found</ng-template>
```

**Next.js JSX (after):**

```tsx
// Basic iteration (key is required!)
<ul>
  {items.map(item => (
    <li key={item.id}>{item.name}</li>
  ))}
</ul>

// With index
<ul>
  {items.map((item, index) => (
    <li key={item.id}>{index + 1}. {item.name}</li>
  ))}
</ul>

// With first/last
<ul>
  {items.map((item, index) => (
    <li
      key={item.id}
      className={clsx(
        index === 0 && 'first',
        index === items.length - 1 && 'last'
      )}
    >
      {item.name}
    </li>
  ))}
</ul>

// With even/odd
<tbody>
  {rows.map((row, index) => (
    <tr
      key={row.id}
      className={index % 2 === 0 ? 'even' : 'odd'}
    >
      <td>{row.data}</td>
    </tr>
  ))}
</tbody>

// trackBy is replaced by key prop
// React uses key to track items efficiently
<div>
  {users.map(user => (
    <UserCard key={user.id} user={user} />
  ))}
</div>

// Nested loops
<div>
  {categories.map(category => (
    <div key={category.id}>
      <h2>{category.name}</h2>
      <ul>
        {category.items.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  ))}
</div>

// Empty state
{items.length > 0 ? (
  <ul>
    {items.map(item => (
      <li key={item.id}>{item.name}</li>
    ))}
  </ul>
) : (
  <p>No items found</p>
)}
```

**Key selection:**

```tsx
// Use stable, unique identifiers
{users.map(user => <User key={user.id} />)}       // Good
{items.map(item => <Item key={item.uuid} />)}     // Good

// Avoid index as key for dynamic lists
{items.map((item, i) => <Item key={i} />)}        // Bad if list changes

// Index is OK for static lists
{staticItems.map((item, i) => <Item key={i} />)}  // OK
```

**Mapping:**

| Angular | JSX |
|---------|-----|
| `*ngFor="let x of items"` | `items.map(x => ...)` |
| `let i = index` | Second param: `(x, i) =>` |
| `let first = first` | `i === 0` |
| `let last = last` | `i === arr.length - 1` |
| `let even = even` | `i % 2 === 0` |
| `let odd = odd` | `i % 2 !== 0` |
| `trackBy: fn` | `key={uniqueId}` prop |
