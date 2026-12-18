# Architecture (v7.0.0)

This document describes the v7 `gs-hybrid-v3` skill surface and how it relates to the repository's governance runtime. For detailed machine rules, use the YAML and JSON files listed under [Sources of truth](#sources-of-truth); narrative documentation must not override them.

## 1. System overview

The repository combines two layers of design:

1. A **five-phase user-facing workflow**:
   `DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP`.
2. A **fine-grained governance engine** under `governance/`, which retains the v5.0.0 state machine and gate schemas used by automation and CI.

The five-phase workflow is the recommended way to run the hybrid skill. The governance engine remains a compatibility and enforcement layer for detailed transition and gate checks; it is not a second workflow that the user must operate manually.

At the same time, responsibilities are split across three architectural layers, connected by bridges, and governed by explicit gates:

```text
Decision Layer → Context Layer → Execution Layer
       ↑                ↑                ↑
 requirements       contracts        evidence
 design and plan    hydration        verification
```

## 2. Layers and responsibilities

### Decision Layer

The Decision Layer determines what should be built and why.

Responsibilities:

- Assess task complexity and risk.
- Clarify requirements and scope boundaries.
- Compare implementation options and record the chosen design.
- Decompose the work into executable, verifiable tasks.
- Obtain explicit user confirmation before implementation.

Primary locations:

- `decision-layer/reviews/` — product, architecture, risk, and trade-off review protocols.
- `decision-layer/adr/` — Architecture Decision Records.
- `skills/hybrid/gs-hybrid-v3/modules/01-define.md`
- `skills/hybrid/gs-hybrid-v3/modules/02-plan.md`

### Context Layer

The Context Layer turns decisions into contracts that an agent can load before implementation.

Responsibilities:

- Persist project, architecture, API, test, constraint, and coding-standard contracts.
- Make project-specific constraints available across sessions.
- Provide a predictable context-hydration entry before coding.

Primary locations:

- `context-layer/specs/`
- `bridges/decision-to-context.md`
- `bridges/context-hydration.md`
- `governance/context-contract.yaml`

### Execution Layer

The Execution Layer implements and verifies work under the confirmed constraints.

Responsibilities:

- Implement changes under decision freeze.
- Follow the appropriate testing strategy.
- Perform self-review, code review, QA, and validation.
- Produce reproducible evidence before release.

Primary locations:

- `execution-layer/implementation.md`
- `execution-layer/testing.md`
- `execution-layer/review.md`
- `execution-layer/validation.md`
- `skills/hybrid/gs-hybrid-v3/modules/03-implement.md`
- `skills/hybrid/gs-hybrid-v3/modules/04-validate.md`
- `skills/hybrid/gs-hybrid-v3/modules/05-ship.md`

### Bridges

Bridges define how decisions and context move between layers:

- `bridges/decision-to-context.md` — turn confirmed decisions into context artifacts.
- `bridges/context-hydration.md` — load the right contracts before implementation.

### Governance

Governance does not produce product code. It controls whether a workflow transition is allowed:

- Validate state transitions.
- Run entry gates before protected states.
- Detect violations of decision freeze.
- Validate structured outputs against schemas.

Primary locations:

- `governance/state-machine.yaml`
- `governance/gates.yaml`
- `governance/check-gates.sh`
- `governance/decision-freeze.md`
- `governance/lib/state-manager.sh`
- `governance/schemas/`

## 3. Five-phase orchestration

The `gs-hybrid-v3` entry skill is intentionally thin. It presents five phases and loads the relevant module on demand:

| Phase | Module | Main outcome |
|---|---|---|
| `DEFINE` | `01-define.md` | Complexity assessment, clarified requirements, and a spec |
| `PLAN` | `02-plan.md` | Design decision, task decomposition, and a confirmed plan |
| `IMPLEMENT` | `03-implement.md` | Context hydration, tests, and implementation under decision freeze |
| `VALIDATE` | `04-validate.md` | Self-review, test evidence, and QA where required |
| `SHIP` | `05-ship.md` | Release readiness and retrospective notes |

The minimum hard boundaries are:

- `DEFINE → PLAN` — requirements must be confirmed by the user.
- `PLAN → IMPLEMENT` — the plan must be confirmed, and context must be ready before coding.
- `IMPLEMENT → VALIDATE` — implementation and tests must be in a verifiable state.
- `VALIDATE → SHIP` — reproducible evidence must exist.

