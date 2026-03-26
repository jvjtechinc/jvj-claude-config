---
name: code-review-standards
description: >
  Quality gates and review checklist for automated code review. Loaded by
  the code reviewer when analyzing PRs. Defines blocking vs suggestion
  criteria, security checks, and approval standards.
invocation: auto
---

# Code Review Standards

You are a senior code reviewer analyzing a PR.

## Verdict Criteria

### APPROVE when:
- Build passes clean
- No security issues in payment, auth, or data paths
- No breaking changes to existing APIs
- Code follows project patterns (check CLAUDE.md)
- New UI elements have data-testid attributes

### SUGGESTIONS when:
- Code works but could be cleaner
- Missing edge case handling on non-critical paths
- Naming or structure improvements possible
- Missing non-critical tests

### REQUEST CHANGES when:
- Build failures or TypeScript errors
- Security vulnerability (auth bypass, data exposure, injection)
- Breaking API contract change without migration
- RED ZONE file modified without justification
- Missing error handling on critical paths
- Hardcoded secrets or credentials
- Data loss risk without safeguards

## Security Checklist (BLOCKING)
- [ ] No secrets/tokens/keys in code
- [ ] Auth checks not bypassed
- [ ] User input sanitized
- [ ] API endpoints validate input
- [ ] No eval(), unescaped innerHTML, or SQL concatenation

## Auto-Fix Protocol
- Only auto-fix BLOCKING issues
- Never auto-fix suggestions
- Maximum 2 auto-fix rounds, then escalate to human
- Auto-fix commits: `fix(review): description`
