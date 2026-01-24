---
title: Migrate Static Images to next/image
impact: HIGH
impactDescription: Automatic image optimization
tags: assets, images, next-image, optimization
---

## Migrate Static Images to next/image

Replace Angular static image handling with Next.js Image component for automatic optimization.

**Angular Static Images (before):**

```html
<!-- app.component.html -->
<img
  src="assets/images/hero.jpg"
  alt="Hero banner"
  class="hero-image"
  loading="lazy"
>

<img
  [src]="'assets/images/products/' + product.image"
  [alt]="product.name"
  width="300"
  height="200"
>

<!-- Background image -->
<div
  class="banner"
  [style.background-image]="'url(assets/images/banner.jpg)'"
></div>
```

```typescript
// image.service.ts
@Injectable()
export class ImageService {
  getImageUrl(path: string): string {
    return `assets/images/${path}`;
  }

  getResponsiveImageSrcset(name: string): string {
    return `
      assets/images/${name}-small.jpg 480w,
      assets/images/${name}-medium.jpg 768w,
      assets/images/${name}-large.jpg 1200w
    `;
  }
}
```

**Next.js Pattern (after):**

```tsx
// components/Hero.tsx
import Image from 'next/image'
import heroImage from '@/public/images/hero.jpg'

export function Hero() {
  return (
    <Image
      src={heroImage}
      alt="Hero banner"
      className="hero-image"
      priority // Load immediately for above-fold images
      placeholder="blur" // Automatic blur placeholder
    />
  )
}
```

```tsx
// components/ProductImage.tsx
import Image from 'next/image'

interface ProductImageProps {
  productImage: string
  productName: string
}

export function ProductImage({ productImage, productName }: ProductImageProps) {
  return (
    <Image
      src={`/images/products/${productImage}`}
      alt={productName}
      width={300}
      height={200}
      className="product-image"
    />
  )
}
```

**Responsive images:**

```tsx
// components/ResponsiveImage.tsx
import Image from 'next/image'

export function ResponsiveImage() {
  return (
    <Image
      src="/images/banner.jpg"
      alt="Banner"
      fill // Fill parent container
      sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
      className="object-cover"
    />
  )
}
```

**Background images:**

```tsx
// For CSS background images, use regular CSS
// components/Banner.module.css
.banner {
  background-image: url('/images/banner.jpg');
  background-size: cover;
  background-position: center;
}

// Or use next/image with fill
// components/Banner.tsx
import Image from 'next/image'

export function Banner({ children }) {
  return (
    <div className="relative h-96">
      <Image
        src="/images/banner.jpg"
        alt=""
        fill
        className="object-cover -z-10"
        priority
      />
      <div className="relative z-10">{children}</div>
    </div>
  )
}
```

**Image configuration:**

```js
// next.config.js
module.exports = {
  images: {
    // Allow external image domains
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'cdn.example.com',
        pathname: '/images/**',
      },
    ],
    // Custom device sizes for responsive images
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
    // Output format
    formats: ['image/avif', 'image/webp'],
  },
}
```

**Migration mapping:**

| Angular Pattern | Next.js Pattern |
|-----------------|-----------------|
| `<img src="assets/...">` | `<Image src="/..." />` |
| `loading="lazy"` | Default behavior (automatic) |
| `loading="eager"` | `priority` prop |
| Manual srcset | `sizes` prop |
| `[style.background-image]` | CSS or `<Image fill />` |

**Static import vs string path:**

```tsx
// Static import (recommended for local images)
import logo from '@/public/images/logo.png'
<Image src={logo} alt="Logo" /> // Dimensions auto-detected

// String path (for dynamic images)
<Image src="/images/logo.png" alt="Logo" width={200} height={50} />

// Remote URL (requires remotePatterns config)
<Image src="https://cdn.example.com/image.jpg" alt="Remote" width={400} height={300} />
```

**Benefits of next/image:**
- Automatic WebP/AVIF conversion
- Responsive image generation
- Lazy loading by default
- Prevents Cumulative Layout Shift
- Built-in blur placeholder support
- Automatic srcset generation
