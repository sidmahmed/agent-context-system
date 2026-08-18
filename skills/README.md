# Project Skills

Skills contain reusable, task-specific procedures that should **not** live in the always-loaded root instruction files.

Each skill follows the Agent Skills convention:

```text
skill-name/
├── SKILL.md
├── scripts/       # optional
├── references/    # optional
└── assets/        # optional
```

The `SKILL.md` frontmatter should include:
- `name`
- `description`

The directory name and `name` should match.

## Included starter skills

- `project-bootstrap/` — bootstrap a greenfield project through adaptive discovery, drafting, validation, and human approval
- `spec-authoring/` — create or materially revise a feature spec
- `feature-implementation/` — implement an approved feature spec
- `code-review/` — review a change against its spec and project rules

## Canonical location and tool adapters

This root `skills/` directory is the project source of truth.

Native discovery locations differ by coding tool. If required, create a symlink or generated mirror rather than hand-maintaining copies.

Examples:
- Codex: `.agents/skills/`
- Claude Code: `.claude/skills/`

## Skill design rule

A skill should:
- have a narrow job
- state when to use it
- name required inputs/context
- provide a repeatable workflow
- define a verifiable completion condition
- avoid duplicating general project rules already in `AGENTS.md`
