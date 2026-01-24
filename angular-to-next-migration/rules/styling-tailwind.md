---
title: Add Tailwind CSS
impact: MEDIUM
impactDescription: Utility-first CSS framework adoption
tags: styling, tailwind, css, utilities
---

## Add Tailwind CSS

Adding Tailwind CSS to a Next.js project provides utility-first styling that can replace or complement Angular's component styles.

**Angular Component Styles (before):**

```scss
// button.component.scss
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: 0.375rem;
  border: none;
  cursor: pointer;
  transition: all 0.2s ease;

  &:focus {
    outline: none;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.5);
  }

  &:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  &--primary {
    background-color: #3b82f6;
    color: white;

    &:hover:not(:disabled) {
      background-color: #2563eb;
    }
  }

  &--secondary {
    background-color: #6b7280;
    color: white;

    &:hover:not(:disabled) {
      background-color: #4b5563;
    }
  }

  &--outline {
    background-color: transparent;
    border: 1px solid #d1d5db;
    color: #374151;

    &:hover:not(:disabled) {
      background-color: #f3f4f6;
    }
  }

  &--small {
    padding: 0.25rem 0.5rem;
    font-size: 0.75rem;
  }

  &--large {
    padding: 0.75rem 1.5rem;
    font-size: 1rem;
  }
}

.card {
  background: white;
  border-radius: 0.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
  padding: 1.5rem;

  &__header {
    margin-bottom: 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid #e5e7eb;
  }

  &__title {
    font-size: 1.25rem;
    font-weight: 600;
    color: #111827;
  }

  &__content {
    color: #6b7280;
  }
}
```

**Next.js with Tailwind CSS (after):**

```bash
# Tailwind is included by default in new Next.js projects
# For existing projects:
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          DEFAULT: '#3b82f6',
          hover: '#2563eb',
        },
        secondary: {
          DEFAULT: '#6b7280',
          hover: '#4b5563',
        },
      },
    },
  },
  plugins: [],
}
```

```css
/* app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom component classes using @apply */
@layer components {
  .btn {
    @apply inline-flex items-center justify-center px-4 py-2 text-sm font-medium rounded-md border-none cursor-pointer transition-all duration-200;
    @apply focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2;
    @apply disabled:opacity-50 disabled:cursor-not-allowed;
  }

  .btn-primary {
    @apply bg-blue-500 text-white hover:bg-blue-600 disabled:hover:bg-blue-500;
  }

  .btn-secondary {
    @apply bg-gray-500 text-white hover:bg-gray-600 disabled:hover:bg-gray-500;
  }

  .btn-outline {
    @apply bg-transparent border border-gray-300 text-gray-700 hover:bg-gray-100;
  }
}
```

```tsx
// components/Button.tsx
import clsx from 'clsx'

interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'outline'
  size?: 'sm' | 'md' | 'lg'
  disabled?: boolean
  children: React.ReactNode
  onClick?: () => void
  className?: string
}

export default function Button({
  variant = 'primary',
  size = 'md',
  disabled = false,
  children,
  onClick,
  className,
}: ButtonProps) {
  return (
    <button
      className={clsx(
        // Base styles
        'inline-flex items-center justify-center font-medium rounded-md',
        'transition-all duration-200',
        'focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2',
        'disabled:opacity-50 disabled:cursor-not-allowed',

        // Variants
        {
          'bg-blue-500 text-white hover:bg-blue-600': variant === 'primary',
          'bg-gray-500 text-white hover:bg-gray-600': variant === 'secondary',
          'bg-transparent border border-gray-300 text-gray-700 hover:bg-gray-100':
            variant === 'outline',
        },

        // Sizes
        {
          'px-2 py-1 text-xs': size === 'sm',
          'px-4 py-2 text-sm': size === 'md',
          'px-6 py-3 text-base': size === 'lg',
        },

        className
      )}
      disabled={disabled}
      onClick={onClick}
    >
      {children}
    </button>
  )
}
```

