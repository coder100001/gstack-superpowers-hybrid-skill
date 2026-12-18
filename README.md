# AI Engineering Governance System · v7.0

A hybrid skill bundle that gives AI coding agents a governed engineering workflow instead of letting them jump straight into code.

[![CI](https://github.com/coder100001/gstack-superpowers-hybrid-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/coder100001/gstack-superpowers-hybrid-skill/actions/workflows/ci.yml)

---

## Problems this project solves

AI coding agents are powerful, but real projects repeatedly run into the same failure modes:

| Failure mode | What it looks like | How this project handles it |
|---|---|---|
| Coding before understanding | The agent starts editing immediately, then discovers it solved the wrong problem | `DEFINE` and `PLAN` require explicit user confirmation before implementation |
| Architecture drift | The agent changes module boundaries, APIs, or scope halfway through implementation | Decisions are frozen during `IMPLEMENT`; changes must go back through `PLAN` |
| Lost project context | A new session forgets conventions, constraints, and earlier decisions | `IMPLEMENT` starts with context hydration from specs, ADRs, and coding standards |

The result is a repeatable workflow that keeps requirements, design decisions, implementation, and verification aligned.

---

## Quick start

```bash
git clone https://github.com/coder100001/gstack-superpowers-hybrid-skill.git
cd gstack-superpowers-hybrid-skill
chmod +x scripts/*.sh governance/*.sh governance/gates/*.sh governance/lib/*.sh

# Only needed if PyYAML is not already installed
python3 -m pip install --user pyyaml 2>/dev/null || true

./scripts/validate-project.sh
```

`validate-project.sh` checks version consistency, documentation references, required directories, and YAML/JSON synchronization. A valid checkout exits with status `0` and reports `All 7 checks passed`.

For installation into Codex, Claude Code, or Trae, see [INSTALL.md](INSTALL.md). For a one-minute prompt-based walkthrough, see [TRY_ME_NOW.md](TRY_ME_NOW.md).

---

## How it works

The system separates **what to build**, **what has been agreed**, and **how to execute safely**:

```text
Decision Layer → Context Layer → Execution Layer
       ↑                ↑                ↑
   requirements      contracts        evidence
   ADRs and plans    hydration        verification
```

| Layer | Question it answers | Primary artifacts |
|---|---|---|
| **Decision** | What should we build, and why? | Specs, ADRs, task plans |
| **Context** | What constraints are already agreed? | Project, architecture, API, test, and constraint specs |
| **Execution** | How do we implement and verify it safely? | Code, tests, review records, verification evidence |
| **Bridges** | How do decisions become executable context? | Decision-to-context and context-hydration protocols |
| **Governance** | How do we prevent invalid transitions and drift? | State machine, gates, schemas, freeze rules |

The authoritative machine-readable files are `governance/state-machine.yaml`, `governance/gates.yaml`, `schema/skill-routes.yaml`, `schema/module-registry.yaml`, `schema/module-load-map.yaml`, and `governance/context-contract.yaml`.

### Five-phase workflow (v7)

The main `gs-hybrid-v3` skill exposes five user-facing phases:

```text
DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP
```

| Phase | What happens | Exit condition |
|---|---|---|
| **DEFINE** | Assess complexity, clarify requirements, and write or update the spec | The user explicitly confirms the requirements |
| **PLAN** | Compare options, record the ADR, decompose tasks, and confirm the plan | The user explicitly confirms the plan |
| **IMPLEMENT** | Hydrate project context, write tests, and implement under decision freeze | The code and tests are ready for validation |
| **VALIDATE** | Self-review, run tests, and perform QA where required | Reproducible verification evidence exists |
| **SHIP** | Run release checks and capture retrospective notes where required | Delivery evidence is complete |

Hard guardrails:

- Do not start coding before requirements are confirmed.
- Do not silently change frozen architecture, scope, API contracts, or domain boundaries.
- Do not claim completion without reproducible verification evidence.
- L2 and L3 work cannot skip intermediate phases; L0 has a minimal fast path.

### Complexity levels

| Level | Typical scope | Workflow |
|---|---|---|
| **L0** | One file, fewer than 10 lines, text or configuration only | Minimal `DEFINE` → `IMPLEMENT` → `SHIP` |
| **L1** | Small feature or bug fix, fewer than 3 files | `DEFINE` → lightweight `PLAN` → `IMPLEMENT` → `SHIP` |
| **L2** | New module or medium feature | Full five-phase workflow |
| **L3** | Cross-module change or architecture, security, or performance risk | Full workflow with deeper validation |

---

## Version scopes

The repository tracks more than one compatibility boundary:

- **Product and skill version**: `v7.0.0`, defined in `project-config.yml` and `skills/hybrid/gs-hybrid-v3/SKILL.md`.
- **Governance schema**: `v5.0.0`, defined in `governance/state-machine.yaml` and `governance/gates.yaml`. The lower-level governance engine retains a fine-grained state machine for gate and CI tooling.
- **GStack upstream bundle**: see `gstack-skills/VERSION`.

The five-phase skill surface is the recommended workflow. The governance YAML remains the machine-readable source for transition and gate behavior.

---

## Repository map

```text
skills/
├── superpowers/                 # Upstream engineering-discipline skills
├── gstack/                      # Upstream review, QA, release, and tooling skills
├── hybrid/gs-hybrid-v3/         # v7 five-phase entry skill and modules
└── custom/                      # Local extension point

schema/
├── skill-routes.yaml            # Machine-readable state-to-skill routing
├── module-registry.yaml         # Module ID → filename registry
└── module-load-map.yaml         # State → module and framework-file loading

governance/                      # State machine, gates, freeze rules, and schemas
bridges/                         # Decision-to-context and context-hydration protocols
decision-layer/                  # Review protocols and ADRs
context-layer/                   # Project, architecture, API, test, and constraint specs
execution-layer/                 # Implementation, review, testing, and validation rules
scripts/                         # Validation, routing, installation, and sync utilities
hooks/                           # Session-start integration for supported harnesses
docs/                            # User and maintainer documentation
```

---

## Validation

```bash
# Project integrity and YAML/JSON synchronization
./scripts/validate-project.sh

# Skill front-matter, schema, and route-reference validation
./scripts/validate-skills.sh

# Module reference and module-load validation
./scripts/resolve-module-refs.sh --check
./scripts/validate-module-load.sh

# Governance state machine and YAML/JSON consistency
./scripts/validate-state-machine.sh
./scripts/yaml2json.sh --check
```

Use `./scripts/generate-skills-reference.sh` after changes to skill definitions or routing. Do not edit the generated reference file by hand.

---

## Documentation

- [Getting Started](docs/getting-started.md) — setup, core concepts, and validation commands
- [Architecture](docs/architecture.md) — layers, bridges, governance, and module loading
- [Glossary](docs/glossary.md) — workflow and governance terminology
- [Skills Reference](docs/skills-reference.md) — generated index of bundled skills
- [Installation Guide](INSTALL.md) — install, validate, roll back, and uninstall
- [Maintenance Guide](MAINTENANCE.md) — upstream synchronization and documentation maintenance
- [Try Me Now](TRY_ME_NOW.md) — minimal prompt-based demonstration

Before opening a pull request, read [AGENTS.md](AGENTS.md). Changes to behavior-shaping skill content require evaluation evidence and explicit user review of the complete diff.
