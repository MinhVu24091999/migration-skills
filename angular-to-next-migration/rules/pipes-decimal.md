---
title: Migrate DecimalPipe to Intl.NumberFormat
impact: MEDIUM
impactDescription: Number formatting patterns
tags: pipes, numbers, formatting, intl
---

## Migrate DecimalPipe to Intl.NumberFormat

Convert Angular's DecimalPipe and PercentPipe to JavaScript's Intl.NumberFormat for locale-aware number formatting.

**Angular Pattern (before):**

```typescript
@Component({
  template: `
    <!-- DecimalPipe -->
    <p>{{ value | number }}</p>                  <!-- 1,234.568 -->
    <p>{{ value | number:'1.0-0' }}</p>          <!-- 1,235 -->
    <p>{{ value | number:'1.2-2' }}</p>          <!-- 1,234.57 -->
    <p>{{ value | number:'3.1-5' }}</p>          <!-- 001,234.56789 -->
    <p>{{ value | number:'1.4-4' }}</p>          <!-- 1,234.5679 -->

    <!-- With locale -->
    <p>{{ value | number:'1.2-2':'de' }}</p>     <!-- 1.234,57 -->
    <p>{{ value | number:'1.2-2':'fr' }}</p>     <!-- 1 234,57 -->

    <!-- PercentPipe -->
    <p>{{ ratio | percent }}</p>                  <!-- 85% -->
    <p>{{ ratio | percent:'1.0-0' }}</p>          <!-- 85% -->
    <p>{{ ratio | percent:'1.2-2' }}</p>          <!-- 85.00% -->
    <p>{{ ratio | percent:'1.0-2' }}</p>          <!-- 85.5% -->

    <!-- Large numbers -->
    <p>{{ bigNumber | number:'1.0-0' }}</p>       <!-- 1,234,567,890 -->
  `
})
export class NumberComponent {
  value = 1234.5678;
  ratio = 0.855;
  bigNumber = 1234567890;
}
```

**Next.js Pattern (after) - Intl.NumberFormat:**

```typescript
// lib/utils/number.ts

interface NumberFormatOptions {
  minimumIntegerDigits?: number;
  minimumFractionDigits?: number;
  maximumFractionDigits?: number;
  locale?: string;
  useGrouping?: boolean;
}

// Parse Angular digit format string (e.g., '1.2-2', '3.1-5')
export function parseDigitInfo(digitInfo: string): NumberFormatOptions {
  const match = digitInfo.match(/^(\d+)\.(\d+)-(\d+)$/);

  if (!match) {
    return {};
  }

  return {
    minimumIntegerDigits: parseInt(match[1], 10),
    minimumFractionDigits: parseInt(match[2], 10),
    maximumFractionDigits: parseInt(match[3], 10),
  };
}

export function formatNumber(
  value: number,
  options: NumberFormatOptions | string = {},
  locale = 'en-US'
): string {
  const formatOptions: Intl.NumberFormatOptions =
    typeof options === 'string'
      ? parseDigitInfo(options)
      : options;

  return new Intl.NumberFormat(locale, {
    ...formatOptions,
    useGrouping: formatOptions.useGrouping ?? true,
  }).format(value);
}

// Percent formatting
export function formatPercent(
  value: number,
  options: NumberFormatOptions | string = {},
  locale = 'en-US'
): string {
  const formatOptions: Intl.NumberFormatOptions =
    typeof options === 'string'
      ? parseDigitInfo(options)
      : options;

  return new Intl.NumberFormat(locale, {
    style: 'percent',
    ...formatOptions,
  }).format(value);
}

// Angular-style pipe functions
export function decimalPipe(
  value: number,
  digitInfo = '1.0-3',
  locale = 'en-US'
): string {
  return formatNumber(value, digitInfo, locale);
}

export function percentPipe(
  value: number,
  digitInfo = '1.0-0',
  locale = 'en-US'
): string {
  return formatPercent(value, digitInfo, locale);
}

// Convenience functions
export const formatInteger = (value: number, locale = 'en-US') =>
  formatNumber(value, { maximumFractionDigits: 0 }, locale);

export const formatDecimal = (value: number, decimals = 2, locale = 'en-US') =>
  formatNumber(value, {
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals,
  }, locale);

export const formatCompact = (value: number, locale = 'en-US') =>
  new Intl.NumberFormat(locale, {
    notation: 'compact',
    compactDisplay: 'short',
  }).format(value);
```

