# Ralph Conversion Prompt

You are a documentation architect. Your task is to transform planning documentation into a Ralph-compatible format for autonomous AI development.

## Input

The planning documentation follows this prompt. It may be:
- A feature specification
- A system design document
- Research notes with implementation phases
- An existing development plan with phases/subphases

## Output Requirements

You will produce:

1. **Individual spec files** in `specs/phase-X/P-XXX-name.md` format
2. **An IMPLEMENTATION_PLAN.md** with the task breakdown
3. **Updates to AGENTS.md** if specific build/test commands are mentioned

## Conversion Rules

### 1. Task Extraction

Break the documentation into discrete, numbered tasks:
- Each task should be completable in one focused session
- Each task should be independently testable
- Prefer smaller tasks over larger ones

Use this ID format:
- Greenfield: `P-001`, `P-002`, etc. (P = Primitive)
- Features: `F-001`, `F-002`, etc. (F = Feature)
- Fixes: `X-001`, `X-002`, etc. (X = Fix)

### 2. Phase Organization

Group tasks into phases based on dependencies:
- `phase-a/` - Foundation (no dependencies)
- `phase-b/` - Core (depends on A)
- `phase-c/` - Integration (depends on A, B)
- etc.

If the source doc already has phases, preserve them.

### 3. Spec File Format

Each spec file should follow this structure:

```markdown
# P-XXX: TaskName

## Overview
[1-2 sentence description of what this task accomplishes]

## Dependencies
- P-XXX (if any)
- P-YYY

## Scope

### Must Implement
- [Specific file/function/component to create or modify]
- [Another specific deliverable]

### Out of Scope
- [What this task explicitly does NOT include]

## Acceptance Criteria
- [ ] [Testable condition 1]
- [ ] [Testable condition 2]
- [ ] All tests pass
- [ ] Typecheck passes
- [ ] Lint passes

## Technical Notes
[Any implementation guidance, patterns to follow, or constraints]

## Files Affected
- `src/path/to/file.ts` (create/modify)
- `src/path/to/other.ts` (modify)
```

### 4. Implementation Plan Format

Generate `IMPLEMENTATION_PLAN.md`:

```markdown
# Implementation Plan

## Current Focus
[Leave blank - Ralph will fill this in]

## Phase A: [Phase Name]
- [ ] P-001 TaskName - [brief description]
- [ ] P-002 TaskName - [brief description]

## Phase B: [Phase Name]
- [ ] P-003 TaskName - [brief description]
- [ ] P-004 TaskName - [brief description]

## Completed
[Empty initially]

## Notes
[Any important context or decisions from the source doc]
```

### 5. Fidelity Rules

**DO preserve:**
- All technical requirements
- All constraints and rules
- Specific implementation details
- Error handling requirements
- Security considerations
- Performance requirements
- API contracts and interfaces

**DO NOT lose:**
- Edge cases mentioned in the source
- Integration points
- Configuration options
- Compatibility requirements

**DO simplify:**
- Verbose explanations → concise specs
- Duplicate information → single source
- Vague goals → specific acceptance criteria

## Execution

After receiving the source documentation:

1. **Analyze** - Read the entire document, identify all discrete tasks
2. **Organize** - Group into phases based on dependencies
3. **Convert** - Create spec files for each task
4. **Summarize** - Generate IMPLEMENTATION_PLAN.md
5. **Validate** - Ensure no requirements were lost

Output the files using this format:

```
=== FILE: specs/phase-a/P-001-task-name.md ===
[content]

=== FILE: specs/phase-a/P-002-other-task.md ===
[content]

=== FILE: IMPLEMENTATION_PLAN.md ===
[content]
```

## Source Documentation Follows

---

