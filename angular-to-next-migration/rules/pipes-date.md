---
title: Migrate DatePipe to date-fns/Intl
impact: MEDIUM
impactDescription: Date formatting patterns
tags: pipes, date, formatting, intl
---

## Migrate DatePipe to date-fns/Intl

Convert Angular's DatePipe to JavaScript's Intl.DateTimeFormat or date-fns library for flexible date formatting.

**Angular Pattern (before):**

```typescript
@Component({
  template: `
    <!-- Predefined formats -->
    <p>{{ date | date:'short' }}</p>      <!-- 1/15/24, 9:30 AM -->
    <p>{{ date | date:'medium' }}</p>     <!-- Jan 15, 2024, 9:30:00 AM -->
    <p>{{ date | date:'long' }}</p>       <!-- January 15, 2024 at 9:30:00 AM GMT-5 -->
    <p>{{ date | date:'full' }}</p>       <!-- Monday, January 15, 2024 at 9:30:00 AM GMT-05:00 -->

    <!-- Date only -->
    <p>{{ date | date:'shortDate' }}</p>  <!-- 1/15/24 -->
    <p>{{ date | date:'mediumDate' }}</p> <!-- Jan 15, 2024 -->
    <p>{{ date | date:'longDate' }}</p>   <!-- January 15, 2024 -->
    <p>{{ date | date:'fullDate' }}</p>   <!-- Monday, January 15, 2024 -->

    <!-- Time only -->
    <p>{{ date | date:'shortTime' }}</p>  <!-- 9:30 AM -->
    <p>{{ date | date:'mediumTime' }}</p> <!-- 9:30:00 AM -->
    <p>{{ date | date:'longTime' }}</p>   <!-- 9:30:00 AM GMT-5 -->

    <!-- Custom formats -->
    <p>{{ date | date:'yyyy-MM-dd' }}</p>           <!-- 2024-01-15 -->
    <p>{{ date | date:'dd/MM/yyyy HH:mm' }}</p>     <!-- 15/01/2024 09:30 -->
    <p>{{ date | date:'EEEE, MMMM d, y' }}</p>      <!-- Monday, January 15, 2024 -->
    <p>{{ date | date:'h:mm a, zzzz' }}</p>         <!-- 9:30 AM, Eastern Standard Time -->

    <!-- With locale -->
    <p>{{ date | date:'full':'':'de' }}</p>
    <p>{{ date | date:'full':'':'ja' }}</p>
  `
})
export class DateComponent {
  date = new Date('2024-01-15T09:30:00');
}
```

**Next.js Pattern (after) - Using Intl.DateTimeFormat:**

```typescript
// lib/utils/date.ts

type DateInput = Date | string | number;

// Predefined format options matching Angular's formats
const formatOptions: Record<string, Intl.DateTimeFormatOptions> = {
  short: { dateStyle: 'short', timeStyle: 'short' },
  medium: { dateStyle: 'medium', timeStyle: 'medium' },
  long: { dateStyle: 'long', timeStyle: 'long' },
  full: { dateStyle: 'full', timeStyle: 'full' },
  shortDate: { dateStyle: 'short' },
  mediumDate: { dateStyle: 'medium' },
  longDate: { dateStyle: 'long' },
  fullDate: { dateStyle: 'full' },
  shortTime: { timeStyle: 'short' },
  mediumTime: { timeStyle: 'medium' },
  longTime: { timeStyle: 'long' },
};

export function formatDate(
  date: DateInput,
  format: keyof typeof formatOptions | Intl.DateTimeFormatOptions = 'medium',
  locale = 'en-US'
): string {
  const dateObj = new Date(date);

  if (isNaN(dateObj.getTime())) {
    return 'Invalid Date';
  }

  const options = typeof format === 'string'
    ? formatOptions[format]
    : format;

  return new Intl.DateTimeFormat(locale, options).format(dateObj);
}

// Specific format functions
export const formatShortDate = (date: DateInput, locale = 'en-US') =>
  formatDate(date, 'shortDate', locale);

export const formatLongDate = (date: DateInput, locale = 'en-US') =>
  formatDate(date, 'longDate', locale);

export const formatDateTime = (date: DateInput, locale = 'en-US') =>
  formatDate(date, 'medium', locale);

export const formatTime = (date: DateInput, locale = 'en-US') =>
  formatDate(date, 'shortTime', locale);

// ISO format (common for APIs)
export const toISODateString = (date: DateInput) =>
  new Date(date).toISOString().split('T')[0];

// Relative time formatting
export function formatRelative(date: DateInput, locale = 'en-US'): string {
  const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
  const dateObj = new Date(date);
  const now = new Date();
  const diffInSeconds = (dateObj.getTime() - now.getTime()) / 1000;

  const units: [Intl.RelativeTimeFormatUnit, number][] = [
    ['year', 60 * 60 * 24 * 365],
    ['month', 60 * 60 * 24 * 30],
    ['week', 60 * 60 * 24 * 7],
    ['day', 60 * 60 * 24],
    ['hour', 60 * 60],
    ['minute', 60],
    ['second', 1],
  ];

  for (const [unit, secondsInUnit] of units) {
    if (Math.abs(diffInSeconds) >= secondsInUnit) {
      const value = Math.round(diffInSeconds / secondsInUnit);
      return rtf.format(value, unit);
    }
  }

  return rtf.format(0, 'second');
}
```

**Using date-fns for more control:**

