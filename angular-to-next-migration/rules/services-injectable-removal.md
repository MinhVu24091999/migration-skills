---
title: Remove @Injectable Decorator
impact: HIGH
impactDescription: Service class conversion
tags: services, injectable, decorator, di
---

## Remove @Injectable Decorator

Angular services use `@Injectable` decorator for dependency injection. React doesn't have DI - convert to plain modules or functions.

**Angular @Injectable (before):**

```typescript
// user.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { User } from '../models/user';

@Injectable({
  providedIn: 'root'  // Singleton at root level
})
export class UserService {
  private apiUrl = '/api/users';

  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }

  getUser(id: string): Observable<User> {
    return this.http.get<User>(`${this.apiUrl}/${id}`);
  }

  createUser(user: Partial<User>): Observable<User> {
    return this.http.post<User>(this.apiUrl, user);
  }

  updateUser(id: string, user: Partial<User>): Observable<User> {
    return this.http.put<User>(`${this.apiUrl}/${id}`, user);
  }

  deleteUser(id: string): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}

// Usage in component
@Component({ ... })
export class UserListComponent {
  constructor(private userService: UserService) {}

  ngOnInit() {
    this.userService.getUsers().subscribe(users => this.users = users);
  }
}
```

**Next.js Module Functions (after):**

```typescript
// lib/user-service.ts
// No decorator needed - just export functions!

const API_URL = process.env.NEXT_PUBLIC_API_URL || '/api'

export interface User {
  id: string
  name: string
  email: string
}

export async function getUsers(): Promise<User[]> {
  const response = await fetch(`${API_URL}/users`)
  if (!response.ok) throw new Error('Failed to fetch users')
  return response.json()
}

export async function getUser(id: string): Promise<User> {
  const response = await fetch(`${API_URL}/users/${id}`)
  if (!response.ok) throw new Error('Failed to fetch user')
  return response.json()
}

export async function createUser(user: Partial<User>): Promise<User> {
  const response = await fetch(`${API_URL}/users`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user),
  })
  if (!response.ok) throw new Error('Failed to create user')
  return response.json()
}

export async function updateUser(id: string, user: Partial<User>): Promise<User> {
  const response = await fetch(`${API_URL}/users/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(user),
  })
  if (!response.ok) throw new Error('Failed to update user')
  return response.json()
}

export async function deleteUser(id: string): Promise<void> {
  const response = await fetch(`${API_URL}/users/${id}`, {
    method: 'DELETE',
  })
  if (!response.ok) throw new Error('Failed to delete user')
}
```

**Usage in components:**

```tsx
// Server Component
import { getUsers } from '@/lib/user-service'

export default async function UserListPage() {
  const users = await getUsers()

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

```tsx
// Client Component
'use client'

import { useEffect, useState } from 'react'
import { getUsers, User } from '@/lib/user-service'

export default function UserList() {
  const [users, setUsers] = useState<User[]>([])

  useEffect(() => {
    getUsers().then(setUsers)
  }, [])

  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `@Injectable()` | Plain exported function |
| `providedIn: 'root'` | Module-level export |
| Constructor injection | Direct import |
| Class with methods | Functions or class |
| Observable return | Promise return |
