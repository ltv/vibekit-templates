# React Best Practices

Production-ready guidelines for React applications (compatible with React 18+).

## Overview

This skill provides comprehensive best practices for building performant React applications using:
- **Hooks** - Modern state management and side effects
- **Component Composition** - Flexible and maintainable component architecture
- **Performance Optimization** - Memoization, async patterns, rendering
- **Advanced Patterns** - Compound components, refs, event handlers

## Categories

### 🔴 Critical Priority
- **Async Optimization** - Eliminate waterfalls, parallel fetching
- **Component Architecture** - Avoid boolean props, use composition

### 🟠 High Priority
- **Performance** - Memoization, re-render optimization
- **Async Patterns** - Promise.all, dependency parallelization

### 🟡 Medium Priority
- **Advanced Hooks** - useEffectEvent, refs, initialization
- **Code Organization** - Compound components, flexible APIs

## Quick Start

1. Read `SKILL.md` for overview
2. Browse `rules/` for specific patterns
3. Check `hooks/` and `skills/` for reusable utilities

## Rule Format

Each rule follows this structure:
- **Title** - Clear, descriptive name
- **Impact** - CRITICAL, HIGH, MEDIUM, or LOW
- **Incorrect** - Anti-pattern example
- **Correct** - Best practice example
- **Why** - Performance/maintainability explanation
- **Reference** - Official documentation link

## Example Rules

- `async-parallel.md` - Parallel operations with Promise.all()
- `rerender-memo.md` - Memoization patterns
- `architecture-compound-components.md` - Flexible component APIs
- `advanced-event-handler-refs.md` - Stable event subscriptions

## Compatibility

These rules are framework-agnostic and work with:
- React (Create React App, Vite)
- Next.js (uses these as base + Next.js-specific rules)
- Remix
- Any React-based framework

## License

MIT
