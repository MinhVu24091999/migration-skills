---
title: Migrate Custom Pipes to Utility Functions
impact: MEDIUM
impactDescription: Custom data transformation patterns
tags: pipes, custom, utilities, transforms
---

## Migrate Custom Pipes to Utility Functions

Convert Angular's custom pipes to TypeScript utility functions and React hooks for reusable data transformations.

**Angular Pattern (before):**

```typescript
// truncate.pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'truncate' })
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 100, ellipsis = '...'): string {
    if (!value) return '';
    if (value.length <= limit) return value;
    return value.substring(0, limit) + ellipsis;
  }
}

// time-ago.pipe.ts
@Pipe({ name: 'timeAgo', pure: false })
export class TimeAgoPipe implements PipeTransform {
  transform(value: Date | string): string {
    const date = new Date(value);
    const now = new Date();
    const seconds = Math.floor((now.getTime() - date.getTime()) / 1000);

    const intervals = {
      year: 31536000,
      month: 2592000,
      week: 604800,
      day: 86400,
      hour: 3600,
      minute: 60,
    };

    for (const [unit, secondsInUnit] of Object.entries(intervals)) {
      const interval = Math.floor(seconds / secondsInUnit);
      if (interval >= 1) {
        return `${interval} ${unit}${interval > 1 ? 's' : ''} ago`;
      }
    }

    return 'just now';
  }
}

// filter.pipe.ts
@Pipe({ name: 'filter' })
export class FilterPipe implements PipeTransform {
  transform<T>(items: T[], field: keyof T, value: any): T[] {
    if (!items) return [];
    return items.filter(item => item[field] === value);
  }
}

// highlight.pipe.ts
@Pipe({ name: 'highlight' })
export class HighlightPipe implements PipeTransform {
  transform(text: string, search: string): string {
    if (!search) return text;
    const regex = new RegExp(`(${search})`, 'gi');
    return text.replace(regex, '<mark>$1</mark>');
  }
}

// safe-html.pipe.ts
@Pipe({ name: 'safeHtml' })
export class SafeHtmlPipe implements PipeTransform {
  constructor(private sanitizer: DomSanitizer) {}

  transform(value: string): SafeHtml {
    return this.sanitizer.bypassSecurityTrustHtml(value);
  }
}

// Usage in template
@Component({
  template: `
    <p>{{ description | truncate:50:'...' }}</p>
    <span>{{ createdAt | timeAgo }}</span>
    <ul>
      <li *ngFor="let item of items | filter:'status':'active'">
        {{ item.name }}
      </li>
    </ul>
    <p [innerHTML]="text | highlight:searchTerm"></p>
    <div [innerHTML]="htmlContent | safeHtml"></div>
  `
})
export class MyComponent {}
```

**Next.js Pattern (after) - Utility Functions:**

```typescript
// lib/utils/text.ts

/**
 * Truncate text to specified length with ellipsis
 */
export function truncate(
  value: string,
  limit = 100,
  ellipsis = '...'
): string {
  if (!value) return '';
  if (value.length <= limit) return value;
  return value.substring(0, limit).trim() + ellipsis;
}

/**
 * Truncate to word boundary
 */
export function truncateWords(
  value: string,
  wordCount = 20,
  ellipsis = '...'
): string {
  if (!value) return '';
  const words = value.split(/\s+/);
  if (words.length <= wordCount) return value;
  return words.slice(0, wordCount).join(' ') + ellipsis;
}
```

