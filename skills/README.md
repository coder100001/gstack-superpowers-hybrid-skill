# Skills Directory

This directory contains the skills bundled with the hybrid system. The authoritative list, including generated descriptions and counts, is maintained in [docs/skills-reference.md](../docs/skills-reference.md).

## Directory layout

```text
skills/
├── superpowers/          # Upstream engineering-discipline skills
├── gstack/               # Upstream review, QA, release, and tooling skills
├── hybrid/gs-hybrid-v3/  # Local five-phase governance skill
└── custom/               # Local extension point
```

## Categories

### `superpowers/`

Skills synchronized from [Superpowers](https://github.com/obra/superpowers). They cover requirements clarification, design, planning, TDD, debugging, code review, worktree usage, and verification.

Maintain these through upstream synchronization rather than local edits:

```bash
./scripts/sync-upstream.sh --superpowers
```

### `gstack/`

Skills synchronized from GStack. They provide multi-role planning reviews, design review, QA, security review, performance checks, release work, context persistence, and retrospectives.

```bash
./scripts/sync-upstream.sh --gstack
```

### `hybrid/`

The locally maintained `gs-hybrid-v3` skill is the main entry point. It exposes the v7 five-phase workflow:

```text
DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP
```

Key properties:

- Thin `SKILL.md` with phase summaries and routing anchors.
- Five phase modules loaded on demand.
- Complexity scaling from L0 through L3.
- Explicit confirmation boundaries before planning and implementation.
- Context hydration and decision freeze during implementation.
- Verification evidence required before shipping.
- Machine-readable routing and module loading in `schema/`.

Entry point: [gs-hybrid-v3/SKILL.md](hybrid/gs-hybrid-v3/SKILL.md)

### `custom/`

Use this directory for project-specific or experimental skills. Upstream synchronization does not overwrite it. See [skills/custom/README.md](custom/README.md) for the extension pattern.

## Usage

Use `gs-hybrid-v3` as the primary workflow entry point in a skill-capable harness. Some harnesses also support command-style prompts; see [commands/README.md](../commands/README.md).

Do not copy full skill definitions into this README. The source of truth is each skill's `SKILL.md`, the machine routing table in `schema/skill-routes.yaml`, and the generated index in [docs/skills-reference.md](../docs/skills-reference.md).

## Updating skills

```bash
# Preview upstream changes
./scripts/sync-upstream.sh --dry-run

# Sync with a backup
./scripts/sync-upstream.sh --backup

# Regenerate the reference after skill or route changes
./scripts/generate-skills-reference.sh

# Validate skill metadata and references
./scripts/validate-skills.sh
./scripts/resolve-module-refs.sh --check
```

See [MAINTENANCE.md](../MAINTENANCE.md) for the full maintenance workflow.
