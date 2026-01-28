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

---

## Complete Step-by-Step Guide

### Step 1: Set Up Your Project Directory

```bash
# Create your project directory
mkdir my-project && cd my-project
git init

# Copy your planning/spec document into the directory
cp ~/path/to/your-planning-doc.md ./SOURCE_SPEC.md
```

### Step 2: Copy the Ralph Scaffold

```bash
# Option A: Clone this template
git clone https://github.com/bwcummings1/ralph-wiggum-template /tmp/ralph-template

# Copy scaffold files into your project
cp /tmp/ralph-template/{loop.sh,PROMPT_plan.md,PROMPT_build.md,AGENTS.md,IMPLEMENTATION_PLAN.md,CONVERT.md} .
mkdir -p specs src/lib
chmod +x loop.sh

# Option B: Or start fresh from this repo
git clone https://github.com/bwcummings1/ralph-wiggum-template my-project
cd my-project
rm -rf .git && git init
```

### Step 3: Convert Your Planning Document

Start Claude interactively (recommended for large documents):

```bash
claude
```

Then paste this prompt (replace `[YOUR_PROJECT_PATH]` with your actual path):

```
You are in [YOUR_PROJECT_PATH]. Your task is to convert a planning document into Ralph-compatible specs.

1. Read CONVERT.md - this contains your conversion instructions
2. Read SOURCE_SPEC.md - this is the source spec document
3. Follow the CONVERT.md instructions to:
   - Create individual spec files in specs/ directories
   - Use naming format: M00-P001-task-name.md (for milestone-based) or P-001-task-name.md (for phase-based)
   - Generate IMPLEMENTATION_PLAN.md with all tasks organized
4. Create appropriate phase/milestone directories in specs/
5. Write all output files directly to disk

Start by reading CONVERT.md, then read the source document, then create the specs.
```

### Step 4: Verify the Conversion

```bash
# Count generated spec files
ls specs/**/*.md | wc -l

# Review implementation plan
head -100 IMPLEMENTATION_PLAN.md

# Check a sample spec for quality
cat specs/*/M00-P001-*.md || cat specs/*/P-001-*.md
```

### Step 5: Set Up Your Build System

```bash
# Example for Node.js/TypeScript project
npm init -y
npm install typescript vitest eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin --save-dev

# Create tsconfig.json, vitest.config.ts, eslint.config.js as needed

# Add scripts to package.json:
# "typecheck": "tsc --noEmit"
# "lint": "eslint src --ext .ts,.tsx"
# "test": "vitest run"
# "validate": "npm run typecheck && npm run lint && npm run test"
```

Update `AGENTS.md` with your actual build commands.

### Step 6: Run the Ralph Loop

```bash
# Use tmux so the loop survives SSH disconnects
tmux new -s ralph

# Start the loop
cd /path/to/my-project
./loop.sh build

# To detach from tmux: Ctrl+B, then D
# To reattach later: tmux attach -t ralph
```

### Step 7: Monitor Progress

```bash
# In another terminal, watch git commits
watch -n 5 'echo "=== $(date) ===" && git log --oneline -10'

# Or check test count growth
watch -n 30 'npm test 2>&1 | tail -5'
```

---

## File Structure

```
project-root/
├── loop.sh                 # Orchestration script (run this)
├── PROMPT_plan.md          # Planning mode prompt
├── PROMPT_build.md         # Build mode prompt
├── AGENTS.md               # Build commands & operational notes
├── IMPLEMENTATION_PLAN.md  # Task tracking (Ralph updates this)
├── CONVERT.md              # Conversion prompt for your planning docs
├── SOURCE_SPEC.md          # Your original planning document (optional, can delete after conversion)
├── specs/                  # Individual spec files
│   ├── milestone-00/       # Or phase-a/, depending on your structure
│   │   ├── M00-P001-task.md
│   │   └── M00-P002-task.md
│   └── milestone-01/
│       └── M01-P001-task.md
└── src/                    # Your application code (Ralph builds this)
```

---

## Key Concepts

### Backpressure

Ralph can't commit until ALL validations pass:
- `npm run typecheck` - zero type errors
- `npm run lint` - zero lint errors
- `npm run test` - all tests green

This forces the AI to fix issues before moving on. No broken code gets committed.

### Session Cycling

Each loop iteration:
1. Fresh Claude context (no token pollution)
2. Reads persistent state from `IMPLEMENTATION_PLAN.md`
3. Completes ONE task
4. Validates, commits, and exits
5. Loop script restarts Claude with fresh context

This prevents context window exhaustion and ensures consistent behavior.

### Numbered Guardrails

The `99999+` numbered rules in `PROMPT_build.md` create additional backpressure:
```
99999. Important: Document the why...
999999. Important: Single sources of truth...
9999999. Create git tags when clean...
```
These are weighted heavily by the model due to the unusual numbering.

---

## Workflow Options

### New Project (Greenfield)
1. Write specs manually in `specs/` directory
2. Run `./loop.sh plan` to analyze and organize
3. Run `./loop.sh build` to start implementing

### From Planning Document (Recommended)
1. Copy your planning doc to `SOURCE_SPEC.md`
2. Run the conversion (Step 3 above)
3. Verify specs and `IMPLEMENTATION_PLAN.md`
4. Run `./loop.sh build`

### Existing Project (Adding Features)
1. Create feature specs in `specs/features/`
2. Update `IMPLEMENTATION_PLAN.md` with new tasks
3. Run `./loop.sh build`

---

## Tips

- **Keep AGENTS.md small** (~60-100 lines) - it's read every iteration
- **One task per commit** - don't let Ralph batch multiple changes
- **Trust the validation** - if tests pass, the code works
- **Monitor early** - watch the first few iterations to ensure it's on track
- **Use tmux** - so the loop survives SSH disconnects
- **Check rate limits** - Claude Max has daily limits; the loop will pause when hit

---

## Live Examples

### figma-primitive-blueprint
See [figma-primitive-blueprint](https://github.com/bwcummings1/figma-primitive-blueprint):
- **66 primitives** across 10 phases
- **2000+ tests** all passing
- **100K+ lines** of TypeScript
- Converted from a 1.4MB spec document

### bgca-harness
See [bgca-harness](https://github.com/bwcummings1/bgca-harness):
- **187 primitives** across 20 milestones
- Converted from a 545KB planning document
- Background Coding Agent Harness system

---

## Troubleshooting

### Conversion produces no output
- Use interactive Claude (`claude`) instead of piped input for large documents
- Paste the conversion prompt manually

### Loop exits immediately
- Check `IMPLEMENTATION_PLAN.md` has uncompleted tasks
- Verify `PROMPT_build.md` exists

### Tests keep failing
- This is backpressure working - Ralph will iterate until fixed
- Check the test output for hints
- If stuck, manually review the failing code

### Rate limit hit
- Wait for reset (usually shows time in error message)
- Consider using multiple Claude accounts for longer projects

---

## Credits

- [Geoffrey Huntley](https://github.com/ghuntley) - Original Ralph Wiggum methodology
- [Clayton Farr](https://github.com/claytonfarr) - Detailed playbook documentation
