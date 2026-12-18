# Superpowers Upstream Archive

> **Status**: Archived reference · **Source**: [Superpowers](https://github.com/obra/superpowers)

This directory documents how upstream Superpowers plans and design documents are retained for reference.

## Layout

```text
docs/superpowers/          # This README
docs/archive/
├── plans/                 # Archived upstream plans
└── specs/                 # Archived upstream design specs
```

## Purpose

- Preserve historical context for design decisions.
- Provide examples of upstream planning and specification style.
- Keep provenance visible when skills are synchronized from Superpowers.

## Maintenance

- Upstream historical documents are for reference and should not be edited casually.
- New plans and design documents belong in the active project locations:
  - `specs/plans/` for implementation plans
  - `decision-layer/adr/` for architecture decisions
  - `context-layer/specs/` for project contracts
- To update a bundled skill, update the relevant `skills/superpowers/*/SKILL.md` through the upstream sync workflow described in [MAINTENANCE.md](../../MAINTENANCE.md).
