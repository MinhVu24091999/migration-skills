---
title: http.put/delete to fetch
impact: MEDIUM
impactDescription: Update and delete operation patterns
tags: data-fetching, put, delete, mutations, crud
---

## http.put/delete to fetch

Angular's `http.put()` and `http.delete()` methods are used for updating and deleting resources. In Next.js, these can be handled through Server Actions for form-based mutations or direct fetch calls for programmatic operations.

**Angular http.put/delete (before):**

```typescript
// item.service.ts
@Injectable({ providedIn: 'root' })
export class ItemService {
  private apiUrl = '/api/items';

  constructor(private http: HttpClient) {}

  // PUT - Full update
  updateItem(id: string, item: Item): Observable<Item> {
    return this.http.put<Item>(`${this.apiUrl}/${id}`, item);
  }

  // PATCH - Partial update
  patchItem(id: string, updates: Partial<Item>): Observable<Item> {
    return this.http.patch<Item>(`${this.apiUrl}/${id}`, updates);
  }

  // DELETE - Remove item
  deleteItem(id: string): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }

  // DELETE with body (less common)
  deleteItems(ids: string[]): Observable<void> {
    return this.http.delete<void>(this.apiUrl, {
      body: { ids }
    });
  }
}

// edit-item.component.ts
@Component({
  selector: 'app-edit-item',
  template: `
    <form [formGroup]="itemForm" (ngSubmit)="onUpdate()">
      <input formControlName="name" placeholder="Name">
      <textarea formControlName="description"></textarea>
      <button type="submit" [disabled]="loading">
        {{ loading ? 'Saving...' : 'Save Changes' }}
      </button>
    </form>
    <button (click)="onDelete()" [disabled]="deleting" class="delete-btn">
      {{ deleting ? 'Deleting...' : 'Delete Item' }}
    </button>
  `
})
export class EditItemComponent implements OnInit {
  itemForm: FormGroup;
  loading = false;
  deleting = false;
  private itemId: string;

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private itemService: ItemService,
    private fb: FormBuilder
  ) {
    this.itemForm = this.fb.group({
      name: ['', Validators.required],
      description: ['']
    });
  }

  ngOnInit(): void {
    this.itemId = this.route.snapshot.params['id'];
    this.itemService.getItem(this.itemId).subscribe(item => {
      this.itemForm.patchValue(item);
    });
  }

  onUpdate(): void {
    if (this.itemForm.invalid) return;

    this.loading = true;
    const updatedItem = { ...this.itemForm.value, id: this.itemId };

    this.itemService.updateItem(this.itemId, updatedItem).subscribe({
      next: () => {
        this.loading = false;
        this.router.navigate(['/items', this.itemId]);
      },
      error: (err) => {
        this.loading = false;
        console.error('Update failed:', err);
      }
    });
  }

  onDelete(): void {
    if (!confirm('Are you sure you want to delete this item?')) return;

    this.deleting = true;
    this.itemService.deleteItem(this.itemId).subscribe({
      next: () => {
        this.router.navigate(['/items']);
      },
      error: (err) => {
        this.deleting = false;
        console.error('Delete failed:', err);
      }
    });
  }
}

// item-list.component.ts (inline delete)
@Component({
  selector: 'app-item-list',
  template: `
    <ul>
      <li *ngFor="let item of items">
        {{ item.name }}
        <button (click)="onToggleStatus(item)">
          {{ item.active ? 'Deactivate' : 'Activate' }}
        </button>
        <button (click)="onDelete(item.id)">Delete</button>
      </li>
    </ul>
  `
})
export class ItemListComponent {
  items: Item[] = [];

  constructor(private itemService: ItemService) {}

  onToggleStatus(item: Item): void {
    this.itemService.patchItem(item.id, { active: !item.active })
      .subscribe(updated => {
        const index = this.items.findIndex(i => i.id === updated.id);
        this.items[index] = updated;
      });
  }

  onDelete(id: string): void {
    this.itemService.deleteItem(id).subscribe(() => {
      this.items = this.items.filter(i => i.id !== id);
    });
  }
}
```

**Next.js fetch with Server Actions (after):**

```typescript
// app/actions/item-actions.ts
'use server'

import { revalidatePath, revalidateTag } from 'next/cache';
import { redirect } from 'next/navigation';

// PUT - Full update
export async function updateItem(id: string, formData: FormData) {
  const item = {
    name: formData.get('name') as string,
    description: formData.get('description') as string,
  };

  const response = await fetch(`${process.env.API_URL}/api/items/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(item),
  });

  if (!response.ok) {
    return { error: 'Failed to update item' };
  }

  revalidateTag(`item-${id}`);
  revalidatePath('/items');
  redirect(`/items/${id}`);
}

