---
title: HttpClient to fetch API
impact: CRITICAL
impactDescription: Core HTTP client replacement
tags: data-fetching, httpclient, fetch, api
---

## HttpClient to fetch API

Angular's HttpClient is a powerful HTTP client with features like interceptors, typed responses, and automatic JSON parsing. In Next.js, we use the native `fetch` API which is enhanced with automatic request deduplication and caching in React Server Components.

**Angular HttpClient (before):**

```typescript
// app.module.ts
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  imports: [HttpClientModule],
  // ...
})
export class AppModule {}

// api.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({ providedIn: 'root' })
export class ApiService {
  private baseUrl = 'https://api.example.com';

  constructor(private http: HttpClient) {}

  // Basic GET request
  getData(): Observable<Data[]> {
    return this.http.get<Data[]>(`${this.baseUrl}/data`);
  }

  // GET with headers
  getWithAuth(token: string): Observable<User> {
    const headers = new HttpHeaders({
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    });
    return this.http.get<User>(`${this.baseUrl}/user`, { headers });
  }

  // GET with query parameters
  search(query: string, page: number): Observable<SearchResult> {
    const params = new HttpParams()
      .set('q', query)
      .set('page', page.toString());
    return this.http.get<SearchResult>(`${this.baseUrl}/search`, { params });
  }

  // POST with body
  createItem(item: Partial<Item>): Observable<Item> {
    return this.http.post<Item>(`${this.baseUrl}/items`, item);
  }

  // PUT request
  updateItem(id: string, item: Partial<Item>): Observable<Item> {
    return this.http.put<Item>(`${this.baseUrl}/items/${id}`, item);
  }

  // DELETE request
  deleteItem(id: string): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/items/${id}`);
  }

  // Request with full response
  getFullResponse(): Observable<HttpResponse<Data>> {
    return this.http.get<Data>(`${this.baseUrl}/data`, { observe: 'response' });
  }

  // Blob download
  downloadFile(fileId: string): Observable<Blob> {
    return this.http.get(`${this.baseUrl}/files/${fileId}`, {
      responseType: 'blob'
    });
  }
}
```

**Next.js fetch API (after):**

```typescript
// lib/api.ts
const BASE_URL = process.env.NEXT_PUBLIC_API_URL || 'https://api.example.com';

// Basic GET request
export async function getData(): Promise<Data[]> {
  const response = await fetch(`${BASE_URL}/data`);
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  return response.json();
}

// GET with headers
export async function getWithAuth(token: string): Promise<User> {
  const response = await fetch(`${BASE_URL}/user`, {
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
  });
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  return response.json();
}

// GET with query parameters
export async function search(query: string, page: number): Promise<SearchResult> {
  const params = new URLSearchParams({
    q: query,
    page: page.toString(),
  });
  const response = await fetch(`${BASE_URL}/search?${params}`);
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  return response.json();
}

// POST with body
export async function createItem(item: Partial<Item>): Promise<Item> {
  const response = await fetch(`${BASE_URL}/items`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(item),
  });
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  return response.json();
}

// PUT request
export async function updateItem(id: string, item: Partial<Item>): Promise<Item> {
  const response = await fetch(`${BASE_URL}/items/${id}`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(item),
  });
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  return response.json();
}

// DELETE request
export async function deleteItem(id: string): Promise<void> {
  const response = await fetch(`${BASE_URL}/items/${id}`, {
    method: 'DELETE',
  });
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
}

// Request with full response access
export async function getFullResponse(): Promise<{ data: Data; headers: Headers; status: number }> {
  const response = await fetch(`${BASE_URL}/data`);
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  const data = await response.json();
  return {
    data,
    headers: response.headers,
    status: response.status,
  };
}

// Blob download
export async function downloadFile(fileId: string): Promise<Blob> {
  const response = await fetch(`${BASE_URL}/files/${fileId}`);
  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }
  return response.blob();
}
```

**Creating a typed fetch wrapper (recommended):**

```typescript
// lib/fetch-client.ts
type RequestConfig = {
  headers?: Record<string, string>;
  cache?: RequestCache;
  next?: { revalidate?: number | false; tags?: string[] };
};

class FetchClient {
  private baseUrl: string;
  private defaultHeaders: Record<string, string>;

  constructor(baseUrl: string, defaultHeaders: Record<string, string> = {}) {
    this.baseUrl = baseUrl;
    this.defaultHeaders = defaultHeaders;
  }

  private async request<T>(
    endpoint: string,
    options: RequestInit & RequestConfig = {}
  ): Promise<T> {
    const { headers, ...rest } = options;

    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      headers: {
        'Content-Type': 'application/json',
        ...this.defaultHeaders,
        ...headers,
      },
      ...rest,
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return response.json();
  }

  get<T>(endpoint: string, config?: RequestConfig): Promise<T> {
    return this.request<T>(endpoint, { method: 'GET', ...config });
  }

  post<T>(endpoint: string, data?: unknown, config?: RequestConfig): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'POST',
      body: JSON.stringify(data),
      ...config,
    });
  }

  put<T>(endpoint: string, data?: unknown, config?: RequestConfig): Promise<T> {
    return this.request<T>(endpoint, {
      method: 'PUT',
      body: JSON.stringify(data),
      ...config,
    });
  }

  delete<T>(endpoint: string, config?: RequestConfig): Promise<T> {
    return this.request<T>(endpoint, { method: 'DELETE', ...config });
  }
}

// Create and export instance
export const api = new FetchClient(
  process.env.NEXT_PUBLIC_API_URL || 'https://api.example.com'
);

// Usage
const users = await api.get<User[]>('/users');
const newUser = await api.post<User>('/users', { name: 'John' });
```

**Mapping:**

| Angular HttpClient | Next.js fetch |
|-------------------|---------------|
| `HttpClient` | Native `fetch` API |
| `HttpClientModule` | No import needed |
| `http.get<T>()` | `fetch().then(r => r.json())` |
| `http.post<T>()` | `fetch({ method: 'POST' })` |
| `HttpHeaders` | Plain object or `Headers` |
| `HttpParams` | `URLSearchParams` |
| `{ observe: 'response' }` | Access `response` object directly |
| `{ responseType: 'blob' }` | `response.blob()` |
| Interceptors | Middleware or wrapper functions |
| `Observable<T>` | `Promise<T>` |
