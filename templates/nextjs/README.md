# Next.js Best Practices

Production-ready guidelines for Next.js 14+ App Router applications.

## Overview

This skill provides comprehensive best practices for building performant Next.js applications using:
- **App Router** - File-based routing with layouts and nested routes
- **Server Components** - Default server-side rendering
- **Server Actions** - Type-safe mutations without API routes
- **Advanced Caching** - Multiple caching strategies
- **Performance Optimization** - Bundle size, async patterns, rendering

## Categories

### 🔴 Critical Priority
- **Async Optimization** - Eliminate waterfalls, parallel fetching
- **Bundle Size** - Dynamic imports, tree shaking, code splitting

### 🟠 High Priority
- **Server Performance** - Caching, parallel data, authentication
- **Architecture** - Component composition, compound components

### 🟡 Medium Priority
- **Client Optimization** - Request deduplication, event listeners
- **Re-render Optimization** - Memoization, dependency management
- **Rendering Performance** - Hydration, content visibility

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

- `async-parallel.md` - Parallel data fetching with Promise.all()
- `bundle-dynamic-imports.md` - Code splitting with next/dynamic
- `server-cache-react.md` - Request deduplication with React.cache()
- `architecture-compound-components.md` - Flexible component APIs

## Contributing

To add a new rule:
1. Copy `rules/_template.md`
2. Follow the naming convention: `{prefix}-{description}.md`
3. Include code examples and references
4. Update `metadata.json` stats

## License

MIT
