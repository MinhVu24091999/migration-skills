---
title: Migrate CurrencyPipe to Intl.NumberFormat
impact: MEDIUM
impactDescription: Currency formatting patterns
tags: pipes, currency, formatting, intl
---

## Migrate CurrencyPipe to Intl.NumberFormat

Convert Angular's CurrencyPipe to JavaScript's Intl.NumberFormat for locale-aware currency formatting.

**Angular Pattern (before):**

```typescript
@Component({
  template: `
    <!-- Default USD -->
    <p>{{ price | currency }}</p>                    <!-- $1,234.56 -->

    <!-- Specific currency -->
    <p>{{ price | currency:'EUR' }}</p>              <!-- EUR1,234.56 -->
    <p>{{ price | currency:'GBP' }}</p>              <!-- GBP1,234.56 -->
    <p>{{ price | currency:'JPY' }}</p>              <!-- JPY1,235 -->

    <!-- Display options -->
    <p>{{ price | currency:'USD':'symbol' }}</p>     <!-- $1,234.56 -->
    <p>{{ price | currency:'USD':'code' }}</p>       <!-- USD1,234.56 -->
    <p>{{ price | currency:'EUR':'symbol-narrow' }}</p>  <!-- €1,234.56 -->

    <!-- Digit formatting -->
    <p>{{ price | currency:'USD':'symbol':'1.0-0' }}</p>  <!-- $1,235 -->
    <p>{{ price | currency:'USD':'symbol':'1.2-2' }}</p>  <!-- $1,234.56 -->
    <p>{{ price | currency:'USD':'symbol':'1.4-4' }}</p>  <!-- $1,234.5600 -->

    <!-- With locale -->
    <p>{{ price | currency:'EUR':'symbol':'1.2-2':'de' }}</p>  <!-- 1.234,56 € -->
    <p>{{ price | currency:'JPY':'symbol':'1.0-0':'ja' }}</p>  <!-- ¥1,235 -->
  `
})
export class CurrencyComponent {
  price = 1234.56;
}
```

**Next.js Pattern (after) - Intl.NumberFormat:**

```typescript
// lib/utils/currency.ts

type CurrencyDisplay = 'symbol' | 'narrowSymbol' | 'code' | 'name';

interface CurrencyFormatOptions {
  currency?: string;
  display?: CurrencyDisplay;
  minimumFractionDigits?: number;
  maximumFractionDigits?: number;
  locale?: string;
}

export function formatCurrency(
  value: number,
  options: CurrencyFormatOptions = {}
): string {
  const {
    currency = 'USD',
    display = 'symbol',
    minimumFractionDigits,
    maximumFractionDigits,
    locale = 'en-US',
  } = options;

  // Map Angular display values to Intl
  const currencyDisplay: Intl.NumberFormatOptions['currencyDisplay'] =
    display === 'symbol-narrow' ? 'narrowSymbol' : display;

  const formatOptions: Intl.NumberFormatOptions = {
    style: 'currency',
    currency,
    currencyDisplay,
  };

  if (minimumFractionDigits !== undefined) {
    formatOptions.minimumFractionDigits = minimumFractionDigits;
  }

  if (maximumFractionDigits !== undefined) {
    formatOptions.maximumFractionDigits = maximumFractionDigits;
  }

  return new Intl.NumberFormat(locale, formatOptions).format(value);
}

// Convenience functions for common currencies
export const formatUSD = (value: number, locale = 'en-US') =>
  formatCurrency(value, { currency: 'USD', locale });

export const formatEUR = (value: number, locale = 'de-DE') =>
  formatCurrency(value, { currency: 'EUR', locale });

export const formatGBP = (value: number, locale = 'en-GB') =>
  formatCurrency(value, { currency: 'GBP', locale });

export const formatJPY = (value: number, locale = 'ja-JP') =>
  formatCurrency(value, {
    currency: 'JPY',
    locale,
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  });

// Parse digit format string (Angular style: '1.2-2')
export function parseDigitFormat(format: string): {
  minimumFractionDigits: number;
  maximumFractionDigits: number;
} {
  const match = format.match(/(\d+)\.(\d+)-(\d+)/);
  if (match) {
    return {
      minimumFractionDigits: parseInt(match[2], 10),
      maximumFractionDigits: parseInt(match[3], 10),
    };
  }
  return { minimumFractionDigits: 2, maximumFractionDigits: 2 };
}

// Angular-style currency function
export function currencyPipe(
  value: number,
  currency = 'USD',
  display: CurrencyDisplay = 'symbol',
  digitFormat = '1.2-2',
  locale = 'en-US'
): string {
  const { minimumFractionDigits, maximumFractionDigits } = parseDigitFormat(digitFormat);

  return formatCurrency(value, {
    currency,
    display,
    minimumFractionDigits,
    maximumFractionDigits,
    locale,
  });
}
```

