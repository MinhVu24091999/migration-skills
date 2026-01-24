---
title: "[property] to prop={value}"
impact: CRITICAL
impactDescription: Property/attribute binding
tags: template, binding, props, attributes
---

## [property] to prop={value}

Angular uses `[property]` for property binding. JSX uses `prop={value}` syntax for all dynamic values.

**Angular Property Binding (before):**

```html
<!-- Property binding -->
<img [src]="imageUrl" [alt]="imageAlt">
<input [value]="inputValue" [disabled]="isDisabled">
<button [disabled]="isLoading">Submit</button>

<!-- Attribute binding -->
<div [attr.data-id]="item.id"></div>
<a [attr.href]="linkUrl">Link</a>
<td [attr.colspan]="columnSpan"></td>

<!-- Class binding (single) -->
<div [class.active]="isActive"></div>
<div [class.has-error]="hasError"></div>

<!-- Style binding (single) -->
<div [style.color]="textColor"></div>
<div [style.width.px]="boxWidth"></div>

<!-- Boolean properties -->
<input [readonly]="isReadOnly">
<input [required]="isRequired">
<details [open]="isOpen">

<!-- Component inputs -->
<app-user-card [user]="currentUser" [showBadge]="true"></app-user-card>

<!-- Binding to native properties -->
<div [innerHTML]="htmlContent"></div>
<video [src]="videoUrl" [autoplay]="shouldAutoplay"></video>

<!-- Two-way binding (see separate rule) -->
<input [(ngModel)]="name">
```

**Next.js JSX (after):**

```tsx
// Property binding (just use JSX attributes)
<img src={imageUrl} alt={imageAlt} />
<input value={inputValue} disabled={isDisabled} />
<button disabled={isLoading}>Submit</button>

// Data attributes
<div data-id={item.id}></div>
<a href={linkUrl}>Link</a>
<td colSpan={columnSpan}></td>

// Class binding (use clsx for conditionals)
<div className={clsx(isActive && 'active')} />
<div className={clsx(hasError && 'has-error')} />

// Style binding
<div style={{ color: textColor }} />
<div style={{ width: boxWidth }} />

// Boolean properties
<input readOnly={isReadOnly} />
<input required={isRequired} />
<details open={isOpen}>

// Component props
<UserCard user={currentUser} showBadge={true} />
// Or shorthand for true
<UserCard user={currentUser} showBadge />

// HTML content (use with caution!)
<div dangerouslySetInnerHTML={{ __html: htmlContent }} />

// Media elements
<video src={videoUrl} autoPlay={shouldAutoplay} />

// Controlled inputs (replaces two-way binding)
<input value={name} onChange={(e) => setName(e.target.value)} />
```

**Static vs Dynamic:**

```tsx
// Static values - no braces needed for strings
<img src="/logo.png" alt="Logo" />
<button type="submit">Submit</button>

// Dynamic values - always use braces
<img src={dynamicUrl} alt={dynamicAlt} />
<button type={buttonType}>Submit</button>

// Numbers need braces
<input maxLength={50} />

// Booleans need braces (or shorthand)
<button disabled={true} />
<button disabled />  // Same as disabled={true}
```

**Special cases:**

```tsx
// class -> className
<div className="container" />

// for -> htmlFor
<label htmlFor="email">Email</label>

// tabindex -> tabIndex
<button tabIndex={0}>Focusable</button>

// colspan -> colSpan (camelCase)
<td colSpan={2}>Merged</td>

// rowspan -> rowSpan
<td rowSpan={3}>Tall cell</td>
```

**Mapping:**

| Angular | React JSX |
|---------|-----------|
| `[src]="x"` | `src={x}` |
| `[attr.data-x]="y"` | `data-x={y}` |
| `[class.name]="x"` | `className={x && 'name'}` |
| `[style.prop]="x"` | `style={{ prop: x }}` |
| `[disabled]="x"` | `disabled={x}` |
| `class="x"` | `className="x"` |
| `for="x"` | `htmlFor="x"` |
| `[innerHTML]="x"` | `dangerouslySetInnerHTML` |
