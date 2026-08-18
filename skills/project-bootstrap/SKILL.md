---
name: project-bootstrap
description: Bootstrap a greenfield software project from a user's idea or early conversation. Use when creating the initial project context, including project overview, architecture, coding standards, UI/UX guidelines, delivery tracker, and first feature spec. Elicit only consequential missing information, distinguish confirmed facts from proposals and open decisions, and keep major product or architecture choices subject to human approval.
---

# Project Bootstrap

## Goal

Turn an informal project idea into coherent, reviewable project context without making the user manually fill every template.

The operating model is:

```text
conversation / existing material
        ↓
extract known information
        ↓
identify consequential gaps
        ↓
targeted discovery
        ↓
recommend / clarify
        ↓
draft context
        ↓
cross-document validation
        ↓
human approval
        ↓
implementation-ready project
```

The **agent owns documentation work**.

The **human owns important decisions**.

---

## Use this skill when

Use for:

- a new greenfield project
- a rough product idea with little formal documentation
- an empty or mostly empty project-context template
- initial creation of:
  - `project-overview.md`
  - `architecture.md`
  - `coding-standards.md`
  - `ui-ux-guidelines.md`
  - `progress-tracker.md`
  - first `specs/*_spec.md`
- a project whose context is too incomplete for an implementation agent to work without inventing major requirements

Do not use for ordinary feature work after bootstrap. Use `spec-authoring` instead.

---

## Before asking questions

Inspect what already exists.

Read as applicable:

1. current conversation/context
2. existing project-context files
3. README/product notes
4. repository structure
5. package/runtime configuration
6. schemas/routes
7. tests
8. CI/deployment configuration
9. existing feature specs

Never ask the user to repeat information already available.

---

## Classify information

Treat important information as one of four categories.

### Confirmed

Explicitly stated by the user or reliably established by repository evidence.

May be written as authoritative project context.

### Derived

A low-risk conclusion that directly follows from confirmed information.

Example:

```text
Confirmed: The product is browser-based.
Derived: The primary client is a web browser.
```

May be documented when obvious and reversible.

### Proposed

A recommendation from the agent.

Example:

```text
Proposed: PostgreSQL for the MVP.
```

A proposal is not authoritative until accepted.

### Open decision

Important information that has not been decided.

Example:

```text
Open decision: authentication provider.
```

Never silently invent a value just to complete a template.

---

## Decide whether to ask

Before asking a question, determine:

1. Is it already answered?
2. Can it be safely derived?
3. Is the answer needed now?
4. Would it materially affect product scope, architecture, data, security, UX, or feasibility?
5. Is it expensive to reverse?
6. Can a strong default be proposed instead?

Ask only consequential questions.

Normally ask **3–7 related questions per discovery round**, not a giant questionnaire.

For detailed discovery prompts, read:

```text
references/discovery-guide.md
```

---

## Decision impact

### Low-impact and reversible

The agent may select a sensible default when consistent with repository conventions.

Examples:

- file naming
- local ports
- ordinary folder organization
- minor UI implementation conventions

### Medium-impact

Prefer a concise recommendation with rationale.

Ask when multiple options materially affect the project or organizational constraints are likely.

Examples:

- state-management library
- test framework
- component library
- caching approach

### High-impact

Do not silently choose.

Ask the user or present a recommendation that explicitly requires approval.

Examples:

- MVP scope
- roles/permissions
- authentication model
- tenancy model
- database category
- deployment/cloud architecture
- data retention
- sensitive-data boundary
- public contracts
- payment provider
- irreversible integrations

---

## Bootstrap sequence

Work in this order.

### 1. Product discovery

Establish:

- problem
- target users
- core journeys
- goals
- non-goals
- MVP scope
- success measures
- major constraints

Primary output:

```text
project-overview.md
```

Do not prematurely select architecture unless the user has already constrained it.

### 2. Technical discovery

Establish:

- runtime shape
- required technology constraints
- authentication/authorization
- data ownership
- integrations
- deployment
- environments
- security/privacy boundaries
- reliability/performance expectations

Primary output:

```text
architecture.md
```

### 3. Coding standards initialization

Establish repository-wide implementation rules from the approved architecture and selected stack:

- repository/module organization
- dependency direction
- naming and type conventions
- API coding conventions
- persistence/migrations
- error handling
- security coding rules
- testing and automated quality gates
- logging/observability
- integration patterns
- frontend and AI/LLM coding rules when applicable

Primary output:

```text
coding-standards.md
```

Prefer framework-native conventions and automated enforcement. Do not move system topology or feature-specific requirements into this file.

### 4. UI/UX discovery

Only if the project has a UI.

Establish:

- primary surfaces
- design-system/component approach
- navigation
- responsive targets
- accessibility target
- shared interaction patterns
- important destructive/high-risk actions

Primary output:

```text
ui-ux-guidelines.md
```

### 5. Delivery initialization

Establish:

- current milestone
- first meaningful vertical slice
- blockers
- open decisions
- next action

Primary output:

```text
progress-tracker.md
```

### 6. First feature

If enough is known, create:

```text
specs/01_<feature-name>_spec.md
```

Then use the `spec-authoring` skill for detailed feature specification.

---

## Recommendation style

When proposing an architecture-significant choice, use:

```text
Recommendation:
{{CHOICE}}

Why:
{{SHORT_RATIONALE}}

Main trade-off:
{{DOWNSIDE}}

Status:
Proposed — needs approval
```

