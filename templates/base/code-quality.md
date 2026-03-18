# Code Quality

## Linting
- ESLint with TypeScript rules enabled
- No unused variables, no console.log in production code
- Import order: external → internal → relative

## Formatting
- Prettier with default config
- 2-space indent, single quotes, trailing comma: "all"

## Testing
- Minimum 80% coverage on business logic
- Unit tests next to source files (`*.test.ts`)
- Integration tests in `tests/` directory
