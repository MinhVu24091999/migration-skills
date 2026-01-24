---
title: Migrate Built-in Pipes to JavaScript Functions
impact: MEDIUM
impactDescription: Template transformation patterns
tags: pipes, transforms, utilities, formatting
---

## Migrate Built-in Pipes to JavaScript Functions

Convert Angular's built-in pipes to JavaScript utility functions and React patterns for data transformation.

**Angular Pattern (before):**

```typescript
// Using built-in pipes in templates
@Component({
  template: `
    <!-- String pipes -->
    <p>{{ name | uppercase }}</p>
    <p>{{ name | lowercase }}</p>
    <p>{{ name | titlecase }}</p>
    <p>{{ text | slice:0:100 }}</p>

    <!-- Number pipes -->
    <p>{{ price | currency:'USD' }}</p>
    <p>{{ value | number:'1.2-2' }}</p>
    <p>{{ ratio | percent:'1.0-2' }}</p>

    <!-- Date pipes -->
    <p>{{ date | date:'short' }}</p>
    <p>{{ date | date:'yyyy-MM-dd' }}</p>

    <!-- Object pipes -->
    <p>{{ data | json }}</p>
    <p>{{ items | keyvalue }}</p>

    <!-- Async pipe -->
    <p>{{ user$ | async }}</p>
    <ul>
      <li *ngFor="let item of items$ | async">{{ item.name }}</li>
    </ul>
  `
})
export class MyComponent {
  name = 'john doe';
  price = 99.99;
  value = 1234.5678;
  ratio = 0.85;
  date = new Date();
  data = { key: 'value' };
  items = [{ id: 1 }, { id: 2 }];
  user$ = this.userService.getUser();
  items$ = this.itemService.getItems();
}
```

**Next.js Pattern (after) - Utility Functions:**

```typescript
// lib/utils/formatters.ts

// String formatters
export const uppercase = (str: string) => str.toUpperCase();
export const lowercase = (str: string) => str.toLowerCase();
export const titlecase = (str: string) =>
  str.replace(/\w\S*/g, txt =>
    txt.charAt(0).toUpperCase() + txt.slice(1).toLowerCase()
  );
export const slice = (str: string, start: number, end?: number) =>
  str.slice(start, end);

// Number formatters
export const formatCurrency = (
  value: number,
  currency = 'USD',
  locale = 'en-US'
) => {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
  }).format(value);
};

export const formatNumber = (
  value: number,
  options?: Intl.NumberFormatOptions,
  locale = 'en-US'
) => {
  return new Intl.NumberFormat(locale, options).format(value);
};

export const formatPercent = (
  value: number,
  decimals = 0,
  locale = 'en-US'
) => {
  return new Intl.NumberFormat(locale, {
    style: 'percent',
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals,
  }).format(value);
};

// Date formatters
export const formatDate = (
  date: Date | string | number,
  options?: Intl.DateTimeFormatOptions,
  locale = 'en-US'
) => {
  return new Intl.DateTimeFormat(locale, options).format(new Date(date));
};

export const formatDateShort = (date: Date | string | number, locale = 'en-US') =>
  formatDate(date, { dateStyle: 'short' }, locale);

export const formatDateLong = (date: Date | string | number, locale = 'en-US') =>
  formatDate(date, { dateStyle: 'long' }, locale);

export const formatDateTime = (date: Date | string | number, locale = 'en-US') =>
  formatDate(date, { dateStyle: 'short', timeStyle: 'short' }, locale);

// Object formatters
export const toJson = (value: any, space = 2) =>
  JSON.stringify(value, null, space);

export const keyValue = <T extends Record<string, any>>(obj: T) =>
  Object.entries(obj).map(([key, value]) => ({ key, value }));
```

**Using formatters in components:**

```typescript
// components/ProductCard.tsx
import {
  formatCurrency,
  formatPercent,
  formatDateShort,
  titlecase,
} from '@/lib/utils/formatters';

interface Product {
  name: string;
  price: number;
  discount: number;
  createdAt: Date;
}

export function ProductCard({ product }: { product: Product }) {
  return (
    <div className="product-card">
      <h2>{titlecase(product.name)}</h2>
      <p className="price">{formatCurrency(product.price)}</p>
      <p className="discount">{formatPercent(product.discount)} off</p>
      <p className="date">Added: {formatDateShort(product.createdAt)}</p>
    </div>
  );
}

// Server Component with data formatting
async function ProductList() {
  const products = await getProducts();

  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>
          {titlecase(product.name)} - {formatCurrency(product.price)}
        </li>
      ))}
    </ul>
  );
}
```

**Creating pipe-like hooks:**

```typescript
// hooks/useFormat.ts
'use client';

import { useMemo } from 'react';
import {
  formatCurrency,
  formatNumber,
  formatPercent,
  formatDate,
} from '@/lib/utils/formatters';

// Individual format hooks
export function useCurrency(value: number, currency = 'USD', locale = 'en-US') {
  return useMemo(
    () => formatCurrency(value, currency, locale),
    [value, currency, locale]
  );
}

export function useNumber(
  value: number,
  options?: Intl.NumberFormatOptions,
  locale = 'en-US'
) {
  return useMemo(
    () => formatNumber(value, options, locale),
    [value, options, locale]
  );
}

export function usePercent(value: number, decimals = 0, locale = 'en-US') {
  return useMemo(
    () => formatPercent(value, decimals, locale),
    [value, decimals, locale]
  );
}

export function useDate(
  value: Date | string | number,
  options?: Intl.DateTimeFormatOptions,
  locale = 'en-US'
) {
  return useMemo(
    () => formatDate(value, options, locale),
    [value, options, locale]
  );
}

// Usage
'use client';

function PriceDisplay({ price }: { price: number }) {
  const formattedPrice = useCurrency(price, 'EUR', 'de-DE');
  return <span>{formattedPrice}</span>;
}
```

