# `.agents/`

This directory contains **tool-neutral agent collaboration context** for the project.

It is intentionally separate from vendor-specific agent definition folders such as:
- `.claude/agents/`
- `.codex/agents/`
- `.github/agents/`

Use `.agents/` as the canonical place to describe:
- specialist roles
- context-routing rules
- handoff expectations
- project-specific agent collaboration patterns

Do not assume every coding tool auto-loads files from this directory.

## Structure

```text
.agents/
├── README.md
├── context-routing.md
└── roles/
    ├── planner.md
    ├── implementer.md
    └── reviewer.md
```

## Vendor adapters

If your chosen tool supports native custom/subagents, translate or mirror these role definitions into that tool's native format.

Keep the behavioral intent here canonical so vendor-specific copies do not drift.

## Skills

Canonical reusable procedures live in the root `skills/` directory.

Some tools, including Codex, natively discover skills under `.agents/skills/`. To avoid maintaining duplicate skill content, prefer a symlink or generated mirror from `.agents/skills/` to the root `skills/` directory when your environment supports it.