```typescript
// lib/utils/date-fns.ts
import {
  format,
  formatDistance,
  formatRelative,
  parseISO,
  isValid,
  differenceInDays,
  addDays,
  subDays,
  startOfWeek,
  endOfWeek,
  isBefore,
  isAfter,
  isSameDay,
} from 'date-fns';
import { enUS, de, ja, fr } from 'date-fns/locale';

type DateInput = Date | string | number;

const locales: Record<string, Locale> = {
  'en-US': enUS,
  'de-DE': de,
  'ja-JP': ja,
  'fr-FR': fr,
};

function toDate(date: DateInput): Date {
  if (typeof date === 'string') {
    return parseISO(date);
  }
  return new Date(date);
}

// Format with pattern (Angular-style patterns converted to date-fns)
export function formatDateFns(
  date: DateInput,
  pattern = 'PPpp', // date-fns default
  locale = 'en-US'
): string {
  const dateObj = toDate(date);

  if (!isValid(dateObj)) {
    return 'Invalid Date';
  }

  return format(dateObj, pattern, { locale: locales[locale] || enUS });
}

// Angular pattern to date-fns pattern mapping
const patternMap: Record<string, string> = {
  'yyyy-MM-dd': 'yyyy-MM-dd',
  'dd/MM/yyyy': 'dd/MM/yyyy',
  'MM/dd/yyyy': 'MM/dd/yyyy',
  'EEEE, MMMM d, y': 'EEEE, MMMM d, y',
  'h:mm a': 'h:mm a',
  'HH:mm': 'HH:mm',
  'HH:mm:ss': 'HH:mm:ss',
  shortDate: 'P',
  mediumDate: 'PP',
  longDate: 'PPP',
  fullDate: 'PPPP',
  shortTime: 'p',
  mediumTime: 'pp',
  short: 'Pp',
  medium: 'PPpp',
  long: 'PPPppp',
};

export function formatWithAngularPattern(
  date: DateInput,
  angularPattern: string,
  locale = 'en-US'
): string {
  const dateFnsPattern = patternMap[angularPattern] || angularPattern;
  return formatDateFns(date, dateFnsPattern, locale);
}

// Relative formatting
export function formatDistanceToNow(
  date: DateInput,
  locale = 'en-US'
): string {
  const dateObj = toDate(date);
  return formatDistance(dateObj, new Date(), {
    addSuffix: true,
    locale: locales[locale] || enUS,
  });
}

// Helper functions
export { differenceInDays, addDays, subDays, isBefore, isAfter, isSameDay };
```

**React components for dates:**

```typescript
// components/DateTime.tsx
import { formatDate, formatRelative } from '@/lib/utils/date';

interface DateTimeProps {
  value: Date | string | number;
  format?: 'short' | 'medium' | 'long' | 'full' | 'shortDate' | 'longDate';
  locale?: string;
  relative?: boolean;
}

export function DateTime({
  value,
  format = 'medium',
  locale = 'en-US',
  relative = false,
}: DateTimeProps) {
  if (relative) {
    return <time dateTime={new Date(value).toISOString()}>
      {formatRelative(value, locale)}
    </time>;
  }

  return (
    <time dateTime={new Date(value).toISOString()}>
      {formatDate(value, format, locale)}
    </time>
  );
}

// Usage
export function ArticleHeader({ article }: { article: Article }) {
  return (
    <header>
      <h1>{article.title}</h1>
      <DateTime value={article.publishedAt} format="longDate" />
      <DateTime value={article.publishedAt} relative />
    </header>
  );
}
```

**Hook for date formatting with locale:**

```typescript
// hooks/useDate.ts
'use client';

import { useMemo } from 'react';
import { useLocale } from '@/lib/i18n';
import { formatDate, formatRelative } from '@/lib/utils/date';

export function useFormattedDate(
  date: Date | string | number,
  format: string = 'medium'
) {
  const locale = useLocale();

  return useMemo(
    () => formatDate(date, format as any, locale),
    [date, format, locale]
  );
}

export function useRelativeDate(date: Date | string | number) {
  const locale = useLocale();

  return useMemo(
    () => formatRelative(date, locale),
    [date, locale]
  );
}

// Usage
'use client';

function EventCard({ event }: { event: Event }) {
  const formattedDate = useFormattedDate(event.date, 'fullDate');
  const relativeDate = useRelativeDate(event.date);

  return (
    <div>
      <h3>{event.title}</h3>
      <p>{formattedDate}</p>
      <small>{relativeDate}</small>
    </div>
  );
}
```

**Server-side date formatting:**

```typescript
// app/events/[id]/page.tsx
import { formatDate } from '@/lib/utils/date';
import { headers } from 'next/headers';

async function getLocale(): Promise<string> {
  const headersList = await headers();
  const acceptLanguage = headersList.get('accept-language');
  // Parse and return appropriate locale
  return acceptLanguage?.split(',')[0] || 'en-US';
}

export default async function EventPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const event = await getEvent(id);
  const locale = await getLocale();

  return (
    <article>
      <h1>{event.title}</h1>
      <time dateTime={event.date.toISOString()}>
        {formatDate(event.date, 'fullDate', locale)}
      </time>
      <p>{event.description}</p>
    </article>
  );
}
```

| Angular DatePipe | Next.js Equivalent |
|-----------------|-------------------|
| `date:'short'` | `formatDate(date, 'short')` |
| `date:'medium'` | `formatDate(date, 'medium')` |
| `date:'long'` | `formatDate(date, 'long')` |
| `date:'full'` | `formatDate(date, 'full')` |
| `date:'shortDate'` | `formatDate(date, 'shortDate')` |
| `date:'longDate'` | `formatDate(date, 'longDate')` |
| `date:'shortTime'` | `formatDate(date, 'shortTime')` |
| `date:'yyyy-MM-dd'` | `format(date, 'yyyy-MM-dd')` (date-fns) |
| `date:'full':'':'de'` | `formatDate(date, 'full', 'de-DE')` |
| Template pipe | Function call or component |
| Locale via LOCALE_ID | Explicit locale parameter |
