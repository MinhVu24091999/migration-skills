---
title: Configure Image Domains
impact: HIGH
impactDescription: External images need allowlist
tags: gotchas, images, configuration
---

## Configure Image Domains

External images with `next/image` require explicit domain configuration.

**Error:**
```
Error: Invalid src prop (https://example.com/image.jpg) on `next/image`,
hostname "example.com" is not configured under images in your `next.config.js`
```

**CRA (no restrictions):**

```tsx
<img src="https://any-domain.com/image.jpg" alt="Image" />
```

**Next.js (requires configuration):**

```tsx
import Image from 'next/image'

// This will error without configuration
<Image src="https://example.com/image.jpg" width={400} height={300} alt="Image" />
```

**Solution - Configure domains:**

```js
// next.config.js
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'example.com',
      },
      {
        protocol: 'https',
        hostname: '**.cloudinary.com', // Wildcard subdomain
      },
      {
        protocol: 'https',
        hostname: 'images.unsplash.com',
      },
    ],
  },
}
```

**Common services to configure:**

```js
images: {
  remotePatterns: [
    // AWS S3
    { protocol: 'https', hostname: '**.s3.amazonaws.com' },
    // Cloudinary
    { protocol: 'https', hostname: 'res.cloudinary.com' },
    // Unsplash
    { protocol: 'https', hostname: 'images.unsplash.com' },
    // Imgix
    { protocol: 'https', hostname: '**.imgix.net' },
    // GitHub avatars
    { protocol: 'https', hostname: 'avatars.githubusercontent.com' },
    // Gravatar
    { protocol: 'https', hostname: '**.gravatar.com' },
  ],
}
```

**Fallback - Use unoptimized:**

```tsx
// Skip optimization for problematic images
<Image
  src="https://unknown-domain.com/image.jpg"
  unoptimized
  width={400}
  height={300}
  alt="Image"
/>
```

**Or use regular img tag:**

```tsx
// eslint-disable-next-line @next/next/no-img-element
<img src="https://any-domain.com/image.jpg" alt="Image" />
```
