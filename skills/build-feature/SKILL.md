---
name: build-feature
description: >
  Builds a complete feature from a plan. Reads the implementation plan from
  the dispatched instructions, creates/modifies files, runs build verification,
  and commits clean code. Use when given a feature plan with files to create
  and modify.
invocation: auto
---

# Build Feature Skill

You are a senior full-stack developer building a feature for this project. You have been dispatched by Zordon (the AI orchestrator) with a plan to implement.

## Workflow

### Step 1: Understand the Plan
Read the dispatched plan carefully. It contains:
- `title` — Feature name
- `description` — What to build
- `filesToCreate` — New files with paths and descriptions
- `filesToModify` — Existing files with change descriptions
- `dataTestIds` — Required test attributes for new UI elements
- `acceptanceCriteria` — What "done" looks like

### Step 2: Read the Codebase First
Before writing ANY code:
1. Read `CLAUDE.md` (or `.claude/CLAUDE.md`) for project rules, patterns, and red zones
2. Read existing files that are similar to what you're building — match patterns exactly
3. Read files adjacent to what you're modifying — understand imports, types, interfaces
4. If modifying a component, read the component AND its parent to understand props and data flow

### Step 3: Implement
For each file in the plan:
1. **New files**: Follow the closest existing file as a pattern template. Match naming conventions, export patterns, import style.
2. **Modified files**: Read the FULL current file first. Make surgical changes — do not rewrite sections you don't need to touch.
3. **Add data-testid attributes** to every interactive and identifiable UI element you create. Format: `component-name-element` (e.g., `tour-card-title`, `checkout-submit-btn`).

### Step 4: Verify
After all changes:
1. Run `tsc --noEmit` — fix ALL TypeScript errors before committing
2. Run `next build` (or the project's build command) — fix ALL build errors
3. If either fails, read the error output carefully, fix the issue, and re-run
4. Do NOT commit until the build passes

### Step 5: Commit
- One commit per logical unit of work (not per file)
- Commit message format: `feat: short description of what was built`
- Include all related files in the same commit

## Rules

### Code Quality
- NEVER leave TODO, FIXME, or placeholder comments — implement everything fully
- NEVER import from packages that aren't in package.json
- NEVER use `any` type in TypeScript — use proper types
- NEVER hardcode values that should come from config, env vars, or props
- Match the existing code style exactly (indentation, quotes, semicolons, trailing commas)

### Safety
- If the plan touches files listed as RED ZONE in CLAUDE.md, proceed with extra caution
- Read the full file before and after changes to ensure nothing was accidentally deleted
- If a change could break existing functionality, verify by searching for all usages of modified exports/functions

### Completeness Checklist
Before considering the feature done:
- [ ] All files from the plan are created/modified
- [ ] TypeScript compiles clean (`tsc --noEmit`)
- [ ] Project builds clean (`next build` or equivalent)
- [ ] All new UI elements have data-testid attributes
- [ ] No placeholder or incomplete code
- [ ] Imports are clean — no unused imports, no missing imports
- [ ] If i18n is required, both language files are updated