// PATCH - Partial update
export async function patchItem(id: string, updates: Partial<Item>) {
  const response = await fetch(`${process.env.API_URL}/api/items/${id}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(updates),
  });

  if (!response.ok) {
    throw new Error('Failed to update item');
  }

  revalidateTag(`item-${id}`);
  revalidatePath('/items');
  return response.json();
}

// DELETE - Remove item
export async function deleteItem(id: string) {
  const response = await fetch(`${process.env.API_URL}/api/items/${id}`, {
    method: 'DELETE',
  });

  if (!response.ok) {
    throw new Error('Failed to delete item');
  }

  revalidatePath('/items');
  revalidateTag('items');
}

// DELETE multiple items
export async function deleteItems(ids: string[]) {
  const response = await fetch(`${process.env.API_URL}/api/items`, {
    method: 'DELETE',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ ids }),
  });

  if (!response.ok) {
    throw new Error('Failed to delete items');
  }

  revalidatePath('/items');
  revalidateTag('items');
}
```

```tsx
// app/items/[id]/edit/page.tsx
import { getItem } from '@/lib/items';
import { EditItemForm } from '@/components/EditItemForm';

interface Props {
  params: Promise<{ id: string }>;
}

export default async function EditItemPage({ params }: Props) {
  const { id } = await params;
  const item = await getItem(id);

  return <EditItemForm item={item} />;
}
```

```tsx
// components/EditItemForm.tsx
'use client'

import { useActionState, useTransition } from 'react';
import { updateItem, deleteItem } from '@/app/actions/item-actions';
import { useRouter } from 'next/navigation';

interface Props {
  item: Item;
}

export function EditItemForm({ item }: Props) {
  const router = useRouter();
  const [isPending, startTransition] = useTransition();

  const updateItemWithId = updateItem.bind(null, item.id);
  const [state, formAction] = useActionState(updateItemWithId, null);

  const handleDelete = () => {
    if (!confirm('Are you sure you want to delete this item?')) return;

    startTransition(async () => {
      await deleteItem(item.id);
      router.push('/items');
    });
  };

  return (
    <>
      <form action={formAction}>
        <input
          name="name"
          defaultValue={item.name}
          placeholder="Name"
          required
        />
        <textarea
          name="description"
          defaultValue={item.description}
          placeholder="Description"
        />
        <button type="submit" disabled={isPending}>
          {isPending ? 'Saving...' : 'Save Changes'}
        </button>
        {state?.error && <p className="error">{state.error}</p>}
      </form>

      <button
        onClick={handleDelete}
        disabled={isPending}
        className="delete-btn"
      >
        {isPending ? 'Deleting...' : 'Delete Item'}
      </button>
    </>
  );
}
```

```tsx
// components/ItemList.tsx
'use client'

import { useOptimistic, useTransition } from 'react';
import { patchItem, deleteItem } from '@/app/actions/item-actions';

interface Props {
  items: Item[];
}

export function ItemList({ items: initialItems }: Props) {
  const [isPending, startTransition] = useTransition();
  const [optimisticItems, updateOptimisticItems] = useOptimistic(
    initialItems,
    (state, { action, id, updates }: OptimisticAction) => {
      if (action === 'delete') {
        return state.filter(item => item.id !== id);
      }
      if (action === 'update') {
        return state.map(item =>
          item.id === id ? { ...item, ...updates } : item
        );
      }
      return state;
    }
  );

  const handleToggleStatus = (item: Item) => {
    startTransition(async () => {
      updateOptimisticItems({
        action: 'update',
        id: item.id,
        updates: { active: !item.active },
      });
      await patchItem(item.id, { active: !item.active });
    });
  };

  const handleDelete = (id: string) => {
    startTransition(async () => {
      updateOptimisticItems({ action: 'delete', id });
      await deleteItem(id);
    });
  };

  return (
    <ul>
      {optimisticItems.map(item => (
        <li key={item.id}>
          {item.name}
          <button
            onClick={() => handleToggleStatus(item)}
            disabled={isPending}
          >
            {item.active ? 'Deactivate' : 'Activate'}
          </button>
          <button
            onClick={() => handleDelete(item.id)}
            disabled={isPending}
          >
            Delete
          </button>
        </li>
      ))}
    </ul>
  );
}
```

**Using API Routes for client-side mutations:**

```typescript
// app/api/items/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function PUT(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const body = await request.json();

  const response = await fetch(`${process.env.API_URL}/api/items/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  });

  if (!response.ok) {
    return NextResponse.json(
      { error: 'Failed to update' },
      { status: response.status }
    );
  }

  return NextResponse.json(await response.json());
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;

  const response = await fetch(`${process.env.API_URL}/api/items/${id}`, {
    method: 'DELETE',
  });

  if (!response.ok) {
    return NextResponse.json(
      { error: 'Failed to delete' },
      { status: response.status }
    );
  }

  return NextResponse.json({ success: true });
}
```

**Mapping:**

| Angular http.put/delete | Next.js fetch |
|------------------------|---------------|
| `http.put<T>(url, body)` | `fetch(url, { method: 'PUT', body })` |
| `http.patch<T>(url, body)` | `fetch(url, { method: 'PATCH', body })` |
| `http.delete<T>(url)` | `fetch(url, { method: 'DELETE' })` |
| `http.delete<T>(url, { body })` | `fetch(url, { method: 'DELETE', body })` |
| Service method | Server Action or API route |
| `.subscribe()` callback | `await` / `useTransition` |
| Manual list update | `revalidatePath()` / `useOptimistic` |
| `confirm()` dialog | Same `confirm()` in handler |
| `router.navigate()` | `router.push()` / `redirect()` |
