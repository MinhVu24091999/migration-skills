---
title: Dependency Injection Doesn't Exist in React
impact: CRITICAL
impactDescription: Core architectural pattern must be completely rethought
tags: gotchas, dependency-injection, architecture, migration
---

## Dependency Injection Doesn't Exist in React

Angular's hierarchical dependency injection system is a core feature. React has no built-in DI - you use imports, props, Context, or composition instead.

**Angular DI (before):**

```typescript
// Angular DI system
@Injectable({ providedIn: 'root' })
export class LoggerService {
  log(message: string) {
    console.log(message);
  }
}

@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    private http: HttpClient,
    private logger: LoggerService,
    @Inject(API_URL) private apiUrl: string,
    @Optional() private analytics?: AnalyticsService
  ) {}

  getUsers() {
    this.logger.log('Fetching users');
    return this.http.get(`${this.apiUrl}/users`);
  }
}

@Component({
  selector: 'app-user-list',
  template: `...`,
  providers: [
    // Component-level provider (new instance)
    { provide: CacheService, useClass: LocalCacheService }
  ]
})
export class UserListComponent {
  constructor(
    private userService: UserService,
    private cache: CacheService
  ) {}
}

// Module providers
@NgModule({
  providers: [
    { provide: API_URL, useValue: 'https://api.example.com' },
    { provide: AuthService, useClass: MockAuthService },
    { provide: LoggerService, useFactory: loggerFactory, deps: [ConfigService] }
  ]
})
export class AppModule {}
```

**React alternatives (after):**

**1. Direct imports (most common):**

```typescript
// lib/logger.ts
export function log(message: string) {
  console.log(message);
}

// lib/user-service.ts
import { log } from './logger';

export async function getUsers() {
  log('Fetching users');
  const response = await fetch(`${process.env.API_URL}/users`);
  return response.json();
}

// components/UserList.tsx
import { getUsers } from '@/lib/user-service';

export async function UserList() {
  const users = await getUsers();
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

**2. Props for flexibility:**

```tsx
// Components receive dependencies through props
interface UserListProps {
  fetchUsers: () => Promise<User[]>;
  logger?: (msg: string) => void;
}

export function UserList({ fetchUsers, logger = console.log }: UserListProps) {
  const [users, setUsers] = useState<User[]>([]);

  useEffect(() => {
    logger('Loading users');
    fetchUsers().then(setUsers);
  }, [fetchUsers, logger]);

  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}

// Usage
<UserList
  fetchUsers={api.getUsers}
  logger={customLogger.log}
/>
```

**3. React Context for shared state:**

```tsx
// contexts/AuthContext.tsx
interface AuthContextType {
  user: User | null;
  login: (credentials: Credentials) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);

  const login = async (credentials: Credentials) => {
    const user = await authService.login(credentials);
    setUser(user);
  };

  const logout = () => {
    authService.logout();
    setUser(null);
  };

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}

// Usage in component
function UserProfile() {
  const { user, logout } = useAuth();
  return <div>{user?.name} <button onClick={logout}>Logout</button></div>;
}
```

**4. Factory functions for configuration:**

```typescript
// lib/api-client.ts
export function createApiClient(config: { baseUrl: string; token?: string }) {
  return {
    async get<T>(path: string): Promise<T> {
      const response = await fetch(`${config.baseUrl}${path}`, {
        headers: config.token ? { Authorization: `Bearer ${config.token}` } : {},
      });
      return response.json();
    },
    // ... other methods
  };
}

// Initialize once
export const api = createApiClient({
  baseUrl: process.env.API_URL!,
  token: typeof window !== 'undefined' ? localStorage.getItem('token') : undefined,
});
```

**DI concept mapping:**

| Angular DI Concept | React Alternative |
|-------------------|------------------|
| `@Injectable()` | Export functions/objects |
| `providedIn: 'root'` | Module-level export (singleton) |
| Constructor injection | Props or direct imports |
| `@Inject(TOKEN)` | Environment variables or Context |
| `@Optional()` | Optional props with defaults |
| Component providers | Props or local state |
| Hierarchical injectors | Nested Context providers |
| `useClass` | Different import |
| `useFactory` | Factory function |
| `useValue` | Direct value or env var |

**Testing without DI:**

```typescript
// Angular - swap providers in TestBed
TestBed.configureTestingModule({
  providers: [
    { provide: UserService, useClass: MockUserService }
  ]
});

// React - mock modules with Jest
jest.mock('@/lib/user-service', () => ({
  getUsers: jest.fn().mockResolvedValue([{ id: 1, name: 'Test' }])
}));

// Or pass mocks as props
render(<UserList fetchUsers={mockFetchUsers} />);
```

**When you need DI-like patterns:**

Consider libraries like:
- **InversifyJS**: Full DI container
- **TSyringe**: Lightweight DI
- **Awilix**: Lifetime scoped DI

But usually, simple patterns suffice in React applications.
