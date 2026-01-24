---
title: FormArray to useFieldArray
impact: HIGH
impactDescription: Dynamic form fields
tags: forms, formarray, usefieldarray, dynamic
---

## FormArray to useFieldArray

Angular's FormArray handles dynamic lists. React Hook Form provides useFieldArray.

**Angular FormArray (before):**

```typescript
@Component({
  template: `
    <form [formGroup]="orderForm" (ngSubmit)="onSubmit()">
      <h3>Order Items</h3>

      <div formArrayName="items">
        <div *ngFor="let item of items.controls; let i = index" [formGroupName]="i">
          <input formControlName="name" placeholder="Item name">
          <input formControlName="quantity" type="number">
          <input formControlName="price" type="number">
          <button type="button" (click)="removeItem(i)">Remove</button>
        </div>
      </div>

      <button type="button" (click)="addItem()">Add Item</button>

      <h4>Total: {{ calculateTotal() }}</h4>
      <button type="submit">Submit Order</button>
    </form>
  `
})
export class OrderFormComponent implements OnInit {
  orderForm!: FormGroup;

  constructor(private fb: FormBuilder) {}

  ngOnInit(): void {
    this.orderForm = this.fb.group({
      customerName: ['', Validators.required],
      items: this.fb.array([this.createItem()])
    });
  }

  get items(): FormArray {
    return this.orderForm.get('items') as FormArray;
  }

  createItem(): FormGroup {
    return this.fb.group({
      name: ['', Validators.required],
      quantity: [1, [Validators.required, Validators.min(1)]],
      price: [0, [Validators.required, Validators.min(0)]]
    });
  }

  addItem(): void {
    this.items.push(this.createItem());
  }

  removeItem(index: number): void {
    this.items.removeAt(index);
  }

  calculateTotal(): number {
    return this.items.controls.reduce((total, control) => {
      return total + (control.get('quantity')?.value * control.get('price')?.value);
    }, 0);
  }

  onSubmit(): void {
    console.log(this.orderForm.value);
  }
}
```

**Next.js useFieldArray (after):**

```tsx
// components/OrderForm.tsx
'use client'

import { useForm, useFieldArray, useWatch } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const itemSchema = z.object({
  name: z.string().min(1, 'Item name is required'),
  quantity: z.number().min(1, 'Minimum quantity is 1'),
  price: z.number().min(0, 'Price must be positive'),
})

const orderSchema = z.object({
  customerName: z.string().min(1, 'Customer name is required'),
  items: z.array(itemSchema).min(1, 'At least one item is required'),
})

type OrderFormData = z.infer<typeof orderSchema>

export default function OrderForm() {
  const {
    register,
    control,
    handleSubmit,
    formState: { errors },
  } = useForm<OrderFormData>({
    resolver: zodResolver(orderSchema),
    defaultValues: {
      customerName: '',
      items: [{ name: '', quantity: 1, price: 0 }],
    },
  })

  const { fields, append, remove } = useFieldArray({
    control,
    name: 'items',
  })

  // Watch items for total calculation
  const items = useWatch({ control, name: 'items' })

  const calculateTotal = () => {
    return items?.reduce((total, item) => {
      return total + (item.quantity || 0) * (item.price || 0)
    }, 0) || 0
  }

  const onSubmit = (data: OrderFormData) => {
    console.log(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input
          {...register('customerName')}
          placeholder="Customer Name"
        />
        {errors.customerName && (
          <span>{errors.customerName.message}</span>
        )}
      </div>

      <h3>Order Items</h3>

      {fields.map((field, index) => (
        <div key={field.id}>
          <input
            {...register(`items.${index}.name`)}
            placeholder="Item name"
          />
          {errors.items?.[index]?.name && (
            <span>{errors.items[index]?.name?.message}</span>
          )}

          <input
            type="number"
            {...register(`items.${index}.quantity`, { valueAsNumber: true })}
            placeholder="Quantity"
          />

          <input
            type="number"
            step="0.01"
            {...register(`items.${index}.price`, { valueAsNumber: true })}
            placeholder="Price"
          />

          <button type="button" onClick={() => remove(index)}>
            Remove
          </button>
        </div>
      ))}

      {errors.items?.root && (
        <span>{errors.items.root.message}</span>
      )}

      <button
        type="button"
        onClick={() => append({ name: '', quantity: 1, price: 0 })}
      >
        Add Item
      </button>

      <h4>Total: ${calculateTotal().toFixed(2)}</h4>

      <button type="submit">Submit Order</button>
    </form>
  )
}
```

**Additional useFieldArray features:**

```tsx
const { fields, append, prepend, remove, swap, move, insert, update, replace } = useFieldArray({
  control,
  name: 'items',
})

// Prepend item at start
prepend({ name: '', quantity: 1, price: 0 })

// Insert at specific index
insert(2, { name: '', quantity: 1, price: 0 })

// Swap two items
swap(0, 1)

// Move item to new position
move(0, 2)

// Update item at index
update(0, { name: 'Updated', quantity: 5, price: 10 })

// Replace all items
replace([{ name: 'New', quantity: 1, price: 5 }])
```

**Mapping:**

| Angular FormArray | React Hook Form |
|------------------|-----------------|
| `fb.array([...])` | `useFieldArray({ name })` |
| `formArrayName="items"` | `name: 'items'` in useFieldArray |
| `items.controls` | `fields` array |
| `items.push(group)` | `append(data)` |
| `items.removeAt(i)` | `remove(index)` |
| `items.at(i)` | `fields[i]` |
| `let i = index` | `index` from map |
| `[formGroupName]="i"` | `items.${index}.field` |
