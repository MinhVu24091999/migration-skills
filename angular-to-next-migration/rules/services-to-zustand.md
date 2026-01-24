---
title: Stateful Services to Zustand Stores
impact: HIGH
impactDescription: Complex state management
tags: services, zustand, state, store
---

## Stateful Services to Zustand Stores

Angular services with complex state can be converted to Zustand stores for global state management.

**Angular Stateful Service (before):**

```typescript
// cart.service.ts
@Injectable({ providedIn: 'root' })
export class CartService {
  private items = new BehaviorSubject<CartItem[]>([]);
  private loading = new BehaviorSubject<boolean>(false);

  items$ = this.items.asObservable();
  loading$ = this.loading.asObservable();

  get total(): number {
    return this.items.value.reduce(
      (sum, item) => sum + item.price * item.quantity,
      0
    );
  }

  get itemCount(): number {
    return this.items.value.reduce(
      (count, item) => count + item.quantity,
      0
    );
  }

  addItem(product: Product, quantity = 1): void {
    const current = this.items.value;
    const existing = current.find(i => i.productId === product.id);

    if (existing) {
      this.items.next(
        current.map(i =>
          i.productId === product.id
            ? { ...i, quantity: i.quantity + quantity }
            : i
        )
      );
    } else {
      this.items.next([
        ...current,
        {
          productId: product.id,
          name: product.name,
          price: product.price,
          quantity
        }
      ]);
    }
  }

  removeItem(productId: string): void {
    this.items.next(
      this.items.value.filter(i => i.productId !== productId)
    );
  }

  updateQuantity(productId: string, quantity: number): void {
    if (quantity <= 0) {
      this.removeItem(productId);
      return;
    }
    this.items.next(
      this.items.value.map(i =>
        i.productId === productId ? { ...i, quantity } : i
      )
    );
  }

  clearCart(): void {
    this.items.next([]);
  }

  async checkout(): Promise<Order> {
    this.loading.next(true);
    try {
      const order = await this.http.post<Order>('/api/orders', {
        items: this.items.value
      }).toPromise();
      this.clearCart();
      return order!;
    } finally {
      this.loading.next(false);
    }
  }
}
```

**Next.js Zustand Store (after):**

```typescript
// stores/cart-store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface CartItem {
  productId: string
  name: string
  price: number
  quantity: number
}

interface CartState {
  items: CartItem[]
  loading: boolean

  // Computed values (as getters)
  getTotal: () => number
  getItemCount: () => number

  // Actions
  addItem: (product: Product, quantity?: number) => void
  removeItem: (productId: string) => void
  updateQuantity: (productId: string, quantity: number) => void
  clearCart: () => void
  checkout: () => Promise<Order>
}

export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({
      items: [],
      loading: false,

      getTotal: () => {
        return get().items.reduce(
          (sum, item) => sum + item.price * item.quantity,
          0
        )
      },

      getItemCount: () => {
        return get().items.reduce(
          (count, item) => count + item.quantity,
          0
        )
      },

      addItem: (product, quantity = 1) => {
        set(state => {
          const existing = state.items.find(i => i.productId === product.id)

          if (existing) {
            return {
              items: state.items.map(i =>
                i.productId === product.id
                  ? { ...i, quantity: i.quantity + quantity }
                  : i
              ),
            }
          }

          return {
            items: [
              ...state.items,
              {
                productId: product.id,
                name: product.name,
                price: product.price,
                quantity,
              },
            ],
          }
        })
      },

      removeItem: (productId) => {
        set(state => ({
          items: state.items.filter(i => i.productId !== productId),
        }))
      },

      updateQuantity: (productId, quantity) => {
        if (quantity <= 0) {
          get().removeItem(productId)
          return
        }
        set(state => ({
          items: state.items.map(i =>
            i.productId === productId ? { ...i, quantity } : i
          ),
        }))
      },

      clearCart: () => set({ items: [] }),

      checkout: async () => {
        set({ loading: true })
        try {
          const response = await fetch('/api/orders', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ items: get().items }),
          })
          const order = await response.json()
          set({ items: [] })
          return order
        } finally {
          set({ loading: false })
        }
      },
    }),
    {
      name: 'cart-storage', // localStorage key
    }
  )
)
```

**Usage in components:**

```tsx
'use client'

import { useCartStore } from '@/stores/cart-store'

export default function Cart() {
  const {
    items,
    loading,
    getTotal,
    getItemCount,
    removeItem,
    updateQuantity,
    checkout,
  } = useCartStore()

  return (
    <div>
      <h2>Cart ({getItemCount()} items)</h2>

      {items.map(item => (
        <div key={item.productId}>
          <span>{item.name}</span>
          <input
            type="number"
            value={item.quantity}
            onChange={e => updateQuantity(item.productId, +e.target.value)}
          />
          <button onClick={() => removeItem(item.productId)}>Remove</button>
        </div>
      ))}

      <p>Total: ${getTotal().toFixed(2)}</p>

      <button onClick={checkout} disabled={loading}>
        {loading ? 'Processing...' : 'Checkout'}
      </button>
    </div>
  )
}
```

**Selectors for performance:**

```tsx
// Only re-render when specific state changes
function CartCount() {
  const itemCount = useCartStore(state => state.getItemCount())
  return <span>{itemCount}</span>
}

function CartTotal() {
  const total = useCartStore(state => state.getTotal())
  return <span>${total.toFixed(2)}</span>
}
```

**Mapping:**

| Angular | Zustand |
|---------|---------|
| BehaviorSubject | Store state property |
| `subject.next(val)` | `set({ prop: val })` |
| `subject.value` | `get().prop` |
| Observable `$` | Selector: `useStore(s => s.prop)` |
| Service methods | Store actions |
| `providedIn: 'root'` | Store is singleton |
