# Next.js Best Practices

Production-ready guidelines for Next.js 14+ App Router applications.

## Overview

This skill provides **Next.js-specific** best practices. For general React patterns (hooks, composition, memoization), see `../react/`.

Next.js-specific patterns covered:
- **App Router** - File-based routing with layouts and nested routes
- **Server Components** - Default server-side rendering
- **Server Actions** - Type-safe mutations without API routes
- **Advanced Caching** - Multiple caching strategies
- **next/dynamic** - Code splitting for Next.js
- **API Routes** - Next.js server endpoints

## Categories

### 🔴 Critical Priority
- **Server Components** - Server/Client boundary optimization
- **Data Fetching** - Parallel fetching in Server Components
- **Bundle Size** - next/dynamic for code splitting

### 🟠 High Priority
- **Caching** - React.cache(), request deduplication
- **API Routes** - Waterfall prevention in server endpoints

### 🟡 Medium Priority
- **Client Boundaries** - Minimize client-side JavaScript
- **Rendering** - Server vs Client Component patterns

## Quick Start

1. Read `SKILL.md` for overview
2. Browse `rules/` for specific patterns
3. Use `_template.md` to create new rules

## Rule Format

Each rule follows this structure:
- **Title** - Clear, descriptive name
- **Impact** - CRITICAL, HIGH, MEDIUM, or LOW
- **Incorrect** - Anti-pattern example
- **Correct** - Best practice example
- **Why** - Performance/maintainability explanation
- **Reference** - Official documentation link

## Example Rules

- `async-parallel-fetching.md` - Parallel data fetching in Server Components
- `bundle-dynamic-imports.md` - Code splitting with next/dynamic
- `server-cache-react.md` - Request deduplication with React.cache()
- `server-component-patterns.md` - Server vs Client Component patterns
- `async-api-routes.md` - Waterfall prevention in API routes
- `client-boundary-optimization.md` - Minimize client-side JavaScript

## Related Templates

- **`../react/`** - General React patterns (hooks, composition, memoization, async)
- Use React templates for framework-agnostic patterns
- Use Next.js templates for Next.js-specific features

## Contributing

To add a new rule:
1. Copy `rules/_template.md`
2. Follow the naming convention: `{prefix}-{description}.md`
3. Include code examples and references
4. Update `metadata.json` stats

## License

MIT
