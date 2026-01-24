---
title: Replace RouterTestingModule with Mocks
impact: MEDIUM
impactDescription: Router testing approach changes
tags: testing, router, mocking, navigation
---

## Replace RouterTestingModule with Mocks

Angular's RouterTestingModule provides test doubles for router. In Next.js, router hooks are mocked directly using Jest.

**Angular Router Testing (before):**

```typescript
// navigation.component.spec.ts
import { ComponentFixture, TestBed, fakeAsync, tick } from '@angular/core/testing';
import { RouterTestingModule } from '@angular/router/testing';
import { Router, ActivatedRoute, convertToParamMap } from '@angular/router';
import { Location } from '@angular/common';
import { Component } from '@angular/core';
import { BehaviorSubject, of } from 'rxjs';
import { NavigationComponent } from './navigation.component';

@Component({ template: '' })
class DummyComponent {}

describe('NavigationComponent', () => {
  let component: NavigationComponent;
  let fixture: ComponentFixture<NavigationComponent>;
  let router: Router;
  let location: Location;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [
        RouterTestingModule.withRoutes([
          { path: 'home', component: DummyComponent },
          { path: 'users', component: DummyComponent },
          { path: 'users/:id', component: DummyComponent }
        ])
      ],
      declarations: [NavigationComponent, DummyComponent]
    }).compileComponents();

    router = TestBed.inject(Router);
    location = TestBed.inject(Location);
    fixture = TestBed.createComponent(NavigationComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should navigate to home', fakeAsync(() => {
    component.goHome();
    tick();
    expect(location.path()).toBe('/home');
  }));

  it('should navigate with params', fakeAsync(() => {
    component.goToUser('123');
    tick();
    expect(location.path()).toBe('/users/123');
  }));

  it('should navigate with query params', fakeAsync(() => {
    router.navigate(['/users'], { queryParams: { sort: 'name' } });
    tick();
    expect(location.path()).toBe('/users?sort=name');
  }));
});

describe('UserDetailComponent with ActivatedRoute', () => {
  let component: UserDetailComponent;
  let fixture: ComponentFixture<UserDetailComponent>;
  let paramMapSubject: BehaviorSubject<any>;
  let queryParamMapSubject: BehaviorSubject<any>;

  beforeEach(async () => {
    paramMapSubject = new BehaviorSubject(convertToParamMap({ id: '123' }));
    queryParamMapSubject = new BehaviorSubject(convertToParamMap({ tab: 'profile' }));

    await TestBed.configureTestingModule({
      declarations: [UserDetailComponent],
      providers: [
        {
          provide: ActivatedRoute,
          useValue: {
            paramMap: paramMapSubject.asObservable(),
            queryParamMap: queryParamMapSubject.asObservable(),
            snapshot: {
              paramMap: convertToParamMap({ id: '123' }),
              queryParamMap: convertToParamMap({ tab: 'profile' })
            }
          }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(UserDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should read route param', () => {
    expect(component.userId).toBe('123');
  });

  it('should react to param changes', fakeAsync(() => {
    paramMapSubject.next(convertToParamMap({ id: '456' }));
    tick();
    fixture.detectChanges();
    expect(component.userId).toBe('456');
  }));
});
```

**Next.js Router Mocking (after):**

```typescript
// jest.setup.js
import { useRouter, useSearchParams, usePathname, useParams } from 'next/navigation';

jest.mock('next/navigation', () => ({
  useRouter: jest.fn(),
  useSearchParams: jest.fn(),
  usePathname: jest.fn(),
  useParams: jest.fn(),
}));
```

```tsx
// __tests__/components/Navigation.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { useRouter, usePathname } from 'next/navigation';
import { Navigation } from '@/components/Navigation';

const mockPush = jest.fn();
const mockReplace = jest.fn();
const mockBack = jest.fn();

beforeEach(() => {
  jest.clearAllMocks();
  (useRouter as jest.Mock).mockReturnValue({
    push: mockPush,
    replace: mockReplace,
    back: mockBack,
    prefetch: jest.fn(),
  });
  (usePathname as jest.Mock).mockReturnValue('/');
});

describe('Navigation', () => {
  it('should navigate to home', async () => {
    const user = userEvent.setup();
    render(<Navigation />);

    await user.click(screen.getByRole('button', { name: /home/i }));

    expect(mockPush).toHaveBeenCalledWith('/home');
  });

  it('should navigate with params', async () => {
    const user = userEvent.setup();
    render(<Navigation userId="123" />);

    await user.click(screen.getByRole('button', { name: /profile/i }));

    expect(mockPush).toHaveBeenCalledWith('/users/123');
  });

  it('should navigate with query params', async () => {
    const user = userEvent.setup();
    render(<Navigation />);

    await user.click(screen.getByRole('button', { name: /sorted list/i }));

    expect(mockPush).toHaveBeenCalledWith('/users?sort=name');
  });

  it('should highlight active link', () => {
    (usePathname as jest.Mock).mockReturnValue('/users');
    render(<Navigation />);

    expect(screen.getByRole('link', { name: /users/i })).toHaveClass('active');
  });

  it('should go back', async () => {
    const user = userEvent.setup();
    render(<Navigation />);

    await user.click(screen.getByRole('button', { name: /back/i }));

    expect(mockBack).toHaveBeenCalled();
  });
});
```

**Testing with route params:**

```tsx
// __tests__/app/users/[id]/page.test.tsx
import { render, screen } from '@testing-library/react';
import { useParams, useSearchParams } from 'next/navigation';
import UserDetail from '@/app/users/[id]/page';

beforeEach(() => {
  (useParams as jest.Mock).mockReturnValue({ id: '123' });
  (useSearchParams as jest.Mock).mockReturnValue(new URLSearchParams('tab=profile'));
});

describe('UserDetail', () => {
  it('should read route param', () => {
    render(<UserDetail />);
    expect(screen.getByText(/User #123/)).toBeInTheDocument();
  });

  it('should read query param', () => {
    render(<UserDetail />);
    expect(screen.getByRole('tab', { selected: true })).toHaveTextContent('Profile');
  });

  it('should handle param changes', () => {
    const { rerender } = render(<UserDetail />);

    (useParams as jest.Mock).mockReturnValue({ id: '456' });
    rerender(<UserDetail />);

    expect(screen.getByText(/User #456/)).toBeInTheDocument();
  });
});
```

**Testing Link components:**

```tsx
// __tests__/components/NavLinks.test.tsx
import { render, screen } from '@testing-library/react';
import { NavLinks } from '@/components/NavLinks';

describe('NavLinks', () => {
  it('should render links with correct hrefs', () => {
    render(<NavLinks />);

    expect(screen.getByRole('link', { name: /home/i })).toHaveAttribute('href', '/');
    expect(screen.getByRole('link', { name: /users/i })).toHaveAttribute('href', '/users');
    expect(screen.getByRole('link', { name: /about/i })).toHaveAttribute('href', '/about');
  });
});
```

**Comparison table:**

| Angular RouterTestingModule | Next.js Mock |
|---------------------------|--------------|
| `RouterTestingModule.withRoutes()` | `jest.mock('next/navigation')` |
| `router.navigate()` | `push()`, `replace()` |
| `location.path()` | Test the push/replace call args |
| `ActivatedRoute.paramMap` | `useParams()` mock |
| `ActivatedRoute.queryParamMap` | `useSearchParams()` mock |
| `routerLink` directive | `<Link href="">` |
| `routerLinkActive` | Custom logic with `usePathname()` |
