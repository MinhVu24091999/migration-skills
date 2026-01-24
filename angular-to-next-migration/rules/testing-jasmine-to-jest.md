---
title: Migrate Jasmine Tests to Jest
impact: HIGH
impactDescription: Test syntax changes throughout codebase
tags: testing, jasmine, jest, migration
---

## Migrate Jasmine Tests to Jest

Angular uses Jasmine as its default testing framework. Next.js projects typically use Jest with nearly identical syntax but some key differences.

**Angular Jasmine Test (before):**

```typescript
// user.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule } from '@angular/common/http/testing';
import { UserService } from './user.service';

describe('UserService', () => {
  let service: UserService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [UserService]
    });
    service = TestBed.inject(UserService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should fetch users', (done: DoneFn) => {
    service.getUsers().subscribe(users => {
      expect(users.length).toBeGreaterThan(0);
      done();
    });
  });

  it('should handle error', () => {
    spyOn(console, 'error');
    service.handleError(new Error('test'));
    expect(console.error).toHaveBeenCalledWith(jasmine.any(String));
  });

  afterEach(() => {
    // Jasmine cleanup
  });
});
```

**Jest Test (after):**

```typescript
// __tests__/user-service.test.ts
import { getUsers, handleError } from '@/lib/user-service';

describe('UserService', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should fetch users', async () => {
    const users = await getUsers();
    expect(users.length).toBeGreaterThan(0);
  });

  it('should handle error', () => {
    const consoleSpy = jest.spyOn(console, 'error').mockImplementation();
    handleError(new Error('test'));
    expect(consoleSpy).toHaveBeenCalledWith(expect.any(String));
    consoleSpy.mockRestore();
  });

  afterEach(() => {
    // Jest cleanup
  });
});
```

**Key syntax differences:**

| Jasmine | Jest |
|---------|------|
| `jasmine.createSpy()` | `jest.fn()` |
| `spyOn(obj, 'method')` | `jest.spyOn(obj, 'method')` |
| `jasmine.any(Type)` | `expect.any(Type)` |
| `jasmine.objectContaining()` | `expect.objectContaining()` |
| `jasmine.arrayContaining()` | `expect.arrayContaining()` |
| `and.returnValue()` | `mockReturnValue()` |
| `and.callFake()` | `mockImplementation()` |
| `and.callThrough()` | (default behavior) |
| `calls.count()` | `mock.calls.length` |
| `calls.argsFor(0)` | `mock.calls[0]` |
| `done: DoneFn` | `async/await` or `done` |

**Spy migration examples:**

```typescript
// Jasmine spy
const spy = jasmine.createSpy('callback');
spy.and.returnValue(42);
spy.and.callFake((x) => x * 2);
expect(spy).toHaveBeenCalledWith(jasmine.any(Number));
expect(spy.calls.count()).toBe(2);

// Jest mock
const mock = jest.fn();
mock.mockReturnValue(42);
mock.mockImplementation((x) => x * 2);
expect(mock).toHaveBeenCalledWith(expect.any(Number));
expect(mock).toHaveBeenCalledTimes(2);
```

**Async test migration:**

```typescript
// Jasmine async with done
it('should load data', (done: DoneFn) => {
  service.getData().subscribe({
    next: (data) => {
      expect(data).toBeDefined();
      done();
    },
    error: done.fail
  });
});

// Jest async/await
it('should load data', async () => {
  const data = await getData();
  expect(data).toBeDefined();
});
```

**Jest configuration (jest.config.js):**

```javascript
const nextJest = require('next/jest');

const createJestConfig = nextJest({
  dir: './',
});

const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testEnvironment: 'jest-environment-jsdom',
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/$1',
  },
  testMatch: ['**/__tests__/**/*.test.ts?(x)', '**/*.test.ts?(x)'],
  collectCoverageFrom: [
    'app/**/*.{ts,tsx}',
    'components/**/*.{ts,tsx}',
    'lib/**/*.{ts,tsx}',
    '!**/*.d.ts',
  ],
};

module.exports = createJestConfig(customJestConfig);
```
