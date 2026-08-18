# Feature Spec: {{FEATURE_NAME}}

## Metadata

| Field | Value |
|---|---|
| Spec ID | `SPEC-001` |
| Status | Draft / Review / Approved / In Progress / Implemented / Verified |
| Owner | `{{OWNER}}` |
| Created | `{{YYYY-MM-DD}}` |
| Last updated | `{{YYYY-MM-DD}}` |
| Target release/milestone | `{{RELEASE}}` |
| Depends on | `{{DEPENDENCIES}}` |
| Related specs | `{{RELATED_SPECS}}` |
| Implementation PR(s) | `{{PR_LINKS}}` |

## 1. Summary

In 2–5 sentences, describe what this feature does and the outcome it creates.

`{{FEATURE_SUMMARY}}`

## 2. Problem

### User/business problem

`{{PROBLEM}}`

### Evidence / context

`{{WHY_WE_BELIEVE_THIS_PROBLEM_EXISTS}}`

## 3. Goals

- `{{GOAL_1}}`
- `{{GOAL_2}}`
- `{{GOAL_3}}`

## 4. Non-goals

- `{{NON_GOAL_1}}`
- `{{NON_GOAL_2}}`

## 5. Users and permissions

| Actor/persona | Need | Allowed actions | Restricted actions |
|---|---|---|---|
| `{{USER}}` | `{{NEED}}` | `{{ALLOWED}}` | `{{RESTRICTED}}` |

## 6. User stories / jobs

- As a `{{USER}}`, I want `{{ACTION}}` so that `{{OUTCOME}}`.
- As a `{{USER}}`, I want `{{ACTION}}` so that `{{OUTCOME}}`.

## 7. User flow

Describe the primary happy path.

1. `{{STEP_1}}`
2. `{{STEP_2}}`
3. `{{STEP_3}}`

### Alternate flows

- `{{ALTERNATE_FLOW}}`

### Failure/recovery flows

- `{{FAILURE_FLOW}}`

Use a diagram when the flow is easier to understand visually.

```mermaid
flowchart TD
    A[Start] --> B[User action]
    B --> C{Valid?}
    C -- Yes --> D[Complete operation]
    C -- No --> E[Show actionable error]
```

## 8. Functional requirements

Requirements must be observable and testable.

- **FR-001:** The system shall `{{REQUIREMENT}}`.
- **FR-002:** The system shall `{{REQUIREMENT}}`.
- **FR-003:** When `{{CONDITION}}`, the system shall `{{BEHAVIOR}}`.
- **FR-004:** The system shall not `{{PROHIBITED_BEHAVIOR}}`.

## 9. Business rules

| ID | Rule | Rationale/source |
|---|---|---|
| BR-001 | `{{RULE}}` | `{{WHY_OR_SOURCE}}` |

Include precedence when rules can conflict.

## 10. Frontend / UI specification

Delete this section if the feature has no frontend impact.

### Entry points
- `{{ROUTE_SCREEN_COMPONENT_ENTRY}}`

### Screens/components

| Surface | Purpose | Key elements | States |
|---|---|---|---|
| `{{SCREEN}}` | `{{PURPOSE}}` | `{{ELEMENTS}}` | Loading / Empty / Error / Success / Disabled |

### Interaction behavior

- `{{INTERACTION_1}}`
- `{{INTERACTION_2}}`

### Form fields

| Field | Type | Required? | Validation | Default | Error copy/behavior |
|---|---|---:|---|---|---|
| `{{FIELD}}` | `{{TYPE}}` | Yes/No | `{{RULE}}` | `{{DEFAULT}}` | `{{ERROR}}` |

### Responsive behavior

- Small screen: `{{BEHAVIOR}}`
- Medium screen: `{{BEHAVIOR}}`
- Large screen: `{{BEHAVIOR}}`

### Accessibility

