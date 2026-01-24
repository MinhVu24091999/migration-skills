---
title: valueChanges to watch()
impact: MEDIUM
impactDescription: Reactive form value observation
tags: forms, valuechanges, watch, reactive
---

## valueChanges to watch()

Angular's `valueChanges` Observable streams form updates. React Hook Form's `watch` provides similar reactivity.

**Angular valueChanges (before):**

```typescript
@Component({ ... })
export class FormComponent implements OnInit, OnDestroy {
  form!: FormGroup;
  private subscriptions: Subscription[] = [];

  ngOnInit(): void {
    this.form = this.fb.group({
      country: [''],
      state: [''],
      search: [''],
      quantity: [1],
      price: [0],
    });

    // Watch single field
    this.subscriptions.push(
      this.form.get('country')!.valueChanges.subscribe(country => {
        this.loadStates(country);
      })
    );

    // Watch with debounce
    this.subscriptions.push(
      this.form.get('search')!.valueChanges.pipe(
        debounceTime(300),
        distinctUntilChanged()
      ).subscribe(term => {
        this.performSearch(term);
      })
    );

    // Watch multiple fields for computed value
    this.subscriptions.push(
      combineLatest([
        this.form.get('quantity')!.valueChanges.pipe(startWith(1)),
        this.form.get('price')!.valueChanges.pipe(startWith(0))
      ]).subscribe(([quantity, price]) => {
        this.total = quantity * price;
      })
    );

    // Watch entire form
    this.subscriptions.push(
      this.form.valueChanges.subscribe(values => {
        console.log('Form changed:', values);
        this.autoSave(values);
      })
    );
  }

  ngOnDestroy(): void {
    this.subscriptions.forEach(s => s.unsubscribe());
  }
}
```

**Next.js watch() (after):**

```tsx
'use client'

import { useEffect, useMemo } from 'react'
import { useForm, useWatch } from 'react-hook-form'
import { useDebounce } from '@/hooks/useDebounce'

interface FormData {
  country: string
  state: string
  search: string
  quantity: number
  price: number
}

export default function FormComponent() {
  const { register, control, watch, setValue } = useForm<FormData>({
    defaultValues: {
      country: '',
      state: '',
      search: '',
      quantity: 1,
      price: 0,
    },
  })

  // Watch single field
  const country = watch('country')

  useEffect(() => {
    if (country) {
      loadStates(country).then(states => {
        // Update state options
      })
    }
  }, [country])

  // Watch with debounce
  const search = watch('search')
  const debouncedSearch = useDebounce(search, 300)

  useEffect(() => {
    if (debouncedSearch) {
      performSearch(debouncedSearch)
    }
  }, [debouncedSearch])

  // Watch multiple fields - using useWatch for performance
  const quantity = useWatch({ control, name: 'quantity' })
  const price = useWatch({ control, name: 'price' })

  const total = useMemo(() => {
    return (quantity || 0) * (price || 0)
  }, [quantity, price])

  // Watch entire form
  const allValues = watch()

  useEffect(() => {
    console.log('Form changed:', allValues)
    autoSave(allValues)
  }, [JSON.stringify(allValues)]) // Or use deep comparison

  return (
    <form>
      <select {...register('country')}>
        <option value="">Select country</option>
        <option value="us">United States</option>
        <option value="ca">Canada</option>
      </select>

      <select {...register('state')}>
        {/* State options loaded based on country */}
      </select>

      <input {...register('search')} placeholder="Search..." />

      <input
        type="number"
        {...register('quantity', { valueAsNumber: true })}
      />

      <input
        type="number"
        step="0.01"
        {...register('price', { valueAsNumber: true })}
      />

      <p>Total: ${total.toFixed(2)}</p>
    </form>
  )
}
```

**useWatch for optimized watching:**

```tsx
// useWatch only causes re-render for watched fields
function WatchedFields({ control }: { control: Control<FormData> }) {
  // Only re-renders when these specific fields change
  const watchedValues = useWatch({
    control,
    name: ['quantity', 'price'],
  })

  const [quantity, price] = watchedValues
  return <p>Total: {quantity * price}</p>
}

// In parent
function Form() {
  const { control, register } = useForm<FormData>()

  return (
    <form>
      <input {...register('unrelatedField')} />
      <input {...register('quantity', { valueAsNumber: true })} />
      <input {...register('price', { valueAsNumber: true })} />

      {/* This component only re-renders for quantity/price changes */}
      <WatchedFields control={control} />
    </form>
  )
}
```

**Subscription pattern with callback:**

```tsx
// For side effects without re-render
useEffect(() => {
  const subscription = watch((value, { name, type }) => {
    console.log(`Field ${name} changed to:`, value[name])
  })

  return () => subscription.unsubscribe()
}, [watch])
```

**Mapping:**

| Angular | React Hook Form |
|---------|-----------------|
| `control.valueChanges` | `watch('field')` |
| `form.valueChanges` | `watch()` (all fields) |
| `valueChanges.pipe(debounceTime())` | `useDebounce(watch('x'))` |
| `combineLatest([a$, b$])` | `useWatch({ name: ['a', 'b'] })` |
| `.subscribe(callback)` | `useEffect` with dependency |
| `startWith(initial)` | `defaultValues` |
| Unsubscribe cleanup | Effect cleanup automatic |
