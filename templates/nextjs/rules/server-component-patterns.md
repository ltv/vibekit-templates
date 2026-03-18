---
title: Server Component Patterns
description: Use Server Components by default, Client Components only when needed
tech_tag: nextjs
ide_target: all
category: rule
sort_order: 20
---

# Server Component Patterns

**Impact: HIGH**

Server Components are the default in Next.js 14+. Only use Client Components when you need interactivity.

## Incorrect (Unnecessary Client Component)

```typescript
// components/UserProfile.tsx
"use client"  // ❌ Not needed!

export function UserProfile({ user }: { user: User }) {
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

## Correct (Server Component)

```typescript
// components/UserProfile.tsx
// ✅ No "use client" - Server Component by default

export function UserProfile({ user }: { user: User }) {
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  )
}
```

## When to Use "use client"

Only add `"use client"` when you need:

```typescript
// components/Counter.tsx
"use client"  // ✅ Needed for useState

import { useState } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  )
}
```

## Benefits of Server Components

- Zero JavaScript sent to client
- Direct database access
- Automatic code splitting
- Better SEO

## Client Component Indicators

Use `"use client"` when you need:
- `useState`, `useEffect`, `useContext`
- Event handlers (`onClick`, `onChange`)
- Browser APIs (`window`, `localStorage`)
- Third-party libraries that use hooks

## Reference

[Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
