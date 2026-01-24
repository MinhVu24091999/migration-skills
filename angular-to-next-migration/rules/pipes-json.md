---
title: Migrate JsonPipe to JSON.stringify
impact: LOW
impactDescription: Object serialization for debugging
tags: pipes, json, debugging, formatting
---

## Migrate JsonPipe to JSON.stringify

Convert Angular's JsonPipe to JSON.stringify for object serialization and debugging display.

**Angular Pattern (before):**

```typescript
@Component({
  template: `
    <!-- Basic JSON display -->
    <pre>{{ data | json }}</pre>

    <!-- Nested objects -->
    <pre>{{ user | json }}</pre>

    <!-- Arrays -->
    <pre>{{ items | json }}</pre>

    <!-- Debug in development -->
    <div *ngIf="debugMode">
      <h4>Debug Info:</h4>
      <pre>{{ debugData | json }}</pre>
    </div>

    <!-- Form values -->
    <pre>{{ form.value | json }}</pre>
  `
})
export class JsonComponent {
  data = { key: 'value', count: 42 };
  user = {
    name: 'John',
    email: 'john@example.com',
    roles: ['admin', 'user']
  };
  items = [1, 2, 3, 4, 5];
  debugMode = true;
  debugData = { timestamp: Date.now(), status: 'active' };
}
```

**Next.js Pattern (after) - JSON.stringify:**

```typescript
// lib/utils/json.ts

/**
 * Format value as JSON string with pretty printing
 */
export function toJson(value: any, space = 2): string {
  try {
    return JSON.stringify(value, null, space);
  } catch (error) {
    return `[Error serializing: ${error instanceof Error ? error.message : 'Unknown error'}]`;
  }
}

/**
 * Format value as JSON with custom replacer for special types
 */
export function toJsonSafe(value: any, space = 2): string {
  const replacer = (key: string, val: any) => {
    // Handle circular references
    const seen = new WeakSet();

    const handle = (v: any): any => {
      if (typeof v === 'object' && v !== null) {
        if (seen.has(v)) {
          return '[Circular]';
        }
        seen.add(v);
      }

      // Handle special types
      if (v instanceof Date) {
        return v.toISOString();
      }
      if (v instanceof Map) {
        return Object.fromEntries(v);
      }
      if (v instanceof Set) {
        return Array.from(v);
      }
      if (typeof v === 'bigint') {
        return v.toString();
      }
      if (v instanceof Error) {
        return { name: v.name, message: v.message, stack: v.stack };
      }
      if (typeof v === 'function') {
        return `[Function: ${v.name || 'anonymous'}]`;
      }
      if (typeof v === 'symbol') {
        return v.toString();
      }

      return v;
    };

    return handle(val);
  };

  try {
    return JSON.stringify(value, replacer, space);
  } catch (error) {
    return `[Error: ${error instanceof Error ? error.message : 'Unknown'}]`;
  }
}

/**
 * Compact JSON (no whitespace)
 */
export function toJsonCompact(value: any): string {
  return JSON.stringify(value);
}
```

**JSON display component:**

```typescript
// components/JsonView.tsx
import { toJson, toJsonSafe } from '@/lib/utils/json';

interface JsonViewProps {
  data: any;
  space?: number;
  safe?: boolean;
  className?: string;
  maxHeight?: string;
}

export function JsonView({
  data,
  space = 2,
  safe = false,
  className = '',
  maxHeight,
}: JsonViewProps) {
  const json = safe ? toJsonSafe(data, space) : toJson(data, space);

  return (
    <pre
      className={`bg-gray-100 p-4 rounded overflow-auto text-sm ${className}`}
      style={maxHeight ? { maxHeight } : undefined}
    >
      <code>{json}</code>
    </pre>
  );
}

// Usage
export function UserDebug({ user }: { user: User }) {
  return (
    <div>
      <h3>User Data:</h3>
      <JsonView data={user} />
    </div>
  );
}
```

**Syntax highlighted JSON:**

```typescript
// components/JsonHighlight.tsx
'use client';

import { useMemo } from 'react';

interface JsonHighlightProps {
  data: any;
  space?: number;
}

export function JsonHighlight({ data, space = 2 }: JsonHighlightProps) {
  const highlighted = useMemo(() => {
    const json = JSON.stringify(data, null, space);
    return syntaxHighlight(json);
  }, [data, space]);

  return (
    <pre className="bg-gray-900 text-gray-100 p-4 rounded overflow-auto">
      <code dangerouslySetInnerHTML={{ __html: highlighted }} />
    </pre>
  );
}

function syntaxHighlight(json: string): string {
  return json
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(
      /("(\\u[a-zA-Z0-9]{4}|\\[^u]|[^\\"])*"(\s*:)?|\b(true|false|null)\b|-?\d+(?:\.\d*)?(?:[eE][+\-]?\d+)?)/g,
      (match) => {
        let cls = 'text-orange-400'; // number
        if (/^"/.test(match)) {
          if (/:$/.test(match)) {
            cls = 'text-blue-400'; // key
          } else {
            cls = 'text-green-400'; // string
          }
        } else if (/true|false/.test(match)) {
          cls = 'text-purple-400'; // boolean
        } else if (/null/.test(match)) {
          cls = 'text-gray-500'; // null
        }
        return `<span class="${cls}">${match}</span>`;
      }
    );
}
```

**Debug panel component:**

