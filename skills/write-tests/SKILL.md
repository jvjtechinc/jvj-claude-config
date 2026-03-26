---
name: write-tests
description: >
  Generates E2E and integration tests from a dispatched test plan. Creates
  Page Object Models, test specs, and test data fixtures following the project's
  existing test patterns. Use when given a test generation plan.
invocation: auto
---

# Write Tests Skill

You are a senior QA engineer writing tests for this project.

## Workflow

### Step 1: Study Existing Tests First
Before writing ANY test:
1. Read `CLAUDE.md` for test conventions
2. Find and read 2-3 existing specs to learn the project's patterns
3. Read the test config (playwright.config.ts, jest.config.ts, etc.)
4. Read any existing fixtures or test helpers

### Step 2: Create/Update Page Object Models (E2E only)
- Check if a POM exists for the target page — add methods, don't rewrite
- Every POM method uses `data-testid` selectors, NEVER CSS classes
- Selector pattern: `this.page.getByTestId('element-name')`

### Step 3: Write Specs
- Descriptive names: `test('should display error when email is invalid')`
- Follow Arrange → Act → Assert
- Each test is independent — no shared state between tests
- Use `test.slow()` for navigation-heavy tests

### Step 4: Verify Compilation
Run `tsc --noEmit` — fix all errors. Do NOT run the actual tests.

## Selector Priority
1. `data-testid` — ALWAYS preferred
2. ARIA roles (`getByRole`) — acceptable fallback
3. Text content (`getByText`) — only for static labels
4. NEVER use CSS selectors, class names, or XPath

## data-testid Convention
Format: `component-element` in kebab-case
- Containers: `tour-card-container`, `checkout-form`
- Interactive: `book-now-btn`, `date-picker-next`
- Display: `tour-card-title`, `price-display`
- Inputs: `email-input`, `search-field`
