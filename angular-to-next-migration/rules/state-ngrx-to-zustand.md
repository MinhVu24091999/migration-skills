---
title: NgRx Store to Zustand
impact: HIGH
impactDescription: Complete state management paradigm shift
tags: state, ngrx, zustand, store, redux
---

## NgRx Store to Zustand

NgRx uses Redux patterns with actions, reducers, and effects. Zustand provides simpler state management with less boilerplate.

**Angular NgRx Store (before):**

```typescript
// store/user/user.actions.ts
import { createAction, props } from '@ngrx/store';

export const loadUser = createAction('[User] Load User', props<{ id: string }>());
export const loadUserSuccess = createAction(
  '[User] Load User Success',
  props<{ user: User }>()
);
export const loadUserFailure = createAction(
  '[User] Load User Failure',
  props<{ error: string }>()
);
export const updateUser = createAction(
  '[User] Update User',
  props<{ user: Partial<User> }>()
);
export const logout = createAction('[User] Logout');
```

```typescript
// store/user/user.reducer.ts
import { createReducer, on } from '@ngrx/store';
import * as UserActions from './user.actions';

export interface UserState {
  user: User | null;
  loading: boolean;
  error: string | null;
}

const initialState: UserState = {
  user: null,
  loading: false,
  error: null,
};

export const userReducer = createReducer(
  initialState,
  on(UserActions.loadUser, (state) => ({
    ...state,
    loading: true,
    error: null,
  })),
  on(UserActions.loadUserSuccess, (state, { user }) => ({
    ...state,
    user,
    loading: false,
  })),
  on(UserActions.loadUserFailure, (state, { error }) => ({
    ...state,
    error,
    loading: false,
  })),
  on(UserActions.updateUser, (state, { user }) => ({
    ...state,
    user: state.user ? { ...state.user, ...user } : null,
  })),
  on(UserActions.logout, () => initialState)
);
```

```typescript
// store/user/user.selectors.ts
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { UserState } from './user.reducer';

export const selectUserState = createFeatureSelector<UserState>('user');

export const selectUser = createSelector(
  selectUserState,
  (state) => state.user
);

export const selectUserLoading = createSelector(
  selectUserState,
  (state) => state.loading
);

export const selectUserError = createSelector(
  selectUserState,
  (state) => state.error
);

export const selectIsAuthenticated = createSelector(
  selectUser,
  (user) => !!user
);
```

```typescript
// Component usage
@Component({...})
export class ProfileComponent {
  user$ = this.store.select(selectUser);
  loading$ = this.store.select(selectUserLoading);

  constructor(private store: Store) {}

  ngOnInit() {
    this.store.dispatch(loadUser({ id: 'current' }));
  }

  updateProfile(data: Partial<User>) {
    this.store.dispatch(updateUser({ user: data }));
  }
}
```

**Next.js Zustand Store (after):**

```typescript
// stores/user-store.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface User {
  id: string
  name: string
  email: string
  avatar?: string
}

interface UserState {
  // State
  user: User | null
  loading: boolean
  error: string | null

  // Actions
  loadUser: (id: string) => Promise<void>
  updateUser: (data: Partial<User>) => Promise<void>
  logout: () => void
  clearError: () => void
}

export const useUserStore = create<UserState>()(
  persist(
    (set, get) => ({
      // Initial state
      user: null,
      loading: false,
      error: null,

      // Actions (combining actions + effects + reducers)
      loadUser: async (id: string) => {
        set({ loading: true, error: null })
        try {
          const response = await fetch(`/api/users/${id}`)
          if (!response.ok) throw new Error('Failed to load user')
          const user = await response.json()
          set({ user, loading: false })
        } catch (error) {
          set({
            error: error instanceof Error ? error.message : 'Unknown error',
            loading: false,
          })
        }
      },

      updateUser: async (data: Partial<User>) => {
        const currentUser = get().user
        if (!currentUser) return

        set({ loading: true, error: null })
        try {
          const response = await fetch(`/api/users/${currentUser.id}`, {
            method: 'PATCH',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(data),
          })
          if (!response.ok) throw new Error('Failed to update user')
          const updatedUser = await response.json()
          set({ user: updatedUser, loading: false })
        } catch (error) {
          set({
            error: error instanceof Error ? error.message : 'Unknown error',
            loading: false,
          })
        }
      },

      logout: () => {
        set({ user: null, loading: false, error: null })
      },

      clearError: () => set({ error: null }),
    }),
    {
      name: 'user-storage',
      partialize: (state) => ({ user: state.user }), // Only persist user
    }
  )
)

// Derived selectors (equivalent to NgRx selectors)
export const useIsAuthenticated = () =>
  useUserStore((state) => !!state.user)

export const useUserName = () =>
  useUserStore((state) => state.user?.name ?? 'Guest')
```

```tsx
// components/Profile.tsx
'use client'

import { useEffect } from 'react'
import { useUserStore, useIsAuthenticated } from '@/stores/user-store'

export default function Profile() {
  const { user, loading, error, loadUser, updateUser } = useUserStore()
  const isAuthenticated = useIsAuthenticated()

  useEffect(() => {
    loadUser('current')
  }, [loadUser])

  if (loading) return <div>Loading...</div>
  if (error) return <div>Error: {error}</div>
  if (!user) return <div>Not logged in</div>

  const handleUpdate = async (data: Partial<User>) => {
    await updateUser(data)
  }

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
      <button onClick={() => handleUpdate({ name: 'New Name' })}>
        Update Name
      </button>
    </div>
  )
}
```

**Mapping:**

| NgRx Concept | Zustand Equivalent |
|--------------|-------------------|
| `createAction()` | Not needed - direct function calls |
| `createReducer()` | `set()` function in store |
| `createSelector()` | Selector function or derived hook |
| `createEffect()` | Async actions in store |
| `store.dispatch(action)` | `store.action()` direct call |
| `store.select(selector)` | `useStore(selector)` |
| Feature modules | Separate store files |
| `StoreModule.forRoot()` | Just import and use store |
| Action payload | Function parameters |
| `on(action, reducer)` | Logic in action function |
