---
title: trackBy to key Prop
impact: HIGH
impactDescription: List rendering optimization
tags: template, trackby, key, performance
---

## trackBy to key Prop

Angular uses `trackBy` function to track items in `*ngFor`. React uses the `key` prop to identify elements in lists.

**Angular trackBy (before):**

```html
<!-- Without trackBy (re-renders all items on change) -->
<div *ngFor="let user of users">{{ user.name }}</div>

<!-- With trackBy function -->
<div *ngFor="let user of users; trackBy: trackByUserId">
  {{ user.name }}
</div>

<!-- trackBy with index -->
<div *ngFor="let item of items; trackBy: trackByIndex">
  {{ item }}
</div>
```

```typescript
// Component
@Component({ ... })
export class UserListComponent {
  users: User[] = [];

  trackByUserId(index: number, user: User): string {
    return user.id;
  }

  trackByIndex(index: number, item: any): number {
    return index;
  }

  // Complex trackBy
  trackByComposite(index: number, item: Item): string {
    return `${item.type}-${item.id}`;
  }
}
```

**Next.js key Prop (after):**

```tsx
// With key prop (always required in React!)
<div>
  {users.map(user => (
    <div key={user.id}>{user.name}</div>
  ))}
</div>

// With index (only for static lists)
<div>
  {items.map((item, index) => (
    <div key={index}>{item}</div>
  ))}
</div>

// Complex key
<div>
  {items.map(item => (
    <div key={`${item.type}-${item.id}`}>{item.name}</div>
  ))}
</div>
```

**Why key is required:**

```tsx
// React REQUIRES key in lists - it's an error without it
// This helps React identify which items changed, were added, or removed

// WRONG - no key
{users.map(user => <UserCard user={user} />)}
// Warning: Each child in a list should have a unique "key" prop

// CORRECT - with key
{users.map(user => <UserCard key={user.id} user={user} />)}
```

**Good vs bad keys:**

```tsx
// GOOD - stable, unique identifiers
{users.map(user => <User key={user.id} />)}
{posts.map(post => <Post key={post.uuid} />)}
{items.map(item => <Item key={item.slug} />)}

// BAD - index as key for dynamic lists
{users.map((user, i) => <User key={i} />)}
// Problems when list reorders, filters, or items are added/removed

// OK - index for static lists that never change
{navItems.map((item, i) => <NavItem key={i} item={item} />)}
```

**Nested lists:**

```tsx
// Each level needs its own unique key
{categories.map(category => (
  <div key={category.id}>
    <h2>{category.name}</h2>
    {category.items.map(item => (
      <div key={item.id}>{item.name}</div>
    ))}
  </div>
))}
```

**Key must be stable:**

```tsx
// BAD - new key every render causes remount
{items.map(item => (
  <Item key={Math.random()} item={item} />  // Never do this!
))}

// BAD - key changes when content changes
{items.map(item => (
  <Item key={`${item.name}-${item.count}`} item={item} />  // Avoid if these change
))}

// GOOD - stable identifier
{items.map(item => (
  <Item key={item.id} item={item} />
))}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `trackBy: trackFn` | `key={uniqueId}` |
| `trackByUserId(i, user)` | `key={user.id}` |
| `trackByIndex(i, item)` | `key={index}` (static only) |
| Return type: `any` | Must be string or number |
| Optional optimization | Required for lists |

**Note:** In React, the `key` prop is not passed to the component. If you need the id inside the component, pass it as a separate prop:

```tsx
{users.map(user => (
  <UserCard key={user.id} userId={user.id} user={user} />
))}
```