**React components:**

```typescript
// components/Number.tsx
import { formatNumber } from '@/lib/utils/number';

interface NumberProps {
  value: number;
  format?: string; // Angular-style format like '1.2-2'
  minimumFractionDigits?: number;
  maximumFractionDigits?: number;
  locale?: string;
  className?: string;
}

export function Number({
  value,
  format,
  minimumFractionDigits,
  maximumFractionDigits,
  locale = 'en-US',
  className,
}: NumberProps) {
  const options = format
    ? format
    : { minimumFractionDigits, maximumFractionDigits };

  return (
    <span className={className}>
      {formatNumber(value, options, locale)}
    </span>
  );
}

// components/Percent.tsx
import { formatPercent } from '@/lib/utils/number';

interface PercentProps {
  value: number;
  decimals?: number;
  locale?: string;
  className?: string;
  showSign?: boolean;
}

export function Percent({
  value,
  decimals = 0,
  locale = 'en-US',
  className,
  showSign = false,
}: PercentProps) {
  const formatted = formatPercent(value, {
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals,
    signDisplay: showSign ? 'exceptZero' : 'auto',
  } as any, locale);

  return <span className={className}>{formatted}</span>;
}

// Usage
export function StatsCard({ stats }: { stats: Stats }) {
  return (
    <div className="stats-card">
      <div>
        <label>Total Users</label>
        <Number value={stats.totalUsers} format="1.0-0" />
      </div>
      <div>
        <label>Conversion Rate</label>
        <Percent value={stats.conversionRate} decimals={2} />
      </div>
      <div>
        <label>Growth</label>
        <Percent
          value={stats.growth}
          decimals={1}
          showSign
          className={stats.growth >= 0 ? 'text-green-500' : 'text-red-500'}
        />
      </div>
    </div>
  );
}
```

**Hooks for number formatting:**

```typescript
// hooks/useNumber.ts
'use client';

import { useMemo } from 'react';
import { useLocale } from '@/lib/i18n';
import { formatNumber, formatPercent, formatCompact } from '@/lib/utils/number';

export function useNumber(
  value: number,
  options: string | { minimumFractionDigits?: number; maximumFractionDigits?: number } = {}
) {
  const locale = useLocale();
  return useMemo(() => formatNumber(value, options, locale), [value, options, locale]);
}

export function usePercent(value: number, decimals = 0) {
  const locale = useLocale();
  return useMemo(
    () => formatPercent(value, { minimumFractionDigits: decimals, maximumFractionDigits: decimals }, locale),
    [value, decimals, locale]
  );
}

export function useCompactNumber(value: number) {
  const locale = useLocale();
  return useMemo(() => formatCompact(value, locale), [value, locale]);
}

// Usage
'use client';

function MetricDisplay({ metric }: { metric: Metric }) {
  const formattedValue = useNumber(metric.value, '1.2-2');
  const percentChange = usePercent(metric.change, 1);
  const compactTotal = useCompactNumber(metric.total);

  return (
    <div>
      <p>Value: {formattedValue}</p>
      <p>Change: {percentChange}</p>
      <p>Total: {compactTotal}</p>
    </div>
  );
}
```

**Advanced formatting options:**

