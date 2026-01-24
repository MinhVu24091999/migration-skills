---
title: Replace TestBed with React Testing Library
impact: CRITICAL
impactDescription: Core testing approach changes completely
tags: testing, testbed, react-testing-library, migration
---

## Replace TestBed with React Testing Library

Angular's TestBed provides a testing module system for dependency injection. React Testing Library tests components by rendering them directly without a module system.

**Angular TestBed Test (before):**

```typescript
// user-list.component.spec.ts
import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { HttpClientTestingModule } from '@angular/common/http/testing';
import { RouterTestingModule } from '@angular/router/testing';
import { NO_ERRORS_SCHEMA } from '@angular/core';
import { of } from 'rxjs';

import { UserListComponent } from './user-list.component';
import { UserService } from '../services/user.service';

describe('UserListComponent', () => {
  let component: UserListComponent;
  let fixture: ComponentFixture<UserListComponent>;
  let userService: jasmine.SpyObj<UserService>;

  beforeEach(async () => {
    const userServiceSpy = jasmine.createSpyObj('UserService', ['getUsers', 'deleteUser']);

    await TestBed.configureTestingModule({
      imports: [
        HttpClientTestingModule,
        RouterTestingModule
      ],
      declarations: [UserListComponent],
      providers: [
        { provide: UserService, useValue: userServiceSpy }
      ],
      schemas: [NO_ERRORS_SCHEMA]
    }).compileComponents();

    userService = TestBed.inject(UserService) as jasmine.SpyObj<UserService>;
  });

  beforeEach(() => {
    fixture = TestBed.createComponent(UserListComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should load users on init', fakeAsync(() => {
    const mockUsers = [{ id: 1, name: 'John' }];
    userService.getUsers.and.returnValue(of(mockUsers));

    fixture.detectChanges(); // triggers ngOnInit
    tick();

    expect(component.users).toEqual(mockUsers);
    expect(userService.getUsers).toHaveBeenCalled();
  }));

  it('should display users in template', () => {
    userService.getUsers.and.returnValue(of([{ id: 1, name: 'John' }]));
    fixture.detectChanges();

    const compiled = fixture.nativeElement as HTMLElement;
    expect(compiled.querySelector('.user-name')?.textContent).toContain('John');
  });

  it('should delete user', fakeAsync(() => {
    userService.deleteUser.and.returnValue(of(void 0));
    component.users = [{ id: 1, name: 'John' }];

    component.onDelete(1);
    tick();

    expect(userService.deleteUser).toHaveBeenCalledWith(1);
  }));
});
```

**React Testing Library Test (after):**

```tsx
// __tests__/components/UserList.test.tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { UserList } from '@/components/UserList';
import * as userService from '@/lib/user-service';

// Mock the service module
jest.mock('@/lib/user-service');
const mockedUserService = userService as jest.Mocked<typeof userService>;

describe('UserList', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should render', () => {
    mockedUserService.getUsers.mockResolvedValue([]);
    render(<UserList />);
    expect(screen.getByRole('list')).toBeInTheDocument();
  });

  it('should load users on mount', async () => {
    const mockUsers = [{ id: 1, name: 'John' }];
    mockedUserService.getUsers.mockResolvedValue(mockUsers);

    render(<UserList />);

    await waitFor(() => {
      expect(screen.getByText('John')).toBeInTheDocument();
    });
    expect(mockedUserService.getUsers).toHaveBeenCalled();
  });

  it('should display users', async () => {
    mockedUserService.getUsers.mockResolvedValue([{ id: 1, name: 'John' }]);

    render(<UserList />);

    expect(await screen.findByText('John')).toBeInTheDocument();
  });

  it('should delete user on button click', async () => {
    const user = userEvent.setup();
    mockedUserService.getUsers.mockResolvedValue([{ id: 1, name: 'John' }]);
    mockedUserService.deleteUser.mockResolvedValue(undefined);

    render(<UserList />);

    await screen.findByText('John');
    await user.click(screen.getByRole('button', { name: /delete/i }));

    await waitFor(() => {
      expect(mockedUserService.deleteUser).toHaveBeenCalledWith(1);
    });
  });
});
```

**TestBed concept mapping:**

| Angular TestBed | React Testing Library |
|-----------------|----------------------|
| `TestBed.configureTestingModule()` | Not needed |
| `TestBed.createComponent()` | `render(<Component />)` |
| `fixture.detectChanges()` | Automatic on render |
| `fixture.nativeElement` | `screen` queries |
| `providers: [{ provide, useValue }]` | `jest.mock()` |
| `NO_ERRORS_SCHEMA` | Not needed |
| `TestBed.inject()` | Import and mock directly |
| `fixture.debugElement` | `screen.debug()` |

**Query methods:**

```typescript
// Angular
const el = fixture.debugElement.query(By.css('.user-name'));
const els = fixture.debugElement.queryAll(By.directive(MyDirective));
const native = fixture.nativeElement.querySelector('.user');

// React Testing Library
const el = screen.getByText('John');
const button = screen.getByRole('button', { name: /submit/i });
const input = screen.getByLabelText('Email');
const items = screen.getAllByRole('listitem');
```

**Async handling:**

```typescript
// Angular TestBed
it('test', fakeAsync(() => {
  fixture.detectChanges();
  tick(1000);
  expect(component.loaded).toBe(true);
}));

// React Testing Library
it('test', async () => {
  render(<Component />);
  await waitFor(() => {
    expect(screen.getByText('Loaded')).toBeInTheDocument();
  });
});

// Or use findBy (combines getBy + waitFor)
it('test', async () => {
  render(<Component />);
  expect(await screen.findByText('Loaded')).toBeInTheDocument();
});
```

**Component with props (replacing @Input):**

```tsx
// Test component with props
describe('UserCard', () => {
  it('displays user info', () => {
    const user = { id: 1, name: 'John', email: 'john@example.com' };
    render(<UserCard user={user} onDelete={jest.fn()} />);

    expect(screen.getByText('John')).toBeInTheDocument();
    expect(screen.getByText('john@example.com')).toBeInTheDocument();
  });
});
```
