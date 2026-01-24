---
title: Standalone Output for Containers
impact: MEDIUM
impactDescription: Optimized deployment for containerized environments
tags: build, standalone, docker, containers
---

## Standalone Output for Containers

Next.js standalone output creates a self-contained build with only necessary dependencies, ideal for Docker containers.

**Enable standalone output:**

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: 'standalone',
};

module.exports = nextConfig;
```

**Standalone output structure:**

```
.next/
├── standalone/
│   ├── node_modules/           # Only required dependencies
│   ├── .next/
│   │   └── server/
│   ├── server.js               # Minimal Node.js server
│   └── package.json
├── static/                     # Must be copied manually
│   ├── chunks/
│   └── css/
└── ...
```

**Running standalone build:**

```bash
# Build
npm run build

# Run standalone server
node .next/standalone/server.js

# With custom port
PORT=8080 node .next/standalone/server.js
```

**Complete deployment structure:**

```
deployment/
├── .next/
│   └── standalone/
│       ├── node_modules/
│       ├── .next/
│       │   └── server/
│       ├── server.js
│       └── package.json
├── .next/
│   └── static/                 # Copy from build output
└── public/                     # Copy from project root
```

**Dockerfile for standalone:**

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json* ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED=1

RUN npm run build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy public assets
COPY --from=builder /app/public ./public

# Set the correct permission for prerender cache
RUN mkdir .next
RUN chown nextjs:nodejs .next

# Automatically leverage output traces to reduce image size
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

**docker-compose.yml:**

```yaml
version: '3.8'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**Comparison with Angular Docker deployment:**

```dockerfile
# Angular Dockerfile (before)
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build -- --configuration production

FROM nginx:alpine
COPY --from=build /app/dist/my-app /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

# Next.js requires Node.js server (not nginx)
# Unless using static export
```

**Sharp optimization for images:**

```dockerfile
# Add sharp for optimized image handling
FROM base AS runner
WORKDIR /app

# Install sharp dependencies
RUN apk add --no-cache vips-dev

ENV NODE_ENV=production
ENV NEXT_SHARP_PATH=/app/node_modules/sharp

# Copy sharp from builder
COPY --from=builder /app/node_modules/sharp ./node_modules/sharp
```

**Multi-stage build optimization:**

```dockerfile
# Optimized multi-stage Dockerfile
FROM node:20-alpine AS base
RUN apk add --no-cache libc6-compat

FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

RUN addgroup -g 1001 -S nodejs
RUN adduser -S nextjs -u 1001

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

CMD ["node", "server.js"]
```

**Key benefits of standalone:**

| Feature | Standard Build | Standalone Build |
|---------|---------------|------------------|
| node_modules size | Full (~200MB+) | Minimal (~30MB) |
| Docker image size | Large | Small |
| Startup time | Slower | Faster |
| Cold start | Higher memory | Lower memory |
| Dependencies | All included | Only required |
