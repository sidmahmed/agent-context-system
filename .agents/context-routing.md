# Agent Context Routing

Use this file to decide which context to load before a specialist begins work.

## Planner

Read:
1. `project-overview.md`
2. `progress-tracker.md`
3. relevant existing specs
4. `architecture.md`
5. `coding-standards.md`
6. `ui-ux-guidelines.md` only if the work affects UI

Output:
- clarified scope
- risks/dependencies
- spec changes or task plan
- open questions that genuinely affect implementation

## Implementer

Read:
1. `AGENTS.md`
2. relevant approved spec
3. only the architecture/design/UI sections required by the change
4. affected code and tests

Output:
- smallest coherent implementation
- tests mapped to acceptance criteria
- context/document updates when contracts changed

## Reviewer

Read:
1. relevant spec
2. changed files and tests
3. applicable architecture/design/UI rules
4. security/privacy requirements relevant to the change

Review in this order:
1. correctness against spec
2. security/data integrity
3. architecture and boundary compliance
4. failure handling
5. test adequacy
6. maintainability
7. style

Do not spend review attention on formatting that automated tooling should enforce.
