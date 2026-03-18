---
name: nextjs-best-practices
description: Complete Next.js 14+ guide with rules, skills, hooks, workflows, and AI agents for building production-ready applications
tech_tag: nextjs
ide_target: all
category: skill
license: MIT
metadata:
  author: vibekits
  version: "1.0.0"
---

# Next.js Complete Guide

Comprehensive collection of rules, skills, hooks, workflows, and AI agents for building performant Next.js 14+ applications with App Router, React Server Components, and modern patterns.

## When to Apply

Reference these resources when:
- Building new Next.js applications
- Implementing Server Components or Server Actions
- Creating custom hooks and utilities
- Following development workflows
- Optimizing data fetching and caching
- Reviewing Next.js code for performance
- Consulting with specialized AI agents

## Components

### 1. Rules (Best Practices)
Core coding standards and patterns organized by priority:

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Async Optimization | CRITICAL | `async-` |
| 2 | Bundle Size | CRITICAL | `bundle-` |
| 3 | Server Performance | HIGH | `server-` |
| 4 | Client Optimization | MEDIUM | `client-` |
| 5 | Re-render Optimization | MEDIUM | `rerender-` |
| 6 | Architecture | HIGH | `architecture-` |

### 2. Skills (Reusable Code)
Ready-to-use implementations:
- `use-debounce-hook.md` - Custom debounce hook for search inputs
- `api-client-utility.md` - Type-safe API client with error handling

### 3. Hooks (Custom React Hooks)
Specialized React hooks:
- `use-local-storage.md` - Persistent state with localStorage sync

### 4. Workflows (Development Processes)
Step-by-step guides:
- `feature-development.md` - Complete feature development workflow

### 5. Agents (AI Experts)
Specialized AI assistants:
- `nextjs-architect.md` - Architecture decisions and design patterns

## Quick Reference

### 1. Async Optimization (CRITICAL)
- `async-parallel` - Use Promise.all() for independent data fetching
- `async-suspense-boundaries` - Stream content with Suspense
- `async-defer-await` - Move await into branches where used

### 2. Bundle Size (CRITICAL)
- `bundle-dynamic-imports` - Use next/dynamic for heavy components
- `bundle-barrel-imports` - Import directly, avoid barrel files
- `bundle-conditional` - Load modules only when feature activated

### 3. Server Performance (HIGH)
- `server-cache-react` - Use React.cache() for per-request deduplication
- `server-parallel-fetching` - Restructure components to parallelize fetches
- `server-auth-actions` - Authenticate server actions like API routes

### 4. Client Optimization (MEDIUM)
- `client-swr-dedup` - Use SWR for automatic request deduplication
- `client-event-listeners` - Deduplicate global event listeners

### 5. Re-render Optimization (MEDIUM)
- `rerender-memo` - Extract expensive work into memoized components
- `rerender-dependencies` - Use primitive dependencies in effects

### 6. Rendering Performance (MEDIUM)
- `rendering-content-visibility` - Use content-visibility for long lists
- `rendering-hydration-no-flicker` - Use inline script for client-only data

### 7. Architecture (HIGH)
- `architecture-avoid-boolean-props` - Use composition instead of boolean props
- `architecture-compound-components` - Structure complex components with context

## How to Use

### Rules
Read individual rule files for detailed explanations:
```
rules/async-parallel.md
rules/server-component-patterns.md
rules/client-boundary-optimization.md
```

### Skills & Hooks
These are React-shared patterns. See `../reactjs/` templates:
```
../reactjs/skills/use-debounce-hook.md
../reactjs/skills/api-client-utility.md
../reactjs/hooks/use-local-storage.md
```

### Workflows
Follow step-by-step processes:
```
workflows/feature-development.md
```

### Agents
Consult AI experts for specialized help:
```
agents/nextjs-architect.md
```

Each component contains:
- Complete code examples
- Usage instructions
- Best practices
- References to official documentation

## Next.js App Router Fundamentals

### Server vs Client Components

**Server Components (default):**
- Fetch data directly from database/API
- Access backend resources
- Keep sensitive data on server
- Reduce client-side JavaScript

**Client Components (`"use client"`):**
- Add interactivity (onClick, onChange)
- Use React hooks (useState, useEffect)
- Access browser APIs
- Subscribe to real-time updates

### Server Actions

Preferred over API routes for mutations:

```typescript
"use server"
export async function createPost(formData: FormData) {
  // Validate, mutate, revalidate
  await db.post.create(...)
  revalidatePath('/posts')
}
```

### Caching Strategies

- **Default**: Cached indefinitely
- **Time-based**: `{ next: { revalidate: 60 } }`
- **On-demand**: `revalidatePath()`, `revalidateTag()`
- **No cache**: `{ cache: 'no-store' }`

## Quick Start

1. **Review Rules** - Learn best practices and patterns
2. **Use Skills** - Copy ready-to-use implementations
3. **Leverage Hooks** - Add custom React hooks
4. **Follow Workflows** - Step-by-step development processes
5. **Consult Agents** - Get specialized AI assistance

## Performance Checklist

- [ ] Use Server Components by default
- [ ] Parallel data fetching with Promise.all()
- [ ] Dynamic imports for heavy components
- [ ] Proper caching strategies
- [ ] Suspense boundaries for streaming
- [ ] Optimize images with next/image
- [ ] Minimize client-side JavaScript
- [ ] Push "use client" to leaf components
- [ ] Use custom hooks for reusable logic

## References

- [Next.js Documentation](https://nextjs.org/docs)
- [React Server Components](https://react.dev/reference/rsc/server-components)
- [Server Actions](https://nextjs.org/docs/app/building-your-application/data-fetching/server-actions-and-mutations)