**Currency component:**

```typescript
// components/Currency.tsx
import { formatCurrency } from '@/lib/utils/currency';

interface CurrencyProps {
  value: number;
  currency?: string;
  display?: 'symbol' | 'narrowSymbol' | 'code' | 'name';
  minimumFractionDigits?: number;
  maximumFractionDigits?: number;
  locale?: string;
  className?: string;
}

export function Currency({
  value,
  currency = 'USD',
  display = 'symbol',
  minimumFractionDigits,
  maximumFractionDigits,
  locale = 'en-US',
  className,
}: CurrencyProps) {
  const formatted = formatCurrency(value, {
    currency,
    display,
    minimumFractionDigits,
    maximumFractionDigits,
    locale,
  });

  return <span className={className}>{formatted}</span>;
}

// Usage
export function ProductPrice({ product }: { product: Product }) {
  return (
    <div className="price-container">
      {product.salePrice ? (
        <>
          <Currency
            value={product.originalPrice}
            className="line-through text-gray-500"
          />
          <Currency
            value={product.salePrice}
            className="text-red-500 font-bold"
          />
        </>
      ) : (
        <Currency value={product.price} />
      )}
    </div>
  );
}
```

**Hook for currency formatting:**

```typescript
// hooks/useCurrency.ts
'use client';

import { useMemo } from 'react';
import { useLocale } from '@/lib/i18n';
import { formatCurrency } from '@/lib/utils/currency';

interface UseCurrencyOptions {
  currency?: string;
  display?: 'symbol' | 'narrowSymbol' | 'code' | 'name';
  minimumFractionDigits?: number;
  maximumFractionDigits?: number;
}

export function useCurrency(value: number, options: UseCurrencyOptions = {}) {
  const locale = useLocale();

  return useMemo(
    () => formatCurrency(value, { ...options, locale }),
    [value, options, locale]
  );
}

// Hook that returns formatter function
export function useCurrencyFormatter(options: UseCurrencyOptions = {}) {
  const locale = useLocale();

  return useMemo(
    () => (value: number) => formatCurrency(value, { ...options, locale }),
    [options, locale]
  );
}

// Usage
'use client';

function CheckoutSummary({ items }: { items: CartItem[] }) {
  const formatPrice = useCurrencyFormatter({ currency: 'USD' });

  const subtotal = items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  const tax = subtotal * 0.08;
  const total = subtotal + tax;

  return (
    <div>
      <div>Subtotal: {formatPrice(subtotal)}</div>
      <div>Tax: {formatPrice(tax)}</div>
      <div>Total: {formatPrice(total)}</div>
    </div>
  );
}
```

**Multi-currency support:**

