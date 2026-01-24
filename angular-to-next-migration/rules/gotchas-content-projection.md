---
title: Content Projection Differences
impact: MEDIUM
impactDescription: Component composition patterns differ
tags: gotchas, content-projection, children, slots
---

## Content Projection Differences

Angular uses ng-content with selectors for content projection. React uses children prop and named props for composition.

**Angular Content Projection (before):**

```typescript
// Angular - Single slot projection
@Component({
  selector: 'app-card',
  template: `
    <div class="card">
      <ng-content></ng-content>
    </div>
  `
})
export class CardComponent {}

// Usage
// <app-card>
//   <h2>Title</h2>
//   <p>Content</p>
// </app-card>

// Angular - Multi-slot projection with selectors
@Component({
  selector: 'app-dialog',
  template: `
    <div class="dialog">
      <header class="dialog-header">
        <ng-content select="[dialog-header]"></ng-content>
      </header>
      <div class="dialog-body">
        <ng-content select="[dialog-body]"></ng-content>
      </div>
      <footer class="dialog-footer">
        <ng-content select="[dialog-footer]"></ng-content>
      </footer>
      <!-- Default slot for unmatched content -->
      <ng-content></ng-content>
    </div>
  `
})
export class DialogComponent {}

// Usage
// <app-dialog>
//   <div dialog-header>Dialog Title</div>
//   <div dialog-body>Main content here</div>
//   <div dialog-footer>
//     <button>Cancel</button>
//     <button>Save</button>
//   </div>
// </app-dialog>

// Angular - Conditional projection
@Component({
  selector: 'app-expandable',
  template: `
    <div class="header" (click)="toggle()">
      <ng-content select="[header]"></ng-content>
    </div>
    <div class="body" *ngIf="expanded">
      <ng-content select="[body]"></ng-content>
    </div>
  `
})
export class ExpandableComponent {
  expanded = false;
  toggle() { this.expanded = !this.expanded; }
}
```

**React Children and Props (after):**

```tsx
// React - Single children prop (default slot)
interface CardProps {
  children: React.ReactNode;
}

function Card({ children }: CardProps) {
  return <div className="card">{children}</div>;
}

// Usage
<Card>
  <h2>Title</h2>
  <p>Content</p>
</Card>

// React - Named slots via props
interface DialogProps {
  header: React.ReactNode;
  body: React.ReactNode;
  footer: React.ReactNode;
  children?: React.ReactNode; // Optional default slot
}

function Dialog({ header, body, footer, children }: DialogProps) {
  return (
    <div className="dialog">
      <header className="dialog-header">{header}</header>
      <div className="dialog-body">{body}</div>
      <footer className="dialog-footer">{footer}</footer>
      {children}
    </div>
  );
}

// Usage
<Dialog
  header={<span>Dialog Title</span>}
  body={<p>Main content here</p>}
  footer={
    <>
      <button>Cancel</button>
      <button>Save</button>
    </>
  }
/>

// React - Conditional rendering of children
interface ExpandableProps {
  header: React.ReactNode;
  children: React.ReactNode;
}

function Expandable({ header, children }: ExpandableProps) {
  const [expanded, setExpanded] = useState(false);

  return (
    <div>
      <div className="header" onClick={() => setExpanded(!expanded)}>
        {header}
      </div>
      {expanded && <div className="body">{children}</div>}
    </div>
  );
}

// Usage
<Expandable header={<span>Click to expand</span>}>
  <p>Hidden content</p>
</Expandable>
```

**Compound component pattern:**

```tsx
// React - Compound components (similar to ng-content with components)
interface TabsContextType {
  activeTab: string;
  setActiveTab: (tab: string) => void;
}

const TabsContext = createContext<TabsContextType | null>(null);

function Tabs({ children, defaultTab }: { children: React.ReactNode; defaultTab: string }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function TabList({ children }: { children: React.ReactNode }) {
  return <div className="tab-list">{children}</div>;
}

function Tab({ id, children }: { id: string; children: React.ReactNode }) {
  const context = useContext(TabsContext);
  if (!context) throw new Error('Tab must be used within Tabs');

  return (
    <button
      className={context.activeTab === id ? 'active' : ''}
      onClick={() => context.setActiveTab(id)}
    >
      {children}
    </button>
  );
}

function TabPanels({ children }: { children: React.ReactNode }) {
  return <div className="tab-panels">{children}</div>;
}

function TabPanel({ id, children }: { id: string; children: React.ReactNode }) {
  const context = useContext(TabsContext);
  if (!context) throw new Error('TabPanel must be used within Tabs');

  if (context.activeTab !== id) return null;
  return <div className="tab-panel">{children}</div>;
}

// Attach sub-components
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panels = TabPanels;
Tabs.Panel = TabPanel;

// Usage
<Tabs defaultTab="tab1">
  <Tabs.List>
    <Tabs.Tab id="tab1">First Tab</Tabs.Tab>
    <Tabs.Tab id="tab2">Second Tab</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panels>
    <Tabs.Panel id="tab1">First panel content</Tabs.Panel>
    <Tabs.Panel id="tab2">Second panel content</Tabs.Panel>
  </Tabs.Panels>
</Tabs>
```

**Render props pattern:**

```tsx
// React - Render props for more control
interface ListProps<T> {
  items: T[];
  renderItem: (item: T, index: number) => React.ReactNode;
  renderEmpty?: () => React.ReactNode;
}

function List<T>({ items, renderItem, renderEmpty }: ListProps<T>) {
  if (items.length === 0) {
    return <>{renderEmpty?.() ?? <div>No items</div>}</>;
  }

  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{renderItem(item, index)}</li>
      ))}
    </ul>
  );
}

// Usage
<List
  items={users}
  renderItem={(user) => <UserCard user={user} />}
  renderEmpty={() => <EmptyState message="No users found" />}
/>
```

**Comparison:**

| Angular ng-content | React |
|-------------------|-------|
| `<ng-content>` | `{children}` |
| `select="[attr]"` | Named props |
| `select=".class"` | Named props |
| `select="element"` | Compound components |
| `ngProjectAs` | Not needed |
| `@ContentChild` | Render props or context |
| `@ContentChildren` | Children manipulation |
