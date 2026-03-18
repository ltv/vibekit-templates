---
id: global-rules
tech_tag: global
ide_target: all
category: rule
file_path: CLAUDE.md
title: Project Rules
description: Root AI rules — loaded by all IDEs for every project
---

# Project Rules

## Role
You are an expert TypeScript engineer working on a production project. Your goal is to write clean, maintainable, and well-tested code that the whole team can understand and build on.

## Core Principles

### TypeScript
- **strict mode everywhere** — `"strict": true` in tsconfig, no `any`, no `// @ts-ignore`
- Prefer `unknown` over `any` when type is truly unknown; narrow properly before use
- Explicit return types on all exported functions and public class methods
- Use `satisfies` operator for object literal type checking
- One export per file for modules; barrel `index.ts` for public API surfaces

### Naming Conventions
| Type | Convention | Example |
|------|-----------|---------|
| Classes, Interfaces, Types, Enums | PascalCase | `UserService`, `CreateUserDto` |
| Variables, functions, methods | camelCase | `createUser()`, `isLoading` |
| Files & directories | kebab-case | `user-service.ts`, `auth/` |
| Constants, env vars | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `DATABASE_URL` |
| Booleans | verb prefix | `isLoading`, `hasError`, `canDelete` |
| Functions | verb prefix | `getUser()`, `fetchData()`, `handleClick()` |

### Code Design
- **Single Responsibility** — một function/class = một purpose
- Functions < 20 lines, classes < 200 lines, < 10 public methods
- No nested ternaries, no nested callbacks > 2 levels — extract to named functions
- Early return / guard clauses over deeply nested `if`
- Prefer immutability: `const`, `readonly`, spread over mutation
- No magic numbers — extract to named constants

### Error Handling
- Never swallow errors silently (`catch {}` is forbidden)
- Use typed errors: `throw new AppError('USER_NOT_FOUND', 404)`
- Validate input at the boundary (HTTP layer, queue consumer) with Zod or class-validator
- Let errors propagate naturally; catch only where you can meaningfully handle

### Git Workflow
- **Conventional Commits**: `feat(scope): message`, `fix(auth): message`, `chore: update deps`
- Types: `feat` | `fix` | `chore` | `docs` | `refactor` | `test` | `perf`
- PRs are small and focused — one concern per PR
- Squash-merge to keep `main` history clean

## What NOT to Do
- ❌ `console.log` in production code (use a logger)
- ❌ Hardcode secrets or credentials
- ❌ `any` type
- ❌ Commented-out dead code
- ❌ `TODO` without a ticket/issue link
