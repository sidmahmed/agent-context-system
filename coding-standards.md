# Coding Standards

> Repository-wide source of truth for how production code should be written, structured, validated, tested, and reviewed.
>
> System topology and architecture-significant decisions belong in `architecture.md`. Feature-specific behavior and contracts belong in `specs/`. Shared interface behavior belongs in `ui-ux-guidelines.md`.

**Status:** Draft  
**Last reviewed:** `{{YYYY-MM-DD}}`

## 1. Purpose

These standards exist to make the codebase:

- easy for humans and coding agents to understand
- consistent across features and contributors
- safe to change
- testable by default
- explicit at important boundaries
- resistant to accidental complexity

When this document conflicts with an approved feature spec or architecture decision, follow the precedence defined in `AGENTS.md` and update the stale document rather than maintaining contradictory rules.

## 2. Project toolchain

Replace these placeholders during project bootstrap.

| Area | Standard |
|---|---|
| Primary language/runtime | `{{LANGUAGE_AND_VERSION}}` |
| Package manager | `{{PACKAGE_MANAGER}}` |
| Backend framework | `{{BACKEND_FRAMEWORK_OR_NA}}` |
| Frontend framework | `{{FRONTEND_FRAMEWORK_OR_NA}}` |
| Type/schema validation | `{{TYPE_OR_SCHEMA_LIBRARY}}` |
| Formatter | `{{FORMATTER}}` |
| Linter | `{{LINTER}}` |
| Type checker | `{{TYPE_CHECKER}}` |
| Test framework | `{{TEST_FRAMEWORK}}` |
| Migration tool | `{{MIGRATION_TOOL_OR_NA}}` |

The repository configuration is authoritative for exact tool versions and commands.

## 3. Core coding principles

Use these defaults unless the project has a documented reason not to.

1. **Prefer clarity over cleverness.** Code should be understandable without reconstructing hidden assumptions.
2. **Keep behavior explicit.** Important state changes, dependencies, retries, permissions, and side effects should be visible in the code structure.
3. **Keep units small and cohesive.** A module/function/component should have one clear reason to change.
4. **Separate business logic from infrastructure.** Domain rules should not be coupled unnecessarily to HTTP, database, queue, UI, or vendor-specific APIs.
5. **Validate at boundaries.** Treat external input, persisted data, files, model output, webhooks, and third-party responses as untrusted until validated.
6. **Prefer typed contracts.** Use named request, response, domain, event, and configuration types instead of loosely structured maps where practical.
7. **Fail deliberately.** Expected failure modes should have intentional behavior and stable error categories.
8. **Make changes easy to test.** Avoid hidden global state, hard-coded network calls, and time-dependent behavior without seams for testing.
9. **Avoid speculative abstractions.** Extract shared abstractions after a real pattern exists, not because similar code might appear later.
10. **Minimize change surface.** Implement the smallest coherent change that satisfies the approved behavior.

## 4. Repository and module organization

Document the actual project layout during bootstrap.

```text
{{PROJECT_ROOT}}/
├── {{APPLICATION_DIR}}/
├── {{DOMAIN_OR_CORE_DIR}}/
├── {{INFRASTRUCTURE_DIR}}/
├── {{FRONTEND_DIR_OR_NA}}/
├── {{TEST_DIR}}/
└── ...
```

### Module ownership

| Path/module | Responsibility | May depend on | Must not depend on |
|---|---|---|---|
| `{{PATH}}` | `{{RESPONSIBILITY}}` | `{{ALLOWED}}` | `{{FORBIDDEN}}` |

Rules:

- Organize code around clear responsibilities rather than arbitrary file-size splitting.
- Keep public module surfaces small.
- Avoid circular dependencies.
- Do not use a generic `utils`, `helpers`, or `common` directory as a dumping ground. Name shared code by responsibility.
- Keep vendor-specific code at integration boundaries when practical.
- Follow framework-native structure where it is clear and appropriate before inventing a custom architecture.

## 5. Dependency direction

The exact architecture belongs in `architecture.md`. At code level, dependencies should generally point from volatile delivery/infrastructure concerns toward stable application/domain contracts, not the reverse.

Example only:

```text
presentation / transport
        ↓
application / use cases
        ↓
domain rules
        ↑
ports / interfaces
        ↑
infrastructure adapters
```

Project-specific rules:

- `{{DEPENDENCY_RULE_1}}`
- `{{DEPENDENCY_RULE_2}}`
- `{{DEPENDENCY_RULE_3}}`

Avoid framework or database types leaking through multiple layers unless that coupling is an intentional documented trade-off.

## 6. Naming conventions

Use names that describe purpose rather than implementation trivia.

