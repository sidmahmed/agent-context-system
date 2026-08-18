# Feature Specifications

Each material feature gets one end-to-end specification.

## Naming

Use:

```text
NN_<short-feature-name>_spec.md
```

Examples:

```text
01_authentication_spec.md
02_product-search_spec.md
03_checkout_spec.md
```

Keep numbers stable after creation. Do not renumber old specs just to change ordering.

## Status lifecycle

Recommended statuses:

```text
Draft -> Review -> Approved -> In Progress -> Implemented -> Verified
```

Use `Superseded` when a spec is replaced.

## Ownership rule

A feature spec is the source of truth for:
- feature behavior
- user flows
- functional requirements
- feature-specific API contracts
- feature-specific data changes
- frontend behavior
- edge/failure cases
- acceptance criteria
- testing expectations
- rollout/compatibility
- open questions

Do not duplicate repository-wide architecture, design, or UI rules. Link to:
- `../architecture.md`
- `../coding-standards.md`
- `../ui-ux-guidelines.md`

## Requirement IDs

Use stable IDs so implementation, tests, and reviews can refer to the same requirement:

- `FR-001` functional requirement
- `NFR-001` non-functional requirement
- `AC-001` acceptance criterion
- `API-001` API contract item
- `DATA-001` data rule
- `SEC-001` security/privacy requirement

IDs should not be reused after deletion. Mark obsolete requirements as removed/superseded in change history when traceability matters.

## Spec quality rule

A spec should describe **what must be true** clearly enough that another engineer can implement it and a reviewer can verify it.

Avoid:
- vague requirements such as “make it fast”
- implementation details that are not necessary constraints
- copying large sections of architecture/design docs
- unresolved contradictions
- acceptance criteria that cannot be tested or observed