Do not overwhelm the user with exhaustive option comparisons unless needed.

---

## Document ownership

Each fact should have one primary home.

| Document | Owns |
|---|---|
| `project-overview.md` | problem, users, goals, scope, non-goals, product constraints |
| `architecture.md` | system boundaries, services, data ownership, deployment, major security/reliability decisions |
| `coding-standards.md` | repository and implementation conventions |
| `ui-ux-guidelines.md` | reusable UI/UX and accessibility rules |
| `specs/*` | one feature's behavior, API, data, frontend, acceptance, testing |
| `progress-tracker.md` | current milestone, blockers, decisions, next actions |
| `AGENTS.md` | concise repository-wide agent operating rules |
| `CLAUDE.md` | Claude-specific adapter only |

Prefer links over duplicated rules.

For detailed ownership guidance, read:

```text
references/document-ownership.md
```

---

## Document status

Substantive project-context documents should expose their status:

```text
Draft
Review
Approved
Superseded
```

Default generated documents to `Draft`.

Do not mark them `Approved` merely because the agent created them.

---

## Approval gates

### Product gate

Before locking architecture, validate:

- problem
- target users
- MVP scope
- non-goals
- core journeys
- major constraints

### Architecture gate

Before treating architecture as authoritative, validate:

- major technology choices
- data ownership
- authentication/authorization
- integrations
- deployment model
- sensitive-data handling
- expensive-to-reverse trade-offs

### Implementation-readiness gate

Before feature implementation:

- project context is internally consistent
- no hidden high-impact decision would force the implementer to guess
- first feature is identified
- its behavior can be specified
- acceptance criteria can be written

---

## Assumption policy

Assumptions must be:

- explicit
- bounded
- reversible where possible
- located in the owning document
- never presented as confirmed requirements

High-impact assumptions remain open decisions until approved.

---

## Repository-aware bootstrap

If code already exists, derive context from reality.

Inspect:

- manifests
- directories/modules
- schemas
- routes
- tests
- environment examples
- CI
- deployment config

If code and proposed documentation disagree, surface the mismatch.

Do not rewrite documentation merely to hide an architectural inconsistency.

---

## Security and privacy

Always determine whether the project handles:

- credentials
- personal information
- financial/health/confidential data
- uploaded files
- payments
- secrets/tokens
- user-generated content
- URLs or remote content
- privileged administrative actions

Make relevant trust boundaries explicit.

Do not invent regulatory obligations.

---

## AI/LLM projects

If AI/LLM functionality exists, additionally determine:

- model providers
- whether user/client data leaves the deployment boundary
- retrieval/data-source boundaries
- tool/action permissions
- human approval requirements for consequential actions
- evaluation strategy
- prompt/model version management
- cost/latency constraints
- fallback behavior
- safety/abuse considerations
- observability without leaking sensitive content

---

## Cross-document validation

Before approval, validate the generated context.

Read:

```text
references/validation-checklist.md
```

At minimum check:

- architecture supports product scope
- data ownership is unambiguous
- permissions match user roles
- deployment matches constraints
- design conventions fit the architecture/framework
- UI rules support primary journeys
- first milestone is realistic
- no high-impact unknown is hidden
- documents do not materially contradict each other

---

## First feature selection

Prefer a meaningful vertical slice that:

- exercises core architecture
- produces visible user value
- validates important assumptions
- is small enough to complete end to end

A strong first slice often covers:

```text
user action
→ API/application logic
→ persistence/integration
→ UI/result
→ automated tests
```

Avoid starting with peripheral infrastructure unless infrastructure itself is the product.

---

## Updating `AGENTS.md`

During bootstrap, replace project placeholders only when known.

Prefer repository evidence for:

- runtime
- package manager
- install command
- test command
- lint command
- typecheck command
- build command

Never invent commands.

---

## Anti-patterns

Do not:

- ask the user to manually fill every template
- ask dozens of questions at once
- fill unknown fields just to make documents look complete
- present recommendations as approved decisions
- duplicate the same rule across several files
- over-document irrelevant detail
- continue discovery indefinitely after the important decisions are known

The purpose is implementation-ready context, not perfect paperwork.

---

## Completion criteria

Bootstrap is complete when:

- [ ] `project-overview.md` accurately captures product intent and scope.
- [ ] `architecture.md` captures approved/proposed system structure and boundaries.
- [ ] `coding-standards.md` provides enough conventions for consistent implementation.
- [ ] `ui-ux-guidelines.md` is usable if a UI exists.
- [ ] `progress-tracker.md` contains milestone, blockers, decisions, and next action.
- [ ] `AGENTS.md` contains real project environment/commands where known.
- [ ] high-impact unknowns are resolved or explicitly visible.
- [ ] proposals are not misrepresented as confirmed facts.
- [ ] project documents do not materially contradict each other.
- [ ] the first feature has been selected.
- [ ] the next workflow is clear.
- [ ] important product/architecture decisions have human approval, or remain marked Draft/Review.

---

## Final handoff

End with a concise summary:

```text
Bootstrap complete

Created/updated
- ...

Approved decisions
- ...

Proposed decisions
- ...

Open decisions
- ...

Assumptions
- ...

First feature
- ...

Next workflow
- spec-authoring
```

Keep detailed knowledge in the files, not in the conversational handoff.
