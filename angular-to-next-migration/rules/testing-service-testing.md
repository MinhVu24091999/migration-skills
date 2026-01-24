---
title: Migrate Service Tests to Function Tests
impact: MEDIUM
impactDescription: Service tests simplify without DI
tags: testing, services, functions, unit-tests
---

## Migrate Service Tests to Function Tests

Angular services are classes with dependency injection requiring TestBed setup. In Next.js, services become plain functions or modules that are tested directly.

**Angular Service Test (before):**

```typescript
// user.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { UserService } from './user.service';
import { LoggerService } from './logger.service';
import { ConfigService } from './config.service';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;
  let loggerSpy: jasmine.SpyObj<LoggerService>;
  let configSpy: jasmine.SpyObj<ConfigService>;

  beforeEach(() => {
    loggerSpy = jasmine.createSpyObj('LoggerService', ['log', 'error']);
    configSpy = jasmine.createSpyObj('ConfigService', ['get']);
    configSpy.get.and.returnValue('https://api.example.com');

    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [
        UserService,
        { provide: LoggerService, useValue: loggerSpy },
        { provide: ConfigService, useValue: configSpy }
      ]
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should fetch users', () => {
    const mockUsers = [{ id: 1, name: 'John' }];

    service.getUsers().subscribe(users => {
      expect(users).toEqual(mockUsers);
    });

    const req = httpMock.expectOne('https://api.example.com/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });

  it('should handle errors', () => {
    service.getUsers().subscribe({
      next: () => fail('should have failed'),
      error: (error) => {
        expect(error.status).toBe(500);
        expect(loggerSpy.error).toHaveBeenCalled();
      }
    });

    const req = httpMock.expectOne('https://api.example.com/users');
    req.flush('Server Error', { status: 500, statusText: 'Error' });
  });

  it('should create user', () => {
    const newUser = { name: 'Jane', email: 'jane@example.com' };
    const createdUser = { id: 2, ...newUser };

    service.createUser(newUser).subscribe(user => {
      expect(user).toEqual(createdUser);
      expect(loggerSpy.log).toHaveBeenCalledWith('User created');
    });

    const req = httpMock.expectOne('https://api.example.com/users');
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(newUser);
    req.flush(createdUser);
  });
});
```

**Function Test (after):**

```typescript
// __tests__/lib/user-service.test.ts
import { getUsers, createUser, deleteUser } from '@/lib/user-service';
import * as logger from '@/lib/logger';

// Mock fetch globally
global.fetch = jest.fn();
const mockFetch = fetch as jest.MockedFunction<typeof fetch>;

// Mock logger module
jest.mock('@/lib/logger');
const mockLogger = logger as jest.Mocked<typeof logger>;

describe('userService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
    process.env.API_URL = 'https://api.example.com';
  });

  describe('getUsers', () => {
    it('should fetch users', async () => {
      const mockUsers = [{ id: 1, name: 'John' }];
      mockFetch.mockResolvedValueOnce({
        ok: true,
        json: async () => mockUsers,
      } as Response);

      const users = await getUsers();

      expect(users).toEqual(mockUsers);
      expect(mockFetch).toHaveBeenCalledWith(
        'https://api.example.com/users',
        expect.objectContaining({ method: 'GET' })
      );
    });

    it('should handle errors', async () => {
      mockFetch.mockResolvedValueOnce({
        ok: false,
        status: 500,
        statusText: 'Server Error',
      } as Response);

      await expect(getUsers()).rejects.toThrow('Failed to fetch users');
      expect(mockLogger.error).toHaveBeenCalled();
    });
  });

  describe('createUser', () => {
    it('should create user', async () => {
      const newUser = { name: 'Jane', email: 'jane@example.com' };
      const createdUser = { id: 2, ...newUser };

      mockFetch.mockResolvedValueOnce({
        ok: true,
        json: async () => createdUser,
      } as Response);

      const user = await createUser(newUser);

      expect(user).toEqual(createdUser);
      expect(mockFetch).toHaveBeenCalledWith(
        'https://api.example.com/users',
        expect.objectContaining({
          method: 'POST',
          body: JSON.stringify(newUser),
        })
      );
      expect(mockLogger.log).toHaveBeenCalledWith('User created');
    });
  });
});
```

**Service implementation comparison:**

```typescript
// Angular Service
@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    private http: HttpClient,
    private logger: LoggerService,
    private config: ConfigService
  ) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(`${this.config.get('apiUrl')}/users`).pipe(
      catchError(err => {
        this.logger.error('Failed to fetch users', err);
        return throwError(() => err);
      })
    );
  }
}

// Next.js Module
// lib/user-service.ts
import { log, error } from './logger';

export async function getUsers(): Promise<User[]> {
  const response = await fetch(`${process.env.API_URL}/users`);

  if (!response.ok) {
    error('Failed to fetch users', response.statusText);
    throw new Error('Failed to fetch users');
  }

  return response.json();
}
```

**Testing pure utility functions:**

```typescript
// __tests__/lib/utils.test.ts
import { formatCurrency, validateEmail, slugify } from '@/lib/utils';

describe('utils', () => {
  describe('formatCurrency', () => {
    it('formats USD correctly', () => {
      expect(formatCurrency(29.99, 'USD')).toBe('$29.99');
    });

    it('handles zero', () => {
      expect(formatCurrency(0, 'USD')).toBe('$0.00');
    });
  });

  describe('validateEmail', () => {
    it('validates correct email', () => {
      expect(validateEmail('test@example.com')).toBe(true);
    });

    it('rejects invalid email', () => {
      expect(validateEmail('invalid')).toBe(false);
    });
  });
});
```

**Testing async functions with dependencies:**

```typescript
// lib/order-service.ts
import { getUser } from './user-service';
import { getProducts } from './product-service';

export async function createOrder(userId: string, productIds: string[]) {
  const user = await getUser(userId);
  const products = await Promise.all(productIds.map(getProducts));
  // ... create order logic
}

// __tests__/lib/order-service.test.ts
jest.mock('@/lib/user-service');
jest.mock('@/lib/product-service');

import { createOrder } from '@/lib/order-service';
import { getUser } from '@/lib/user-service';
import { getProducts } from '@/lib/product-service';

describe('createOrder', () => {
  it('fetches user and products', async () => {
    (getUser as jest.Mock).mockResolvedValue({ id: '1', name: 'John' });
    (getProducts as jest.Mock).mockResolvedValue({ id: 'p1', price: 10 });

    await createOrder('1', ['p1']);

    expect(getUser).toHaveBeenCalledWith('1');
    expect(getProducts).toHaveBeenCalledWith('p1');
  });
});
```
