# Project Bootstrap Discovery Guide

Load this reference only when additional discovery is needed.

The questions below are a **question bank**, not a mandatory questionnaire.

Ask only what materially affects the current project.

# 1. Product discovery

## Problem

Useful questions:

- What problem are you trying to solve?
- Who experiences this problem?
- How is it handled today?
- What is painful or inefficient about the current approach?
- What outcome would make the product worth using?

## Users

- Who is the primary user?
- Are there secondary users?
- Are there administrators/operators?
- Do different users have different permissions?

## Core journeys

- What are the 2–5 most important things a user needs to accomplish?
- Which journey is essential for the MVP?
- Which workflows are explicitly not part of V1?

## Scope

- What must be in the first usable release?
- What should deliberately wait?
- Is this prototype, internal tool, MVP, or production product?

## Success

- How would you measure success?
- Is there a business, operational, quality, or adoption target?

## Constraints

Only ask relevant questions:

- Is there a deadline?
- Is there a fixed budget?
- Must the project use an existing technology stack?
- Must it run in a specific cloud or environment?
- Are there integrations it must use?
- Is sensitive/client data involved?
- Are there geographical/data-residency constraints?

# 2. Technical discovery

## Runtime

Determine:

- browser application
- mobile
- desktop
- API
- CLI
- background service
- combination

Ask only if unclear.

## Expected usage

Potentially important:

- approximate user count
- concurrency
- request volume
- data volume
- batch vs real time
- latency expectations

Do not demand detailed capacity estimates for an early prototype if they will not affect architecture.

## Identity

Ask when relevant:

- Is authentication required?
- Existing identity provider?
- Individual or organization accounts?
- Multiple tenants?
- Roles/permissions?
- Anonymous sessions?

## Data

Clarify:

- main business entities
- source of truth
- user-created vs imported data
- sensitive data
- retention/deletion
- search/reporting requirements
- offline requirements
- auditability

## Integrations

For each major integration determine:

- required or optional
- inbound/outbound
- synchronous/asynchronous
- expected failure behavior
- credentials/authentication
- sensitive data crossing the boundary

## Deployment

Ask only what matters:

- existing cloud requirement
- private network requirement
- SaaS vs on-premise
- deployment ownership
- production environments
- data residency
- availability target

# 3. Coding standards initialization

Prefer framework defaults and automated enforcement unless requirements justify alternatives. The goal is to establish how code will be written and organized, not to duplicate system architecture.

Potential decisions:

- monorepo vs separate repositories
- backend layering
- schema/type library
- migration tooling
- API error envelope
- background jobs
- integration adapters
- test pyramid
- observability stack

These are often better **recommended** than asked directly.

# 4. UI/UX discovery

Only for projects with UI.

Clarify when important:

- existing Figma/design system?
- existing brand?
- desktop/mobile priority?
- accessibility requirement?
- target device sizes?
- primary navigation model?
- high-risk/destructive actions?
- complex tables/data visualization?
- offline/degraded mode?

If no design language exists, propose simple accessible defaults.

# 5. AI/LLM discovery

For AI systems, consider:

## Models

- allowed providers
- on-device/local requirement
- private cloud requirement
- model portability
- latency/cost constraints

## Data

- can prompts/content leave the client environment?
- may providers retain data?
- sensitive documents?
- data residency?
- embeddings/vector store location?

## Actions

- read-only vs state-changing tools
- human approval for consequential actions
- audit requirements
- tool permission boundaries

## Quality

- what constitutes a correct answer?
- grounded sources?
- hallucination tolerance?
- evaluation dataset?
- human review requirement?

# 6. Question batching

Prefer:

```text
I understand the users, MVP workflow, and required Azure deployment.

The three decisions that still materially affect the architecture are:

1. Should employees sign in through your existing Microsoft Entra ID?
2. Will uploaded client documents be allowed to leave your Azure environment?
3. Roughly how long do those documents need to be retained?
```

Avoid:

```text
Please answer these 42 questions...
```

# 7. Stop asking when

Discovery is sufficient when:

- product intent is coherent
- architecture-significant constraints are known
- remaining unknowns are low-impact or can be explicitly deferred
- first feature can be specified without inventing major requirements
