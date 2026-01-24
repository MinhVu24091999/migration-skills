---
title: Typed HttpClient to typed fetch
impact: MEDIUM
impactDescription: Type-safe API response handling
tags: data-fetching, typescript, types, generics
---

## Typed HttpClient to typed fetch

Angular's HttpClient supports generic type parameters for type-safe responses (`http.get<User[]>()`). In Next.js, we achieve the same type safety by creating typed fetch wrapper functions and using TypeScript generics.

**Angular typed HttpClient (before):**

```typescript
// models/user.model.ts
export interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest';
  createdAt: string;
}

export interface CreateUserDto {
  name: string;
  email: string;
  role?: 'admin' | 'user' | 'guest';
}

export interface ApiResponse<T> {
  data: T;
  meta: {
    total: number;
    page: number;
    pageSize: number;
  };
}

export interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}

// user.service.ts
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(private http: HttpClient) {}

  // Typed GET - returns User[]
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }

  // Typed GET with path parameter
  getUser(id: string): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }

  // Typed POST - accepts CreateUserDto, returns User
  createUser(data: CreateUserDto): Observable<User> {
    return this.http.post<User>('/api/users', data);
  }

  // Typed PUT - accepts Partial<User>, returns User
  updateUser(id: string, data: Partial<User>): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, data);
  }

  // Generic paginated response
  getUsersPaginated(page: number, pageSize: number): Observable<PaginatedResponse<User>> {
    const params = new HttpParams()
      .set('page', page.toString())
      .set('pageSize', pageSize.toString());

    return this.http.get<PaginatedResponse<User>>('/api/users', { params });
  }

  // Wrapped API response
  searchUsers(query: string): Observable<ApiResponse<User[]>> {
    return this.http.get<ApiResponse<User[]>>('/api/users/search', {
      params: { q: query }
    });
  }
}

// generic-api.service.ts
@Injectable({ providedIn: 'root' })
export class GenericApiService {
  constructor(private http: HttpClient) {}

  get<T>(url: string, params?: HttpParams): Observable<T> {
    return this.http.get<T>(url, { params });
  }

  post<T, D>(url: string, data: D): Observable<T> {
    return this.http.post<T>(url, data);
  }

  put<T, D>(url: string, data: D): Observable<T> {
    return this.http.put<T>(url, data);
  }

  delete<T>(url: string): Observable<T> {
    return this.http.delete<T>(url);
  }
}
```

**Next.js typed fetch (after):**

```typescript
// types/user.ts
export interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user' | 'guest';
  createdAt: string;
}

export interface CreateUserDto {
  name: string;
  email: string;
  role?: 'admin' | 'user' | 'guest';
}

export interface ApiResponse<T> {
  data: T;
  meta: {
    total: number;
    page: number;
    pageSize: number;
  };
}

export interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}
```

```typescript
// lib/fetch-client.ts
const BASE_URL = process.env.API_URL || '';

type FetchOptions = RequestInit & {
  next?: { revalidate?: number | false; tags?: string[] };
};

// Generic typed fetch wrapper
async function typedFetch<T>(
  url: string,
  options?: FetchOptions
): Promise<T> {
  const response = await fetch(`${BASE_URL}${url}`, {
    headers: {
      'Content-Type': 'application/json',
      ...options?.headers,
    },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }

  return response.json() as Promise<T>;
}

// API client with typed methods
export const api = {
  get<T>(url: string, options?: FetchOptions): Promise<T> {
    return typedFetch<T>(url, { method: 'GET', ...options });
  },

  post<T, D = unknown>(url: string, data: D, options?: FetchOptions): Promise<T> {
    return typedFetch<T>(url, {
      method: 'POST',
      body: JSON.stringify(data),
      ...options,
    });
  },

  put<T, D = unknown>(url: string, data: D, options?: FetchOptions): Promise<T> {
    return typedFetch<T>(url, {
      method: 'PUT',
      body: JSON.stringify(data),
      ...options,
    });
  },

  patch<T, D = unknown>(url: string, data: D, options?: FetchOptions): Promise<T> {
    return typedFetch<T>(url, {
      method: 'PATCH',
      body: JSON.stringify(data),
      ...options,
    });
  },

  delete<T = void>(url: string, options?: FetchOptions): Promise<T> {
    return typedFetch<T>(url, { method: 'DELETE', ...options });
  },
};
```

```typescript
// lib/users.ts
import { api } from './fetch-client';
import type { User, CreateUserDto, PaginatedResponse, ApiResponse } from '@/types/user';

// Typed GET - returns User[]
export async function getUsers(): Promise<User[]> {
  return api.get<User[]>('/api/users', {
    next: { revalidate: 60, tags: ['users'] },
  });
}

// Typed GET with path parameter
export async function getUser(id: string): Promise<User> {
  return api.get<User>(`/api/users/${id}`, {
    next: { tags: ['users', `user-${id}`] },
  });
}

// Typed POST - accepts CreateUserDto, returns User
export async function createUser(data: CreateUserDto): Promise<User> {
  return api.post<User, CreateUserDto>('/api/users', data);
}

// Typed PUT - accepts Partial<User>, returns User
export async function updateUser(id: string, data: Partial<User>): Promise<User> {
  return api.put<User, Partial<User>>(`/api/users/${id}`, data);
}

// Generic paginated response
export async function getUsersPaginated(
  page: number,
  pageSize: number
): Promise<PaginatedResponse<User>> {
  const params = new URLSearchParams({
    page: page.toString(),
    pageSize: pageSize.toString(),
  });

  return api.get<PaginatedResponse<User>>(`/api/users?${params}`);
}

// Wrapped API response
export async function searchUsers(query: string): Promise<ApiResponse<User[]>> {
  const params = new URLSearchParams({ q: query });
  return api.get<ApiResponse<User[]>>(`/api/users/search?${params}`);
}
```

