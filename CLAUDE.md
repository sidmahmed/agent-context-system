# Claude Code Project Instructions

@AGENTS.md

## Claude-specific guidance

- Treat `AGENTS.md` as the shared, cross-agent source of operational instructions.
- Do not duplicate shared rules here. Add content here only when it is specific to Claude Code.
- Use progressive disclosure: read only the project documents relevant to the current task.
- For a feature task, read the relevant `specs/NN_<feature>_spec.md` before implementation.
- For reusable multi-step workflows, prefer the relevant skill under `skills/` instead of expanding this file.
- If a task changes architecture, product scope, shared design conventions, or UI/UX conventions, update the owning context document in the same change.
- When a task is complete, update `progress-tracker.md` if project status, blockers, decisions, or next actions changed.

## Optional native Claude Code skill discovery

The canonical project skills live under `skills/`.

If you want Claude Code to auto-discover them natively, mirror or symlink the canonical skill folders under:

```text
.claude/skills/
```

Keep `skills/` as the source of truth. Do not maintain two divergent copies.