```typescript
// lib/utils/time.ts

const intervals: [string, number][] = [
  ['year', 31536000],
  ['month', 2592000],
  ['week', 604800],
  ['day', 86400],
  ['hour', 3600],
  ['minute', 60],
  ['second', 1],
];

/**
 * Format date as relative time (e.g., "2 hours ago")
 */
export function timeAgo(value: Date | string | number): string {
  const date = new Date(value);
  const now = new Date();
  const seconds = Math.floor((now.getTime() - date.getTime()) / 1000);

  if (seconds < 5) return 'just now';

  for (const [unit, secondsInUnit] of intervals) {
    const interval = Math.floor(seconds / secondsInUnit);
    if (interval >= 1) {
      return `${interval} ${unit}${interval > 1 ? 's' : ''} ago`;
    }
  }

  return 'just now';
}

/**
 * Using Intl.RelativeTimeFormat for localized output
 */
export function timeAgoLocalized(
  value: Date | string | number,
  locale = 'en'
): string {
  const rtf = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });
  const date = new Date(value);
  const now = new Date();
  const diffInSeconds = (date.getTime() - now.getTime()) / 1000;

  for (const [unit, secondsInUnit] of intervals) {
    if (Math.abs(diffInSeconds) >= secondsInUnit) {
      const value = Math.round(diffInSeconds / secondsInUnit);
      return rtf.format(value, unit as Intl.RelativeTimeFormatUnit);
    }
  }

  return rtf.format(0, 'second');
}
```

```typescript
// lib/utils/array.ts

/**
 * Filter array by field value
 */
export function filterBy<T>(
  items: T[],
  field: keyof T,
  value: T[keyof T]
): T[] {
  if (!items) return [];
  return items.filter((item) => item[field] === value);
}

/**
 * Filter with predicate function
 */
export function filterWhere<T>(
  items: T[],
  predicate: (item: T) => boolean
): T[] {
  if (!items) return [];
  return items.filter(predicate);
}

/**
 * Sort array by field
 */
export function sortBy<T>(
  items: T[],
  field: keyof T,
  direction: 'asc' | 'desc' = 'asc'
): T[] {
  if (!items) return [];
  return [...items].sort((a, b) => {
    const aVal = a[field];
    const bVal = b[field];
    const compare = aVal < bVal ? -1 : aVal > bVal ? 1 : 0;
    return direction === 'asc' ? compare : -compare;
  });
}

/**
 * Group array by field
 */
export function groupBy<T>(
  items: T[],
  field: keyof T
): Record<string, T[]> {
  return items.reduce((acc, item) => {
    const key = String(item[field]);
    if (!acc[key]) acc[key] = [];
    acc[key].push(item);
    return acc;
  }, {} as Record<string, T[]>);
}
```

```typescript
// lib/utils/highlight.ts

/**
 * Highlight search terms in text (returns HTML string)
 */
export function highlight(
  text: string,
  search: string,
  className = 'bg-yellow-200'
): string {
  if (!search || !text) return text;

  const escaped = search.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  const regex = new RegExp(`(${escaped})`, 'gi');
  return text.replace(regex, `<mark class="${className}">$1</mark>`);
}

/**
 * Highlight with React elements (safer than innerHTML)
 */
export function highlightToElements(
  text: string,
  search: string
): (string | React.ReactElement)[] {
  if (!search || !text) return [text];

  const escaped = search.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
  const regex = new RegExp(`(${escaped})`, 'gi');
  const parts = text.split(regex);

  return parts.map((part, i) =>
    regex.test(part) ? (
      <mark key={i} className="bg-yellow-200">
        {part}
      </mark>
    ) : (
      part
    )
  );
}
```

**React components using utilities:**

```typescript
// components/TruncatedText.tsx
import { truncate, truncateWords } from '@/lib/utils/text';

interface TruncatedTextProps {
  text: string;
  limit?: number;
  mode?: 'chars' | 'words';
  showMore?: boolean;
}

export function TruncatedText({
  text,
  limit = 100,
  mode = 'chars',
  showMore = false,
}: TruncatedTextProps) {
  const [expanded, setExpanded] = useState(false);

  if (expanded) {
    return (
      <span>
        {text}
        {showMore && (
          <button onClick={() => setExpanded(false)} className="text-blue-500 ml-1">
            Show less
          </button>
        )}
      </span>
    );
  }

  const truncated = mode === 'words'
    ? truncateWords(text, limit)
    : truncate(text, limit);

  const isTruncated = truncated !== text;

  return (
    <span>
      {truncated}
      {showMore && isTruncated && (
        <button onClick={() => setExpanded(true)} className="text-blue-500 ml-1">
          Show more
        </button>
      )}
    </span>
  );
}

// components/TimeAgo.tsx
'use client';

import { useState, useEffect } from 'react';
import { timeAgo } from '@/lib/utils/time';

interface TimeAgoProps {
  date: Date | string | number;
  updateInterval?: number;
}

export function TimeAgo({ date, updateInterval = 60000 }: TimeAgoProps) {
  const [text, setText] = useState(() => timeAgo(date));

  useEffect(() => {
    const timer = setInterval(() => {
      setText(timeAgo(date));
    }, updateInterval);

    return () => clearInterval(timer);
  }, [date, updateInterval]);

  return (
    <time dateTime={new Date(date).toISOString()} title={new Date(date).toLocaleString()}>
      {text}
    </time>
  );
}

// components/HighlightedText.tsx
import { highlightToElements } from '@/lib/utils/highlight';

interface HighlightedTextProps {
  text: string;
  search: string;
}

export function HighlightedText({ text, search }: HighlightedTextProps) {
  return <span>{highlightToElements(text, search)}</span>;
}
```