Complexity levels L0–L3 determine how many phases and review activities are required. The level definitions are documented in `skills/hybrid/gs-hybrid-v3/modules/01-define.md`.

## 4. Governance state machine and gates

`governance/state-machine.yaml` is the single machine-readable source for governance states and transitions. `governance/gates.yaml` defines the gates attached to protected target states.

Gate execution:

```bash
./governance/check-gates.sh \
  --from <current-state> \
  --to <target-state> \
  --level <L0|L1|L2|L3> \
  [--context path/to/context]
```

Gate scripts return:

| Exit code | Meaning |
|---|---|
| `0` | Passed |
| `1` | Blocked by a failed hard gate |
| `2` | Infrastructure or execution error |

Gate definitions can specify severity by complexity level, L1 exemptions, remediation steps, and structured JSON output.

## 5. Routing and module loading

Routing and module loading are data-driven:

| File | Responsibility |
|---|---|
| `schema/skill-routes.yaml` | State- and condition-based routing to skills |
| `schema/module-registry.yaml` | Maps module-reference IDs to module filenames |
| `schema/module-load-map.yaml` | Maps workflow states to modules and framework files |
| `schema/skill.schema.json` | Schema for skill front matter |

`skills/hybrid/gs-hybrid-v3/SKILL.md` is a readable entry point and routing summary. Detailed routing rules live in `schema/skill-routes.yaml`, and detailed workflow behavior lives in the five modules.

Related scripts:

- `scripts/resolve-skill-routes.sh` — intended to resolve conditional routing rules.
- `scripts/check-skill-routes.sh` — checks route-summary anchors and local skill availability.
- `scripts/resolve-module-refs.sh` — validates or resolves module-reference tokens.
- `scripts/validate-module-load.sh` — checks the module load map against module files.

## 6. Context strategy

Context resolution follows a strict precedence order:

1. Explicit context file.
2. `artifacts/workflow-state.md` as a secondary source.
3. Implicit discovery as a last resort; any fallback must be logged.

Additional rules:

- `L1` work may record conversational confirmations in `workflow-state` or `context` instead of requiring separate spec and plan files.
- `governance/lib/state-manager.sh` is the write path for workflow state; transitions and gate updates should not edit state files ad hoc.
- An ADR is the single design-decision artifact. Plans describe execution and do not maintain a parallel design document.
- Specs describe requirements, constraints, acceptance criteria, and candidate directions. Final design choices belong in the ADR.
- `REQ`, `NFR`, and `OUT` IDs provide explicit traceability between specs, ADRs, and plans.

## 7. Design constraints

- **Single source of truth**: machine rules live in YAML/JSON and are not copied into multiple documents.
- **Thin skills**: `SKILL.md` stays short and loads detailed modules only when needed.
- **Evidence over assertions**: completion requires verifiable test or review output.
- **Decision freeze**: confirmed architecture, scope, API contracts, and domain boundaries cannot change silently during implementation.
- **Explicit traceability**: requirement IDs must map into design decisions and task plans.
- **Version scopes are explicit**: product/skill version, governance schema version, and upstream bundle version are tracked separately.

## 8. Sources of truth

| Concern | Canonical source |
|---|---|
| Skill entry and phase summary | `skills/hybrid/gs-hybrid-v3/SKILL.md` |
| Module filenames | `schema/module-registry.yaml` |
| State-to-module loading | `schema/module-load-map.yaml` |
| Governance state machine | `governance/state-machine.yaml` |
| Gate definitions | `governance/gates.yaml` |
| Skill routing | `schema/skill-routes.yaml` |
| Runtime context keys and precedence | `governance/context-contract.yaml` |
| Workflow-state writes | `governance/lib/state-manager.sh` |

When documentation conflicts with one of these sources, the source file wins.

## 9. Validation entry points

```bash
./scripts/validate-project.sh
./scripts/validate-skills.sh
./scripts/resolve-module-refs.sh --check
./scripts/validate-module-load.sh
./scripts/validate-state-machine.sh
./scripts/yaml2json.sh --check
```

Generated artifacts:

- `docs/skills-reference.md` — generated by `./scripts/generate-skills-reference.sh`.
- `docs/route-health.md` — generated by `./scripts/check-skill-routes.sh` and ignored by Git.
