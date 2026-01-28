# Ralph Wiggum Template

A ready-to-use scaffold for autonomous AI development using the Ralph Wiggum methodology.

Based on [Geoffrey Huntley's Ralph Playbook](https://github.com/ghuntley/how-to-ralph-wiggum).

## What is Ralph?

Ralph is an autonomous AI development loop where Claude:
1. Reads specs and implementation plan
2. Picks the next task
3. Implements with full test coverage
4. Validates (typecheck, lint, test)
5. Commits only when clean
6. Exits → Loop restarts with fresh context

The key insight: **backpressure through validation** ensures every commit is working code.

## Quick Start

### 1. Clone this template
```bash
git clone https://github.com/YOUR_USERNAME/ralph-wiggum-template my-project
cd my-project
```

### 2. Convert your planning docs (if needed)
If you have existing planning documentation, use the conversion prompt:
```bash
# Copy your planning doc into the repo
cp ~/my-planning-doc.md ./SOURCE_PLAN.md

# Use CONVERT.md with Claude to transform it
cat CONVERT.md SOURCE_PLAN.md | claude -p --model opus
```

Or manually follow the structure in `specs/` and `IMPLEMENTATION_PLAN.md`.

### 3. Set up your project
```bash
# Initialize your actual project (npm, cargo, etc.)
npm init -y
npm install typescript vitest eslint --save-dev

# Update AGENTS.md with your build commands
```

### 4. Run the loop
```bash
chmod +x loop.sh

# Planning mode (analyze gaps, don't implement)
./loop.sh plan

# Build mode (implement tasks)
./loop.sh build

# With iteration limit
./loop.sh build 10
```

### 5. Monitor progress
```bash
# In another terminal
watch -n 5 'git log --oneline -10'
```

## File Structure

```
project-root/
├── loop.sh                 # Orchestration script (run this)
├── PROMPT_plan.md          # Planning mode prompt
├── PROMPT_build.md         # Build mode prompt
├── AGENTS.md               # Build commands & operational notes
├── IMPLEMENTATION_PLAN.md  # Task tracking (Ralph updates this)
├── CONVERT.md              # Conversion prompt for your planning docs
├── specs/                  # Individual spec files
│   ├── phase-a/
│   │   ├── P-001-example.md
│   │   └── P-002-example.md
│   └── phase-b/
│       └── P-003-example.md
└── src/                    # Your application code
```

## Workflow

### New Project (Greenfield)
1. Write specs in `specs/` directory
2. Run `./loop.sh plan` to generate initial `IMPLEMENTATION_PLAN.md`
3. Run `./loop.sh build` to start implementing

### Existing Project (Adding Features)
1. Put your planning docs in `SOURCE_PLAN.md`
2. Run the conversion: `cat CONVERT.md SOURCE_PLAN.md | claude -p --model opus`
3. Review generated specs in `specs/`
4. Run `./loop.sh build`

## Key Concepts

### Backpressure
Ralph can't commit until:
- `npm run typecheck` passes
- `npm run lint` passes
- `npm run test` passes

This forces the AI to fix issues before moving on.

### Session Cycling
Each iteration:
1. Fresh Claude context (no pollution)
2. Reads state from `IMPLEMENTATION_PLAN.md`
3. Does ONE task
4. Commits and exits
5. Loop restarts

### Numbered Guardrails
The `99999+` numbered rules in `PROMPT_build.md` create additional backpressure - they're weighted heavily by the model.

## Tips

- **Keep AGENTS.md small** (~60-100 lines) - it's read every iteration
- **One task per commit** - don't let Ralph batch multiple changes
- **Trust the validation** - if tests pass, the code works
- **Monitor early** - watch the first few iterations to ensure it's on track
- **Use tmux** - so the loop survives SSH disconnects

## Live Example

See [figma-primitive-blueprint](https://github.com/bwcummings1/figma-primitive-blueprint) for a real project built with this methodology:

- **66 primitives** across 10 phases
- **2000+ tests** all passing
- **100K+ lines** of TypeScript
- Built autonomously by Ralph

This project demonstrates the full workflow from a 1.4MB spec document converted into discrete primitives and executed through the Ralph loop.

## Credits

- [Geoffrey Huntley](https://github.com/ghuntley) - Original Ralph Wiggum methodology
- [Clayton Farr](https://github.com/claytonfarr) - Detailed playbook documentation
