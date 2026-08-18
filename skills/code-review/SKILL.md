---
name: code-review
description: Review a code change against its feature specification, architecture, design rules, security expectations, and tests. Use for pull request review, pre-merge verification, regression review, or checking whether an implementation actually satisfies its acceptance criteria.
---

# Code Review

## Inputs

Read:
1. relevant feature spec
2. changed files/diff
3. relevant tests
4. only the applicable sections of `architecture.md`, `coding-standards.md`, and `ui-ux-guidelines.md`

## Review workflow

1. Map the change to spec requirements and acceptance criteria.
2. Look for incorrect behavior and missing scenarios.
3. Check authorization, privacy, secret handling, and unsafe trust boundaries.
4. Check data integrity, migration safety, transactions, and concurrency where relevant.
5. Check API compatibility and error behavior.
6. Check architecture/module boundary violations.
7. Check failure/retry/idempotency behavior for integrations and async work.
8. Check whether tests prove the important behavior and regression.
9. Check observability for significant failure paths.
10. Check for unnecessary complexity or dependencies.
11. Ignore style issues that automated tooling should catch unless tooling is absent.

## Finding format

For each real issue provide:
- severity: blocker / high / medium / low
- file/location
- requirement or project rule affected
- concrete consequence
- suggested remediation

If no substantive issues are found, say so and list any residual risk or unverified area.
