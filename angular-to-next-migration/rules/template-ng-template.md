---
title: ng-template to Render Props
impact: MEDIUM
impactDescription: Template reference patterns
tags: template, ng-template, render-props, composition
---

## ng-template to Render Props

Angular uses `<ng-template>` for reusable template fragments. React uses render props, children, or component props patterns.

**Angular ng-template (before):**

```html
<!-- Template with ngTemplateOutlet -->
<ng-template #userTemplate let-user>
  <div class="user">
    <img [src]="user.avatar">
    <span>{{ user.name }}</span>
  </div>
</ng-template>

<div *ngFor="let user of users">
  <ng-container *ngTemplateOutlet="userTemplate; context: { $implicit: user }">
  </ng-container>
</div>

<!-- Conditional templates -->
<div *ngIf="isLoggedIn; else guestTemplate">
  Welcome back!
</div>
<ng-template #guestTemplate>
  Please log in
</ng-template>

<!-- Template as input to component -->
@Component({
  selector: 'app-list',
  template: `
    <div *ngFor="let item of items">
      <ng-container *ngTemplateOutlet="itemTemplate; context: { $implicit: item }">
      </ng-container>
    </div>
  `
})
export class ListComponent {
  @Input() items: any[] = [];
  @ContentChild('itemTemplate') itemTemplate!: TemplateRef<any>;
}

<!-- Usage -->
<app-list [items]="users">
  <ng-template #itemTemplate let-user>
    <span>{{ user.name }}</span>
  </ng-template>
</app-list>

<!-- Multiple templates -->
<app-table [data]="data">
  <ng-template #headerTemplate let-column>
    <th>{{ column.label }}</th>
  </ng-template>
  <ng-template #cellTemplate let-value>
    <td>{{ value }}</td>
  </ng-template>
</app-table>
```

**Next.js Render Props (after):**

**Pattern 1: Render prop function**

```tsx
// components/List.tsx
interface ListProps<T> {
  items: T[]
  renderItem: (item: T, index: number) => React.ReactNode
}

function List<T>({ items, renderItem }: ListProps<T>) {
  return (
    <div>
      {items.map((item, index) => (
        <div key={index}>{renderItem(item, index)}</div>
      ))}
    </div>
  )
}

// Usage
<List
  items={users}
  renderItem={(user) => (
    <div className="user">
      <img src={user.avatar} />
      <span>{user.name}</span>
    </div>
  )}
/>
```

**Pattern 2: Component prop**

```tsx
// components/List.tsx
interface ListProps<T> {
  items: T[]
  ItemComponent: React.ComponentType<{ item: T }>
}

function List<T>({ items, ItemComponent }: ListProps<T>) {
  return (
    <div>
      {items.map((item, index) => (
        <ItemComponent key={index} item={item} />
      ))}
    </div>
  )
}

// Usage
function UserItem({ item: user }) {
  return (
    <div className="user">
      <img src={user.avatar} />
      <span>{user.name}</span>
    </div>
  )
}

<List items={users} ItemComponent={UserItem} />
```

**Pattern 3: Children as function**

```tsx
// components/DataFetcher.tsx
interface DataFetcherProps<T> {
  url: string
  children: (data: T | null, loading: boolean) => React.ReactNode
}

function DataFetcher<T>({ url, children }: DataFetcherProps<T>) {
  const [data, setData] = useState<T | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(setData)
      .finally(() => setLoading(false))
  }, [url])

  return <>{children(data, loading)}</>
}

// Usage
<DataFetcher url="/api/user">
  {(user, loading) => (
    loading ? <Spinner /> : <UserCard user={user} />
  )}
</DataFetcher>
```

**Pattern 4: Multiple slots**

```tsx
// components/Table.tsx
interface TableProps<T> {
  data: T[]
  renderHeader: (column: Column) => React.ReactNode
  renderCell: (value: any, column: Column) => React.ReactNode
  columns: Column[]
}

function Table<T>({ data, columns, renderHeader, renderCell }: TableProps<T>) {
  return (
    <table>
      <thead>
        <tr>
          {columns.map(col => (
            <React.Fragment key={col.key}>
              {renderHeader(col)}
            </React.Fragment>
          ))}
        </tr>
      </thead>
      <tbody>
        {data.map((row, i) => (
          <tr key={i}>
            {columns.map(col => (
              <React.Fragment key={col.key}>
                {renderCell(row[col.key], col)}
              </React.Fragment>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  )
}

// Usage
<Table
  data={data}
  columns={columns}
  renderHeader={(col) => <th>{col.label}</th>}
  renderCell={(value) => <td>{value}</td>}
/>
```

**Mapping:**

| Angular | React |
|---------|-------|
| `<ng-template let-x>` | Render prop: `(x) => JSX` |
| `*ngTemplateOutlet` | Call render function |
| `@ContentChild('template')` | Component/function prop |
| `context: { $implicit: x }` | Pass as function argument |
| Multiple templates | Multiple render props |
