# Next.js App Router Rules

## Server vs Client Components
- Default to Server Components.
- Add `"use client"` only for interactivity, browser APIs, or React hooks.
- Data fetching in Server Components via `fetch()` with `cache` option.

## File Conventions
- `page.tsx` — route entry point
- `layout.tsx` — shared UI wrapper
- `loading.tsx` — streaming skeleton
- `error.tsx` — error boundary
- `not-found.tsx` — 404 UI

## Performance
- Use `next/image` for all images.
- Dynamic imports for heavy client components: `const Comp = dynamic(() => import(...))`
- Avoid large client bundles — keep client components small.