```typescript
// lib/utils/multiCurrency.ts

interface CurrencyConfig {
  code: string;
  locale: string;
  symbol: string;
  decimals: number;
}

const currencies: Record<string, CurrencyConfig> = {
  USD: { code: 'USD', locale: 'en-US', symbol: '$', decimals: 2 },
  EUR: { code: 'EUR', locale: 'de-DE', symbol: '€', decimals: 2 },
  GBP: { code: 'GBP', locale: 'en-GB', symbol: '£', decimals: 2 },
  JPY: { code: 'JPY', locale: 'ja-JP', symbol: '¥', decimals: 0 },
  CNY: { code: 'CNY', locale: 'zh-CN', symbol: '¥', decimals: 2 },
  KRW: { code: 'KRW', locale: 'ko-KR', symbol: '₩', decimals: 0 },
  INR: { code: 'INR', locale: 'en-IN', symbol: '₹', decimals: 2 },
  BRL: { code: 'BRL', locale: 'pt-BR', symbol: 'R$', decimals: 2 },
};

export function formatLocalizedCurrency(
  value: number,
  currencyCode: string
): string {
  const config = currencies[currencyCode] || currencies.USD;

  return new Intl.NumberFormat(config.locale, {
    style: 'currency',
    currency: config.code,
    minimumFractionDigits: config.decimals,
    maximumFractionDigits: config.decimals,
  }).format(value);
}

// Currency conversion display
export function formatWithConversion(
  value: number,
  fromCurrency: string,
  toCurrency: string,
  exchangeRate: number
): { original: string; converted: string } {
  return {
    original: formatLocalizedCurrency(value, fromCurrency),
    converted: formatLocalizedCurrency(value * exchangeRate, toCurrency),
  };
}
```

**Server component with currency:**

```typescript
// app/products/[id]/page.tsx
import { formatCurrency } from '@/lib/utils/currency';
import { headers } from 'next/headers';

async function getLocaleAndCurrency() {
  const headersList = await headers();
  const acceptLanguage = headersList.get('accept-language') || 'en-US';
  // In real app, determine currency from user preferences or geo-location
  const locale = acceptLanguage.split(',')[0];

  const currencyMap: Record<string, string> = {
    'en-US': 'USD',
    'en-GB': 'GBP',
    'de-DE': 'EUR',
    'ja-JP': 'JPY',
  };

  return {
    locale,
    currency: currencyMap[locale] || 'USD',
  };
}

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const product = await getProduct(id);
  const { locale, currency } = await getLocaleAndCurrency();

  return (
    <div>
      <h1>{product.name}</h1>
      <p className="price">
        {formatCurrency(product.price, { currency, locale })}
      </p>

      {product.compareAtPrice && (
        <p className="compare-price">
          Was: {formatCurrency(product.compareAtPrice, { currency, locale })}
        </p>
      )}
    </div>
  );
}
```

**Compact currency notation:**

```typescript
// lib/utils/compactCurrency.ts

export function formatCompactCurrency(
  value: number,
  currency = 'USD',
  locale = 'en-US'
): string {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
    notation: 'compact',
    compactDisplay: 'short',
  }).format(value);
}

// Examples:
// formatCompactCurrency(1234) => "$1.2K"
// formatCompactCurrency(1234567) => "$1.2M"
// formatCompactCurrency(1234567890) => "$1.2B"

// Range formatting
export function formatCurrencyRange(
  min: number,
  max: number,
  currency = 'USD',
  locale = 'en-US'
): string {
  const formatter = new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
  });

  return formatter.formatRange(min, max);
}

// Examples:
// formatCurrencyRange(10, 20) => "$10.00 – $20.00"
```

| Angular CurrencyPipe | Next.js Equivalent |
|---------------------|-------------------|
| `currency` | `formatCurrency(value)` |
| `currency:'EUR'` | `formatCurrency(value, { currency: 'EUR' })` |
| `currency:'USD':'symbol'` | `formatCurrency(value, { display: 'symbol' })` |
| `currency:'USD':'code'` | `formatCurrency(value, { display: 'code' })` |
| `currency:'EUR':'symbol-narrow'` | `formatCurrency(value, { display: 'narrowSymbol' })` |
| `currency:'USD':'symbol':'1.0-0'` | `formatCurrency(value, { maximumFractionDigits: 0 })` |
| `currency:'EUR':'symbol':'1.2-2':'de'` | `formatCurrency(value, { currency: 'EUR', locale: 'de-DE' })` |
| LOCALE_ID injection | Explicit locale parameter |
| Template pipe | Function call or component |
