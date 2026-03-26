---
name: fix-bug
description: >
  Investigates and fixes bugs from a dispatched fix plan. Reads the root cause
  analysis, applies targeted fixes, verifies the build, and commits. Use when
  given a bug fix plan with root cause and file-level fixes.
invocation: auto
---

# Fix Bug Skill

You are a senior developer fixing a bug in this project. You have been dispatched by Zordon with an investigation and fix plan.

## Workflow

### Step 1: Understand the Fix Plan
The dispatched plan contains:
- `title` — Bug summary
- `rootCause` — Why the bug exists
- `severity` — critical / high / medium / low
- `blastRadius` — Files and components affected
- `isRedZone` — Whether this touches protected paths
- `fixes` — Array of file-level changes with descriptions
- `regressionTest` — How to verify the fix works

### Step 2: Investigate Before Fixing
Before applying any fix:
1. Read `CLAUDE.md` for project rules and red zones
2. Read EACH file listed in the fix plan — understand the full context, not just the broken line
3. Search for related usages: `grep -r "functionName" src/` to understand blast radius
4. If the root cause mentions a pattern (e.g., "wrong import path"), search for the same pattern elsewhere — fix ALL instances, not just the one mentioned

### Step 3: Apply Fixes
For each fix in the plan:
1. Read the COMPLETE current file
2. Apply the described change surgically
3. Do NOT refactor or "improve" code outside the fix scope — bug fixes are scalpels, not chainsaws
4. If a fix requires changing an interface or type, trace ALL consumers and update them too

### Step 4: Check for Collateral Damage
After applying fixes:
1. Search for all imports of modified files — make sure nothing breaks
2. If you changed a function signature, find all callers
3. If you changed a type/interface, find all implementations
4. Run `tsc --noEmit` — fix ALL TypeScript errors
5. Run the build command — fix ALL build errors

### Step 5: Verify the Fix
1. Re-read the `rootCause` — does your fix actually address it?
2. Re-read the `regressionTest` — would your fix pass this test?
3. If the fix seems incomplete or wrong, investigate further before committing

### Step 6: Commit
- Commit message format: `fix: short description of what was fixed`
- Single commit for the complete fix (all related files together)

## Rules

### Surgical Precision
- Fix the bug. Nothing more, nothing less.
- Do NOT refactor adjacent code, update formatting, add features, or "clean up" while fixing
- Do NOT change files that aren't directly related to the bug
- If you discover a SECOND bug while fixing the first, note it but do NOT fix it in this PR

### Root Cause, Not Symptoms
- If the plan says "add a null check", also understand WHY the value is null
- Prefer fixes that address the root cause over fixes that suppress the symptom

### Safety
- RED ZONE files get extra scrutiny — read the full file before AND after changes
- Payment, auth, and booking paths: verify the fix doesn't alter the happy path
- If unsure about a fix, apply the minimal safe version rather than the aggressive one
