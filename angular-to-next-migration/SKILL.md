---
name: angular-to-next-migration
description: Comprehensive guide for migrating Angular applications to Next.js 16. Use when migrating an Angular app, converting NgModules to React components, replacing RxJS with async patterns, or adopting Next.js features like Server Components, App Router, and proxy.ts middleware.
license: MIT
metadata:
  author: community
  version: "1.0.0"
---

# Angular to Next.js 16 Migration Guide

Comprehensive migration guide for converting Angular applications to Next.js 16, covering modules, components, routing, RxJS, services, forms, and deployment. Contains 181 rules across 21 categories, prioritized by migration impact.

## When to Apply

Reference these guidelines when:
- Migrating an existing Angular application to Next.js
- Converting NgModules and decorators to React patterns
- Replacing RxJS Observables with async/await patterns
- Converting Angular template syntax to JSX
- Migrating Angular services and DI to React Context/modules
- Converting Angular Router to file-based routing
- Replacing Angular forms with React Hook Form
- Migrating HTTP interceptors and guards to Next.js patterns

## Rule Categories by Priority

| Priority | Category | Impact | Prefix | Rules |
|----------|----------|--------|--------|-------|
| 1 | Project Setup | CRITICAL | `setup-` | 8 |
| 2 | Modules & Architecture | CRITICAL | `modules-` | 7 |
| 3 | Components | CRITICAL | `components-` | 12 |
| 4 | Routing | CRITICAL | `routing-` | 14 |
| 5 | Template Syntax | CRITICAL | `template-` | 15 |
| 6 | Services & DI | HIGH | `services-` | 10 |
| 7 | RxJS & Observables | HIGH | `rxjs-` | 12 |
| 8 | Forms | HIGH | `forms-` | 10 |
| 9 | Data Fetching | CRITICAL | `data-` | 10 |
| 10 | State Management | MEDIUM | `state-` | 8 |
| 11 | Environment Variables | HIGH | `env-` | 5 |
| 12 | Styling | MEDIUM | `styling-` | 8 |
| 13 | HTTP Interceptors | HIGH | `http-` | 6 |
| 14 | Guards & Resolvers | HIGH | `guards-` | 7 |
| 15 | Pipes | MEDIUM | `pipes-` | 8 |
| 16 | Directives | MEDIUM | `directives-` | 8 |
| 17 | Images & Assets | MEDIUM | `assets-` | 5 |
| 18 | SEO & Metadata | MEDIUM | `seo-` | 6 |
| 19 | Testing | LOW | `testing-` | 10 |
| 20 | Build & Deploy | LOW | `build-` | 7 |
| 21 | Common Gotchas | HIGH | `gotchas-` | 15 |

## Quick Reference

### 1. Project Setup (CRITICAL)