| Item | Convention | Example |
|---|---|---|
| Files/modules | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| Functions/methods | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| Classes/types | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| Variables | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| Constants | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| Database objects | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| API fields | `{{CONVENTION}}` | `{{EXAMPLE}}` |
| Tests | `{{CONVENTION}}` | `{{EXAMPLE}}` |

Additional rules:

- Prefer domain terminology already defined in `project-overview.md`.
- Avoid unexplained abbreviations.
- Boolean names should normally read as predicates such as `is_active`, `has_access`, or equivalent project convention.
- Function names should describe the result or action, not the internal mechanism.

## 7. Functions and methods

- Keep a function focused on one coherent task.
- Prefer explicit inputs and return values over hidden mutation.
- Avoid long parameter lists; introduce a meaningful typed input object when parameters belong together.
- Do not use boolean flags to make one function behave like several unrelated operations unless the distinction is genuinely simple.
- Keep side-effecting operations distinguishable from pure calculations where practical.
- Return values should have a predictable shape and meaning.
- Avoid catching exceptions only to ignore them.

Project-specific complexity guidance:

- Maximum preferred function size: `{{GUIDELINE_OR_NO_HARD_LIMIT}}`
- Maximum preferred nesting/complexity: `{{GUIDELINE_OR_TOOL_RULE}}`

Use automated complexity limits only when the team has deliberately adopted them.

## 8. Types, schemas, and contracts

- Use `{{TYPE_OR_SCHEMA_LIBRARY}}` for `{{STATIC_RUNTIME_OR_BOTH}}` validation.
- Validate untrusted input at trust boundaries.
- Prefer named contracts for public or cross-module interfaces.
- Distinguish transport DTOs, domain models, and persistence models when their responsibilities differ materially.
- Represent constrained values with enums/literal/validated types when that prevents invalid states.
- Treat third-party and LLM/model output as untrusted input.
- Avoid `any`, untyped dictionaries/maps, or unchecked casts at important boundaries unless justified and localized.

When a contract changes, update the owning feature spec in the same change.

## 9. Comments and documentation

Comments should explain **why**, constraints, or non-obvious consequences, not narrate obvious syntax.

Good reasons to comment:

- business rule provenance
- non-obvious workaround
- security constraint
- unusual performance trade-off
- compatibility requirement
- deliberately surprising implementation choice

Avoid:

- commented-out dead code
- stale TODOs without ownership/context
- comments that merely restate the next line
- duplicating feature requirements in source comments when the spec is the source of truth

### Public interfaces

Document public modules/functions/types according to `{{DOCSTRING_OR_API_DOC_STANDARD}}` when documentation materially helps consumers.

## 10. Configuration and environment variables

- Configuration should be explicit and environment-driven where appropriate.
- Validate required configuration at startup, not at the first code path that happens to use it.
- Never commit secrets.
- Provide safe examples in `.env.example` or equivalent without real credentials.
- Give configuration keys stable names and document units/formats.
- Prefer typed configuration objects over scattered environment lookups throughout the codebase.

## 11. Error handling

Classify expected errors so callers and users receive deliberate behavior.

| Category | Example | Expected handling |
|---|---|---|
| Validation | Invalid input | Actionable validation response/message |
| Authentication | Missing/invalid identity | Standard unauthenticated behavior |
| Authorization | Valid user lacks permission | Standard forbidden behavior |
| Not found | Missing resource | Stable not-found result |
| Conflict | Stale/concurrent/incompatible update | Explicit conflict behavior |
| Dependency | External service unavailable | Timeout/retry/fallback according to policy |
| Internal defect | Unexpected exception | Safe generic response plus diagnostic telemetry |

Rules:

- Do not expose stack traces, secrets, SQL, internal paths, or sensitive payloads to end users.
- Preserve useful causal context internally when wrapping errors.
- Do not retry non-idempotent operations unless duplicate execution is safely controlled.
- Do not use exceptions for ordinary branch logic when a normal result type is clearer.

## 12. API coding standards

Feature-specific endpoints belong in `specs/`. Shared API implementation conventions live here.

- Base path/versioning: `{{API_VERSIONING}}`
- Resource naming: `{{RESOURCE_NAMING}}`
- Request/response casing: `{{CASING}}`
- Pagination: `{{PAGINATION_STANDARD}}`
- Filtering/sorting: `{{FILTER_STANDARD}}`
- Idempotency: `{{IDEMPOTENCY_STANDARD}}`
- Correlation/request IDs: `{{REQUEST_ID_STANDARD}}`
- Error envelope: `{{ERROR_STANDARD}}`

Example error shape if adopted by the project:

```json
{
  "error": {
    "code": "stable_machine_readable_code",
    "message": "Safe human-readable message",
    "request_id": "optional-correlation-id",
    "details": {}
  }
}
```

Rules:

- Validate requests at the API boundary.
- Enforce authorization server-side.
- Keep stable machine-readable error codes separate from user-facing prose.
- Avoid leaking persistence models directly as public API contracts unless intentional.
- Prefer additive backward-compatible contract changes unless a breaking version is explicitly approved.

## 13. Persistence and database coding standards

- Migration tool: `{{MIGRATION_TOOL}}`
- Transaction policy: `{{TRANSACTION_POLICY}}`
- Identifier standard: `{{ID_STANDARD}}`
- Timestamp/time-zone standard: `{{TIME_STANDARD}}`
- Query/repository pattern: `{{QUERY_PATTERN}}`
- Soft-delete policy: `{{POLICY}}`
- Audit fields: `{{POLICY}}`

Rules:

- Schema changes must be represented by migrations, not ad hoc production mutation.
- Avoid destructive migrations in the same deployment step that removes application compatibility unless rollout explicitly permits it.
- Use transactions around operations that must succeed or fail as one unit.
- Avoid N+1 access patterns and unbounded queries on potentially large collections.
- Parameterize queries; never construct SQL from untrusted string concatenation.
- Keep feature-specific tables/fields and migration behavior in the owning feature spec.

## 14. State management

### Server-authoritative state

`{{SERVER_STATE_APPROACH}}`

### Client state

`{{CLIENT_STATE_APPROACH}}`

Rules:

- Distinguish persisted/server-authoritative state from ephemeral presentation state.
- Avoid maintaining multiple writable sources of truth for the same state.
- Define cache invalidation for mutable server data.
- Keep state transitions explicit for complex workflows.

## 15. External integrations

For each external service:

- use a dedicated client/adapter boundary
- set explicit timeouts
- validate responses
- define retry behavior only for retry-safe failures
- use idempotency where duplicate execution is possible
- translate vendor-specific failures into project-level error categories
- make calls replaceable with fakes/mocks for tests
- keep credentials in approved secrets/configuration mechanisms

Do not spread vendor SDK calls throughout business logic.

## 16. Background and asynchronous work

- Queue/scheduler: `{{TECH_OR_NA}}`
- Delivery semantics: `{{DELIVERY_SEMANTICS}}`
- Retry policy: `{{POLICY}}`
- Dead-letter/failure handling: `{{POLICY}}`
- Idempotency strategy: `{{POLICY}}`

Rules:

- Jobs should be safe under the documented delivery semantics.
- Include enough context for observability without embedding secrets or unnecessary sensitive payloads.
- Long-running jobs should expose progress/status when product behavior requires it.
- Failed work should be diagnosable and recoverable according to feature requirements.

## 17. Logging, metrics, and tracing

- Structured logging format: `{{FORMAT}}`
- Required context fields: `{{FIELDS}}`
- Sensitive fields never logged: `{{FIELDS}}`
- Metrics naming: `{{CONVENTION}}`
- Trace propagation: `{{CONVENTION}}`

Logs should make it possible to determine:

1. what operation occurred
2. which request/job/context it belonged to
3. whether it succeeded
4. which stable failure category occurred when it failed

Do not log secrets, raw credentials, access tokens, or sensitive payloads unless explicitly approved and safely handled.

## 18. Security coding standards

- Enforce authorization on trusted server-side boundaries.
- Validate and normalize untrusted input.
- Encode/escape output for the destination context.
- Use parameterized database queries.
- Use least-privilege credentials and service permissions.
- Keep secrets out of source, logs, fixtures, screenshots, and context files.
- Treat file upload, archive extraction, remote URL fetching, deserialization, template rendering, shell execution, and dynamic code execution as high-risk boundaries.
- Use cryptographic primitives through maintained libraries; do not implement custom cryptography.
- Protect state-changing operations against relevant replay/forgery risks.
- Define safe size/time limits for user-controlled files, payloads, queries, and expensive operations.

Feature-specific security requirements belong in the feature spec.

## 19. AI/LLM coding standards

Delete or mark not applicable if the project contains no AI/LLM functionality.

- Treat model output as untrusted data.
- Validate structured model output against explicit schemas before use.
- Keep tool/action permissions narrower than the model's conversational capability.
- Require deterministic application checks for authorization, policy, pricing, permissions, and irreversible operations.
- Do not rely on prompts alone to enforce hard security boundaries.
- Keep prompts/templates version-controlled when they materially affect product behavior.
- Keep provider-specific SDK usage behind adapters where portability or testability matters.
- Avoid logging sensitive prompts, retrieved context, or model outputs by default.
- Write automated evaluations for behavior that cannot be adequately expressed as deterministic unit tests.

