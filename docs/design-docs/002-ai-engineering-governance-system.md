# AI Engineering Governance System (DEPRECATED)

> **⚠️ Migrated to `decision-layer/adr/ADR-001-initial-architecture-framework.md`**
> This document is a historical archive; its content has been restructured into the standard ADR format. New readers should refer to ADR-001.

> **Design Document ID**: 002
> **Status**: Superseded (2026-05-18)
> **Complexity**: L2
> **Designer**: Human + AI

---

## 1. Background and Motivation

Problems with the current gs-hybrid-v3 v3.7:

1. **Mixing decisions and execution**: Superpowers and GStack skills are organized by source rather than by responsibility, causing "thinking" and "implementation" to be mixed within the same skill.
2. **Missing Decision Artifact**: jumping straight to coding after discussion, without a formal decision record → context consolidation → execution handoff chain.
3. **Role-playing instead of decision dimensions**: GStack review skills operate with "role personas" rather than "decision dimensions," resulting in insufficient review depth.
4. **No context-hydration mechanism**: all context is lost after a session restart, with no protocol that enforces loading contracts.

## 2. Core Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AI Engineering Governance System                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐        │
│  │  Decision     │ ──→ │   Context     │ ──→ │  Execution    │        │
│  │  Layer        │     │   Layer       │     │  Layer        │        │
│  │               │     │               │     │               │        │
│  │  Multi-role   │     │  Spec Contract│     │  TDD          │        │
│  │  Deliberation │     │  ADR          │     │  Verification │        │
│  │  Tradeoff     │     │  Constraints  │     │  Self-Review  │        │
│  └──────┬───────┘     └──────┬───────┘     └──────┬───────┘        │
│         │                    │                     │                  │
│         └──────────┬─────────┴──────────┬──────────┘                  │
│                    │                     │                            │
│               ┌────▼────┐          ┌────▼────┐                       │
│               │ Bridges  │          │Governance│                      │
│               │ decision │          │ decision │                      │
│               │ →context │          │ freeze   │                      │
│               │ context  │          │ state    │                      │
│               │ →exec    │          │ machine  │                      │
│               └─────────┘          └─────────┘                       │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## 3. Three-Layer Responsibility Definitions

### 3.1 Decision Layer

**Responsibilities**: multi-role deliberation, solution decisions, and trade-off analysis

**Trigger conditions**:
- Automatically triggered for L2+ tasks
- Triggered when an L1 task involves ambiguous boundaries
- Triggered when the user explicitly requests a review

**Deliberation dimensions**:
| Dimension | Decision Focus | Deliberation Content |
|------|---------|---------|
| Product dimension | Business value | User impact, scope reasonableness, ROI |
| Architect dimension | Architecture | Module boundaries, dependency direction, technology selection |
| Performance dimension | Performance | Throughput, latency, caching, bottlenecks |
| Security dimension | Security | Trust boundaries, data exposure, permissions |
| Operations dimension | Operations | Deployment, rollback, monitoring, migration cost |

> **Note**: AI is an analysis engine that outputs facts and risk assessments by dimension; generating role-playing content is prohibited.

**Output artifacts**:
- Approved solution
- Rejected alternatives and the reasons
- Identified risks and mitigation strategies
- Rollback strategy

### 3.2 Context Layer

**Responsibilities**: context persistence, spec contracts, and boundary enforcement

**Core contracts**:
| Contract | Content | Enforcement Scope |
|------|------|---------|
| Project standards | Architectural style, dependency direction, prohibited patterns | Global |
| Domain boundaries | Responsibilities of each domain, isolation rules | Module level |
| Constraint rules | Transactions, concurrency, naming, security | Implementation level |
| ADR | Architecture Decision Record | Global |

**Context Hydration Protocol**:
Before any implementation work, the following must be loaded:
1. Project standards (project-spec)
2. Architecture standards (architecture-spec)
3. Active decisions (current ADRs)
4. Active constraints (active constraints)

Entering the Execution Layer is prohibited before hydration is complete.

### 3.3 Execution Layer

**Responsibilities**: constrained implementation, testing, and verification

**Mandatory process**:
1. Context hydration (read all specs)
2. Failing test (TDD Red)
3. Minimal implementation (TDD Green)
4. Refactoring within constraints
5. Self-review against contracts

**Red lines**:
- Do not redesign the architecture
- Do not modify domain boundaries
- Do not ignore constraint rules
- Do not skip tests

## 4. State Machine

```
IDEA → DISCOVERY → REQUIREMENT_LOCK → ARCH_REVIEW → TASK_DECOMPOSITION
    → IMPLEMENTATION → SELF_REVIEW → QA → SHIP_REVIEW → RETRO
```

| State | Responsibility | Output |
|------|------|--------|
| DISCOVERY | Requirement discovery | Requirements document (functional/non-functional/boundaries) |
| REQUIREMENT_LOCK | Requirement lock | Confirmed requirements list |
| ARCH_REVIEW | Architecture review | Architecture design document + ADR |
| TASK_DECOMPOSITION | Task decomposition | Task list (including acceptance criteria) |
| IMPLEMENTATION | Implementation | Code that passes tests |
| SELF_REVIEW | Self-review | Self-review report (against contracts) |
| QA | Quality verification | Regression test report |
| SHIP_REVIEW | Release review | Release checklist |
| RETRO | Retrospective | Retrospective record |

## 5. Legacy Skill Mapping

| New Layer | Source | Mapped Skills |
|:----|:-----|:---------|
| Decision Layer | GStack (primary) | `plan-ceo-review`, `plan-eng-review`, `plan-design-review`, `plan-devex-review`, `office-hours`, `design-shotgun`, `cso` |
| Decision Layer | Superpowers (secondary) | `brainstorming` (requirement divergence stage) |
| Context Layer | GStack (primary) | `context-save`, `context-restore`, `learn`, `document-generate` |
| Execution Layer | Superpowers (primary) | `test-driven-development`, `requesting-code-review`, `verification-before-completion`, `systematic-debugging` |
| Execution Layer | GStack (secondary) | `qa`, `review` |

## 6. Complexity Levels

| Level | Applicable Scenarios | Required Stages | Skippable |
|:----|:---------|:---------|:-------|
| L1 | Small fixes, variable renames, documentation corrections | IMPLEMENTATION → SELF_REVIEW | DISCOVERY → ARCH_REVIEW |
| L2 | New features, medium refactoring | DISCOVERY → ARCH_REVIEW → TASK_DECOMPOSITION → IMPLEMENTATION → SELF_REVIEW | QA → RETRO |
| L3 | Cross-system, security-sensitive, architecture changes | Full process (including multi-role deliberation, QA, RETRO) | None |

## 7. Governance Rules

### 7.1 Decision Freeze
After entering IMPLEMENTATION, the following are frozen:
- Architecture decisions
- Requirement scope
- API contracts
- Domain boundaries

Changing a frozen item requires:
1. Return to the Decision Layer for re-deliberation
2. Update the context contracts
3. Re-run context hydration
4. Assess the impact on existing implementation

### 7.2 Core Principles
1. Strict separation of thinking and implementation
2. Every decision must have a record and rationale
3. Context contracts are the single source of truth
4. Execution must not deviate from contracts
5. Changes must follow the formal process and cannot be bypassed

---

**Related document**: PLAN.md (`specs/plans/2026-05-16-three-layer-architecture-restructure.md`)
