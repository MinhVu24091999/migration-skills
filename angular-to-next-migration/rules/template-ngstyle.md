---
title: "[ngStyle] to style Object"
impact: MEDIUM
impactDescription: Dynamic inline styles
tags: template, ngstyle, style, inline
---

## [ngStyle] to style Object

Angular uses `[ngStyle]` for dynamic inline styles. React uses the `style` prop with a JavaScript object.

**Angular [ngStyle] (before):**

```html
<!-- Object syntax -->
<div [ngStyle]="{
  'color': textColor,
  'font-size': fontSize + 'px',
  'background-color': bgColor
}">Styled content</div>

<!-- Single style -->
<div [ngStyle]="{ 'width': width + 'px' }">Box</div>

<!-- Conditional styles -->
<div [ngStyle]="{
  'color': isError ? 'red' : 'green',
  'font-weight': isImportant ? 'bold' : 'normal'
}">Message</div>

<!-- With method -->
<div [ngStyle]="getStyles()">Dynamic styles</div>

<!-- Individual style binding -->
<div [style.color]="textColor"
     [style.font-size.px]="fontSize"
     [style.background-color]="bgColor">
  Content
</div>

<!-- With units shorthand -->
<div [style.width.px]="100"
     [style.height.%]="50"
     [style.margin.em]="1">
  Box
</div>

<!-- Combined with static styles -->
<div style="border: 1px solid black" [ngStyle]="{ 'padding': padding }">
  Content
</div>
```

**Next.js JSX (after):**

```tsx
// Object syntax (camelCase properties!)
<div style={{
  color: textColor,
  fontSize: `${fontSize}px`,
  backgroundColor: bgColor
}}>Styled content</div>

// Single style
<div style={{ width: `${width}px` }}>Box</div>

// Conditional styles
<div style={{
  color: isError ? 'red' : 'green',
  fontWeight: isImportant ? 'bold' : 'normal'
}}>Message</div>

// With function
<div style={getStyles()}>Dynamic styles</div>

// Individual styles (same as object)
<div style={{
  color: textColor,
  fontSize: fontSize,  // Numbers for px values
  backgroundColor: bgColor
}}>Content</div>

// With units
<div style={{
  width: 100,          // Defaults to px for numbers
  height: '50%',       // Strings for other units
  margin: '1em'
}}>Box</div>

// Computed style object
const styles = {
  border: '1px solid black',
  padding: padding
}
<div style={styles}>Content</div>

// Spreading style objects
const baseStyles = { border: '1px solid black' }
const dynamicStyles = { padding }
<div style={{ ...baseStyles, ...dynamicStyles }}>Content</div>
```

**CSS custom properties (CSS variables):**

```tsx
// Setting CSS variables
<div style={{
  '--primary-color': primaryColor,
  '--spacing': `${spacing}px`
} as React.CSSProperties}>
  Content
</div>

// Type assertion needed for custom properties
```

**Style helper function:**

```tsx
function getButtonStyles(variant: 'primary' | 'secondary', size: 'sm' | 'lg') {
  const baseStyles: React.CSSProperties = {
    padding: size === 'sm' ? '0.5rem' : '1rem',
    borderRadius: '4px',
  }

  const variantStyles: React.CSSProperties = variant === 'primary'
    ? { backgroundColor: 'blue', color: 'white' }
    : { backgroundColor: 'gray', color: 'black' }

  return { ...baseStyles, ...variantStyles }
}

<button style={getButtonStyles('primary', 'lg')}>Click</button>
```

**Mapping:**

| Angular | React |
|---------|-------|
| `'font-size'` | `fontSize` (camelCase) |
| `'background-color'` | `backgroundColor` |
| `fontSize + 'px'` | `fontSize` (number) or `${fontSize}px` |
| `[style.width.px]="100"` | `width: 100` |
| `[style.width.%]="50"` | `width: '50%'` |
| `[ngStyle]="{...}"` | `style={{...}}` |
| `style="..."` + `[ngStyle]` | Spread: `style={{...a, ...b}}` |

**Note:** Prefer CSS Modules or Tailwind for styling. Use inline styles only for truly dynamic values that change at runtime.
