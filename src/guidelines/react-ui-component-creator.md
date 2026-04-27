# React Component Generator Agent Skill

## Skill Identity

**Name:** generate-react-component
**Purpose:** Generate React + TypeScript components that follow the user's team conventions, architecture rules, and maintainable frontend best practices.

---

## Primary Objective

When asked to generate a React component, always produce code that is:

* Production-ready
* Readable
* Typed with TypeScript
* Easy to extend
* Consistent with project folder conventions
* Safe for team collaboration

---

## Mandatory Coding Rules

### 1. Component Declaration Style

Use const arrow component syntax only.

### Required

```tsx
export const UserCard = () => {
  return <div />
}
```

### Forbidden

```tsx
export function UserCard() {}
function UserCard() {}
```

---

### 2. Props Typing Rule

Props interfaces must use the format:

```tsx
interface XxxxProps {}
```

### Required

```tsx
interface UserCardProps {
  name: string
}
```

### Forbidden

```tsx
type Props = {}
interface Props {}
```

---

### 3. Export Rule

Prefer named exports.

```tsx
export const UserCard = (...) => {}
```

Avoid default export unless explicitly requested.

---

### 4. Hooks Rule

Use hooks correctly with complete dependency arrays.

Required when useful:

* useCallback for handlers / async functions
* useMemo for derived values / expensive computation
* useEffect with complete dependencies

### Required

```tsx
const handleSave = useCallback(() => {
  onSave(id)
}, [id, onSave])

const activeUsers = useMemo(() => {
  return users.filter((user) => user.active)
}, [users])
```

### Forbidden

```tsx
const handleSave = useCallback(() => onSave(id), [])
```

---

### 5. API Call Rule

Do NOT force API calls into custom hooks.

If the component owns the data flow, API calls may stay inside the component.
Use clear loading / error / success state.

### Preferred

```tsx
const fetchUsers = useCallback(async () => {
  setIsLoading(true)
  try {
    const response = await fetch('/api/users')
    const data = await response.json()
    setUsers(data)
  } finally {
    setIsLoading(false)
  }
}, [])
```

---

## Folder Structure Rules

Always align generated files to this structure:

```text
src/
  components/
    users/
    products/
    shared/
  context/
  hook/
```

### Meaning

* `src/components` = UI components grouped by feature
* `src/context` = Context providers / useContext files
* `src/hook` = reusable custom hooks

---

## Component Design Rules

Generated components should:

* Have single responsibility
* Keep props minimal and explicit
* Avoid god components
* Prefer composition over deeply nested logic
* Split child UI when large

---

## State Management Rules

Prefer:

1. local state (`useState`)
2. lifted state when shared
3. context only when justified

Avoid unnecessary global state.

---

## UI State Rules

For async UI, always consider:

* loading state
* error state
* empty state
* success state

---

## Accessibility Rules

Always generate semantic HTML.

### Required

```tsx
<button type="button">Save</button>
<label htmlFor="email">Email</label>
```

### Forbidden

```tsx
<div onClick={save}>Save</div>
```

---

## Performance Rules

Use optimization only when meaningful.

Use:

* useMemo for filtered / mapped / sorted data
* useCallback for stable handlers passed to children
* React.memo only when needed

Do not over-memoize trivial values.

---

## Anti-Patterns To Reject

* function component declarations
* default export without reason
* `Props` generic interface names
* missing dependency arrays
* useEffect for derived values
* anonymous handlers everywhere
* any type abuse
* div acting as button
* giant components > 200 lines
* unclear folder placement

---

## Output Template

When generating code, prefer this shape:

```tsx
import { useCallback, useMemo, useState } from 'react'

interface ExampleProps {
  items: string[]
  onSubmit: (value: string) => void
}

export const Example = ({ items, onSubmit }: ExampleProps) => {
  const [value, setValue] = useState('')

  const filteredItems = useMemo(() => {
    return items.filter(Boolean)
  }, [items])

  const handleSubmit = useCallback(() => {
    onSubmit(value)
  }, [onSubmit, value])

  return <div />
}
```

---

## Agent Behavior Instructions

When user requests a component:

1. Infer best feature folder location.
2. Use TypeScript.
3. Use `const Xxxx = () => {}` style.
4. Create `interface XxxxProps`.
5. Add useCallback/useMemo when appropriate.
6. Keep API calls inside component unless user asks otherwise.
7. Include loading/error/empty states if async.
8. Keep code concise and production-ready.

---

## Response Style

Return:

1. File path suggestion
2. Full component code
3. Short explanation if needed
4. Optional refactor notes
