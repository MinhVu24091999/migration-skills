---
title: Replace img with next/image
impact: HIGH
impactDescription: Automatic image optimization
tags: images, optimization, next-image
---

## Replace img with next/image

Replace HTML `<img>` tags with Next.js `<Image>` component for automatic optimization.

**CRA Pattern (before):**

```tsx
// src/components/Product.tsx
export function Product({ product }) {
  return (
    <div>
      <img
        src={product.imageUrl}
        alt={product.name}
        className="product-image"
      />
      <h2>{product.name}</h2>
    </div>
  )
}
```

**Next.js Pattern (after):**

```tsx
// components/Product.tsx
import Image from 'next/image'

export function Product({ product }) {
  return (
    <div>
      <Image
        src={product.imageUrl}
        alt={product.name}
        width={400}
        height={300}
        className="product-image"
      />
      <h2>{product.name}</h2>
    </div>
  )
}
```

**Benefits of next/image:**
- Automatic WebP/AVIF conversion
- Responsive image generation
- Lazy loading by default
- Prevents Cumulative Layout Shift
- On-demand optimization

**With static imports (best practice):**

```tsx
import Image from 'next/image'
import productPhoto from './product.jpg'

export function Product() {
  return (
    <Image
      src={productPhoto}
      alt="Product"
      // width/height inferred from import
      placeholder="blur"  // Automatic blur placeholder
    />
  )
}
```

**When to keep using `<img>`:**
- SVG icons (use inline SVG instead)
- Tiny images (< 1KB)
- Images from sources you can't configure
