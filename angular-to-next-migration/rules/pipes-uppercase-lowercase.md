---
title: Migrate UpperCase/LowerCase Pipes to JS Methods
impact: LOW
impactDescription: String case transformation
tags: pipes, strings, formatting, text
---

## Migrate UpperCase/LowerCase Pipes to JS Methods

Convert Angular's string case pipes to native JavaScript string methods.

**Angular Pattern (before):**

```typescript
@Component({
  template: `
    <!-- UpperCasePipe -->
    <p>{{ name | uppercase }}</p>           <!-- JOHN DOE -->
    <p>{{ title | uppercase }}</p>          <!-- HELLO WORLD -->

    <!-- LowerCasePipe -->
    <p>{{ name | lowercase }}</p>           <!-- john doe -->
    <p>{{ code | lowercase }}</p>           <!-- abc123 -->

    <!-- TitleCasePipe -->
    <p>{{ name | titlecase }}</p>           <!-- John Doe -->
    <p>{{ sentence | titlecase }}</p>       <!-- Hello World From Angular -->

    <!-- Combining pipes -->
    <p>{{ text | uppercase | slice:0:10 }}</p>

    <!-- In attribute bindings -->
    <input [placeholder]="label | uppercase">

    <!-- Conditional -->
    <span [class.uppercase]="isUpper">
      {{ isUpper ? (text | uppercase) : (text | lowercase) }}
    </span>
  `
})
export class StringComponent {
  name = 'john doe';
  title = 'hello world';
  code = 'ABC123';
  sentence = 'hello world from angular';
  text = 'Some Text Here';
  label = 'enter value';
  isUpper = true;
}
```

**Next.js Pattern (after) - JavaScript Methods:**

```typescript
// lib/utils/string.ts

/**
 * Convert string to uppercase
 */
export const uppercase = (str: string): string => str.toUpperCase();

/**
 * Convert string to lowercase
 */
export const lowercase = (str: string): string => str.toLowerCase();

/**
 * Convert string to title case (capitalize first letter of each word)
 */
export const titlecase = (str: string): string =>
  str.replace(
    /\w\S*/g,
    (txt) => txt.charAt(0).toUpperCase() + txt.slice(1).toLowerCase()
  );

/**
 * Capitalize first letter only
 */
export const capitalize = (str: string): string =>
  str.charAt(0).toUpperCase() + str.slice(1);

/**
 * Convert to sentence case (capitalize first letter of sentence)
 */
export const sentenceCase = (str: string): string =>
  str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();

/**
 * Convert to camelCase
 */
export const camelCase = (str: string): string =>
  str
    .replace(/(?:^\w|[A-Z]|\b\w)/g, (letter, index) =>
      index === 0 ? letter.toLowerCase() : letter.toUpperCase()
    )
    .replace(/\s+/g, '');

/**
 * Convert to kebab-case
 */
export const kebabCase = (str: string): string =>
  str
    .replace(/([a-z])([A-Z])/g, '$1-$2')
    .replace(/[\s_]+/g, '-')
    .toLowerCase();

/**
 * Convert to snake_case
 */
export const snakeCase = (str: string): string =>
  str
    .replace(/([a-z])([A-Z])/g, '$1_$2')
    .replace(/[\s-]+/g, '_')
    .toLowerCase();

/**
 * Convert to CONSTANT_CASE
 */
export const constantCase = (str: string): string =>
  snakeCase(str).toUpperCase();
```

**Direct usage in components:**

```typescript
// components/UserName.tsx
import { uppercase, lowercase, titlecase } from '@/lib/utils/string';

interface UserNameProps {
  name: string;
  format?: 'upper' | 'lower' | 'title' | 'default';
}

export function UserName({ name, format = 'default' }: UserNameProps) {
  const formatters = {
    upper: uppercase,
    lower: lowercase,
    title: titlecase,
    default: (s: string) => s,
  };

  return <span>{formatters[format](name)}</span>;
}

// Usage
<UserName name="john doe" format="title" />  // John Doe
<UserName name="john doe" format="upper" />  // JOHN DOE
```

**Inline usage (most common):**

```typescript
// Direct method calls - simplest approach
export function ProductCard({ product }: { product: Product }) {
  return (
    <div className="product-card">
      {/* Direct string method */}
      <h2>{product.name.toUpperCase()}</h2>

      {/* Title case utility */}
      <p>{titlecase(product.description)}</p>

      {/* Conditional formatting */}
      <span className={product.inStock ? 'text-green-500' : 'text-red-500'}>
        {product.inStock ? 'IN STOCK' : 'out of stock'.toUpperCase()}
      </span>
    </div>
  );
}
```

**Text formatting component:**

