---
title: Module vs Component Tree-Shaking Differences
impact: MEDIUM
impactDescription: Bundle optimization works differently
tags: gotchas, modules, tree-shaking, bundling
---

## Module vs Component Tree-Shaking Differences

Angular's NgModules can bundle unused code. React/Next.js with ES modules enables better tree-shaking by default.

**Angular NgModule bundling issues:**

```typescript
// Angular - NgModule imports entire module
@NgModule({
  imports: [
    SharedModule, // Imports ALL exports, even unused ones
  ],
  declarations: [MyComponent]
})
export class FeatureModule {}

// shared.module.ts
@NgModule({
  declarations: [
    ComponentA,  // Used
    ComponentB,  // Used
    ComponentC,  // NOT USED - still bundled!
    DirectiveA,  // NOT USED - still bundled!
    PipeA,       // NOT USED - still bundled!
  ],
  exports: [
    ComponentA,
    ComponentB,
    ComponentC,
    DirectiveA,
    PipeA,
  ]
})
export class SharedModule {}

// Angular - providedIn: 'root' helps tree-shaking
@Injectable({ providedIn: 'root' })
export class UserService {} // Only included if injected somewhere
```

**React/Next.js ES Module tree-shaking:**

```typescript
// Next.js - Direct imports enable tree-shaking
// Only ComponentA and ComponentB are bundled

// components/index.ts (barrel file)
export { ComponentA } from './ComponentA';
export { ComponentB } from './ComponentB';
export { ComponentC } from './ComponentC';

// Using specific imports (tree-shakeable)
import { ComponentA, ComponentB } from '@/components';
// ComponentC is NOT bundled

// Or even better - direct imports
import { ComponentA } from '@/components/ComponentA';
import { ComponentB } from '@/components/ComponentB';
```

**Barrel file considerations:**

```typescript
// components/index.ts - Barrel file
// Can prevent tree-shaking in some bundlers

// CAREFUL - some tools bundle everything from barrel
export * from './ComponentA';
export * from './ComponentB';
export * from './ComponentC';

// BETTER - named re-exports
export { ComponentA } from './ComponentA';
export { ComponentB } from './ComponentB';

// BEST for tree-shaking - direct imports
// Don't use barrel, import directly:
import { ComponentA } from '@/components/ComponentA';
```

**Next.js modularizeImports optimization:**

```javascript
// next.config.js
module.exports = {
  modularizeImports: {
    // Transforms barrel imports to direct imports
    '@/components': {
      transform: '@/components/{{member}}',
    },
    'lodash': {
      transform: 'lodash/{{member}}',
    },
    '@mui/material': {
      transform: '@mui/material/{{member}}',
    },
    '@mui/icons-material': {
      transform: '@mui/icons-material/{{member}}',
    },
  },
};

// Before transformation:
import { Button, TextField } from '@mui/material';

// After transformation (by bundler):
import Button from '@mui/material/Button';
import TextField from '@mui/material/TextField';
```

**Dynamic imports for code splitting:**

```tsx
// Angular - Lazy loaded modules
const routes: Routes = [
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule)
  }
];

// Next.js - Dynamic imports
import dynamic from 'next/dynamic';

// Component-level code splitting
const AdminPanel = dynamic(() => import('@/components/AdminPanel'), {
  loading: () => <Spinner />,
});

// Page-level splitting is automatic with App Router
// app/admin/page.tsx - automatically code-split
```

**Side effects configuration:**

```json
// package.json - Mark package as side-effect free
{
  "name": "my-package",
  "sideEffects": false
}

// Or specify files with side effects
{
  "sideEffects": [
    "*.css",
    "*.scss",
    "./src/polyfills.ts"
  ]
}
```

**Analyzing tree-shaking effectiveness:**

```bash
# Next.js bundle analyzer
ANALYZE=true npm run build

# Check what's included
# - client.html shows client bundles
# - Look for unexpectedly large modules
```

**Common tree-shaking issues:**

```typescript
// Issue 1: Side effects in module scope
// utils.ts
console.log('Module loaded'); // Side effect - can't be tree-shaken
export const util1 = () => {};
export const util2 = () => {};

// Fix: Move side effects to functions
export const init = () => {
  console.log('Initialized');
};

// Issue 2: Class with static properties
class Utils {
  static helper1() {}
  static helper2() {} // Can't tree-shake individual methods
}

// Fix: Use separate functions
export const helper1 = () => {};
export const helper2 = () => {};

// Issue 3: Default exports can be harder to tree-shake
export default {
  method1: () => {},
  method2: () => {},
};

// Fix: Named exports
export const method1 = () => {};
export const method2 = () => {};
```

**Comparison:**

| Aspect | Angular NgModules | React/Next.js |
|--------|------------------|---------------|
| Unit of bundling | NgModule | ES Module |
| Default tree-shaking | Limited | Automatic |
| Lazy loading | loadChildren | dynamic() or file-based |
| Side effects | Common in modules | Avoided |
| Barrel files | Required | Optional, can hurt |
| Bundle analysis | webpack-bundle-analyzer | @next/bundle-analyzer |
