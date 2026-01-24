---
title: RxJS Operators to Array Methods
impact: HIGH
impactDescription: Data transformation patterns
tags: rxjs, operators, array, transformation
---

## RxJS Operators to Array Methods

RxJS pipe operators have JavaScript/TypeScript equivalents for synchronous data transformation.

**Angular RxJS Operators (before):**

```typescript
// Using RxJS operators
import { map, filter, tap, reduce, take, distinctUntilChanged } from 'rxjs/operators';

// In service or component
this.users$.pipe(
  filter(user => user.active),
  map(user => user.name),
  tap(name => console.log('Processing:', name)),
  take(5)
).subscribe(names => this.names = names);

// Complex transformation
this.orders$.pipe(
  filter(order => order.status === 'completed'),
  map(order => ({
    id: order.id,
    total: order.items.reduce((sum, item) => sum + item.price, 0)
  })),
  reduce((acc, order) => acc + order.total, 0)
).subscribe(total => this.totalRevenue = total);

// Array from observable
this.http.get<Product[]>('/api/products').pipe(
  map(products => products.filter(p => p.inStock)),
  map(products => products.map(p => ({ ...p, displayPrice: `$${p.price}` }))),
  map(products => products.slice(0, 10))
).subscribe(products => this.products = products);
```

**Next.js Array Methods (after):**

```typescript
// Using native array methods
const processUsers = (users: User[]) => {
  return users
    .filter(user => user.active)
    .map(user => user.name)
    .slice(0, 5)
}

// With logging (tap equivalent)
const processUsersWithLog = (users: User[]) => {
  return users
    .filter(user => user.active)
    .map(user => {
      console.log('Processing:', user.name)
      return user.name
    })
    .slice(0, 5)
}

// Complex transformation
const calculateRevenue = (orders: Order[]) => {
  return orders
    .filter(order => order.status === 'completed')
    .map(order => ({
      id: order.id,
      total: order.items.reduce((sum, item) => sum + item.price, 0)
    }))
    .reduce((acc, order) => acc + order.total, 0)
}

// Data fetching with transformation
async function getDisplayProducts(): Promise<DisplayProduct[]> {
  const response = await fetch('/api/products')
  const products: Product[] = await response.json()

  return products
    .filter(p => p.inStock)
    .map(p => ({ ...p, displayPrice: `$${p.price}` }))
    .slice(0, 10)
}
```

**In React components:**

```tsx
// Server Component
async function ProductList() {
  const products = await getDisplayProducts()
  return (
    <ul>
      {products.map(p => (
        <li key={p.id}>{p.name} - {p.displayPrice}</li>
      ))}
    </ul>
  )
}

// Client Component with useMemo
'use client'

import { useMemo } from 'react'

function FilteredList({ users, filter }: { users: User[]; filter: string }) {
  const filteredUsers = useMemo(() => {
    return users
      .filter(u => u.name.toLowerCase().includes(filter.toLowerCase()))
      .map(u => ({ ...u, displayName: `${u.firstName} ${u.lastName}` }))
  }, [users, filter])

  return (
    <ul>
      {filteredUsers.map(u => (
        <li key={u.id}>{u.displayName}</li>
      ))}
    </ul>
  )
}
```

**Operator mapping:**

| RxJS Operator | JavaScript Equivalent |
|---------------|----------------------|
| `map()` | `Array.map()` |
| `filter()` | `Array.filter()` |
| `reduce()` | `Array.reduce()` |
| `take(n)` | `Array.slice(0, n)` |
| `skip(n)` | `Array.slice(n)` |
| `first()` | `Array[0]` or `Array.at(0)` |
| `last()` | `Array.at(-1)` |
| `tap()` | Side effect in map callback |
| `find()` | `Array.find()` |
| `every()` | `Array.every()` |
| `some()` | `Array.some()` |
| `distinctUntilChanged()` | Custom dedup logic or Set |
| `pluck('prop')` | `Array.map(x => x.prop)` |
| `scan()` | `Array.reduce()` with intermediate results |

**Distinct values:**

```typescript
// RxJS distinctUntilChanged
values$.pipe(distinctUntilChanged())

// JavaScript
const distinct = [...new Set(values)]

// Or for objects by property
const uniqueById = Array.from(
  new Map(items.map(item => [item.id, item])).values()
)
```
