---
title: TypeScript Decorators Not Needed in React
impact: MEDIUM
impactDescription: Fundamental paradigm shift from decorators to functions
tags: gotchas, decorators, typescript, migration
---

## TypeScript Decorators Not Needed in React

Angular heavily uses TypeScript decorators (@Component, @Injectable, @Input). React/Next.js uses plain functions and doesn't require decorator support.

**Angular Decorators (before):**

```typescript
// Angular relies on decorators for metadata
import {
  Component,
  Input,
  Output,
  EventEmitter,
  Injectable,
  Inject,
  HostListener,
  HostBinding,
  ViewChild,
  ContentChild,
  Directive,
  Pipe,
  NgModule
} from '@angular/core';

@Component({
  selector: 'app-user-card',
  templateUrl: './user-card.component.html',
  styleUrls: ['./user-card.component.scss']
})
export class UserCardComponent {
  @Input() user: User;
  @Input('cardTitle') title: string; // aliased input
  @Output() delete = new EventEmitter<string>();
  @ViewChild('avatar') avatarRef: ElementRef;

  @HostBinding('class.active') isActive = false;

  @HostListener('click', ['$event'])
  onClick(event: MouseEvent) {
    this.isActive = true;
  }
}

@Injectable({ providedIn: 'root' })
export class UserService {
  constructor(
    @Inject(API_TOKEN) private apiUrl: string,
    private http: HttpClient
  ) {}
}

@Directive({ selector: '[appHighlight]' })
export class HighlightDirective {
  @Input() appHighlight: string;
}

@Pipe({ name: 'formatDate' })
export class FormatDatePipe implements PipeTransform {
  transform(value: Date): string {
    return value.toLocaleDateString();
  }
}
```

**React/Next.js Equivalents (after):**

```tsx
// No decorators needed - plain functions

// Component (replaces @Component)
interface UserCardProps {
  user: User;
  title: string; // Just a prop, no alias needed
  onDelete: (id: string) => void;
}

export function UserCard({ user, title, onDelete }: UserCardProps) {
  const avatarRef = useRef<HTMLDivElement>(null);
  const [isActive, setIsActive] = useState(false);

  const handleClick = () => {
    setIsActive(true);
  };

  return (
    <div
      className={isActive ? 'card active' : 'card'}
      onClick={handleClick}
    >
      <div ref={avatarRef}>{user.avatar}</div>
      <h2>{title}</h2>
      <button onClick={() => onDelete(user.id)}>Delete</button>
    </div>
  );
}

// Service (replaces @Injectable)
// Just a module with functions
export async function getUser(id: string): Promise<User> {
  const response = await fetch(`${process.env.API_URL}/users/${id}`);
  return response.json();
}

// Or use a class without decorators
class UserService {
  private apiUrl: string;

  constructor(apiUrl: string) {
    this.apiUrl = apiUrl;
  }

  async getUser(id: string) {
    return fetch(`${this.apiUrl}/users/${id}`).then(r => r.json());
  }
}

export const userService = new UserService(process.env.API_URL);

// Directive (replaces @Directive)
// Use a custom hook or wrapper component
function useHighlight(color: string) {
  const ref = useRef<HTMLElement>(null);

  useEffect(() => {
    if (ref.current) {
      ref.current.style.backgroundColor = color;
    }
  }, [color]);

  return ref;
}

// Pipe (replaces @Pipe)
// Just a function
export function formatDate(value: Date): string {
  return value.toLocaleDateString();
}

// Or in component
<span>{formatDate(user.createdAt)}</span>
```

**tsconfig.json changes:**

```json
// Angular tsconfig.json (with decorators)
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    // ... other options
  }
}

// Next.js tsconfig.json (decorators not needed)
{
  "compilerOptions": {
    // No decorator options needed
    "target": "es5",
    "lib": ["dom", "dom.iterable", "esnext"],
    "jsx": "preserve",
    "strict": true,
    "moduleResolution": "bundler",
    // ... other options
  }
}
```

**Decorator to function mapping:**

| Angular Decorator | React/Next.js Equivalent |
|------------------|-------------------------|
| `@Component()` | Function component |
| `@Input()` | Props interface |
| `@Output()` | Callback props |
| `@Injectable()` | Export functions/class |
| `@ViewChild()` | `useRef()` |
| `@HostListener()` | `onClick`, `onKeyDown`, etc. |
| `@HostBinding()` | Dynamic className |
| `@Directive()` | Custom hook or HOC |
| `@Pipe()` | Utility function |
| `@NgModule()` | Not needed |
| `@Inject()` | Not needed (no DI) |

**Benefits of no decorators:**

1. **Simpler mental model**: Functions are just functions
2. **Better tree shaking**: No decorator metadata
3. **Easier testing**: No TestBed or DI setup
4. **Standard JavaScript**: Works in any JS environment
5. **Better IDE support**: No decorator-specific tooling needed

**Common mistakes to avoid:**

```typescript
// DON'T try to use decorators in React
@observer // MobX decorator - use observer() function instead
class MyComponent extends React.Component {}

// DO use function wrappers
const MyComponent = observer(function MyComponent() {
  return <div>...</div>;
});

// DON'T look for decorator equivalents
// Instead, embrace the functional paradigm
```
