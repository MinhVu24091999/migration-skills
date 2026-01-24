---
title: Replace HttpClientTestingModule with MSW
impact: HIGH
impactDescription: HTTP mocking approach changes completely
tags: testing, http, msw, mocking
---

## Replace HttpClientTestingModule with MSW

Angular's HttpClientTestingModule provides request interception for testing. In Next.js, Mock Service Worker (MSW) or simple fetch mocking provides API mocking.

**Angular HTTP Testing (before):**

```typescript
// api.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { HttpErrorResponse } from '@angular/common/http';
import { ApiService } from './api.service';

describe('ApiService', () => {
  let service: ApiService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [ApiService]
    });

    service = TestBed.inject(ApiService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // Verify no outstanding requests
  });

  it('should fetch data with GET', () => {
    const mockData = { id: 1, name: 'Test' };

    service.getData().subscribe(data => {
      expect(data).toEqual(mockData);
    });

    const req = httpMock.expectOne('/api/data');
    expect(req.request.method).toBe('GET');
    expect(req.request.headers.get('Authorization')).toBe('Bearer token');
    req.flush(mockData);
  });

  it('should send data with POST', () => {
    const payload = { name: 'New Item' };
    const response = { id: 2, name: 'New Item' };

    service.createItem(payload).subscribe(data => {
      expect(data).toEqual(response);
    });

    const req = httpMock.expectOne('/api/items');
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(payload);
    req.flush(response);
  });

  it('should handle 404 error', () => {
    service.getData().subscribe({
      next: () => fail('should have failed'),
      error: (error: HttpErrorResponse) => {
        expect(error.status).toBe(404);
        expect(error.statusText).toBe('Not Found');
      }
    });

    const req = httpMock.expectOne('/api/data');
    req.flush('Not Found', { status: 404, statusText: 'Not Found' });
  });

  it('should handle multiple requests', () => {
    service.getAll().subscribe();

    const requests = httpMock.match('/api/items');
    expect(requests.length).toBe(2);
    requests[0].flush([{ id: 1 }]);
    requests[1].flush([{ id: 2 }]);
  });
});
```

**MSW Setup (after):**

```typescript
// mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/data', () => {
    return HttpResponse.json({ id: 1, name: 'Test' });
  }),

  http.post('/api/items', async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: 2, ...body });
  }),

  http.get('/api/users/:id', ({ params }) => {
    const { id } = params;
    return HttpResponse.json({ id, name: `User ${id}` });
  }),

  http.delete('/api/items/:id', () => {
    return new HttpResponse(null, { status: 204 });
  }),
];
```

```typescript
// mocks/server.ts
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

```typescript
// jest.setup.js
import { server } from './mocks/server';

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

**MSW Test (after):**

```typescript
// __tests__/lib/api-service.test.ts
import { http, HttpResponse } from 'msw';
import { server } from '@/mocks/server';
import { getData, createItem } from '@/lib/api-service';

describe('apiService', () => {
  it('should fetch data with GET', async () => {
    const mockData = { id: 1, name: 'Test' };

    server.use(
      http.get('/api/data', () => {
        return HttpResponse.json(mockData);
      })
    );

    const data = await getData();
    expect(data).toEqual(mockData);
  });

  it('should send data with POST', async () => {
    const payload = { name: 'New Item' };

    server.use(
      http.post('/api/items', async ({ request }) => {
        const body = await request.json();
        return HttpResponse.json({ id: 2, ...body });
      })
    );

    const data = await createItem(payload);
    expect(data).toEqual({ id: 2, name: 'New Item' });
  });

  it('should handle 404 error', async () => {
    server.use(
      http.get('/api/data', () => {
        return new HttpResponse(null, { status: 404, statusText: 'Not Found' });
      })
    );

    await expect(getData()).rejects.toThrow('Not Found');
  });

  it('should verify request headers', async () => {
    let capturedHeaders: Headers;

    server.use(
      http.get('/api/data', ({ request }) => {
        capturedHeaders = request.headers;
        return HttpResponse.json({ id: 1 });
      })
    );

    await getData();

    expect(capturedHeaders.get('Authorization')).toBe('Bearer token');
  });
});
```

**Simple fetch mocking alternative:**

```typescript
// __tests__/lib/api-service.test.ts
describe('apiService', () => {
  const originalFetch = global.fetch;

  beforeEach(() => {
    global.fetch = jest.fn();
  });

  afterEach(() => {
    global.fetch = originalFetch;
  });

  it('should fetch data', async () => {
    const mockData = { id: 1, name: 'Test' };

    (global.fetch as jest.Mock).mockResolvedValueOnce({
      ok: true,
      json: async () => mockData,
    });

    const data = await getData();

    expect(data).toEqual(mockData);
    expect(global.fetch).toHaveBeenCalledWith('/api/data', expect.any(Object));
  });

  it('should handle network error', async () => {
    (global.fetch as jest.Mock).mockRejectedValueOnce(new Error('Network error'));

    await expect(getData()).rejects.toThrow('Network error');
  });
});
```

**Comparison table:**

| HttpTestingController | MSW |
|----------------------|-----|
| `httpMock.expectOne(url)` | `server.use(http.get(url, handler))` |
| `req.flush(data)` | `HttpResponse.json(data)` |
| `req.request.method` | Handler type (`http.get`, `http.post`) |
| `req.request.body` | `request.json()` |
| `req.request.headers.get()` | `request.headers.get()` |
| `httpMock.verify()` | `onUnhandledRequest: 'error'` |
| `httpMock.match()` | Multiple handlers / request capture |