**Formatter components:**

```typescript
// components/formatters/Currency.tsx
import { formatCurrency } from '@/lib/utils/formatters';

interface CurrencyProps {
  value: number;
  currency?: string;
  locale?: string;
}

export function Currency({
  value,
  currency = 'USD',
  locale = 'en-US',
}: CurrencyProps) {
  return <>{formatCurrency(value, currency, locale)}</>;
}

// components/formatters/DateTime.tsx
import { formatDate } from '@/lib/utils/formatters';

interface DateTimeProps {
  value: Date | string | number;
  format?: 'short' | 'long' | 'full';
  locale?: string;
}

export function DateTime({
  value,
  format = 'short',
  locale = 'en-US',
}: DateTimeProps) {
  const options: Intl.DateTimeFormatOptions = {
    short: { dateStyle: 'short', timeStyle: 'short' },
    long: { dateStyle: 'long', timeStyle: 'long' },
    full: { dateStyle: 'full', timeStyle: 'full' },
  }[format];

  return <>{formatDate(value, options, locale)}</>;
}

// Usage
export function OrderSummary({ order }: { order: Order }) {
  return (
    <div>
      <p>Total: <Currency value={order.total} currency="USD" /></p>
      <p>Ordered: <DateTime value={order.createdAt} format="long" /></p>
    </div>
  );
}
```

**KeyValue pipe equivalent:**

```typescript
// components/ObjectDisplay.tsx
import { keyValue, toJson } from '@/lib/utils/formatters';

interface ObjectDisplayProps {
  data: Record<string, any>;
  mode?: 'keyvalue' | 'json';
}

export function ObjectDisplay({ data, mode = 'keyvalue' }: ObjectDisplayProps) {
  if (mode === 'json') {
    return (
      <pre className="bg-gray-100 p-4 rounded overflow-auto">
        <code>{toJson(data)}</code>
      </pre>
    );
  }

  return (
    <dl className="grid grid-cols-2 gap-2">
      {keyValue(data).map(({ key, value }) => (
        <div key={key}>
          <dt className="font-bold">{key}</dt>
          <dd>{typeof value === 'object' ? toJson(value) : String(value)}</dd>
        </div>
      ))}
    </dl>
  );
}
```

**Complete formatters index:**

```typescript
// lib/utils/formatters/index.ts
export * from './string';
export * from './number';
export * from './date';
export * from './object';

// lib/utils/formatters/string.ts
export const uppercase = (str: string) => str.toUpperCase();
export const lowercase = (str: string) => str.toLowerCase();
export const titlecase = (str: string) =>
  str.replace(/\w\S*/g, t => t.charAt(0).toUpperCase() + t.slice(1).toLowerCase());
export const capitalize = (str: string) =>
  str.charAt(0).toUpperCase() + str.slice(1);
export const truncate = (str: string, length: number, suffix = '...') =>
  str.length > length ? str.slice(0, length) + suffix : str;

// lib/utils/formatters/number.ts
export const formatCurrency = (value: number, currency = 'USD', locale = 'en-US') =>
  new Intl.NumberFormat(locale, { style: 'currency', currency }).format(value);

export const formatNumber = (value: number, options?: Intl.NumberFormatOptions, locale = 'en-US') =>
  new Intl.NumberFormat(locale, options).format(value);

export const formatPercent = (value: number, decimals = 0, locale = 'en-US') =>
  new Intl.NumberFormat(locale, {
    style: 'percent',
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals,
  }).format(value);

// lib/utils/formatters/date.ts
export const formatDate = (date: Date | string | number, options?: Intl.DateTimeFormatOptions, locale = 'en-US') =>
  new Intl.DateTimeFormat(locale, options).format(new Date(date));

// lib/utils/formatters/object.ts
export const toJson = (value: any, space = 2) => JSON.stringify(value, null, space);
export const keyValue = <T extends Record<string, any>>(obj: T) =>
  Object.entries(obj).map(([key, value]) => ({ key, value }));
```

| Angular Pipe | Next.js Equivalent |
|--------------|-------------------|
| `uppercase` | `str.toUpperCase()` / `uppercase()` |
| `lowercase` | `str.toLowerCase()` / `lowercase()` |
| `titlecase` | `titlecase()` utility function |
| `slice` | `str.slice(start, end)` |
| `currency` | `Intl.NumberFormat` / `formatCurrency()` |
| `number` | `Intl.NumberFormat` / `formatNumber()` |
| `percent` | `Intl.NumberFormat` / `formatPercent()` |
| `date` | `Intl.DateTimeFormat` / `formatDate()` |
| `json` | `JSON.stringify()` / `toJson()` |
| `keyvalue` | `Object.entries()` / `keyValue()` |
| `async` | React hooks / Suspense |
| Template binding | Function call in JSX |
