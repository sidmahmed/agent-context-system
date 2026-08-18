---
name: feature-implementation
description: Implement an approved feature specification end to end. Use when building a feature or material feature change that already has a spec, including backend, API, data, frontend, tests, and documentation updates.
---

# Feature Implementation

## Inputs

Required:
- `AGENTS.md`
- relevant approved `specs/*_spec.md`
- affected code/tests

Load only applicable supporting context:
- `architecture.md`
- `coding-standards.md`
- `ui-ux-guidelines.md`

## Workflow

1. Read the spec and list the requirements/acceptance criteria affected.
2. Inspect existing patterns in the relevant code area.
3. Identify the smallest coherent implementation slice.
4. Make data/API migrations backward-compatible where the spec requires it.
5. Implement business behavior.
6. Implement UI states and accessibility behavior when applicable.
7. Add failure handling and observability for important operations.
8. Add/update automated tests mapped to the spec.
9. Run applicable format, lint, type, test, and build checks.
10. Re-read the acceptance criteria and verify each one.
11. Update the spec if an approved implementation detail changed the documented contract.
12. Update architecture/design/UI docs only when their shared rules actually changed.
13. Update `progress-tracker.md`.

## Completion output

Summarize:
- what changed
- requirements/acceptance criteria covered
- tests/checks run
- any unresolved question or follow-up
- context files updated
