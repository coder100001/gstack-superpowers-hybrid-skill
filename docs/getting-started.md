# Getting Started (v7.0.0)

This guide covers the minimum setup needed to inspect, validate, and use the repository.

## 1. Prerequisites

- macOS or Linux
- Bash
- Git
- Python 3 with PyYAML for YAML validation and gate checks

Install PyYAML if it is not already available:

```bash
python3 -m pip install --user pyyaml
```

## 2. Clone and validate

```bash
git clone https://github.com/coder100001/gstack-superpowers-hybrid-skill.git
cd gstack-superpowers-hybrid-skill
chmod +x scripts/*.sh governance/*.sh governance/gates/*.sh governance/lib/*.sh
./scripts/validate-project.sh
```

Expected result:

```text
All 7 checks passed
```

Run the additional consistency checks:

```bash
./scripts/validate-skills.sh
./scripts/validate-state-machine.sh
./scripts/yaml2json.sh --check
./scripts/resolve-module-refs.sh --check
./scripts/validate-module-load.sh
```

## 3. Understand the main files

| File | Purpose |
|---|---|
| `skills/hybrid/gs-hybrid-v3/SKILL.md` | Thin entry skill and five-phase workflow |
| `skills/hybrid/gs-hybrid-v3/modules/` | Detailed instructions for DEFINE, PLAN, IMPLEMENT, VALIDATE, and SHIP |
| `schema/module-registry.yaml` | Maps module IDs to module files |
| `schema/module-load-map.yaml` | Maps phases to modules and framework files |
| `schema/skill-routes.yaml` | Machine-readable routing rules |
| `governance/state-machine.yaml` | Fine-grained governance state machine |
| `governance/gates.yaml` | Gate definitions and remediation |
| `governance/context-contract.yaml` | Runtime context keys and precedence |
| `project-config.yml` | Project metadata and hydration paths |

The v7 skill uses five user-facing phases:

```text
DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP
```

The governance YAML under `governance/` retains the detailed v5.0.0 state and gate model used by validation and automation scripts. Treat the five phases as the workflow interface and the governance files as the machine-readable enforcement layer.

## 4. Run a gate check

Gate checks can run against the detailed governance states:

```bash
./governance/check-gates.sh \
  --from TASK_DECOMPOSITION \
  --to PLAN_CONFIRM \
  --level L2
```

Exit codes:

- `0` — no blocking gate failed
- `1` — a hard gate blocked the transition
- `2` — infrastructure or script error

For clean JSON output:

```bash
./governance/check-gates.sh \
  --from TASK_DECOMPOSITION \
  --to PLAN_CONFIRM \
  --level L2 \
  --json
```

A zero exit code can still include soft-gate warnings. Treat the JSON output or printed gate summary as the source of truth.

## 5. Refresh generated documentation

```bash
./scripts/generate-skills-reference.sh
```

The generated file is `docs/skills-reference.md`. Do not edit it by hand; update the source skill definitions or `schema/skill-routes.yaml` and regenerate it.

## 6. Install into an agent

```bash
# Codex
./scripts/install.sh install --agent codex

# Claude Code
./scripts/install.sh install --agent claude

# Trae
./scripts/install.sh install --agent trae
```

See [INSTALL.md](../INSTALL.md) for target paths, backups, rollback, and custom directories.

## 7. Common troubleshooting

### A gate is blocked

- Confirm that the required spec, ADR, plan, or verification evidence exists.
- For `plan-confirm`, check the plan or provide an explicit context file.
- For `decision-freeze`, do not modify frozen ADRs or specs during implementation; return to the planning phase and re-confirm.

### YAML parsing fails

Install PyYAML:

```bash
python3 -m pip install --user pyyaml
```

### Module references fail

```bash
./scripts/resolve-module-refs.sh --check
```

Check `schema/module-registry.yaml` and ensure every registered module file exists under `skills/hybrid/gs-hybrid-v3/modules/`.

### Route health reports drift

`./scripts/check-skill-routes.sh` writes `docs/route-health.md`. A non-zero exit code means the routing summary in `SKILL.md` and the installed skill set disagree; fix the routing summary or update the anchor expectations before relying on automatic routing.

## 8. Reference

- [README](../README.md)
- [Architecture](architecture.md)
- [Glossary](glossary.md)
- [Main skill entry](../skills/hybrid/gs-hybrid-v3/SKILL.md)