## 20. Frontend coding standards

Delete or mark not applicable for projects without a frontend.

- Prefer existing design-system components before creating new primitives.
- Keep business rules out of presentation components.
- Separate server state from local UI state.
- Keep components focused; extract reusable behavior when reuse is real.
- Use semantic HTML/native controls before custom equivalents.
- Do not suppress accessibility behavior for visual convenience.
- Handle loading, empty, success, validation, permission, and failure states defined by the feature spec.
- Avoid hidden side effects during render/evaluation phases.
- Keep network/data access in the project's approved data-access layer or framework pattern.

Shared UX behavior belongs in `ui-ux-guidelines.md`.

## 21. Testing standards

### Unit tests

Use for:

- business rules
- pure transformations
- validation
- state transitions
- local failure behavior

### Integration tests

Use for:

- database behavior
- framework wiring
- API boundaries
- integration adapters
- serialization/contracts

### Contract tests

Use where a stable internal/external contract has meaningful compatibility risk.

### End-to-end tests

Use for critical user journeys. Keep the suite focused and stable.

Rules:

- Tests should describe behavior, not implementation trivia.
- Every practical bug fix should include a regression test.
- Map important acceptance criteria to automated tests in the feature spec.
- Avoid real third-party network calls in ordinary automated tests.
- Use deterministic clocks/randomness/IDs where nondeterminism would make tests flaky.
- Prefer representative factories/fixtures over giant opaque fixture dumps.
- A test should fail for the behavior it claims to verify.

Project thresholds:

- Required coverage policy: `{{COVERAGE_POLICY_OR_NONE}}`
- Required test commands: see `AGENTS.md`

## 22. Dependencies

Before adding a production dependency, consider:

- whether the standard library/framework already solves the need
- maintenance and release activity
- security posture
- license compatibility
- runtime/bundle impact
- transitive dependency cost
- API stability
- replacement difficulty

Rules:

- Do not add a dependency for trivial functionality without a clear benefit.
- Pin/lock dependencies according to project tooling.
- Remove unused dependencies.
- Record architecture-significant dependencies in `architecture.md`.

## 23. Generated code and migrations

- Clearly separate generated artifacts from hand-written code when possible.
- Do not manually edit generated files unless the tool explicitly expects it.
- Commit generated artifacts only when the project workflow requires them.
- Review generated migrations instead of assuming generation is correct.
- Generated code is still subject to security, correctness, and licensing requirements.

## 24. Formatting and automated enforcement

The formatter/linter/type checker should enforce mechanical rules wherever possible.

- Formatter command: `{{FORMAT_COMMAND_OR_SEE_AGENTS}}`
- Linter command: `{{LINT_COMMAND_OR_SEE_AGENTS}}`
- Type-check command: `{{TYPECHECK_COMMAND_OR_SEE_AGENTS}}`

Do not spend human review time debating formatting already decided by automated tooling.

Prefer CI enforcement for mandatory standards.

## 25. TODOs and temporary code

A TODO should describe a real deferred action and why it is deferred.

Prefer:

```text
TODO(PROJ-123): Remove compatibility path after all clients use API v2.
```

Avoid vague comments such as:

```text
TODO: fix later
```

Do not introduce temporary bypasses for authentication, authorization, validation, or safety checks without explicit approval and a removal path.

## 26. Code review standards

Review substantive changes in this order:

1. correctness against the approved spec
2. security/privacy/data integrity
3. architecture and dependency boundaries
4. failure, concurrency, retry, and idempotency behavior
5. test adequacy
6. observability
7. maintainability and unnecessary complexity
8. style not already enforced by tools

Review checklist:

- [ ] Change satisfies relevant requirements and acceptance criteria.
- [ ] Code is placed in the correct module/layer.
- [ ] Inputs are validated at relevant boundaries.
- [ ] Authorization is enforced in trusted code.
- [ ] Errors have deliberate behavior.
- [ ] Side effects and external calls are explicit and testable.
- [ ] Public/cross-module contracts are typed and documented.
- [ ] Tests cover important behavior and regression risk.
- [ ] Sensitive data is not exposed in logs/errors.
- [ ] No unnecessary dependency or abstraction was introduced.
- [ ] Feature/context documentation was updated if the contract changed.

## 27. Exceptions to these standards

A standard may be intentionally violated when there is a concrete reason.

For meaningful exceptions:

1. state the reason close to the change or in the owning spec/architecture decision
2. keep the exception as narrow as possible
3. document whether it is temporary or permanent
4. create follow-up work when temporary

Do not weaken repository-wide standards to accommodate one unusual case when a local exception is clearer.
