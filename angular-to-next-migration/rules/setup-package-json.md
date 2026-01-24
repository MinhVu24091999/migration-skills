---
title: Update Dependencies - Remove Angular, Add Next.js
impact: CRITICAL
impactDescription: Required for project initialization
tags: setup, dependencies, package-json
---

## Update Dependencies - Remove Angular, Add Next.js

Remove all Angular packages and add Next.js dependencies. This is a complete framework replacement.

**Angular package.json (before):**

```json
{
  "name": "my-angular-app",
  "dependencies": {
    "@angular/animations": "^17.0.0",
    "@angular/common": "^17.0.0",
    "@angular/compiler": "^17.0.0",
    "@angular/core": "^17.0.0",
    "@angular/forms": "^17.0.0",
    "@angular/platform-browser": "^17.0.0",
    "@angular/platform-browser-dynamic": "^17.0.0",
    "@angular/router": "^17.0.0",
    "rxjs": "~7.8.0",
    "tslib": "^2.3.0",
    "zone.js": "~0.14.0"
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "^17.0.0",
    "@angular/cli": "^17.0.0",
    "@angular/compiler-cli": "^17.0.0",
    "typescript": "~5.2.0"
  },
  "scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test"
  }
}
```

**Next.js package.json (after):**

```json
{
  "name": "my-nextjs-app",
  "dependencies": {
    "next": "^16.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "typescript": "^5.0.0",
    "eslint": "^9.0.0",
    "eslint-config-next": "^16.0.0"
  },
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

**Common additional dependencies:**

```json
{
  "dependencies": {
    "react-hook-form": "^7.0.0",
    "zod": "^3.0.0",
    "zustand": "^4.0.0",
    "date-fns": "^3.0.0",
    "clsx": "^2.0.0"
  }
}
```

**Packages to remove completely:**
- All `@angular/*` packages
- `rxjs` (unless needed for specific libraries)
- `zone.js`
- `tslib`
- All `@angular-devkit/*` packages
