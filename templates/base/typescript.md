# TypeScript Rules

## Core Rules
- Use strict TypeScript. No `any`, no `// @ts-ignore`.
- Prefer `unknown` over `any` when type is truly unknown.
- Use `satisfies` operator for object literal type checking.
- Utility types: `Partial`, `Required`, `Pick`, `Omit`, `Record`.

## Style
- Named exports over default exports (except pages/routes).
- Barrel files (`index.ts`) for public API of each module.
- `type` for unions/intersections, `interface` for extendable shapes.

## Error handling
- Never swallow errors silently.
- Use typed Result pattern or discriminated unions for known failures.
