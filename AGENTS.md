# AGENTS.md

This file contains repository-wide operational instructions for AI coding agents.

Keep it concise. Put durable project facts in the owning context file and reusable procedures in `skills/`.

## 1. Source-of-truth hierarchy

When information conflicts, use this precedence unless an explicit user instruction says otherwise:

1. Current user/task instruction
2. Relevant approved feature spec in `specs/`
3. `architecture.md` for system structure and architectural constraints
4. `coding-standards.md` for coding and implementation standards
5. `ui-ux-guidelines.md` for shared UI/UX rules
6. `project-overview.md` for product goals, scope, users, and non-goals
7. `progress-tracker.md` for current delivery state
8. Existing code and tests
9. Historical comments or stale documentation

Do not silently reconcile contradictions. If two authoritative sources disagree, identify the conflict and update the appropriate source of truth.

## 2. Context-loading rule

Do not read every context file by default.

Always start with:
- `project-overview.md`
- `progress-tracker.md`
- the relevant feature spec, when one exists

Then load only what the task needs:

| Task type | Read additionally |
|---|---|
| New feature / feature change | Relevant `specs/*_spec.md`, `architecture.md`, `coding-standards.md`; add `ui-ux-guidelines.md` for UI work |
| Backend/API change | Relevant spec, `architecture.md`, `coding-standards.md` |
| Database/data-model change | Relevant spec, `architecture.md`, `coding-standards.md` |
| Frontend/UI change | Relevant spec, `coding-standards.md`, `ui-ux-guidelines.md` |
| Architecture change | `architecture.md`, affected specs, `coding-standards.md` |
| Bug fix | Relevant spec if known, affected code/tests; read architecture/design only if the fix crosses boundaries |
| Code review | Relevant spec, changed files, tests, then architecture/design/UI rules that apply |
| Planning/specification | `project-overview.md`, `architecture.md`, `coding-standards.md`, relevant existing specs, `progress-tracker.md` |

For reusable procedures, inspect `skills/README.md` and load only the matching `SKILL.md`.

## 3. Spec-first workflow

For material feature work:

1. Find the relevant spec in `specs/`.
2. If no spec exists, create one from `specs/01_feature-name_spec.md` before implementation.
3. Resolve high-impact ambiguity in the spec rather than burying assumptions in code.
4. Implement against explicit requirements and acceptance criteria.
5. Add or update tests that demonstrate the acceptance criteria.
6. Update affected context documents when the implementation changes a documented contract.
7. Update `progress-tracker.md` when status or next steps change.

Small refactors, formatting-only changes, obvious typo fixes, and narrowly scoped bug fixes do not require a new feature spec unless they change behavior or contracts.

## 4. Engineering rules

Replace the placeholders below when the project is initialized.

### Environment

- Primary language/runtime: `{{LANGUAGE_AND_VERSION}}`
- Package manager: `{{PACKAGE_MANAGER}}`
- Application framework: `{{FRAMEWORK}}`
- Database: `{{DATABASE}}`
- Infrastructure/runtime: `{{DEPLOYMENT_PLATFORM}}`

### Commands

- Install dependencies: `{{INSTALL_COMMAND}}`
- Run development environment: `{{DEV_COMMAND}}`
- Run unit tests: `{{UNIT_TEST_COMMAND}}`
- Run integration tests: `{{INTEGRATION_TEST_COMMAND}}`
- Run all tests: `{{TEST_COMMAND}}`
- Run linter: `{{LINT_COMMAND}}`
- Run formatter/check: `{{FORMAT_COMMAND}}`
- Run type checker: `{{TYPECHECK_COMMAND}}`
- Build: `{{BUILD_COMMAND}}`

Never invent a command. If a placeholder has not been replaced, inspect the repository configuration first.

## 5. Implementation expectations

- Prefer the smallest coherent change that satisfies the approved spec.
- Preserve existing public contracts unless the spec explicitly changes them.
- Follow existing repository patterns before introducing new abstractions.
- Do not add a production dependency without a clear need and documented rationale.
- Keep business logic out of presentation/UI layers.
- Keep external-service access behind explicit adapters/interfaces.
- Validate inputs at trust boundaries.
- Handle expected failures explicitly.
- Do not log secrets, credentials, access tokens, or sensitive payloads.
- Do not put secrets in any context file.
- Prefer deterministic tests over timing-dependent or network-dependent tests.
- Avoid unrelated cleanup in feature branches unless required for the change.

## 6. Definition of done

A task is not complete until the applicable items below are true:

- Requirements and acceptance criteria are satisfied.
- Relevant automated tests pass.
- Lint/type/build checks pass where applicable.
- Error and empty/loading states are handled where applicable.
- Security/privacy implications were considered.
- Observability was added for important failure paths where applicable.
- Public API/data changes are documented.
- The relevant feature spec reflects the implemented contract.
- `progress-tracker.md` reflects the new project state.
- No unresolved TODO introduced by the change is hidden from the spec or tracker.

## 7. Documentation ownership

Each fact should have one primary home:

- Product intent and scope → `project-overview.md`
- System structure and architecture → `architecture.md`
- Coding and implementation standards → `coding-standards.md`
- Shared interface/design-system rules → `ui-ux-guidelines.md`
- Feature-specific behavior and contracts → `specs/`
- Current delivery state → `progress-tracker.md`
- Repeatable agent workflows → `skills/`
- Specialist agent roles/context routing → `.agents/`

Prefer links over copying the same rule into multiple files.

## 8. Working with uncertainty

Classify assumptions before acting:

- **Low impact and reversible:** make a reasonable choice and document it in the spec or implementation notes if useful.
- **High impact, contractual, security-sensitive, or expensive to reverse:** do not silently assume. Record it under `Open Questions` in the relevant spec and surface it for resolution.
- If implementation is blocked by an unresolved question, make the safest reversible progress possible without fabricating a requirement.