- `setup-initial-structure` - Convert Angular CLI structure to Next.js App Router
- `setup-package-json` - Update dependencies (remove @angular/*, add next)
- `setup-next-config` - Create next.config.js from angular.json settings
- `setup-typescript` - Migrate tsconfig.json (paths, decorators off)
- `setup-eslint` - Replace TSLint/ESLint Angular rules
- `setup-gitignore` - Update .gitignore for Next.js
- `setup-angular-json-removal` - Remove angular.json, convert build options
- `setup-polyfills` - Remove zone.js, polyfills.ts

### 2. Modules & Architecture (CRITICAL)

- `modules-ngmodule-removal` - Remove NgModule decorator pattern
- `modules-standalone-components` - Standalone components to React components
- `modules-providers-removal` - Remove providers array pattern
- `modules-imports-to-esm` - Convert module imports to ES modules
- `modules-lazy-loading` - Lazy modules to dynamic imports
- `modules-shared-modules` - Shared modules to component libraries
- `modules-core-module` - Core module services to providers/context

### 3. Components (CRITICAL)

- `components-decorator-removal` - Remove @Component decorator
- `components-selector-to-export` - Component selector to named export
- `components-template-to-jsx` - templateUrl to inline JSX
- `components-styles-migration` - styleUrls to CSS modules or inline
- `components-inputs-to-props` - @Input() to props
- `components-outputs-to-callbacks` - @Output() EventEmitter to callback props
- `components-viewchild-to-refs` - @ViewChild to useRef
- `components-contentchild` - @ContentChild to children pattern
- `components-lifecycle-hooks` - ngOnInit/ngOnDestroy to useEffect
- `components-change-detection` - ChangeDetection strategy to React patterns
- `components-encapsulation` - ViewEncapsulation to CSS Modules
- `components-host-binding` - @HostBinding/@HostListener to event handlers

### 4. Routing (CRITICAL)

- `routing-basic-routes` - RouterModule.forRoot to file-based routes
- `routing-dynamic-routes` - :id params to [id] folders
- `routing-child-routes` - children array to nested folders
- `routing-lazy-routes` - loadChildren to dynamic imports/folders
- `routing-router-outlet` - `<router-outlet>` to {children} prop
- `routing-routerlink` - routerLink directive to Link component
- `routing-routerlinkactive` - routerLinkActive to usePathname
- `routing-activated-route` - ActivatedRoute to useParams/useSearchParams
- `routing-router-navigate` - Router.navigate to useRouter().push
- `routing-route-data` - route data/resolve to generateMetadata
- `routing-route-guards` - canActivate to proxy.ts middleware
- `routing-route-params` - ParamMap to params prop
- `routing-query-params` - queryParams to searchParams
- `routing-nested-outlets` - Named outlets to parallel routes

### 5. Template Syntax (CRITICAL)

- `template-interpolation` - {{ expression }} to {expression}
- `template-ngif` - *ngIf to conditional rendering
- `template-ngfor` - *ngFor to .map()
- `template-ngswitch` - *ngSwitch to switch/conditional
- `template-ngclass` - [ngClass] to className logic
- `template-ngstyle` - [ngStyle] to style object
- `template-event-binding` - (click) to onClick
- `template-property-binding` - [property] to prop={value}
- `template-two-way-binding` - [(ngModel)] to controlled inputs
- `template-ng-template` - `<ng-template>` to render props
- `template-ng-container` - `<ng-container>` to React fragments
- `template-ng-content` - `<ng-content>` to children prop
- `template-safe-navigation` - ?. operator (same in both)
- `template-async-pipe` - | async to useEffect/Suspense
- `template-trackby` - trackBy to key prop

### 6. Services & DI (HIGH)

- `services-injectable-removal` - Remove @Injectable decorator
- `services-to-modules` - Services to plain modules/functions
- `services-singleton` - providedIn: 'root' to module singleton
- `services-to-context` - DI services to React Context
- `services-to-hooks` - Services to custom hooks
- `services-to-zustand` - Stateful services to Zustand stores
- `services-constructor-injection` - Constructor injection to imports
- `services-hierarchical` - Hierarchical DI to provider nesting
- `services-factory-providers` - useFactory to factory functions
- `services-injection-token` - InjectionToken to typed context

### 7. RxJS & Observables (HIGH)

- `rxjs-observable-to-promise` - Observable to Promise/async-await
- `rxjs-subject-to-state` - Subject/BehaviorSubject to useState
- `rxjs-behaviorsubject-zustand` - BehaviorSubject to Zustand
- `rxjs-pipe-operators` - RxJS operators to array methods
- `rxjs-map-switchmap` - map/switchMap to async/await
- `rxjs-combinelatest` - combineLatest to Promise.all
- `rxjs-mergemap-forkjoin` - mergeMap/forkJoin to parallel fetches
- `rxjs-debounce` - debounceTime to useDeferredValue/lodash
- `rxjs-retry` - retry/catchError to try-catch
- `rxjs-takeuntil` - takeUntil to useEffect cleanup
- `rxjs-async-pipe-removal` - Remove async pipe, use hooks
- `rxjs-subscription-cleanup` - Subscription.unsubscribe to cleanup

### 8. Forms (HIGH)

- `forms-reactive-to-hook-form` - Reactive Forms to React Hook Form
- `forms-template-driven` - Template-driven to controlled components
- `forms-formgroup` - FormGroup to useForm hook
- `forms-formarray` - FormArray to useFieldArray
- `forms-validators` - Validators to yup/zod schemas
- `forms-async-validators` - Async validators to schema validation
- `forms-formcontrol` - FormControl to register/Controller
- `forms-valuechanges` - valueChanges to watch()
- `forms-formerrors` - formErrors to formState.errors
- `forms-ngmodel` - ngModel to controlled state

### 9. Data Fetching (CRITICAL)

- `data-httpclient-to-fetch` - HttpClient to fetch API
- `data-get-requests` - http.get() to fetch in RSC
- `data-post-requests` - http.post() to Server Actions
- `data-put-delete` - http.put/delete to fetch
- `data-error-handling` - catchError to try-catch/error.tsx
- `data-loading-states` - Loading observables to loading.tsx
- `data-caching` - HTTP caching to fetch cache options
- `data-parallel-requests` - forkJoin to Promise.all
- `data-typed-responses` - Typed HttpClient to typed fetch
- `data-base-url` - Environment baseUrl to env vars

### 10. State Management (MEDIUM)

- `state-ngrx-to-zustand` - NgRx Store to Zustand
- `state-ngrx-effects` - NgRx Effects to Server Actions/hooks
- `state-ngrx-selectors` - Selectors to Zustand selectors
- `state-service-state` - Service state to React Context
- `state-component-store` - ComponentStore to local state
- `state-signals-to-state` - Angular Signals to useState
- `state-url-state` - Router state to URL params
- `state-server-state` - Minimize client state with RSC

### 11. Environment Variables (HIGH)

- `env-environment-ts` - environment.ts to .env files
- `env-production-dev` - environment.prod.ts to .env.production
- `env-runtime-config` - APP_INITIALIZER to runtime config
- `env-public-prefix` - Client-side vars need NEXT_PUBLIC_
- `env-server-only` - Server-only environment variables

### 12. Styling (MEDIUM)

- `styling-component-styles` - styleUrls to CSS Modules
- `styling-view-encapsulation` - ViewEncapsulation to CSS Modules
- `styling-global-styles` - styles.css to app/globals.css
- `styling-scss` - Angular SCSS to Next.js SCSS
- `styling-angular-material` - Angular Material to alternatives
- `styling-tailwind` - Add Tailwind CSS
- `styling-css-variables` - CSS variables migration
- `styling-host-selector` - :host selector to wrapper patterns

### 13. HTTP Interceptors (HIGH)

- `http-interceptors-overview` - Interceptors to fetch wrappers
- `http-auth-interceptor` - Auth token interceptor to fetch wrapper
- `http-error-interceptor` - Error interceptor to error handling
- `http-loading-interceptor` - Loading interceptor to React patterns
- `http-retry-interceptor` - Retry interceptor to fetch-retry
- `http-cache-interceptor` - Cache interceptor to fetch cache

### 14. Guards & Resolvers (HIGH)

- `guards-canactivate` - CanActivate to proxy.ts middleware
- `guards-candeactivate` - CanDeactivate to beforeunload/state
- `guards-auth-guard` - Auth guard to middleware redirect
- `guards-role-guard` - Role-based guard to middleware
- `guards-resolvers` - Resolvers to RSC data fetching
- `guards-canload` - CanLoad to dynamic imports
- `guards-functional-guards` - Functional guards to middleware

### 15. Pipes (MEDIUM)

- `pipes-builtin-overview` - Built-in pipes to JS functions
- `pipes-date` - DatePipe to date-fns/Intl
- `pipes-currency` - CurrencyPipe to Intl.NumberFormat
- `pipes-decimal` - DecimalPipe to Intl.NumberFormat
- `pipes-json` - JsonPipe to JSON.stringify
- `pipes-uppercase-lowercase` - UpperCase/LowerCase to JS methods
- `pipes-async` - AsyncPipe to hooks/Suspense
- `pipes-custom` - Custom pipes to utility functions

### 16. Directives (MEDIUM)

- `directives-structural` - Structural directives overview
- `directives-ngif-else` - *ngIf else to ternary/&&
- `directives-ngfor-first-last` - *ngFor first/last/index to map params
- `directives-attribute` - Attribute directives to props/hooks
- `directives-custom-structural` - Custom structural to render props
- `directives-custom-attribute` - Custom attribute to custom hooks
- `directives-ngclass-complex` - Complex ngClass to clsx/classnames
- `directives-ngstyle-complex` - Complex ngStyle to style objects

### 17. Images & Assets (MEDIUM)

- `assets-static-files` - assets/ folder to public/
- `assets-images` - Static images to next/image
- `assets-svg` - SVG files to React components
- `assets-fonts` - Font files to next/font
- `assets-json-data` - JSON files import patterns

### 18. SEO & Metadata (MEDIUM)

- `seo-title-service` - Title service to Metadata API
- `seo-meta-service` - Meta service to Metadata API
- `seo-dynamic-metadata` - Dynamic titles to generateMetadata
- `seo-angular-universal` - Angular Universal to Next.js SSR
- `seo-transfer-state` - TransferState to RSC hydration
- `seo-structured-data` - JSON-LD in Angular to Next.js

### 19. Testing (LOW)

- `testing-jasmine-to-jest` - Jasmine to Jest syntax
- `testing-karma-removal` - Remove Karma, use Jest
- `testing-testbed-removal` - TestBed to React Testing Library
- `testing-component-testing` - Component tests migration
- `testing-service-testing` - Service tests to function tests
- `testing-http-mocking` - HttpClientTestingModule to MSW
- `testing-router-testing` - RouterTestingModule to mock
- `testing-async-testing` - fakeAsync/tick to waitFor
- `testing-e2e-protractor` - Protractor to Playwright
- `testing-coverage` - Coverage configuration

### 20. Build & Deploy (LOW)

- `build-ng-to-next` - ng build to next build
- `build-output` - dist/ to .next/ structure
- `build-standalone` - Standalone output for containers
- `build-static-export` - Static site generation
- `build-vercel` - Deploy to Vercel
- `build-docker` - Docker deployment
- `build-bundle-analysis` - Bundle analysis tools

### 21. Common Gotchas (HIGH)

- `gotchas-decorators` - TypeScript decorators not needed
- `gotchas-zone-js` - Zone.js removal implications
- `gotchas-dependency-injection` - DI doesn't exist in React
- `gotchas-change-detection` - No change detection in React
- `gotchas-modules-tree-shaking` - Module vs component tree-shaking
- `gotchas-two-way-binding` - No two-way binding in React
- `gotchas-template-refs` - Template refs are different
- `gotchas-ngondestroy-timing` - Cleanup timing differences
- `gotchas-observable-memory` - Observable subscriptions to hooks
- `gotchas-view-children` - ViewChildren querying patterns
- `gotchas-content-projection` - Content projection differences
- `gotchas-encapsulation` - Style encapsulation differences
- `gotchas-async-rendering` - Async components in Next.js
- `gotchas-hydration` - SSR hydration mismatches
- `gotchas-window-undefined` - Browser APIs in SSR

## How to Use

Read individual rule files for detailed explanations and code examples:

```
rules/setup-initial-structure.md
rules/modules-ngmodule-removal.md
rules/components-decorator-removal.md
```

Each rule file contains:
- Brief explanation of the migration step
- Angular "before" code example
- Next.js "after" code example
- Additional context and gotchas

## Migration Order

For best results, migrate in this order:

1. **Setup** - Initialize Next.js, remove Angular CLI config
2. **Modules & Architecture** - Understand module decomposition
3. **Environment Variables** - Set up .env configuration
4. **Components** - Convert decorators, lifecycle hooks
5. **Template Syntax** - Convert to JSX
6. **Services & DI** - Extract to modules/context
7. **RxJS & Observables** - Convert to Promise patterns
8. **Routing** - File-based routing setup
9. **Data Fetching** - HttpClient to fetch/RSC
10. **Guards & Resolvers** - Middleware/RSC patterns
11. **HTTP Interceptors** - Fetch wrapper patterns
12. **Forms** - Form handling migration
13. **Pipes** - Utility function creation
14. **Directives** - JSX pattern conversion
15. **State Management** - Store migration
16. **Styling** - CSS Modules, Tailwind
17. **Images & Assets** - Next.js optimizations
18. **SEO & Metadata** - Metadata API adoption
19. **Common Gotchas** - Fix edge cases
20. **Testing** - Test migration
21. **Build & Deploy** - Deployment setup

## Key Angular-to-Next.js Concept Mapping

| Angular Concept | Next.js Target |
|----------------|----------------|
| NgModule, @NgModule | ES module imports |
| @Injectable, constructor injection | Context, imports, Zustand |
| @Component, @Input, @Output | Props, refs, callbacks |
| Observable, Subject, pipe operators | Promises, useState, async/await |
| *ngIf, *ngFor, (event), [property] | JSX, .map(), onClick |
| DatePipe, CurrencyPipe, custom | Utility functions, Intl API |
| Structural/attribute directives | Components, hooks, JSX |
| Reactive Forms, FormGroup | React Hook Form |
| CanActivate, resolvers | proxy.ts, RSC |
| HTTP interceptors | Fetch wrappers |
| OnPush, Zone.js | React reconciliation |
| Angular Material | Alternative UI libs |
| Angular Universal | Next.js built-in SSR |

## Next.js 16 Specific Features

- **proxy.ts** replaces middleware.ts (Node.js runtime, not Edge)
- **Server Components** are default (no 'use client' needed for data fetching)
- **Server Actions** for form mutations and data changes
- **Metadata API** for SEO (generateMetadata)
- **App Router** file-based routing with folders
- **Caching** built into fetch() with revalidation options