```tsx
// components/Card.tsx
import clsx from 'clsx'

interface CardProps {
  title?: string
  children: React.ReactNode
  className?: string
}

export default function Card({ title, children, className }: CardProps) {
  return (
    <div
      className={clsx(
        'bg-white rounded-lg shadow-md p-6',
        className
      )}
    >
      {title && (
        <div className="mb-4 pb-4 border-b border-gray-200">
          <h3 className="text-xl font-semibold text-gray-900">{title}</h3>
        </div>
      )}
      <div className="text-gray-600">{children}</div>
    </div>
  )
}
```

**Using Tailwind with cva (Class Variance Authority):**

```bash
npm install class-variance-authority
```

```tsx
// components/Button.tsx
import { cva, type VariantProps } from 'class-variance-authority'
import clsx from 'clsx'

const buttonVariants = cva(
  // Base styles
  [
    'inline-flex items-center justify-center font-medium rounded-md',
    'transition-all duration-200',
    'focus:outline-none focus:ring-2 focus:ring-offset-2',
    'disabled:opacity-50 disabled:cursor-not-allowed',
  ],
  {
    variants: {
      variant: {
        primary: 'bg-blue-500 text-white hover:bg-blue-600 focus:ring-blue-500',
        secondary: 'bg-gray-500 text-white hover:bg-gray-600 focus:ring-gray-500',
        outline: 'bg-transparent border border-gray-300 text-gray-700 hover:bg-gray-100 focus:ring-gray-500',
        ghost: 'bg-transparent text-gray-700 hover:bg-gray-100 focus:ring-gray-500',
        destructive: 'bg-red-500 text-white hover:bg-red-600 focus:ring-red-500',
      },
      size: {
        sm: 'px-2 py-1 text-xs',
        md: 'px-4 py-2 text-sm',
        lg: 'px-6 py-3 text-base',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
)

interface ButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {}

export default function Button({
  variant,
  size,
  className,
  ...props
}: ButtonProps) {
  return (
    <button
      className={clsx(buttonVariants({ variant, size }), className)}
      {...props}
    />
  )
}

// Usage
<Button variant="primary" size="lg">Click me</Button>
<Button variant="outline">Cancel</Button>
```

**Responsive Design:**

```tsx
// Angular responsive styles
// @media (min-width: 768px) { ... }

// Tailwind responsive prefixes
<div className="
  flex flex-col        /* mobile: column */
  md:flex-row          /* tablet+: row */
  lg:gap-8             /* desktop+: larger gap */
  p-4 md:p-6 lg:p-8    /* responsive padding */
">
  <aside className="w-full md:w-64 lg:w-80">
    Sidebar
  </aside>
  <main className="flex-1">
    Content
  </main>
</div>
```

**Dark Mode:**

```javascript
// tailwind.config.js
module.exports = {
  darkMode: 'class', // or 'media'
  // ...
}
```

```tsx
<div className="bg-white dark:bg-gray-900 text-gray-900 dark:text-white">
  <h1 className="text-2xl font-bold text-gray-900 dark:text-white">
    Title
  </h1>
  <p className="text-gray-600 dark:text-gray-400">
    Content
  </p>
</div>
```

**Mapping:**

| Angular/SCSS Pattern | Tailwind Equivalent |
|---------------------|---------------------|
| `.class { padding: 1rem }` | `className="p-4"` |
| `&:hover { ... }` | `hover:bg-blue-600` |
| `&:focus { ... }` | `focus:ring-2` |
| `&:disabled { ... }` | `disabled:opacity-50` |
| `@media (min-width: 768px)` | `md:` prefix |
| `$variable: value` | Tailwind config or CSS vars |
| `@mixin` | `@apply` or component |
| BEM `.block__element` | Descriptive classes |
| SCSS nesting | Flat utility classes |
| Component-scoped | Inline or extracted classes |
| Theme colors | Tailwind config colors |