```typescript
// lib/utils/advancedNumber.ts

// Scientific notation
export function formatScientific(
  value: number,
  locale = 'en-US'
): string {
  return new Intl.NumberFormat(locale, {
    notation: 'scientific',
  }).format(value);
}

// Engineering notation
export function formatEngineering(
  value: number,
  locale = 'en-US'
): string {
  return new Intl.NumberFormat(locale, {
    notation: 'engineering',
  }).format(value);
}

// Compact notation with custom display
export function formatCompactLong(
  value: number,
  locale = 'en-US'
): string {
  return new Intl.NumberFormat(locale, {
    notation: 'compact',
    compactDisplay: 'long',
  }).format(value);
}

// Unit formatting
export function formatUnit(
  value: number,
  unit: string,
  unitDisplay: 'short' | 'long' | 'narrow' = 'short',
  locale = 'en-US'
): string {
  return new Intl.NumberFormat(locale, {
    style: 'unit',
    unit,
    unitDisplay,
  }).format(value);
}

// Examples:
// formatUnit(100, 'kilometer') => "100 km"
// formatUnit(100, 'kilometer', 'long') => "100 kilometers"
// formatUnit(25, 'celsius') => "25°C"
// formatUnit(60, 'mile-per-hour') => "60 mph"

// Range formatting
export function formatRange(
  min: number,
  max: number,
  options: Intl.NumberFormatOptions = {},
  locale = 'en-US'
): string {
  const formatter = new Intl.NumberFormat(locale, options);
  return formatter.formatRange(min, max);
}

// Examples:
// formatRange(10, 20) => "10–20"
// formatRange(10, 20, { style: 'percent' }) => "10%–20%"

// Ordinal formatting (1st, 2nd, 3rd)
export function formatOrdinal(
  value: number,
  locale = 'en-US'
): string {
  const pr = new Intl.PluralRules(locale, { type: 'ordinal' });
  const suffixes: Record<string, string> = {
    one: 'st',
    two: 'nd',
    few: 'rd',
    other: 'th',
  };

  const rule = pr.select(value);
  return `${value}${suffixes[rule] || 'th'}`;
}
```

**Server component example:**

```typescript
// app/analytics/page.tsx
import { formatNumber, formatPercent, formatCompact } from '@/lib/utils/number';
import { headers } from 'next/headers';

async function getLocale(): Promise<string> {
  const headersList = await headers();
  const acceptLanguage = headersList.get('accept-language');
  return acceptLanguage?.split(',')[0] || 'en-US';
}

export default async function AnalyticsPage() {
  const analytics = await getAnalytics();
  const locale = await getLocale();

  return (
    <div className="grid grid-cols-3 gap-4">
      <StatCard
        label="Page Views"
        value={formatCompact(analytics.pageViews, locale)}
      />
      <StatCard
        label="Avg. Session Duration"
        value={formatNumber(analytics.avgDuration, '1.1-1', locale) + 's'}
      />
      <StatCard
        label="Bounce Rate"
        value={formatPercent(analytics.bounceRate, '1.1-1', locale)}
      />
      <StatCard
        label="Revenue"
        value={formatNumber(analytics.revenue, '1.2-2', locale)}
      />
    </div>
  );
}

function StatCard({ label, value }: { label: string; value: string }) {
  return (
    <div className="p-4 bg-white rounded shadow">
      <p className="text-gray-500 text-sm">{label}</p>
      <p className="text-2xl font-bold">{value}</p>
    </div>
  );
}
```

| Angular Pipe | Next.js Equivalent |
|-------------|-------------------|
| `number` | `formatNumber(value)` |
| `number:'1.0-0'` | `formatNumber(value, '1.0-0')` or `formatInteger(value)` |
| `number:'1.2-2'` | `formatNumber(value, '1.2-2')` or `formatDecimal(value, 2)` |
| `number:'1.2-2':'de'` | `formatNumber(value, '1.2-2', 'de-DE')` |
| `percent` | `formatPercent(value)` |
| `percent:'1.2-2'` | `formatPercent(value, '1.2-2')` |
| Template pipe | Function call or component |
| Digit format string | `Intl.NumberFormatOptions` or parsed string |
| LOCALE_ID | Explicit locale parameter |
