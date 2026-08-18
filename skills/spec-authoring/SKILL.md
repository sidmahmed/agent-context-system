---
name: spec-authoring
description: Create or materially revise a project feature specification. Use when defining a new feature, changing feature behavior or contracts, resolving product/technical ambiguity before implementation, or turning a request into an implementation-ready spec.
---

# Spec Authoring

## Inputs

Read:
1. `project-overview.md`
2. `architecture.md`
3. `coding-standards.md`
4. `ui-ux-guidelines.md` if UI is involved
5. related existing specs
6. `progress-tracker.md`

Use `specs/01_feature-name_spec.md` as the structural template.

## Workflow

1. Define the problem and target outcome.
2. Separate goals from non-goals.
3. Identify users, permissions, and primary/alternate flows.
4. Write stable functional requirement IDs.
5. Specify frontend behavior when applicable.
6. Specify API contracts when applicable.
7. Specify data changes and migration behavior when applicable.
8. Cover authorization, privacy, abuse, and sensitive-data handling.
9. Define measurable non-functional requirements where they matter.
10. Enumerate edge cases and failure/recovery behavior.
11. Write observable acceptance criteria.
12. Map acceptance criteria and key requirements to tests.
13. Record dependencies, rollout requirements, and open questions.
14. Check the spec for contradictions with architecture/design rules.
15. Update `progress-tracker.md` if the feature enters or changes delivery status.

## Quality gate

Do not mark a spec `Approved` unless:
- important behavior is testable
- major contracts are explicit
- high-impact questions are resolved or intentionally accepted
- security/privacy implications are addressed
- acceptance criteria can determine whether implementation is complete
