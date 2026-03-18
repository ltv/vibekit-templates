---
title: Client Boundary Optimization
description: Push "use client" boundaries down to leaf components
tech_tag: nextjs
ide_target: all
category: rule
sort_order: 30
---

# Client Boundary Optimization

**Impact: MEDIUM**

Keep Server Components as much as possible by pushing `"use client"` to the smallest components that need interactivity.

## Incorrect (Entire Page is Client)

```typescript
// app/dashboard/page.tsx
"use client"  // ❌ Makes everything client-side

import { useState } from 'react'
import { Header } from './Header'
import { Sidebar } from './Sidebar'
import { Content } from './Content'

export default function DashboardPage() {
  const [isOpen, setIsOpen] = useState(false)
  
  return (
    <>
      <Header />
      <Sidebar isOpen={isOpen} />
      <Content />
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
    </>
  )
}
```

## Correct (Only Interactive Parts are Client)

```typescript
// app/dashboard/page.tsx
// ✅ Server Component (default)

import { Header } from './Header'          // Server Component
import { Sidebar } from './Sidebar'        // Server Component
import { Content } from './Content'        // Server Component
import { ToggleButton } from './ToggleButton'  // Client Component

export default function DashboardPage() {
  return (
    <>
      <Header />
      <Sidebar />
      <Content />
      <ToggleButton />  {/* Only this is client-side */}
    </>
  )
}
```

```typescript
// components/ToggleButton.tsx
"use client"  // ✅ Isolated to small component

import { useState } from 'react'

export function ToggleButton() {
  const [isOpen, setIsOpen] = useState(false)
  
  return (
    <button onClick={() => setIsOpen(!isOpen)}>
      {isOpen ? 'Close' : 'Open'}
    </button>
  )
}
```

## Why This Matters

- **Bundle Size**: Less JavaScript to download
- **Performance**: Faster initial page load
- **SEO**: More content rendered on server
- **Hydration**: Less work for the browser

## Pattern: Composition

Pass Server Components as children to Client Components:

```typescript
// ClientWrapper.tsx
"use client"

export function ClientWrapper({ children }: { children: React.ReactNode }) {
  const [state, setState] = useState()
  
  return (
    <div onClick={() => setState(...)}>
      {children}  {/* Server Component can be passed here */}
    </div>
  )
}
```

```typescript
// page.tsx (Server Component)
export default function Page() {
  return (
    <ClientWrapper>
      <ServerComponent />  {/* Stays server-rendered */}
    </ClientWrapper>
  )
}
```

## Reference

[Composition Patterns](https://nextjs.org/docs/app/building-your-application/rendering/composition-patterns)
