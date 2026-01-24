---
title: Migrate Component Tests
impact: HIGH
impactDescription: All component tests need rewriting
tags: testing, components, react-testing-library, migration
---

## Migrate Component Tests

Angular component tests use TestBed and fixture-based testing. React components are tested with React Testing Library focusing on user behavior.

**Angular Component Test (before):**

```typescript
// product-card.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { DebugElement } from '@angular/core';
import { ProductCardComponent } from './product-card.component';

describe('ProductCardComponent', () => {
  let component: ProductCardComponent;
  let fixture: ComponentFixture<ProductCardComponent>;
  let debugElement: DebugElement;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ProductCardComponent]
    }).compileComponents();

    fixture = TestBed.createComponent(ProductCardComponent);
    component = fixture.componentInstance;
    debugElement = fixture.debugElement;
  });

  it('should display product name', () => {
    component.product = { id: 1, name: 'Widget', price: 29.99 };
    fixture.detectChanges();

    const nameEl = debugElement.query(By.css('.product-name'));
    expect(nameEl.nativeElement.textContent).toContain('Widget');
  });

  it('should format price correctly', () => {
    component.product = { id: 1, name: 'Widget', price: 29.99 };
    fixture.detectChanges();

    const priceEl = fixture.nativeElement.querySelector('.product-price');
    expect(priceEl.textContent).toContain('$29.99');
  });

  it('should emit addToCart event', () => {
    component.product = { id: 1, name: 'Widget', price: 29.99 };
    fixture.detectChanges();

    spyOn(component.addToCart, 'emit');
    const button = debugElement.query(By.css('.add-to-cart-btn'));
    button.triggerEventHandler('click', null);

    expect(component.addToCart.emit).toHaveBeenCalledWith(component.product);
  });

  it('should show out of stock message', () => {
    component.product = { id: 1, name: 'Widget', price: 29.99, inStock: false };
    fixture.detectChanges();

    const badge = fixture.nativeElement.querySelector('.out-of-stock');
    expect(badge).toBeTruthy();
  });

  it('should apply discount class when on sale', () => {
    component.product = { id: 1, name: 'Widget', price: 29.99, onSale: true };
    fixture.detectChanges();

    const card = debugElement.query(By.css('.product-card'));
    expect(card.classes['on-sale']).toBe(true);
  });
});
```

**React Component Test (after):**

```tsx
// __tests__/components/ProductCard.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ProductCard } from '@/components/ProductCard';

describe('ProductCard', () => {
  const mockProduct = { id: 1, name: 'Widget', price: 29.99 };

  it('should display product name', () => {
    render(<ProductCard product={mockProduct} onAddToCart={jest.fn()} />);

    expect(screen.getByText('Widget')).toBeInTheDocument();
  });

  it('should format price correctly', () => {
    render(<ProductCard product={mockProduct} onAddToCart={jest.fn()} />);

    expect(screen.getByText('$29.99')).toBeInTheDocument();
  });

  it('should call onAddToCart when button clicked', async () => {
    const user = userEvent.setup();
    const handleAddToCart = jest.fn();
    render(<ProductCard product={mockProduct} onAddToCart={handleAddToCart} />);

    await user.click(screen.getByRole('button', { name: /add to cart/i }));

    expect(handleAddToCart).toHaveBeenCalledWith(mockProduct);
  });

  it('should show out of stock message', () => {
    const outOfStockProduct = { ...mockProduct, inStock: false };
    render(<ProductCard product={outOfStockProduct} onAddToCart={jest.fn()} />);

    expect(screen.getByText(/out of stock/i)).toBeInTheDocument();
  });

  it('should apply discount styling when on sale', () => {
    const saleProduct = { ...mockProduct, onSale: true };
    render(<ProductCard product={saleProduct} onAddToCart={jest.fn()} />);

    const card = screen.getByTestId('product-card');
    expect(card).toHaveClass('on-sale');
  });
});
```

**Testing patterns comparison:**

| Angular Pattern | React Testing Library |
|-----------------|----------------------|
| `fixture.detectChanges()` | Automatic after render |
| `By.css('.class')` | `screen.getByRole()`, `screen.getByText()` |
| `debugElement.query()` | `screen.getBy*()` |
| `triggerEventHandler('click')` | `userEvent.click()` |
| `spyOn(output, 'emit')` | Pass `jest.fn()` as prop |
| `nativeElement.querySelector()` | `screen.getByTestId()` |
| `debugElement.classes` | `toHaveClass()` matcher |

**Testing form inputs:**

```tsx
// Angular
component.form.setValue({ email: 'test@example.com' });
fixture.detectChanges();
const input = fixture.nativeElement.querySelector('input');
expect(input.value).toBe('test@example.com');

// React
render(<EmailForm onSubmit={jest.fn()} />);
const input = screen.getByLabelText('Email');
await userEvent.type(input, 'test@example.com');
expect(input).toHaveValue('test@example.com');
```

**Testing conditional rendering:**

```tsx
// Angular
component.isLoading = true;
fixture.detectChanges();
expect(fixture.nativeElement.querySelector('.spinner')).toBeTruthy();

component.isLoading = false;
fixture.detectChanges();
expect(fixture.nativeElement.querySelector('.spinner')).toBeFalsy();

// React
const { rerender } = render(<DataList loading={true} data={[]} />);
expect(screen.getByRole('progressbar')).toBeInTheDocument();

rerender(<DataList loading={false} data={[{ id: 1 }]} />);
expect(screen.queryByRole('progressbar')).not.toBeInTheDocument();
```

**Testing with context/providers:**

```tsx
// Wrap component with providers
import { ThemeProvider } from '@/contexts/ThemeContext';

const renderWithProviders = (ui: React.ReactElement) => {
  return render(
    <ThemeProvider>
      {ui}
    </ThemeProvider>
  );
};

it('should use theme', () => {
  renderWithProviders(<ThemedButton />);
  expect(screen.getByRole('button')).toHaveClass('dark-theme');
});
```

**Snapshot testing (optional):**

```tsx
it('matches snapshot', () => {
  const { container } = render(
    <ProductCard product={mockProduct} onAddToCart={jest.fn()} />
  );
  expect(container).toMatchSnapshot();
});
```
