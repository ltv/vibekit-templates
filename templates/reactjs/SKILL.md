# React Best Practices Skill

## Description

Comprehensive React patterns and best practices for building performant, maintainable applications.

## What This Skill Covers

### Component Architecture
- **Compound Components** - Flexible composition without prop drilling
- **Avoid Boolean Props** - Prevent exponential complexity
- **Component Composition** - Clean, maintainable component APIs

### Performance Optimization
- **Memoization** - React.memo, useMemo for expensive operations
- **Re-render Optimization** - Extract to memoized components
- **Async Patterns** - Parallel fetching, dependency management

### Advanced Hooks
- **useEffectEvent** - Stable callback refs without stale closures
- **Event Handler Refs** - Stable subscriptions for effects
- **Initialization** - App-wide setup without duplicate runs

### Async Patterns
- **Promise.all()** - Parallel independent operations
- **Dependency Parallelization** - Maximize concurrency with partial dependencies
- **Defer Await** - Avoid blocking unused code paths

## When to Use This Skill

- Building React applications (any framework)
- Optimizing component performance
- Refactoring complex component hierarchies
- Implementing advanced React patterns
- Avoiding common React anti-patterns

## Key Principles

1. **Composition over Configuration** - Use component composition instead of boolean props
2. **Parallel by Default** - Run independent operations concurrently
3. **Memoize Strategically** - Only when it provides measurable benefit
4. **Stable References** - Use refs for callbacks in effects
5. **Early Returns** - Defer expensive operations until needed

## Related Skills

- **Next.js** - Extends these patterns with Server Components, App Router
- **TypeScript** - Type-safe React components and hooks
- **Testing** - Unit and integration testing for React components

## Resources

- [React Documentation](https://react.dev)
- [React Compiler](https://react.dev/learn/react-compiler)
- [Patterns.dev](https://patterns.dev)
