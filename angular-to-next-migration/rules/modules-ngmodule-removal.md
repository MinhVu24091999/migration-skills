---
title: Remove NgModule Decorator Pattern
impact: CRITICAL
impactDescription: Core architectural change
tags: modules, ngmodule, architecture, migration
---

## Remove NgModule Decorator Pattern

Angular organizes code into NgModules with `@NgModule` decorators. React/Next.js uses ES modules directly with no module decorator pattern.

**Angular NgModule (before):**

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { HeaderComponent } from './shared/header/header.component';
import { FooterComponent } from './shared/footer/footer.component';
import { UserService } from './services/user.service';

@NgModule({
  declarations: [
    AppComponent,
    HeaderComponent,
    FooterComponent
  ],
  imports: [
    BrowserModule,
    HttpClientModule,
    FormsModule,
    ReactiveFormsModule,
    AppRoutingModule
  ],
  providers: [
    UserService
  ],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

**Next.js (after):**

No module file needed. Components are imported directly where used.

```tsx
// app/layout.tsx
import Header from '@/components/Header'
import Footer from '@/components/Footer'
import './globals.css'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <Header />
        {children}
        <Footer />
      </body>
    </html>
  )
}
```

```tsx
// components/Header.tsx
export default function Header() {
  return <header>My App</header>
}
```

**NgModule concepts mapping:**

| NgModule concept | Next.js equivalent |
|------------------|-------------------|
| `declarations` | Direct imports in components |
| `imports` (modules) | ES imports |
| `providers` | Context providers, direct imports |
| `exports` | ES module exports |
| `bootstrap` | `app/layout.tsx` root |
| `entryComponents` | Not needed (dynamic imports) |

**Key insight:** React's component model is simpler - components are just functions that can be imported anywhere. No registration or declaration needed.
