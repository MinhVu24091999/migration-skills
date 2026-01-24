---
title: Configure Test Coverage
impact: MEDIUM
impactDescription: Coverage tooling configuration change
tags: testing, coverage, configuration
---

## Configure Test Coverage

Angular uses Karma with Istanbul for coverage. Next.js uses Jest with built-in coverage support.

**Angular Coverage Configuration (before):**

```javascript
// karma.conf.js
module.exports = function (config) {
  config.set({
    plugins: [
      require('karma-coverage'),
      require('karma-coverage-istanbul-reporter')
    ],
    coverageReporter: {
      dir: require('path').join(__dirname, './coverage/my-app'),
      subdir: '.',
      reporters: [
        { type: 'html' },
        { type: 'text-summary' },
        { type: 'lcov' },
        { type: 'cobertura' }
      ],
      check: {
        global: {
          statements: 80,
          branches: 80,
          functions: 80,
          lines: 80
        }
      }
    }
  });
};
```

```json
// angular.json
{
  "test": {
    "options": {
      "codeCoverage": true,
      "codeCoverageExclude": [
        "src/test.ts",
        "**/*.spec.ts",
        "**/environments/**",
        "**/*.module.ts"
      ]
    }
  }
}
```

**Jest Coverage Configuration (after):**

```javascript
// jest.config.js
const nextJest = require('next/jest');

const createJestConfig = nextJest({
  dir: './',
});

const customJestConfig = {
  setupFilesAfterEnv: ['<rootDir>/jest.setup.js'],
  testEnvironment: 'jest-environment-jsdom',
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/$1',
  },

  // Coverage configuration
  collectCoverage: false, // Set true to always collect, or use --coverage flag
  collectCoverageFrom: [
    'app/**/*.{ts,tsx}',
    'components/**/*.{ts,tsx}',
    'lib/**/*.{ts,tsx}',
    'hooks/**/*.{ts,tsx}',
    '!**/*.d.ts',
    '!**/node_modules/**',
    '!**/.next/**',
    '!**/coverage/**',
    '!**/*.config.{js,ts}',
    '!**/types/**',
  ],
  coverageDirectory: 'coverage',
  coverageReporters: ['text', 'text-summary', 'lcov', 'html', 'cobertura'],
  coverageThreshold: {
    global: {
      statements: 80,
      branches: 80,
      functions: 80,
      lines: 80,
    },
    // Per-file thresholds
    './lib/critical-service.ts': {
      statements: 95,
      branches: 90,
      functions: 95,
      lines: 95,
    },
  },
};

module.exports = createJestConfig(customJestConfig);
```

**Package.json scripts:**

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:ci": "jest --ci --coverage --maxWorkers=2",
    "test:update": "jest --updateSnapshot"
  }
}
```

**Coverage commands:**

```bash
# Generate coverage report
npm run test:coverage

# Coverage with specific files
npx jest --coverage --collectCoverageFrom='app/**/*.tsx'

# Coverage for single file
npx jest --coverage path/to/file.test.tsx

# Watch mode with coverage
npx jest --watch --coverage
```

**Coverage report output:**

```
----------------------|---------|----------|---------|---------|-------------------
File                  | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
----------------------|---------|----------|---------|---------|-------------------
All files             |   85.71 |    77.78 |   83.33 |   85.71 |
 components           |   90.00 |    80.00 |   88.89 |   90.00 |
  Button.tsx          |   100   |    100   |   100   |   100   |
  Card.tsx            |   85.71 |    66.67 |   80.00 |   85.71 | 23-25
 lib                  |   82.35 |    75.00 |   78.57 |   82.35 |
  api-service.ts      |   78.95 |    70.00 |   75.00 |   78.95 | 45-52,67
  utils.ts            |   88.24 |    83.33 |   85.71 |   88.24 | 12-14
----------------------|---------|----------|---------|---------|-------------------
```

**CI/CD Integration:**

```yaml
# .github/workflows/test.yml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - run: npm ci
      - run: npm run test:ci

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/lcov.info
          fail_ci_if_error: true

      - name: Coverage Report
        uses: actions/upload-artifact@v3
        with:
          name: coverage-report
          path: coverage/
```

**NYC (Istanbul) alternative for more control:**

```javascript
// nyc.config.js (if not using Jest built-in)
module.exports = {
  extends: '@istanbuljs/nyc-config-typescript',
  all: true,
  include: ['app/**/*.ts', 'app/**/*.tsx', 'lib/**/*.ts'],
  exclude: ['**/*.d.ts', '**/*.test.ts', '**/*.test.tsx'],
  reporter: ['text', 'lcov', 'html'],
  'report-dir': 'coverage',
  'check-coverage': true,
  branches: 80,
  lines: 80,
  functions: 80,
  statements: 80,
};
```

**Comparison table:**

| Angular (Karma/Istanbul) | Next.js (Jest) |
|-------------------------|----------------|
| `karma.conf.js coverageReporter` | `jest.config.js` coverage options |
| `ng test --code-coverage` | `jest --coverage` |
| `codeCoverageExclude` in angular.json | `collectCoverageFrom` negation patterns |
| Istanbul reporters | Jest coverageReporters |
| `coverage/` directory | `coverage/` directory (same) |

**Ignore coverage for specific code:**

```typescript
// Ignore next line
/* istanbul ignore next */
if (process.env.NODE_ENV === 'development') {
  console.log('debug');
}

// Ignore entire function
/* istanbul ignore next */
function debugOnly() {
  // not covered
}

// Ignore else branch
/* istanbul ignore else */
if (condition) {
  // covered
} else {
  // not covered
}
```
