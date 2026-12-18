# Maintenance Guide

This guide explains how to maintain the hybrid skill bundle, synchronize upstream skills, and keep documentation aligned with the runtime.

## Repository ownership

| Path | Maintenance model | Notes |
|---|---|---|
| `skills/superpowers/` | Upstream sync | Sourced from `obra/superpowers`; avoid local edits |
| `skills/gstack/` | Upstream sync | Sourced from GStack; avoid local edits |
| `gstack-skills/` | Upstream sync | GStack tooling and runtime bundle |
| `skills/hybrid/gs-hybrid-v3/` | Local | The v7 five-phase hybrid entry skill and modules |
| `skills/custom/` | Local | User extensions; not overwritten by upstream sync |
| `decision-layer/`, `context-layer/`, `execution-layer/` | Local | Review protocols, ADRs, specs, and implementation rules |
| `bridges/` | Local | Decision-to-context and context-hydration protocols |
| `governance/` | Local | State machine, gates, state manager, and schemas |
| `schema/` | Local | Skill routing, module registry, and module load map |
| `scripts/` | Local | Validation, installation, synchronization, and generation utilities |

## Upstream synchronization

The synchronization script reads upstream directories from local paths and can be configured with environment variables:

```bash
SUPERPOWERS_PATH=/path/to/superpowers \
GSTACK_PATH=/path/to/gstack \
./scripts/sync-upstream.sh
```

Default paths:

- `SUPERPOWERS_PATH`: `~/.trae-cn/superpowers`
- `GSTACK_PATH`: `~/.claude/skills/gstack`

### Common commands

```bash
# Inspect upstream paths and counts without copying
./scripts/sync-upstream.sh --check

# Preview the synchronization
./scripts/sync-upstream.sh --dry-run

# Sync both sources after creating a backup
./scripts/sync-upstream.sh --backup

# Sync both sources
./scripts/sync-upstream.sh

# Sync only one source
./scripts/sync-upstream.sh --superpowers
./scripts/sync-upstream.sh --gstack

# Sync all GStack skills instead of only the routed set
./scripts/sync-upstream.sh --gstack-all

# Restore the latest synchronization backup
./scripts/sync-upstream.sh --rollback
```

Backups are stored under `.backups/`, and the latest backup path is written to `.backups/latest`.

### Sync filters and version tracking

- `.sync-filter.json` controls which GStack skills are synchronized. Its `routed_skills` list should stay aligned with the routing configuration.
- `.upstream-versions.json` records the last synchronized versions and counts.
- `gstack-skills/VERSION` records the bundled GStack version.
- `skills/custom/` is reserved for local extensions and should not be treated as upstream content.

### Handling conflicts

1. Run `./scripts/sync-upstream.sh --dry-run` and inspect the expected changes.
2. Use a backup when replacing a working bundle.
3. Keep local behavior-shaping changes in `skills/hybrid/` or `skills/custom/` unless the change is intended for upstream.
4. After resolving conflicts, run the validation suite before committing.

## Maintaining the hybrid skill

The v7 entry point is `skills/hybrid/gs-hybrid-v3/SKILL.md`. It loads five phase modules:

```text
DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP
```

Module filenames are registered in `schema/module-registry.yaml`, and state-to-module loading is declared in `schema/module-load-map.yaml`.

When changing the hybrid workflow:

1. Update the module or `SKILL.md` source.
2. Update `schema/module-registry.yaml` if a module is added, renamed, or removed.
3. Update `schema/module-load-map.yaml` when loading behavior changes.
4. Verify references:

   ```bash
   ./scripts/resolve-module-refs.sh --check
   ./scripts/validate-module-load.sh
   ```

Because skill prompts shape agent behavior, follow the repository contribution rules in [AGENTS.md](AGENTS.md) and include evaluation evidence for substantive behavioral changes.

## Maintaining governance

The governance files are the machine-readable enforcement layer:

- `governance/state-machine.yaml` — states and transitions
- `governance/gates.yaml` — gate definitions and remediation
- `governance/context-contract.yaml` — context keys and precedence
- `governance/machine.json` and `governance/gates.json` — runtime JSON mirrors

When changing governance definitions:

1. Edit the YAML source.
2. Regenerate the JSON mirrors:

   ```bash
   ./scripts/yaml2json.sh
   ```

3. Validate:

   ```bash
   ./scripts/yaml2json.sh --check
   ./scripts/validate-state-machine.sh
   ```

4. Test representative gate transitions with `governance/check-gates.sh`.

Do not edit the JSON mirrors as the primary source.

## Documentation maintenance

Regenerate the skill reference after changes to skill metadata or routing:

```bash
./scripts/generate-skills-reference.sh
```

Do not edit `docs/skills-reference.md` or `docs/route-health.md` manually.

Use [docs/documentation-maintenance.md](docs/documentation-maintenance.md) for the complete document maintenance workflow.

## Version scopes

Version numbers are deliberately separated:

| Version | Location | Purpose |
|---|---|---|
| Product and skill version | `project-config.yml`, `skills/hybrid/gs-hybrid-v3/SKILL.md` | Hybrid system release |
| Governance schema version | `governance/state-machine.yaml`, `governance/gates.yaml` | State and gate model compatibility |
| GStack version | `gstack-skills/VERSION`, `gstack-skills/package.json` | Upstream GStack bundle |

`scripts/bump-version.sh` reads `.version-bump.json`. Currently that configuration only declares the GStack package version; it is not a repository-wide release bump tool.

## Pre-release checklist

```bash
./scripts/validate-project.sh
./scripts/validate-skills.sh
./scripts/resolve-module-refs.sh --check
./scripts/validate-module-load.sh
./scripts/validate-state-machine.sh
./scripts/yaml2json.sh --check
```

Also review:

- `git diff --check`
- local Markdown links in changed files
- `docs/skills-reference.md` freshness
- version-scope accuracy in edited documents
- any non-zero route-health diagnostics from `./scripts/check-skill-routes.sh`

## Rollback

For upstream synchronization:

```bash
./scripts/sync-upstream.sh --rollback
```

For an installed bundle:

```bash
./scripts/install.sh rollback --agent codex
```

Both operations restore the latest recorded backup. Inspect backups before rolling back.

## Related documents

- [README](README.md)
- [Architecture](docs/architecture.md)
- [Getting Started](docs/getting-started.md)
- [Installation Guide](INSTALL.md)
- [Documentation Maintenance](docs/documentation-maintenance.md)
