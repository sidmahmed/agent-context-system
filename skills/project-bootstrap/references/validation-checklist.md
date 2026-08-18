# Project Bootstrap Validation Checklist

Load before presenting bootstrap context for approval.

# Product consistency

- [ ] Problem and target users are clear.
- [ ] Core journeys align with stated goals.
- [ ] MVP scope is distinguishable from future scope.
- [ ] Non-goals do not conflict with required behavior.
- [ ] Success criteria are meaningful where measurable.
- [ ] Product constraints are represented in architecture.

# Architecture consistency

- [ ] Every major external system has a documented relationship.
- [ ] Data ownership is unambiguous.
- [ ] User roles map to authorization behavior.
- [ ] Authentication model matches product requirements.
- [ ] Deployment matches cloud/network constraints.
- [ ] Sensitive data has explicit trust boundaries.
- [ ] External-service failure behavior is at least directionally understood.
- [ ] Architecture does not depend on an unapproved high-impact assumption.

# Engineering design consistency

- [ ] Repository structure fits selected frameworks.
- [ ] Dependency direction matches architecture boundaries.
- [ ] API conventions can support first feature.
- [ ] Persistence strategy matches the data architecture.
- [ ] Error-handling approach is explicit.
- [ ] Test strategy can verify first feature.
- [ ] Major external integrations can be isolated/mockable.
- [ ] No unnecessary abstraction has been mandated prematurely.

# UI/UX consistency

If UI exists:

- [ ] Primary journeys have plausible surfaces/navigation.
- [ ] Responsive target is known.
- [ ] Accessibility target is stated.
- [ ] Loading/empty/error/success states are expected.
- [ ] High-risk/destructive actions have an interaction principle.
- [ ] Project-wide guidelines do not duplicate feature-specific design.

# AI/LLM systems

If relevant:

- [ ] Model/provider boundary is known or explicitly open.
- [ ] Sensitive-data handling with models is explicit.
- [ ] Tool/action permissions are defined.
- [ ] Human approval requirements are defined for consequential actions.
- [ ] Grounding/evaluation approach is at least directionally defined.
- [ ] Logs/telemetry avoid leaking sensitive prompt/content data.

# Delivery readiness

- [ ] Current milestone is defined.
- [ ] First vertical slice is identified.
- [ ] Known blockers are visible.
- [ ] High-impact open decisions are visible.
- [ ] Next action is explicit.
- [ ] First feature can be specified without inventing major requirements.

# Contradiction scan

Specifically compare:

```text
project-overview.md ↔ architecture.md
architecture.md     ↔ coding-standards.md
project-overview.md ↔ ui-ux-guidelines.md
architecture.md     ↔ first feature spec
progress-tracker.md ↔ actual document status
```

Look for contradictions such as:

- "no external data transfer" vs external SaaS processing
- anonymous product vs mandatory authentication
- single-tenant product vs tenant-scoped data model
- offline requirement vs network-only workflow
- required auditability vs destructive hard deletes
- approved stack vs incompatible repository tooling

Resolve contradictions in the owning source of truth rather than documenting both.
