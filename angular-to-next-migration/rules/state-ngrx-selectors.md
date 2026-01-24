---
title: NgRx Selectors to Zustand Selectors
impact: MEDIUM
impactDescription: Selector pattern simplification
tags: state, ngrx, zustand, selectors, memoization
---

## NgRx Selectors to Zustand Selectors

NgRx selectors use `createSelector` for memoized state derivation. Zustand uses simpler selector functions with optional memoization.

**Angular NgRx Selectors (before):**

```typescript
// store/cart/cart.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { CartState } from './cart.reducer';

// Feature selector
export const selectCartState = createFeatureSelector<CartState>('cart');

// Simple selectors
export const selectCartItems = createSelector(
  selectCartState,
  (state) => state.items
);

export const selectCartLoading = createSelector(
  selectCartState,
  (state) => state.loading
);

export const selectCartError = createSelector(
  selectCartState,
  (state) => state.error
);

// Computed selectors
export const selectCartItemCount = createSelector(
  selectCartItems,
  (items) => items.reduce((count, item) => count + item.quantity, 0)
);

export const selectCartTotal = createSelector(
  selectCartItems,
  (items) => items.reduce((total, item) => total + item.price * item.quantity, 0)
);

export const selectCartTotalWithTax = createSelector(
  selectCartTotal,
  (total) => total * 1.1 // 10% tax
);

// Parameterized selector (factory)
export const selectCartItemById = (productId: string) =>
  createSelector(selectCartItems, (items) =>
    items.find((item) => item.productId === productId)
  );

// Combining multiple feature selectors
export const selectUserState = createFeatureSelector<UserState>('user');

export const selectIsEligibleForDiscount = createSelector(
  selectUserState,
  selectCartTotal,
  (user, total) => user.isPremium && total > 100
);

// Selector with complex computation
export const selectCartSummary = createSelector(
  selectCartItems,
  selectCartTotal,
  selectCartItemCount,
  (items, total, count) => ({
    items,
    total,
    count,
    averageItemPrice: count > 0 ? total / count : 0,
    isEmpty: count === 0,
  })
);
```

```typescript
// Component usage
@Component({...})
export class CartComponent {
  items$ = this.store.select(selectCartItems);
  total$ = this.store.select(selectCartTotal);
  summary$ = this.store.select(selectCartSummary);

  // Parameterized selector
  getItem$(productId: string) {
    return this.store.select(selectCartItemById(productId));
  }

  constructor(private store: Store) {}
}
```

**Next.js Zustand Selectors (after):**

```typescript
// stores/cart-store.ts
import { create } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

interface CartItem {
  productId: string
  name: string
  price: number
  quantity: number
}

interface CartState {
  items: CartItem[]
  loading: boolean
  error: string | null
  addItem: (item: CartItem) => void
  removeItem: (productId: string) => void
  clearCart: () => void
}

export const useCartStore = create<CartState>((set) => ({
  items: [],
  loading: false,
  error: null,
  addItem: (item) =>
    set((state) => ({ items: [...state.items, item] })),
  removeItem: (productId) =>
    set((state) => ({
      items: state.items.filter((i) => i.productId !== productId),
    })),
  clearCart: () => set({ items: [] }),
}))

// Simple selectors - exported functions
export const selectCartItems = (state: CartState) => state.items
export const selectCartLoading = (state: CartState) => state.loading
export const selectCartError = (state: CartState) => state.error

// Computed selectors
export const selectCartItemCount = (state: CartState) =>
  state.items.reduce((count, item) => count + item.quantity, 0)

export const selectCartTotal = (state: CartState) =>
  state.items.reduce((total, item) => total + item.price * item.quantity, 0)

export const selectCartTotalWithTax = (state: CartState) =>
  selectCartTotal(state) * 1.1

// Parameterized selector
export const selectCartItemById = (productId: string) => (state: CartState) =>
  state.items.find((item) => item.productId === productId)

// Complex computed selector
export const selectCartSummary = (state: CartState) => {
  const items = state.items
  const total = selectCartTotal(state)
  const count = selectCartItemCount(state)

  return {
    items,
    total,
    count,
    averageItemPrice: count > 0 ? total / count : 0,
    isEmpty: count === 0,
  }
}
```

```typescript
// hooks/use-cart-selectors.ts
// Custom hooks for memoized selectors
import { useMemo } from 'react'
import { useCartStore, selectCartTotal, selectCartItemCount } from '@/stores/cart-store'
import { useUserStore } from '@/stores/user-store'

// Hook for combining selectors from multiple stores
export function useIsEligibleForDiscount() {
  const total = useCartStore(selectCartTotal)
  const isPremium = useUserStore((state) => state.user?.isPremium ?? false)

  return useMemo(() => isPremium && total > 100, [isPremium, total])
}

// Hook with memoized complex computation
export function useCartSummary() {
  const items = useCartStore((state) => state.items)

  return useMemo(() => {
    const total = items.reduce(
      (sum, item) => sum + item.price * item.quantity,
      0
    )
    const count = items.reduce((sum, item) => sum + item.quantity, 0)

    return {
      items,
      total,
      count,
      averageItemPrice: count > 0 ? total / count : 0,
      isEmpty: count === 0,
    }
  }, [items])
}

// Hook for parameterized selector
export function useCartItem(productId: string) {
  return useCartStore((state) =>
    state.items.find((item) => item.productId === productId)
  )
}
```

```tsx
// components/Cart.tsx
'use client'

import { useCartStore, selectCartItems, selectCartTotal } from '@/stores/cart-store'
import { useCartSummary, useIsEligibleForDiscount } from '@/hooks/use-cart-selectors'
import { useShallow } from 'zustand/react/shallow'

export default function Cart() {
  // Simple selector usage
  const items = useCartStore(selectCartItems)
  const total = useCartStore(selectCartTotal)

  // Multiple values with shallow comparison (prevents unnecessary re-renders)
  const { loading, error } = useCartStore(
    useShallow((state) => ({
      loading: state.loading,
      error: state.error,
    }))
  )

  // Custom hook selectors
  const summary = useCartSummary()
  const isEligibleForDiscount = useIsEligibleForDiscount()

  return (
    <div>
      <h2>Cart ({summary.count} items)</h2>
      {summary.isEmpty ? (
        <p>Your cart is empty</p>
      ) : (
        <>
          {items.map((item) => (
            <div key={item.productId}>
              {item.name} - ${item.price} x {item.quantity}
            </div>
          ))}
          <p>Total: ${total.toFixed(2)}</p>
          {isEligibleForDiscount && <p>You qualify for a discount!</p>}
        </>
      )}
    </div>
  )
}
```

**Mapping:**

| NgRx Selectors | Zustand Selectors |
|----------------|-------------------|
| `createFeatureSelector` | Direct store access |
| `createSelector(input, projector)` | Selector function `(state) => derived` |
| Memoization (automatic) | `useMemo` in custom hook |
| `store.select(selector)` | `useStore(selector)` |
| Parameterized selector factory | Function returning selector |
| Combining feature selectors | Multiple `useStore` calls or custom hook |
| `props` in selector | Closure variable in selector function |
| Selector composition | Call other selectors in function |
| `useShallow` | Prevent re-renders for object selectors |