```typescript
// components/DebugPanel.tsx
'use client';

import { useState } from 'react';
import { JsonView } from './JsonView';

interface DebugPanelProps {
  data: Record<string, any>;
  title?: string;
  defaultOpen?: boolean;
}

export function DebugPanel({
  data,
  title = 'Debug Info',
  defaultOpen = false,
}: DebugPanelProps) {
  const [isOpen, setIsOpen] = useState(defaultOpen);

  // Only show in development
  if (process.env.NODE_ENV !== 'development') {
    return null;
  }

  return (
    <div className="fixed bottom-4 right-4 z-50">
      <button
        onClick={() => setIsOpen(!isOpen)}
        className="bg-gray-800 text-white px-3 py-1 rounded-t text-sm"
      >
        {title} {isOpen ? '▼' : '▲'}
      </button>

      {isOpen && (
        <div className="bg-white border shadow-lg rounded-b max-w-lg max-h-96 overflow-auto">
          <JsonView data={data} className="text-xs" />
        </div>
      )}
    </div>
  );
}

// Usage in page
export function ProductPage({ product }: { product: Product }) {
  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>

      <DebugPanel
        data={{
          product,
          timestamp: new Date().toISOString(),
          environment: process.env.NODE_ENV,
        }}
        title="Product Debug"
      />
    </div>
  );
}
```

**Form debug helper:**

```typescript
// components/FormDebug.tsx
'use client';

import { useFormContext } from 'react-hook-form';
import { JsonView } from './JsonView';

export function FormDebug() {
  const { watch, formState } = useFormContext();
  const values = watch();

  if (process.env.NODE_ENV !== 'development') {
    return null;
  }

  return (
    <div className="mt-4 space-y-2">
      <details>
        <summary className="cursor-pointer text-sm font-medium">
          Form Values
        </summary>
        <JsonView data={values} className="mt-2" />
      </details>

      <details>
        <summary className="cursor-pointer text-sm font-medium">
          Form State
        </summary>
        <JsonView
          data={{
            isDirty: formState.isDirty,
            isValid: formState.isValid,
            isSubmitting: formState.isSubmitting,
            errors: formState.errors,
            touchedFields: formState.touchedFields,
          }}
          className="mt-2"
        />
      </details>
    </div>
  );
}

// Usage with react-hook-form
import { FormProvider, useForm } from 'react-hook-form';
import { FormDebug } from './FormDebug';

export function MyForm() {
  const methods = useForm();

  return (
    <FormProvider {...methods}>
      <form onSubmit={methods.handleSubmit(onSubmit)}>
        {/* form fields */}
        <FormDebug />
      </form>
    </FormProvider>
  );
}
```

**Server component JSON display:**

```typescript
// app/api/debug/route.ts
import { toJson } from '@/lib/utils/json';

export async function GET() {
  const debugInfo = {
    timestamp: new Date().toISOString(),
    env: process.env.NODE_ENV,
    version: process.env.APP_VERSION,
  };

  return new Response(toJson(debugInfo), {
    headers: { 'Content-Type': 'application/json' },
  });
}

// app/debug/page.tsx (development only)
import { JsonView } from '@/components/JsonView';
import { redirect } from 'next/navigation';

export default async function DebugPage() {
  if (process.env.NODE_ENV !== 'development') {
    redirect('/');
  }

  const config = {
    apiUrl: process.env.API_URL,
    features: process.env.FEATURE_FLAGS?.split(','),
    buildTime: process.env.BUILD_TIME,
  };

  return (
    <div className="p-8">
      <h1 className="text-2xl font-bold mb-4">Debug Information</h1>
      <JsonView data={config} />
    </div>
  );
}
```

**Collapsible JSON tree:**

```typescript
// components/JsonTree.tsx
'use client';

import { useState } from 'react';

interface JsonTreeProps {
  data: any;
  name?: string;
  defaultExpanded?: boolean;
}

export function JsonTree({
  data,
  name = 'root',
  defaultExpanded = true,
}: JsonTreeProps) {
  const [expanded, setExpanded] = useState(defaultExpanded);

  if (data === null) return <span className="text-gray-500">null</span>;
  if (data === undefined) return <span className="text-gray-500">undefined</span>;

  const type = typeof data;

  if (type === 'string') return <span className="text-green-600">"{data}"</span>;
  if (type === 'number') return <span className="text-blue-600">{data}</span>;
  if (type === 'boolean') return <span className="text-purple-600">{String(data)}</span>;

  if (Array.isArray(data)) {
    return (
      <div className="ml-4">
        <span
          className="cursor-pointer hover:bg-gray-100"
          onClick={() => setExpanded(!expanded)}
        >
          {expanded ? '▼' : '▶'} [{data.length}]
        </span>
        {expanded && (
          <div className="ml-4">
            {data.map((item, i) => (
              <div key={i}>
                <span className="text-gray-400">{i}: </span>
                <JsonTree data={item} defaultExpanded={false} />
              </div>
            ))}
          </div>
        )}
      </div>
    );
  }

  if (type === 'object') {
    const keys = Object.keys(data);
    return (
      <div className="ml-4">
        <span
          className="cursor-pointer hover:bg-gray-100"
          onClick={() => setExpanded(!expanded)}
        >
          {expanded ? '▼' : '▶'} {'{'}
          {keys.length}
          {'}'}
        </span>
        {expanded && (
          <div className="ml-4">
            {keys.map((key) => (
              <div key={key}>
                <span className="text-blue-800">{key}: </span>
                <JsonTree data={data[key]} defaultExpanded={false} />
              </div>
            ))}
          </div>
        )}
      </div>
    );
  }

  return <span>{String(data)}</span>;
}
```

| Angular JsonPipe | Next.js Equivalent |
|-----------------|-------------------|
| `json` | `JSON.stringify(data, null, 2)` |
| `{{ data \| json }}` | `<JsonView data={data} />` |
| Pre-formatted output | `<pre><code>{toJson(data)}</code></pre>` |
| Template pipe | Function call or component |
| Always available | Consider dev-only rendering |
| No customization | Customizable space, safe mode, highlighting |
