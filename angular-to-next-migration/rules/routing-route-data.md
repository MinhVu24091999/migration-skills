---
title: Route Data/Resolve to generateMetadata
impact: HIGH
impactDescription: Static route data and metadata
tags: routing, route-data, resolve, metadata
---

## Route Data/Resolve to generateMetadata

Angular uses route `data` property and resolvers for static and dynamic route data. Next.js uses the Metadata API and Server Components.

**Angular Route Data (before):**

```typescript
// app-routing.module.ts
const routes: Routes = [
  {
    path: 'about',
    component: AboutComponent,
    data: {
      title: 'About Us',
      description: 'Learn more about our company',
      breadcrumb: 'About'
    }
  },
  {
    path: 'users/:id',
    component: UserComponent,
    resolve: {
      user: UserResolver
    },
    data: {
      requiresAuth: true
    }
  }
];

// user.resolver.ts
@Injectable({ providedIn: 'root' })
export class UserResolver implements Resolve<User> {
  constructor(private userService: UserService) {}

  resolve(route: ActivatedRouteSnapshot): Observable<User> {
    const userId = route.paramMap.get('id')!;
    return this.userService.getUser(userId);
  }
}

// about.component.ts
@Component({ ... })
export class AboutComponent implements OnInit {
  title: string = '';

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.title = this.route.snapshot.data['title'];
  }
}

// user.component.ts
@Component({ ... })
export class UserComponent implements OnInit {
  user!: User;

  constructor(private route: ActivatedRoute) {}

  ngOnInit(): void {
    this.user = this.route.snapshot.data['user'];
  }
}
```

**Next.js Metadata and Server Components (after):**

**Static metadata:**

```tsx
// app/about/page.tsx
import { Metadata } from 'next'

// Static metadata
export const metadata: Metadata = {
  title: 'About Us',
  description: 'Learn more about our company',
}

export default function AboutPage() {
  return <h1>About Us</h1>
}
```

**Dynamic metadata (replaces resolver + data):**

```tsx
// app/users/[id]/page.tsx
import { Metadata } from 'next'
import { getUser } from '@/lib/user-service'

interface Props {
  params: Promise<{ id: string }>
}

// Dynamic metadata generation
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { id } = await params
  const user = await getUser(id)

  return {
    title: `${user.name} - Profile`,
    description: `View ${user.name}'s profile`,
    openGraph: {
      title: user.name,
      images: [user.avatar],
    },
  }
}

// Server Component (replaces resolver)
export default async function UserPage({ params }: Props) {
  const { id } = await params
  const user = await getUser(id)  // Data fetched directly

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

**Custom route data pattern:**

```tsx
// If you need custom data per route (like breadcrumbs)
// Create a configuration object

// lib/route-config.ts
export const routeConfig = {
  '/about': {
    breadcrumb: 'About',
    requiresAuth: false,
  },
  '/dashboard': {
    breadcrumb: 'Dashboard',
    requiresAuth: true,
  },
}

// components/Breadcrumb.tsx
'use client'

import { usePathname } from 'next/navigation'
import { routeConfig } from '@/lib/route-config'

export function Breadcrumb() {
  const pathname = usePathname()
  const config = routeConfig[pathname]

  return <nav>{config?.breadcrumb || 'Home'}</nav>
}
```

**Mapping:**

| Angular | Next.js |
|---------|---------|
| `data: { title: '...' }` | `export const metadata` |
| `resolve: { user: Resolver }` | Direct fetch in Server Component |
| `route.snapshot.data['x']` | Fetch result or metadata |
| Dynamic resolver | `generateMetadata()` function |
| `Resolve<T>` interface | `async function` |
