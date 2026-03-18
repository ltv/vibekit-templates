---
title: Feature Development Workflow
description: Step-by-step process for developing new features in Next.js
tech_tag: nextjs
ide_target: all
category: workflow
sort_order: 10
---

# Feature Development Workflow

Complete workflow for adding new features to a Next.js application.

## 1. Planning

**Before writing code:**

- [ ] Define feature requirements
- [ ] Create user stories
- [ ] Design API contracts
- [ ] Plan component structure
- [ ] Identify Server vs Client Components

**Questions to answer:**
- Does this need interactivity? (Client Component)
- Can this be static? (Server Component)
- What data needs to be fetched?
- What are the error states?

## 2. Setup

**Create feature branch:**

```bash
git checkout -b feature/user-profile
```

**Create folder structure:**

```
app/
└── profile/
    ├── page.tsx           # Main page (Server Component)
    ├── loading.tsx        # Loading UI
    ├── error.tsx          # Error boundary
    └── components/
        ├── ProfileHeader.tsx
        ├── ProfileForm.tsx    # Client Component
        └── ProfileStats.tsx
```

## 3. Implementation

**Step 1: Create Server Component page**

```typescript
// app/profile/page.tsx
import { ProfileHeader } from './components/ProfileHeader'
import { ProfileForm } from './components/ProfileForm'
import { getUser } from '@/lib/api'

export default async function ProfilePage() {
  const user = await getUser()
  
  return (
    <div>
      <ProfileHeader user={user} />
      <ProfileForm user={user} />
    </div>
  )
}
```

**Step 2: Add loading state**

```typescript
// app/profile/loading.tsx
export default function Loading() {
  return <div>Loading profile...</div>
}
```

**Step 3: Add error boundary**

```typescript
// app/profile/error.tsx
"use client"

export default function Error({
  error,
  reset,
}: {
  error: Error
  reset: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

**Step 4: Implement components**

Server Component (no "use client"):
```typescript
// components/ProfileHeader.tsx
export function ProfileHeader({ user }: { user: User }) {
  return <h1>{user.name}</h1>
}
```

Client Component (with "use client"):
```typescript
// components/ProfileForm.tsx
"use client"

import { useState } from 'react'

export function ProfileForm({ user }: { user: User }) {
  const [name, setName] = useState(user.name)
  
  return (
    <form>
      <input value={name} onChange={(e) => setName(e.target.value)} />
      <button>Save</button>
    </form>
  )
}
```

## 4. Testing

**Run tests:**

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Type check
npm run typecheck
```

**Manual testing checklist:**
- [ ] Feature works as expected
- [ ] Loading states display correctly
- [ ] Error states handled gracefully
- [ ] Mobile responsive
- [ ] Accessibility (keyboard navigation, screen readers)

## 5. Code Review

**Before creating PR:**

- [ ] Run linter: `npm run lint`
- [ ] Format code: `npm run format`
- [ ] Update tests
- [ ] Add documentation
- [ ] Check bundle size impact

**Create Pull Request:**

```bash
git add .
git commit -m "feat: add user profile page"
git push origin feature/user-profile
```

**PR checklist:**
- [ ] Clear description
- [ ] Screenshots/videos
- [ ] Link to issue/ticket
- [ ] Tests passing
- [ ] No console errors

## 6. Deployment

**After PR approval:**

```bash
git checkout main
git pull origin main
git merge feature/user-profile
git push origin main
```

**Monitor deployment:**
- [ ] Check Vercel/deployment logs
- [ ] Verify in production
- [ ] Monitor error tracking (Sentry)
- [ ] Check performance metrics

## 7. Post-Deployment

**Final checks:**
- [ ] Feature works in production
- [ ] No performance regressions
- [ ] Analytics tracking working
- [ ] Update documentation

**Clean up:**

```bash
git branch -d feature/user-profile
git push origin --delete feature/user-profile
```

## Tips

- Start with Server Components
- Add "use client" only when needed
- Use loading.tsx for instant loading states
- Use error.tsx for error boundaries
- Test on mobile devices
- Check Core Web Vitals

## Reference

- [Next.js Routing](https://nextjs.org/docs/app/building-your-application/routing)
- [Loading UI](https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming)
- [Error Handling](https://nextjs.org/docs/app/building-your-application/routing/error-handling)