- Keyboard behavior: `{{BEHAVIOR}}`
- Focus behavior: `{{BEHAVIOR}}`
- Screen-reader semantics: `{{BEHAVIOR}}`
- Announcements/status messages: `{{BEHAVIOR}}`

Shared styling and accessibility rules come from `../ui-ux-guidelines.md`.

## 11. API specification

Delete if no API changes are required.

### API-001 — `{{METHOD}} {{PATH}}`

**Purpose:** `{{PURPOSE}}`

**Authentication/authorization:** `{{AUTH_RULE}}`

**Request**

```json
{
  "example": "{{VALUE}}"
}
```

**Validation**
- `{{RULE}}`

**Success response — `{{STATUS_CODE}}`**

```json
{
  "id": "{{ID}}",
  "example": "{{VALUE}}"
}
```

**Error responses**

| Status | Stable error code | Condition | Retryable? |
|---:|---|---|---|
| 400 | `invalid_request` | `{{CONDITION}}` | No |
| 401 | `unauthorized` | `{{CONDITION}}` | No |
| 403 | `forbidden` | `{{CONDITION}}` | No |
| 404 | `not_found` | `{{CONDITION}}` | No |
| 409 | `conflict` | `{{CONDITION}}` | Maybe |
| 429 | `rate_limited` | `{{CONDITION}}` | Yes |
| 500 | `internal_error` | Unexpected failure | Maybe |

**Idempotency:** `{{POLICY}}`

**Pagination/filtering/sorting:** `{{POLICY_OR_NA}}`

**Rate limits:** `{{POLICY_OR_NA}}`

**Backward compatibility:** `{{POLICY}}`

## 12. Data specification

Delete if no data changes are required.

### Data model

| Entity/table | Field | Type | Null? | Default | Constraints | Notes |
|---|---|---|---:|---|---|---|
| `{{ENTITY}}` | `{{FIELD}}` | `{{TYPE}}` | Yes/No | `{{DEFAULT}}` | `{{CONSTRAINT}}` | `{{NOTES}}` |

### Relationships

`{{RELATIONSHIPS}}`

### Data rules

- **DATA-001:** `{{RULE}}`
- **DATA-002:** `{{RULE}}`

### Migration

- Migration required: Yes / No
- Backfill required: Yes / No
- Backward-compatible rollout: `{{APPROACH}}`
- Rollback considerations: `{{APPROACH}}`

### Retention / deletion

`{{POLICY}}`

## 13. Backend / application behavior

Describe feature-specific orchestration and business logic, without repeating repository-wide patterns.

### Use case / command

`{{USE_CASE}}`

### Processing sequence

1. `{{STEP}}`
2. `{{STEP}}`
3. `{{STEP}}`

### Transaction boundary

`{{BOUNDARY}}`

### Concurrency / duplicate handling

`{{POLICY}}`

## 14. External dependencies and integrations

| Dependency | Purpose | Failure behavior | Timeout | Retry | Fallback |
|---|---|---|---|---|---|
| `{{SERVICE}}` | `{{PURPOSE}}` | `{{FAILURE}}` | `{{TIMEOUT}}` | `{{RETRY}}` | `{{FALLBACK}}` |

## 15. Security and privacy

- **SEC-001:** Authorization rule: `{{RULE}}`
- **SEC-002:** Sensitive data handled: `{{DATA_OR_NONE}}`
- **SEC-003:** Logging redaction: `{{RULE}}`
- Threats/abuse cases: `{{THREATS}}`
- Audit requirement: `{{AUDIT}}`

## 16. Non-functional requirements

- **NFR-001 Performance:** `{{MEASURABLE_TARGET}}`
- **NFR-002 Reliability:** `{{MEASURABLE_TARGET}}`
- **NFR-003 Scalability:** `{{EXPECTED_SCALE}}`
- **NFR-004 Accessibility:** `{{TARGET}}`
- **NFR-005 Compatibility:** `{{TARGET}}`

Avoid subjective requirements such as “fast,” “secure,” or “user friendly” without measurable or reviewable criteria.