**Custom hooks for pipe-like behavior:**

```typescript
// hooks/useFilter.ts
'use client';

import { useMemo } from 'react';
import { filterBy, sortBy, groupBy } from '@/lib/utils/array';

export function useFilter<T>(
  items: T[],
  field: keyof T,
  value: T[keyof T]
) {
  return useMemo(
    () => filterBy(items, field, value),
    [items, field, value]
  );
}

export function useSort<T>(
  items: T[],
  field: keyof T,
  direction: 'asc' | 'desc' = 'asc'
) {
  return useMemo(
    () => sortBy(items, field, direction),
    [items, field, direction]
  );
}

export function useGroupBy<T>(items: T[], field: keyof T) {
  return useMemo(
    () => groupBy(items, field),
    [items, field]
  );
}

// Usage
'use client';

function TaskList({ tasks }: { tasks: Task[] }) {
  const activeTasks = useFilter(tasks, 'status', 'active');
  const sortedTasks = useSort(activeTasks, 'priority', 'desc');
  const groupedByCategory = useGroupBy(sortedTasks, 'category');

  return (
    <div>
      {Object.entries(groupedByCategory).map(([category, categoryTasks]) => (
        <div key={category}>
          <h3>{category}</h3>
          <ul>
            {categoryTasks.map((task) => (
              <li key={task.id}>{task.name}</li>
            ))}
          </ul>
        </div>
      ))}
    </div>
  );
}
```

**Safe HTML rendering:**

```typescript
// components/SafeHtml.tsx
import DOMPurify from 'dompurify';

interface SafeHtmlProps {
  html: string;
  className?: string;
}

export function SafeHtml({ html, className }: SafeHtmlProps) {
  // Sanitize HTML to prevent XSS
  const sanitized = DOMPurify.sanitize(html, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br', 'ul', 'ol', 'li'],
    ALLOWED_ATTR: ['href', 'target', 'rel'],
  });

  return (
    <div
      className={className}
      dangerouslySetInnerHTML={{ __html: sanitized }}
    />
  );
}

// Usage
<SafeHtml html={article.content} className="prose" />
```

**Composing transformations:**

```typescript
// lib/utils/compose.ts

type Transform<T, R> = (value: T) => R;

/**
 * Compose multiple transformations (like pipe chaining)
 */
export function compose<T>(...transforms: Transform<any, any>[]) {
  return (value: T) =>
    transforms.reduce((acc, transform) => transform(acc), value);
}

// Usage
import { truncate, uppercase } from '@/lib/utils/text';

const formatTitle = compose(
  (s: string) => s.trim(),
  uppercase,
  (s: string) => truncate(s, 50)
);

// components/ProductTitle.tsx
function ProductTitle({ title }: { title: string }) {
  return <h2>{formatTitle(title)}</h2>;
}
```

| Angular Custom Pipe | Next.js Equivalent |
|--------------------|-------------------|
| `@Pipe({ name: 'truncate' })` | `function truncate()` utility |
| `PipeTransform` interface | TypeScript function signature |
| `transform()` method | Function body |
| Template `\| pipeName` | Function call `pipeName(value)` |
| Pipe parameters | Function arguments |
| `pure: false` | `useState` + `useEffect` for live updates |
| DI in pipe | Direct imports |
| Module declaration | Named exports |
| Pipe chaining | `compose()` or nested calls |
