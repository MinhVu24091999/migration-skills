---
title: Migrate tsconfig.json - Disable Decorators
impact: CRITICAL
impactDescription: Required for TypeScript compatibility
tags: setup, typescript, tsconfig, decorators
---

## Migrate tsconfig.json - Disable Decorators

Angular requires experimental decorators. Next.js/React doesn't use decorators, so these settings should be removed.

**Angular tsconfig.json (before):**

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "outDir": "./dist/out-tsc",
    "strict": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "sourceMap": true,
    "declaration": false,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "moduleResolution": "node",
    "importHelpers": true,
    "target": "ES2022",
    "module": "ES2022",
    "lib": ["ES2022", "dom"],
    "paths": {
      "@app/*": ["src/app/*"],
      "@env/*": ["src/environments/*"]
    }
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true,
    "strictTemplates": true
  }
}
```

**Next.js tsconfig.json (after):**

```json
{
  "compilerOptions": {
    "target": "ES2017",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./*"],
      "@/components/*": ["./components/*"],
      "@/lib/*": ["./lib/*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

**Key changes:**

| Setting | Angular | Next.js |
|---------|---------|---------|
| `experimentalDecorators` | `true` | Remove |
| `emitDecoratorMetadata` | `true` | Remove |
| `jsx` | Not needed | `"preserve"` |
| `moduleResolution` | `"node"` | `"bundler"` |
| `angularCompilerOptions` | Required | Remove entirely |
| `paths` | `@app/*`, `@env/*` | `@/*` is common convention |

**Note:** Next.js auto-generates `tsconfig.json` on first run if missing. Start with Next.js defaults and customize paths as needed.
