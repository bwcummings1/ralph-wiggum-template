# Operational Guide

## Build Commands

```bash
# Full validation (run this before committing)
npm run validate

# Individual commands
npm run typecheck    # TypeScript type checking
npm run lint         # ESLint
npm run test         # Vitest/Jest tests
```

## Validation Requirements

Before any commit:
1. `npm run typecheck` must pass with zero errors
2. `npm run lint` must pass with zero errors
3. `npm run test` must pass with all tests green

## Project Structure

```
src/
├── lib/          # Shared utilities (Result, validation, etc.)
├── core/         # Core business logic
├── shell/        # Platform/shell layer
└── backend/      # Backend services
```

## Architecture Rules

- Use Result<T, E> pattern for error handling (no thrown exceptions)
- All public APIs must have JSDoc comments
- All functions must have explicit return types
- Prefer composition over inheritance
- Keep files under 500 lines

## Patterns

- **Branded types** for type-safe IDs
- **Schema validation** at boundaries
- **Dependency injection** for testability

## Notes

[Ralph will update this section with operational learnings]
