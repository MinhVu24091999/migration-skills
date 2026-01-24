---
title: Convert SVG Files to React Components
impact: MEDIUM
impactDescription: SVG as interactive components
tags: assets, svg, icons, components
---

## Convert SVG Files to React Components

Transform Angular SVG handling into React SVG components for better control and optimization.

**Angular SVG Handling (before):**

```html
<!-- Direct SVG include -->
<img src="assets/icons/logo.svg" alt="Logo">

<!-- Inline SVG in template -->
<svg width="24" height="24" viewBox="0 0 24 24">
  <path d="M12 2L2 7l10 5 10-5-10-5z"/>
</svg>

<!-- Dynamic SVG with ngIf -->
<svg *ngIf="isActive" class="icon">
  <use [attr.href]="'assets/icons/sprite.svg#' + iconName"></use>
</svg>
```

```typescript
// icon.component.ts
@Component({
  selector: 'app-icon',
  template: `
    <svg [class]="'icon icon-' + name" [style.width.px]="size" [style.height.px]="size">
      <use [attr.href]="'assets/icons/sprite.svg#' + name"></use>
    </svg>
  `
})
export class IconComponent {
  @Input() name: string;
  @Input() size = 24;
}
```

**Next.js Pattern (after) - SVGR Setup:**

```js
// next.config.js
module.exports = {
  webpack(config) {
    config.module.rules.push({
      test: /\.svg$/,
      use: ['@svgr/webpack'],
    })
    return config
  },
}
```

```bash
# Install SVGR
npm install @svgr/webpack
```

```tsx
// components/icons/Logo.tsx (or import directly)
import Logo from '@/public/icons/logo.svg'

export function Header() {
  return (
    <header>
      <Logo className="w-32 h-8" />
    </header>
  )
}
```

**Creating SVG components manually:**

```tsx
// components/icons/CheckIcon.tsx
interface IconProps {
  size?: number
  className?: string
  color?: string
}

export function CheckIcon({
  size = 24,
  className = '',
  color = 'currentColor'
}: IconProps) {
  return (
    <svg
      width={size}
      height={size}
      viewBox="0 0 24 24"
      fill="none"
      stroke={color}
      strokeWidth="2"
      strokeLinecap="round"
      strokeLinejoin="round"
      className={className}
    >
      <polyline points="20,6 9,17 4,12" />
    </svg>
  )
}
```

**Icon component system:**

```tsx
// components/icons/index.tsx
import { ComponentType, SVGProps } from 'react'

// Import all icons
import { CheckIcon } from './CheckIcon'
import { CloseIcon } from './CloseIcon'
import { MenuIcon } from './MenuIcon'

const icons = {
  check: CheckIcon,
  close: CloseIcon,
  menu: MenuIcon,
} as const

type IconName = keyof typeof icons

interface IconProps extends SVGProps<SVGSVGElement> {
  name: IconName
  size?: number
}

export function Icon({ name, size = 24, ...props }: IconProps) {
  const IconComponent = icons[name]
  return <IconComponent width={size} height={size} {...props} />
}

// Usage
<Icon name="check" size={20} className="text-green-500" />
```

**Using popular icon libraries:**

```tsx
// With lucide-react (recommended)
import { Check, X, Menu } from 'lucide-react'

export function Toolbar() {
  return (
    <div className="flex gap-2">
      <button><Check size={20} /></button>
      <button><X size={20} /></button>
      <button><Menu size={20} /></button>
    </div>
  )
}

// With react-icons
import { FiCheck, FiX, FiMenu } from 'react-icons/fi'

export function Toolbar() {
  return (
    <div className="flex gap-2">
      <button><FiCheck size={20} /></button>
      <button><FiX size={20} /></button>
      <button><FiMenu size={20} /></button>
    </div>
  )
}
```

**SVG sprite alternative:**

```tsx
// components/SpriteIcon.tsx
interface SpriteIconProps {
  name: string
  size?: number
  className?: string
}

export function SpriteIcon({ name, size = 24, className }: SpriteIconProps) {
  return (
    <svg width={size} height={size} className={className}>
      <use href={`/icons/sprite.svg#${name}`} />
    </svg>
  )
}
```

**Migration patterns:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| `<img src="*.svg">` | `import Svg from '*.svg'` with SVGR |
| Inline SVG | React SVG component |
| SVG sprite `<use>` | Component or sprite reference |
| `[attr.href]` binding | Template literal or prop |
| `[style.width.px]` | `width={size}` prop |

**TypeScript declarations for SVGR:**

```typescript
// types/svg.d.ts
declare module '*.svg' {
  import { FC, SVGProps } from 'react'
  const content: FC<SVGProps<SVGSVGElement>>
  export default content
}
```

**Best practices:**
- Use SVGR for importing SVGs as components
- Create reusable icon components with consistent APIs
- Consider icon libraries for common icons
- Use `currentColor` for inheriting text color
- Add proper accessibility attributes (`aria-label`, `role`)
