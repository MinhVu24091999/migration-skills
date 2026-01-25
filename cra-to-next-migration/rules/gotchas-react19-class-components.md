---
title: Fix React 19 Class Component this Binding
impact: CRITICAL
impactDescription: this is undefined in setState callbacks
tags: gotchas, react19, class-components, this-binding
---

## Fix React 19 Class Component this Binding

React 19 changes how `this` is bound in certain callback contexts, causing `this` to be `undefined` in Promise `.then()` handlers and `setState` callbacks within class components.

**Error message:**

```
TypeError: Cannot read properties of undefined (reading 'setState')
TypeError: Cannot read properties of undefined (reading 'props')
```

**Problematic pattern:**

```tsx
class MyComponent extends React.Component {
  handleSubmit = () => {
    fetchData()
      .then(function(response) {
        // ERROR in React 19: 'this' is undefined here
        this.setState({ data: response })
      })
  }

  loadData() {
    this.setState({ loading: true }, function() {
      // ERROR in React 19: 'this' is undefined in setState callback
      this.fetchMore()
    })
  }
}
```

**Solution 1: Use `const self = this` pattern**

```tsx
class MyComponent extends React.Component {
  handleSubmit = () => {
    const self = this // Capture this reference

    fetchData()
      .then(function(response) {
        self.setState({ data: response }) // Use self instead of this
      })
  }

  loadData() {
    const self = this

    this.setState({ loading: true }, function() {
      self.fetchMore()
    })
  }
}
```

**Solution 2: Use arrow functions**

```tsx
class MyComponent extends React.Component {
  handleSubmit = () => {
    fetchData()
      .then((response) => {
        // Arrow function preserves 'this' from enclosing scope
        this.setState({ data: response })
      })
  }

  loadData() {
    this.setState({ loading: true }, () => {
      // Arrow function works correctly
      this.fetchMore()
    })
  }
}
```

**Solution 3: Convert to functional components (Recommended)**

```tsx
function MyComponent() {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(false)

  const handleSubmit = async () => {
    const response = await fetchData()
    setData(response)
  }

  const loadData = () => {
    setLoading(true)
    // No callback needed - use useEffect for side effects
  }

  return <div>...</div>
}
```

**Search patterns for affected code:**

```bash
# Find Promise .then() with function keyword in class components
grep -r "\.then(function" --include="*.tsx" --include="*.ts"

# Find setState with callback function
grep -r "setState.*function(" --include="*.tsx" --include="*.ts"

# Find class components
grep -r "extends React.Component\|extends Component" --include="*.tsx" --include="*.ts"
```

**Migration checklist:**

1. Search for all class components in the codebase
2. Check each for Promise `.then()` handlers using `function` keyword
3. Check for `setState` with callback functions
4. Convert `function` to arrow functions, or use `const self = this`
5. Consider converting heavily-affected components to functional components

**Why this happens:**

React 19 optimizes the rendering pipeline and changes internal binding behaviors. Traditional `function` declarations lose their `this` context in async boundaries, while arrow functions capture `this` lexically from their enclosing scope.
