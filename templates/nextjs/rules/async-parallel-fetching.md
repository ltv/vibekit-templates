---
title: Parallel Data Fetching
description: Use Promise.all() for independent data fetching operations
tech_tag: nextjs
ide_target: all
category: rule
sort_order: 10
---

# Parallel Data Fetching

**Impact: CRITICAL**

Always fetch independent data in parallel using `Promise.all()` to avoid sequential waterfalls.

## Incorrect (Sequential - Slow)

```typescript
// app/dashboard/page.tsx
export default async function DashboardPage() {
  const user = await fetchUser()        // 200ms
  const posts = await fetchPosts()      // 300ms
  const comments = await fetchComments() // 250ms
  
  // Total: 750ms (sequential)
  return <Dashboard user={user} posts={posts} comments={comments} />
}
```

## Correct (Parallel - Fast)

```typescript
// app/dashboard/page.tsx
export default async function DashboardPage() {
  const [user, posts, comments] = await Promise.all([
    fetchUser(),        // All run in parallel
    fetchPosts(),
    fetchComments()
  ])
  
  // Total: 300ms (longest request)
  return <Dashboard user={user} posts={posts} comments={comments} />
}
```

## Why This Matters

- **Performance**: Reduces page load time by 2-3x
- **User Experience**: Faster initial page render
- **Server Efficiency**: Better resource utilization

## When to Use

- Multiple independent API calls
- Data from different sources
- No dependencies between requests

## Reference

[Next.js Data Fetching](https://nextjs.org/docs/app/building-your-application/data-fetching/fetching-caching-and-revalidating)
