# Greenfield Context System Guide

This template is designed for AI-assisted greenfield software projects.

## Core idea

Use a small always-loaded instruction layer plus progressively loaded domain context.

```text
User task
   ↓
CLAUDE.md / AGENTS.md
   ↓
context routing
   ↓
relevant project document(s)
   ↓
relevant feature spec
   ↓
relevant skill/workflow
   ↓
code + tests
```

## File responsibilities

| File/folder | Owns | Should not own |
|---|---|---|
| `CLAUDE.md` | Claude-specific adapter/instructions | Full project documentation |
| `AGENTS.md` | Cross-agent operational rules | Detailed feature requirements |
| `.agents/` | Tool-neutral roles/routing | Vendor-specific config as primary source |
| `skills/` | Reusable procedures | Always-applicable rules |
| `project-overview.md` | Product intent/scope/users | API/schema implementation detail |
| `architecture.md` | System structure/boundaries/quality/deployment | Per-feature behavior |
| `coding-standards.md` | Shared coding and implementation standards | Product requirements |
| `ui-ux-guidelines.md` | Shared interface principles/design-system rules | Individual feature screen specs |
| `specs/` | One feature end-to-end | Global rules already owned elsewhere |
| `progress-tracker.md` | Current delivery state/handoff | Long-term history |

## Recommended setup order

For a new project, prefer running the `project-bootstrap` skill rather than asking the user to manually fill every template.

1. Fill `project-overview.md`.
2. Define initial `architecture.md`.
3. Establish repository-wide coding standards in `coding-standards.md` from the approved architecture and chosen stack.
4. Fill `ui-ux-guidelines.md` if the project has a UI.
5. Replace command/runtime placeholders in `AGENTS.md`.
6. Create the first real feature spec by copying `specs/01_feature-name_spec.md`.
7. Initialize `progress-tracker.md`.
8. Adjust `.agents/roles/` to your team workflow.
9. Add project-specific skills only when a workflow repeats.

## Maintenance rules

- One fact, one owner document.
- Link instead of copy.
- Update docs in the same change as the contract they describe.
- Keep root instruction files short.
- Archive progress history elsewhere.
- Add a new skill only for a repeatable procedure.
- Add a new feature spec for material user-visible or contractual behavior.
- Split architecture/design docs only when their size becomes a real navigation problem.

## Native tool notes

### Claude Code

Claude Code reads `CLAUDE.md`. This template imports the shared `AGENTS.md` so shared rules are not duplicated.

For native skills, mirror/symlink root `skills/` into `.claude/skills/`.

### Codex

Codex reads `AGENTS.md` and supports nested `AGENTS.md` files for more local scope.

For native repository skills, mirror/symlink root `skills/` into `.agents/skills/`.

### Other coding agents

Many tools understand `AGENTS.md`. Keep tool-specific adapters thin and keep project facts in the neutral source-of-truth documents.

## When to split files further

Split when:
- a file is routinely loaded even though most of it is irrelevant
- different directories need conflicting/local conventions
- architecture has several independently owned subsystems
- a design section becomes a reusable procedural workflow better expressed as a skill

Do not split merely to create more documentation.