**Type-safe Server Actions:**

```typescript
// app/actions/user-actions.ts
'use server'

import { createUser, updateUser } from '@/lib/users';
import type { User, CreateUserDto } from '@/types/user';
import { revalidateTag } from 'next/cache';
import { z } from 'zod';

// Zod schema for runtime validation
const CreateUserSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  role: z.enum(['admin', 'user', 'guest']).optional(),
}) satisfies z.ZodType<CreateUserDto>;

export type CreateUserState = {
  success?: boolean;
  data?: User;
  errors?: z.ZodError['formErrors']['fieldErrors'];
} | null;

export async function createUserAction(
  prevState: CreateUserState,
  formData: FormData
): Promise<CreateUserState> {
  const rawData = {
    name: formData.get('name'),
    email: formData.get('email'),
    role: formData.get('role') || undefined,
  };

  const validated = CreateUserSchema.safeParse(rawData);

  if (!validated.success) {
    return { errors: validated.error.formErrors.fieldErrors };
  }

  try {
    const user = await createUser(validated.data);
    revalidateTag('users');
    return { success: true, data: user };
  } catch (error) {
    return { errors: { name: ['Failed to create user'] } };
  }
}
```

**Using type guards and validation:**

```typescript
// lib/type-guards.ts
import type { User, ApiResponse } from '@/types/user';

// Type guard for User
export function isUser(data: unknown): data is User {
  return (
    typeof data === 'object' &&
    data !== null &&
    'id' in data &&
    'name' in data &&
    'email' in data &&
    typeof (data as User).id === 'string' &&
    typeof (data as User).name === 'string' &&
    typeof (data as User).email === 'string'
  );
}

// Type guard for ApiResponse
export function isApiResponse<T>(
  data: unknown,
  itemGuard: (item: unknown) => item is T
): data is ApiResponse<T[]> {
  return (
    typeof data === 'object' &&
    data !== null &&
    'data' in data &&
    'meta' in data &&
    Array.isArray((data as ApiResponse<T[]>).data) &&
    (data as ApiResponse<T[]>).data.every(itemGuard)
  );
}
```

```typescript
// lib/safe-fetch.ts
import { isUser } from './type-guards';
import type { User } from '@/types/user';

// Fetch with runtime type validation
export async function getUserSafe(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    throw new Error('Failed to fetch user');
  }

  const data = await response.json();

  if (!isUser(data)) {
    throw new Error('Invalid user data received');
  }

  return data;
}
```

**Generic repository pattern:**

```typescript
// lib/repository.ts
import { api } from './fetch-client';

interface Repository<T, CreateDto, UpdateDto = Partial<T>> {
  getAll(): Promise<T[]>;
  getById(id: string): Promise<T>;
  create(data: CreateDto): Promise<T>;
  update(id: string, data: UpdateDto): Promise<T>;
  delete(id: string): Promise<void>;
}

export function createRepository<T, CreateDto, UpdateDto = Partial<T>>(
  basePath: string
): Repository<T, CreateDto, UpdateDto> {
  return {
    async getAll(): Promise<T[]> {
      return api.get<T[]>(basePath);
    },

    async getById(id: string): Promise<T> {
      return api.get<T>(`${basePath}/${id}`);
    },

    async create(data: CreateDto): Promise<T> {
      return api.post<T, CreateDto>(basePath, data);
    },

    async update(id: string, data: UpdateDto): Promise<T> {
      return api.put<T, UpdateDto>(`${basePath}/${id}`, data);
    },

    async delete(id: string): Promise<void> {
      return api.delete(`${basePath}/${id}`);
    },
  };
}

// Usage
import type { User, CreateUserDto } from '@/types/user';

export const userRepository = createRepository<User, CreateUserDto>(
  '/api/users'
);

// Type-safe usage
const users = await userRepository.getAll(); // User[]
const user = await userRepository.getById('123'); // User
const newUser = await userRepository.create({ name: 'John', email: 'john@example.com' }); // User
```

**Mapping:**

| Angular Typed HttpClient | Next.js Typed fetch |
|-------------------------|---------------------|
| `http.get<User[]>(url)` | `api.get<User[]>(url)` |
| `http.post<User>(url, data)` | `api.post<User, CreateDto>(url, data)` |
| Generic type parameter | Generic type parameter |
| Observable<T> | Promise<T> |
| Interface definitions | Same TypeScript interfaces |
| Service class | Module functions |
| Generic API service | Generic fetch wrapper |
| HttpParams typing | URLSearchParams |
| Response type inference | Explicit return types |
