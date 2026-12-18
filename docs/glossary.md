# Glossary

This glossary defines the terms used by the AI Engineering Governance System.

## Architecture

| Term | Definition |
|---|---|
| **Decision Layer** | The layer responsible for requirements, option analysis, design decisions, and planning. It answers: what should be built, and why? |
| **Context Layer** | The layer responsible for persisted contracts and context hydration. It answers: what constraints have already been agreed? |
| **Execution Layer** | The layer responsible for implementation, tests, reviews, and validation under frozen decisions. It answers: how do we build and verify the work safely? |
| **Bridge** | A protocol that moves decisions or constraints between layers. |
| **Governance** | The cross-layer enforcement mechanism: state transitions, gates, decision freeze, schemas, and audit rules. |
| **Spec** | A written contract describing requirements, constraints, acceptance criteria, and scope boundaries. |
| **ADR (Architecture Decision Record)** | The record of a significant design decision, including context, alternatives, trade-offs, and consequences. |

## Five-phase workflow (v7)

| Phase | Definition |
|---|---|
| **DEFINE** | Assess complexity, clarify requirements, and produce the requirement spec. |
| **PLAN** | Compare options, record the design decision, decompose tasks, and obtain plan confirmation. |
| **IMPLEMENT** | Hydrate context, write tests, and implement within frozen decisions. |
| **VALIDATE** | Self-review, run tests, and perform QA where required. |
| **SHIP** | Run release checks and capture retrospective notes where required. |

## Governance states

`governance/state-machine.yaml` retains a fine-grained state model for gates and automation. These states are grouped here for reference:

| Group | States |
|---|---|
| Discovery and planning | `IDEA`, `DISCOVERY`, `REQUIREMENT_LOCK`, `ARCH_REVIEW`, `TASK_DECOMPOSITION`, `PLAN_CONFIRM` |
| Context and execution | `CONTEXT_HYDRATION`, `IMPLEMENTATION`, `SELF_REVIEW`, `QA`, `SHIP_REVIEW`, `RETRO` |
| Terminal | `ABORTED` |

The governance state machine is an enforcement and compatibility layer; the five-phase workflow is the user-facing skill interface.

## Core concepts

| Term | Definition |
|---|---|
| **Context Hydration** | Loading project, architecture, API, test, and constraint contracts before implementation so the agent works from agreed context. |
| **Decision Freeze** | Locking confirmed architecture, requirements, API contracts, and domain boundaries once implementation begins. Changes require returning to planning. |
| **Gate** | A blocking or advisory check that runs before a protected workflow transition. |
| **Hard Gate** | A gate that blocks the workflow when its required condition is not met. |
| **Soft Gate** | A gate that reports a warning or quality signal without necessarily blocking progress. |
| **Requirement Mapping** | Explicit traceability between `REQ`, `NFR`, and `OUT` items in specs and their coverage in ADRs, plans, and tasks. |
| **Verification Evidence** | Reproducible output showing that tests, reviews, or checks passed. |
| **Module Registry** | `schema/module-registry.yaml`, which maps module IDs to filenames. |
| **Module Load Map** | `schema/module-load-map.yaml`, which maps workflow states to modules and framework files. |
| **Route Health** | A generated diagnostic comparing skill routing references with skills installed on disk. |

## Complexity levels

| Level | Definition |
|---|---|
| **L0** | Minimal change: one file, fewer than 10 lines, text or configuration only. |
| **L1** | Small change or bug fix: fewer than 3 files and fewer than 100 lines of new code. |
| **L2** | Medium change or new module: roughly 3–8 files or 100–500 lines of new code. |
| **L3** | Complex change: more than 8 files, more than 500 lines, or cross-module/architecture/security/performance risk. |

## Review dimensions

| Dimension | Focus |
|---|---|
| **Product** | User value, business impact, scope, and return on investment. |
| **Architecture** | Module boundaries, dependency direction, interfaces, and technical choices. |
| **Security** | Trust boundaries, data exposure, authentication, authorization, and secrets. |
| **Operations** | Deployment, observability, rollback, and operational risk. |
| **Developer Experience** | Maintainability, local development ergonomics, and contribution friction. |

## Abbreviations

| Abbreviation | Expansion |
|---|---|
| **ADR** | Architecture Decision Record |
| **TDD** | Test-Driven Development |
| **QA** | Quality Assurance |
| **ROI** | Return on Investment |
| **SDD** | Subagent-Driven Development |
| **SSOT** | Single Source of Truth |

## Related documents

- [README](../README.md)
- [Architecture](architecture.md)
- [Getting Started](getting-started.md)
- `governance/state-machine.yaml`
- `governance/gates.yaml`
