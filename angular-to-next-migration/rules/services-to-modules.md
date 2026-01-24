---
title: Services to Plain Modules/Functions
impact: HIGH
impactDescription: Stateless service conversion
tags: services, modules, functions, utilities
---

## Services to Plain Modules/Functions

Angular stateless services can become plain JavaScript modules with exported functions.

**Angular Service (before):**

```typescript
// utils/date.service.ts
@Injectable({ providedIn: 'root' })
export class DateService {
  formatDate(date: Date, format: string): string {
    // formatting logic
    return formattedDate;
  }

  parseDate(dateString: string): Date {
    return new Date(dateString);
  }

  isWeekend(date: Date): boolean {
    const day = date.getDay();
    return day === 0 || day === 6;
  }

  getDaysBetween(start: Date, end: Date): number {
    const diff = end.getTime() - start.getTime();
    return Math.ceil(diff / (1000 * 60 * 60 * 24));
  }
}

// validation.service.ts
@Injectable({ providedIn: 'root' })
export class ValidationService {
  isEmail(value: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
  }

  isPhone(value: string): boolean {
    return /^\+?[\d\s-]{10,}$/.test(value);
  }

  minLength(value: string, min: number): boolean {
    return value.length >= min;
  }
}

// Usage
@Component({ ... })
export class FormComponent {
  constructor(
    private dateService: DateService,
    private validationService: ValidationService
  ) {}

  submit() {
    if (this.validationService.isEmail(this.email)) {
      const formatted = this.dateService.formatDate(new Date(), 'yyyy-MM-dd');
    }
  }
}
```

**Next.js Plain Modules (after):**

```typescript
// lib/utils/date.ts
import { format, parse, isWeekend as checkWeekend, differenceInDays } from 'date-fns'

export function formatDate(date: Date, formatStr: string): string {
  return format(date, formatStr)
}

export function parseDate(dateString: string): Date {
  return new Date(dateString)
}

export function isWeekend(date: Date): boolean {
  return checkWeekend(date)
}

export function getDaysBetween(start: Date, end: Date): number {
  return differenceInDays(end, start)
}
```

```typescript
// lib/utils/validation.ts
export function isEmail(value: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)
}

export function isPhone(value: string): boolean {
  return /^\+?[\d\s-]{10,}$/.test(value)
}

export function minLength(value: string, min: number): boolean {
  return value.length >= min
}

// Compose validators
export function createValidator(rules: ((v: string) => boolean)[]) {
  return (value: string) => rules.every(rule => rule(value))
}
```

```typescript
// lib/utils/index.ts - Barrel export
export * from './date'
export * from './validation'
export * from './format'
```

**Usage in components:**

```tsx
// Direct import - no injection needed!
import { formatDate, isWeekend } from '@/lib/utils/date'
import { isEmail, minLength } from '@/lib/utils/validation'

export default function FormComponent() {
  const handleSubmit = (email: string) => {
    if (isEmail(email) && minLength(email, 5)) {
      const formatted = formatDate(new Date(), 'yyyy-MM-dd')
      console.log(formatted)
    }
  }

  return <form>...</form>
}
```

**Organizing utilities:**

```
lib/
├── utils/
│   ├── index.ts       # Barrel exports
│   ├── date.ts        # Date utilities
│   ├── validation.ts  # Validation helpers
│   ├── format.ts      # Formatting helpers
│   └── string.ts      # String utilities
├── api/
│   ├── client.ts      # API client
│   └── endpoints.ts   # API endpoints
└── services/
    ├── user.ts        # User-related functions
    └── auth.ts        # Auth-related functions
```

**Benefits over Angular services:**

1. **Tree-shaking**: Only imported functions are bundled
2. **Simpler testing**: Pure functions are easy to test
3. **No DI overhead**: Direct imports are faster
4. **Type inference**: Better IDE support

**Mapping:**

| Angular Service | Next.js Module |
|-----------------|----------------|
| `@Injectable()` class | Exported functions |
| Class methods | Module functions |
| Constructor injection | Direct imports |
| `providedIn: 'root'` | Module export |
| Service registration | Not needed |
