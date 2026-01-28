# P-001: Example Primitive

## Overview

This is an example spec file showing the structure Ralph expects. Replace this with your actual specification.

## Dependencies

None (Phase A has no dependencies)

## Scope

### Must Implement

- Create `src/lib/example.ts` with core functionality
- Create `src/lib/example.spec.ts` with comprehensive tests
- Export from `src/lib/index.ts`

### Out of Scope

- Integration with other modules (that's Phase B)
- UI components

## Acceptance Criteria

- [ ] `Example` class/function is implemented
- [ ] All edge cases are handled
- [ ] Test coverage > 90%
- [ ] All tests pass
- [ ] Typecheck passes
- [ ] Lint passes

## Technical Notes

- Use the Result<T, E> pattern for error handling
- Follow existing code patterns in `src/lib/`
- Add JSDoc comments for public APIs

## Files Affected

- `src/lib/example.ts` (create)
- `src/lib/example.spec.ts` (create)
- `src/lib/index.ts` (modify - add export)