```typescript
// components/Text.tsx
import {
  uppercase,
  lowercase,
  titlecase,
  capitalize,
  sentenceCase,
} from '@/lib/utils/string';

type TextTransform = 'uppercase' | 'lowercase' | 'titlecase' | 'capitalize' | 'sentence' | 'none';

interface TextProps {
  children: string;
  transform?: TextTransform;
  truncate?: number;
  as?: 'span' | 'p' | 'h1' | 'h2' | 'h3' | 'div';
  className?: string;
}

export function Text({
  children,
  transform = 'none',
  truncate,
  as: Component = 'span',
  className,
}: TextProps) {
  const transforms: Record<TextTransform, (s: string) => string> = {
    uppercase,
    lowercase,
    titlecase,
    capitalize,
    sentence: sentenceCase,
    none: (s) => s,
  };

  let text = transforms[transform](children);

  if (truncate && text.length > truncate) {
    text = text.slice(0, truncate) + '...';
  }

  return <Component className={className}>{text}</Component>;
}

// Usage
<Text transform="uppercase">hello world</Text>  // HELLO WORLD
<Text transform="titlecase">hello world</Text>  // Hello World
<Text transform="capitalize">hello world</Text> // Hello world
<Text truncate={20} transform="uppercase">This is a very long text</Text>  // THIS IS A VERY LONG...
```

**CSS-based alternative:**

```typescript
// For display-only transformations, CSS is often simpler
// components/TextTransform.tsx

type CSSTextTransform = 'uppercase' | 'lowercase' | 'capitalize' | 'none';

interface TextTransformProps {
  children: React.ReactNode;
  transform: CSSTextTransform;
  className?: string;
}

export function TextTransform({
  children,
  transform,
  className = '',
}: TextTransformProps) {
  return (
    <span className={`${transform} ${className}`}>
      {children}
    </span>
  );
}

// With Tailwind CSS
export function TailwindText({
  children,
  transform,
}: {
  children: React.ReactNode;
  transform: 'uppercase' | 'lowercase' | 'capitalize' | 'normal-case';
}) {
  return <span className={transform}>{children}</span>;
}

// Usage
<TextTransform transform="uppercase">Hello</TextTransform>
<TailwindText transform="uppercase">Hello</TailwindText>
```

**Hook for dynamic text transformation:**

```typescript
// hooks/useTextTransform.ts
'use client';

import { useMemo } from 'react';
import {
  uppercase,
  lowercase,
  titlecase,
  capitalize,
} from '@/lib/utils/string';

type Transform = 'uppercase' | 'lowercase' | 'titlecase' | 'capitalize';

export function useTextTransform(text: string, transform: Transform) {
  return useMemo(() => {
    const transforms = { uppercase, lowercase, titlecase, capitalize };
    return transforms[transform](text);
  }, [text, transform]);
}

// Usage
'use client';

function DynamicText({ text, format }: { text: string; format: Transform }) {
  const transformed = useTextTransform(text, format);
  return <span>{transformed}</span>;
}
```

**Form input formatting:**

```typescript
// components/FormattedInput.tsx
'use client';

import { useState, ChangeEvent } from 'react';
import { uppercase, lowercase } from '@/lib/utils/string';

interface FormattedInputProps {
  format?: 'uppercase' | 'lowercase' | 'none';
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
}

export function FormattedInput({
  format = 'none',
  value,
  onChange,
  placeholder,
}: FormattedInputProps) {
  const formatters = {
    uppercase,
    lowercase,
    none: (s: string) => s,
  };

  const displayPlaceholder = format !== 'none'
    ? formatters[format](placeholder || '')
    : placeholder;

  const handleChange = (e: ChangeEvent<HTMLInputElement>) => {
    const formatted = formatters[format](e.target.value);
    onChange(formatted);
  };

  return (
    <input
      value={value}
      onChange={handleChange}
      placeholder={displayPlaceholder}
      className={format === 'uppercase' ? 'uppercase' : format === 'lowercase' ? 'lowercase' : ''}
    />
  );
}

// Usage
function LicensePlateInput() {
  const [plate, setPlate] = useState('');

  return (
    <FormattedInput
      format="uppercase"
      value={plate}
      onChange={setPlate}
      placeholder="enter plate number"
    />
  );
}
```

**Server component usage:**

```typescript
// app/products/page.tsx
import { titlecase, uppercase } from '@/lib/utils/string';

export default async function ProductsPage() {
  const products = await getProducts();

  return (
    <div>
      <h1>{uppercase('Our Products')}</h1>

      <ul>
        {products.map((product) => (
          <li key={product.id}>
            <h2>{titlecase(product.name)}</h2>
            <p>{product.description}</p>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

| Angular Pipe | Next.js Equivalent |
|-------------|-------------------|
| `uppercase` | `str.toUpperCase()` or `uppercase(str)` |
| `lowercase` | `str.toLowerCase()` or `lowercase(str)` |
| `titlecase` | `titlecase(str)` utility function |
| Template pipe | Direct method call or utility function |
| Attribute binding | Same with function call |
| CSS `text-transform` | Tailwind `uppercase`/`lowercase` classes |
| Pipe chaining | Function composition |