## 17. Observability and analytics

### Operational telemetry
- Logs: `{{EVENTS_FIELDS}}`
- Metrics: `{{METRICS}}`
- Traces: `{{SPAN_BOUNDARIES}}`
- Alerts: `{{ALERTS}}`

### Product analytics
- Event: `{{EVENT_NAME}}`
- Trigger: `{{TRIGGER}}`
- Properties: `{{PROPERTIES}}`
- Purpose: `{{DECISION_THE_EVENT_SUPPORTS}}`

Do not collect telemetry without a clear operational or product need.

## 18. Edge cases and failure modes

| Case | Expected behavior |
|---|---|
| Empty input/data | `{{BEHAVIOR}}` |
| Duplicate request | `{{BEHAVIOR}}` |
| Concurrent update | `{{BEHAVIOR}}` |
| Dependency timeout | `{{BEHAVIOR}}` |
| Partial failure | `{{BEHAVIOR}}` |
| Permission change mid-flow | `{{BEHAVIOR}}` |
| Stale client state | `{{BEHAVIOR}}` |

Add feature-specific cases.

## 19. Acceptance criteria

Use observable outcomes. Given/When/Then is recommended when it improves clarity.

### AC-001 — `{{SCENARIO_NAME}}`

**Given** `{{PRECONDITION}}`  
**When** `{{ACTION}}`  
**Then** `{{EXPECTED_RESULT}}`

### AC-002 — `{{SCENARIO_NAME}}`

**Given** `{{PRECONDITION}}`  
**When** `{{ACTION}}`  
**Then** `{{EXPECTED_RESULT}}`

### Completion checklist

- [ ] AC-001 verified
- [ ] AC-002 verified
- [ ] Error states verified
- [ ] Permission/security behavior verified where applicable
- [ ] Responsive/accessibility behavior verified where applicable

## 20. Testing strategy

Map tests back to requirements/acceptance criteria.

| Test level | Scenario | Covers | Location / planned file |
|---|---|---|---|
| Unit | `{{SCENARIO}}` | FR-001 | `{{PATH}}` |
| Integration | `{{SCENARIO}}` | API-001, DATA-001 | `{{PATH}}` |
| E2E | `{{SCENARIO}}` | AC-001 | `{{PATH}}` |

### Test data

`{{FIXTURES_FACTORIES_SYNTHETIC_DATA}}`

### Manual verification

Only list checks that cannot reasonably be automated.

- `{{CHECK}}`

## 21. Rollout and migration

- Feature flag: `{{YES_NO_AND_NAME}}`
- Rollout stages: `{{PLAN}}`
- Backfill: `{{PLAN_OR_NA}}`
- Monitoring during rollout: `{{METRICS_ALERTS}}`
- Rollback trigger: `{{TRIGGER}}`
- Rollback procedure: `{{PROCEDURE}}`

## 22. Dependencies and sequencing

### Must exist first
- `{{DEPENDENCY}}`

### Can be parallelized
- `{{WORKSTREAM}}`

### Blocks
- `{{DOWNSTREAM_WORK}}`

## 23. Open questions

Do not bury unresolved product or contract decisions in implementation notes.

| ID | Question | Impact if unresolved | Owner | Due | Status |
|---|---|---|---|---|---|
| Q-001 | `{{QUESTION}}` | High/Med/Low | `{{OWNER}}` | `{{DATE}}` | Open |

## 24. Decisions made during specification

| Date | Decision | Why | Affected sections |
|---|---|---|---|
| `{{DATE}}` | `{{DECISION}}` | `{{RATIONALE}}` | `{{SECTIONS}}` |

## 25. Implementation notes

Use sparingly for feature-specific constraints that are useful to implementers but are not repository-wide design rules.

- `{{NOTE}}`

## 26. Change history

| Date | Change | Author |
|---|---|---|
| `{{DATE}}` | Initial draft | `{{AUTHOR}}` |
