---
title: Create and Configure next.config.js
impact: CRITICAL
impactDescription: Configures Next.js behavior
tags: setup, config, next-config
---

## Create and Configure next.config.js

CRA uses `react-scripts` with limited configuration (via `craco` or ejecting). Next.js uses `next.config.js` for all configuration.

**CRA Configuration (before):**

```js
// craco.config.js or ejected webpack.config.js
module.exports = {
  webpack: {
    alias: {
      '@': './src'
    }
  }
}
```

**Next.js Configuration (after):**

```js
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Enable React Strict Mode (CRA default)
  reactStrictMode: true,

  // Configure image domains for next/image
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'example.com',
      },
    ],
  },

  // Redirects (replaces react-router redirects)
  async redirects() {
    return [
      {
        source: '/old-path',
        destination: '/new-path',
        permanent: true,
      },
    ]
  },

  // Environment variables exposed to browser
  env: {
    CUSTOM_VAR: process.env.CUSTOM_VAR,
  },
}

module.exports = nextConfig
```

**TypeScript Configuration (next.config.ts):**

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  reactStrictMode: true,
}

export default nextConfig
```

Path aliases are configured in `tsconfig.json` instead of webpack config.
