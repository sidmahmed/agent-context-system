# Architecture

> System-level source of truth for structure, boundaries, constraints, quality attributes, deployment, and important architectural decisions.  
> Feature behavior belongs in `specs/`. Repository-wide coding and implementation rules belong in `coding-standards.md`.

## 1. Architecture status

- **Status:** Proposed / Approved / Evolving
- **Architecture owner:** `{{OWNER}}`
- **Last reviewed:** `{{YYYY-MM-DD}}`
- **Applies to release/version:** `{{VERSION}}`

## 2. Architecture goals

List the qualities the architecture must enable.

1. `{{QUALITY_GOAL_1}}`
2. `{{QUALITY_GOAL_2}}`
3. `{{QUALITY_GOAL_3}}`

Examples: security, maintainability, low operational complexity, low latency, auditability, offline support.

## 3. Constraints

Only architecture-relevant constraints belong here.

- `{{ARCH_CONSTRAINT_1}}`
- `{{ARCH_CONSTRAINT_2}}`
- `{{ARCH_CONSTRAINT_3}}`

## 4. System context

Describe the software system, its users, and external systems.

```mermaid
flowchart LR
    U[{{PRIMARY_USER}}] --> S[{{PROJECT_NAME}}]
    S --> E1[{{EXTERNAL_SYSTEM_1}}]
    S --> E2[{{EXTERNAL_SYSTEM_2}}]
```

### External actors and systems

| Actor/system | Relationship | Protocol/interface | Trust boundary? |
|---|---|---|---|
| `{{ACTOR_OR_SYSTEM}}` | `{{RELATIONSHIP}}` | `{{PROTOCOL}}` | Yes / No |

## 5. Container / service view

Describe deployable or independently running units.

```mermaid
flowchart TB
    UI[Web / Mobile Client]
    API[Application API]
    WORKER[Background Worker]
    DB[(Primary Database)]
    EXT[External Service]

    UI --> API
    API --> DB
    API --> EXT
    API --> WORKER
    WORKER --> DB
```

Replace this example with the real system.

| Container/service | Responsibility | Technology | Owns data? | Exposes |
|---|---|---|---|---|
| `{{SERVICE}}` | `{{RESPONSIBILITY}}` | `{{TECH}}` | `{{DATA}}` | `{{INTERFACE}}` |

## 6. Component boundaries

For each major container, describe important internal modules and dependency direction.

### `{{CONTAINER_NAME}}`

```text
{{ENTRYPOINT}}
    -> {{APPLICATION_LAYER}}
        -> {{DOMAIN_LAYER}}
            -> {{PORTS_OR_INTERFACES}}
                -> {{ADAPTERS}}
```

**Allowed dependencies**
- `{{RULE}}`

**Forbidden dependencies**
- `{{RULE}}`

Do not duplicate per-feature module detail from a feature spec.

## 7. Data architecture

### Systems of record

| Data domain | System of record | Writer(s) | Reader(s) | Retention |
|---|---|---|---|---|
| `{{DOMAIN}}` | `{{STORE}}` | `{{WRITER}}` | `{{READERS}}` | `{{RETENTION}}` |

### Data ownership rules

- `{{DATA_OWNERSHIP_RULE_1}}`
- `{{DATA_OWNERSHIP_RULE_2}}`

### Consistency model

`{{TRANSACTIONAL_BOUNDARIES_EVENTUAL_CONSISTENCY_IDEMPOTENCY}}`

Detailed tables, fields, and migrations belong in the relevant feature spec unless they are truly cross-cutting.

## 8. Runtime views

Document only important cross-component scenarios.

### Example: primary request path

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant API
    participant DB

    User->>UI: Action
    UI->>API: Request
    API->>DB: Read/write
    DB-->>API: Result
    API-->>UI: Response
    UI-->>User: Updated state
```

### Critical runtime scenarios

- `{{SCENARIO_1}}`
- `{{SCENARIO_2}}`

## 9. API and integration boundaries

- Internal synchronous interfaces: `{{DETAIL}}`
- Internal asynchronous interfaces: `{{DETAIL}}`
- External APIs: `{{DETAIL}}`
- Authentication between components: `{{DETAIL}}`
- Versioning policy: `{{DETAIL}}`
- Retry/idempotency policy: `{{DETAIL}}`

Feature endpoint payloads belong in feature specs.

## 10. Deployment architecture

```mermaid
flowchart TB
    CLIENT[Client]
    EDGE[Edge / Load Balancer]
    APP[Application Runtime]
    JOBS[Worker Runtime]
    DATA[(Managed Data Store)]
    OBS[Logs / Metrics / Traces]

    CLIENT --> EDGE --> APP
    APP --> DATA
    APP --> JOBS
    APP --> OBS
    JOBS --> DATA
    JOBS --> OBS
```

### Environments

| Environment | Purpose | Data classification | Deployment trigger |
|---|---|---|---|
| Local | Development | Synthetic/local | Manual |
| Test | Automated validation | Non-production | CI |
| Staging | Pre-production | `{{DATA_RULE}}` | `{{TRIGGER}}` |
| Production | User traffic | Production | `{{TRIGGER}}` |

## 11. Cross-cutting architecture

### Security
- Authentication: `{{AUTH}}`
- Authorization: `{{AUTHZ}}`
- Secrets management: `{{SECRETS}}`
- Encryption: `{{ENCRYPTION}}`
- Threat-model assumptions: `{{ASSUMPTIONS}}`

### Privacy
- Personal/sensitive data: `{{DATA_TYPES}}`
- Minimization: `{{RULES}}`
- Retention/deletion: `{{RULES}}`

### Observability
- Logs: `{{LOGGING}}`
- Metrics: `{{METRICS}}`
- Traces: `{{TRACING}}`
- Alerting/SLOs: `{{ALERTS}}`

### Reliability
- Expected availability: `{{TARGET}}`
- Timeouts/retries: `{{POLICY}}`
- Failure isolation: `{{POLICY}}`
- Backup/recovery: `{{POLICY}}`

### Performance and scale
- Expected usage: `{{LOAD}}`
- Latency target: `{{TARGET}}`
- Known bottlenecks: `{{DETAIL}}`
- Scaling strategy: `{{DETAIL}}`

## 12. Architectural decisions

Keep only the current decision summary here. Use a dedicated ADR folder later if decision history becomes substantial.

| ID | Decision | Status | Rationale | Consequences |
|---|---|---|---|---|
| ARCH-001 | `{{DECISION}}` | Proposed / Accepted / Superseded | `{{WHY}}` | `{{TRADEOFFS}}` |

## 13. Risks and technical debt

| ID | Risk/debt | Impact | Likelihood | Mitigation / trigger |
|---|---|---|---|---|
| RISK-001 | `{{RISK}}` | High/Med/Low | High/Med/Low | `{{MITIGATION}}` |

## 14. Architecture review checklist

- [ ] Context diagram reflects real users and external systems.
- [ ] Container/service boundaries reflect actual deployment/runtime boundaries.
- [ ] Data ownership is unambiguous.
- [ ] Trust boundaries and authentication paths are documented.
- [ ] Important failure modes are considered.
- [ ] Deployment and observability are documented.
- [ ] Architecture decisions reflect current reality.
- [ ] No detailed feature requirements are duplicated here.
