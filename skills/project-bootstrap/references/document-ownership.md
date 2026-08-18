# Project Context Document Ownership

Load when deciding where project knowledge should be written.

# project-overview.md

Owns:

- problem
- product vision
- target users
- core journeys
- goals/non-goals
- current scope
- success measures
- product principles
- external/product constraints
- domain glossary

Avoid:

- detailed endpoint payloads
- database fields
- module dependency rules
- feature-specific UI states

# architecture.md

Owns:

- system context
- containers/services
- deployment
- trust boundaries
- data ownership
- major integrations
- consistency model
- cross-cutting security/reliability/performance
- architecture-significant decisions

Avoid:

- ordinary coding style
- specific feature acceptance criteria
- detailed screen behavior

# coding-standards.md

Owns repository-wide rules for how code is written, structured, validated, tested, secured, and reviewed:


- repository organization
- dependency direction
- naming conventions
- API conventions
- persistence conventions
- state management
- error handling
- integration adapter patterns
- logging conventions
- testing strategy
- dependency policy

Avoid:

- product goals
- user journeys
- cloud topology
- feature-specific requirements

# ui-ux-guidelines.md

Owns:

- design-system conventions
- reusable layout/typography/color rules
- component behavior
- navigation principles
- responsive principles
- accessibility
- content/microcopy conventions
- common application states
- destructive-action principles

Avoid:

- exact fields for one feature
- business rules
- endpoint behavior

# specs/*.md

Owns one feature end to end:

- summary/problem
- feature goals/non-goals
- users/permissions
- user flows
- functional requirements
- feature-specific frontend
- API contract changes
- data changes
- backend behavior
- security/privacy requirements
- NFRs
- observability
- edge cases
- acceptance criteria
- tests
- rollout
- open questions

# progress-tracker.md

Owns current state:

- phase/milestone
- active feature statuses
- blockers
- current open decisions
- next actions
- handoff

Avoid long history.

# AGENTS.md

Owns:

- cross-agent repository operating instructions
- context-loading rules
- real project commands
- definition of done
- compact engineering expectations

Do not turn it into project documentation.

# CLAUDE.md

Owns only Claude-specific differences or imports.

Keep it thin.
