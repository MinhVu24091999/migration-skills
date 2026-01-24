---
title: Update .gitignore for Next.js
impact: MEDIUM
impactDescription: Prevents committing build artifacts
tags: setup, gitignore, git
---

## Update .gitignore for Next.js

Angular and Next.js have different build output directories and cache folders.

**Angular .gitignore (before):**

```gitignore
# Compiled output
/dist
/tmp
/out-tsc
/bazel-out

# Node
/node_modules
npm-debug.log
yarn-error.log

# IDEs and editors
.idea/
.project
.classpath
.c9/
*.launch
.settings/
*.sublime-workspace
.vscode/*
!.vscode/settings.json
!.vscode/tasks.json
!.vscode/launch.json
!.vscode/extensions.json

# Misc
/.angular/cache
.sass-cache/
/connect.lock
/coverage
/libpeerconnection.log
testem.log
/typings

# System files
.DS_Store
Thumbs.db

# e2e
/e2e/*.js
/e2e/*.map
```

**Next.js .gitignore (after):**

```gitignore
# Dependencies
/node_modules
/.pnp
.pnp.js
.yarn/install-state.gz

# Testing
/coverage

# Next.js
/.next/
/out/

# Production
/build

# Misc
.DS_Store
*.pem

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Local env files
.env*.local

# Vercel
.vercel

# TypeScript
*.tsbuildinfo
next-env.d.ts

# IDE
.idea/
.vscode/*
!.vscode/extensions.json
!.vscode/settings.json
```

**Key differences:**

| Angular | Next.js |
|---------|---------|
| `/dist` | `/.next/` |
| `/.angular/cache` | Built into `.next/` |
| `/out-tsc` | Not applicable |
| N/A | `/out/` (static export) |
| N/A | `.env*.local` files |
| N/A | `.vercel` folder |

**Important:** Never commit `.env.local` files - they contain secrets. Only `.env.example` should be committed.
