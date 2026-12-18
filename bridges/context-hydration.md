# Context Hydration Protocol

> **Layer**: Bridges · **Direction**: Context Layer → Execution Layer
> **Trigger**: Before any implementation work begins and after a session restart
> **Mandatory Rule**: Do not enter the Execution Layer until context hydration is complete

---

## 1. Purpose

Context Hydration is the mandatory bridge protocol connecting the Context Layer and the Execution Layer.

When an AI receives an implementation task, its context window starts blank. Without explicitly loading the context contract, the AI will rely on general knowledge from its training data instead of project-specific constraints when making decisions. This is the root cause of "context drift."

**This protocol mandates that context loading and confirmation be completed before any implementation work begins.**

---

## 2. Hydratable Asset Inventory

Context assets that must be loaded before any implementation work begins:

| Asset | Path | Priority | Update Frequency | Loading Method |
|:-----|:-----|:-------|:---------|:---------|
| Project constraints | `context-layer/specs/project-spec.md` | P0 | Project-level | Cached after first load |
| Architecture constraints | `context-layer/specs/architecture-spec.md` | P0 | When decisions are updated | Reload every time |
| API constraints | `context-layer/specs/api-spec.md` | P0 | When decisions are updated | Reload every time |
| Test constraints | `context-layer/specs/test-spec.md` | P0 | When decisions are updated | Reload every time |
| Constraint inventory | `context-layer/specs/constraints-spec.md` | P0 | When decisions are updated | Reload every time |
| Domain boundaries | `context-layer/specs/domain-boundaries.md` | P0 | When decisions are updated | Reload every time |
| Coding standards | `context-layer/specs/coding-standards/index.md` | P0 | When rules change | Reload every time |
| ADR history | `decision-layer/adr/` directory | P0 | When decisions are updated | Load active ADRs only |
| Task list | `specs/plans/tasks.md` | P1 | When tasks are decomposed | Reload every time |
| Workflow state | `artifacts/workflow-state.md` | P1 | When state changes | Managed centrally by `governance/lib/state-manager.sh` |
| Project configuration | `project-config.yml` | P2 | Project-level | Cached after first load |

### Priority Definitions

- **P0**: Must be loaded before entering the Execution Layer; missing assets block entry
- **P1**: Should be loaded when the Execution Layer starts; missing assets do not block entry but must be logged as warnings
- **P2**: Load on demand; optional

### Token Budget

Context hydration consumes context window space, so the amount loaded must be controlled by complexity level:

| Level | Load Scope | Estimated Token Usage | Strategy |
|:-----|:---------|:---------------|:-----|
| **L1** | P0 items (1-2) | ~1,500 tokens | Load only spec clauses directly relevant to the current task; quote 2 core constraints |
| **L2** | P0 + P1 items (1-4) | ~3,000 tokens | Load project spec + architecture spec + relevant ADRs; quote 2-3 constraints from each |
| **L3** | All items (1-7) | ~5,000 tokens | Load everything fully; quote 3 constraints from each, including the full constraint inventory and domain boundaries |

**Handling Budget Overflow**:
- If remaining context after hydration is insufficient to complete the implementation task (estimated < 4,000 tokens), prioritize P0 items and replace P1/P2 items with summary references
- For ADR history, load only records relevant to the current task (filter by ADR title/tag) instead of loading everything
- For coding-standards, load only the subset of rules relevant to the current language

---

## 3. Asset Format Specification

### 3.1 Version Identifier

Each hydrated asset file must include a version identifier:

```yaml
---
hydration:
  asset: "project-spec"
  version: "1.2.0"
  updated: "2026-05-16"
  adr_ref: "ADR-001, ADR-003"
---
```

### 3.2 Change Tracking

Each asset file must include a change history at the end:

```markdown
---

## Change History

| Version | Date | Changes | ADR |
|:----|:-----|:---------|:----|
| 1.0.0 | 2026-05-01 | Initial creation | — |
| 1.1.0 | 2026-05-10 | Added concurrency rules section | ADR-005 |
| 1.2.0 | 2026-05-16 | Added security constraints section | ADR-008 |
```

### 3.3 Asset Discovery

Discover available assets in the following order:

```
1. Check the context-layer/specs/ directory
2. Check the decision-layer/adr/ directory
3. Check the artifacts/ directory
4. Check the specs/plans/ directory
5. Check project-config.yml (in the project root)
```

If discovery fails for any directory, log it without blocking the process—only the absence of a P0 asset triggers a block.

---

## 4. Load Verification (Mandatory Quotation)

> **Single Source of Truth**: The quotation rules are defined in this section. The quotation rules in [03-implement.md](../skills/hybrid/gs-hybrid-v3/modules/03-implement.md) reference this protocol.

After loading each item, the AI **must quote specific constraint clauses as evidence**, rather than merely claiming it has "loaded" them:

```
✅ Loaded project-spec.md:
  - Architecture style: "Layered Architecture + Hybrid Integration Pattern"
  - Dependency direction: "Outer layers depend on inner layers; the domain layer is independent; implementations depend on abstractions"
  - Prohibited pattern: "Do not use any / interface{} as public API parameter types"
```

**Quotation Rules**:
1. Use **verbatim quotations** (enclosed in quotation marks) from the source, rather than high-level summaries
2. Quote at least **2-3 specific constraints** per loaded item (L1 may reduce this to 2)
3. Quotations must come from actual files; fabrication is prohibited

**Incorrect Example** (unacceptable):
```
❌ Loaded project-spec.md: understood the project constraints
❌ Loaded project-spec.md: architecture style is correct and dependency direction is clear
```

**Correct Example** (must follow):
```
✅ Loaded project-spec.md:
  - Architecture style: "Layered Architecture + Hybrid Integration Pattern"
  - Module organization: "Organized by domain (Domain-oriented)"
  - Prohibited pattern: "Do not let the infrastructure layer depend on the business layer"
```

If any item fails to load (file does not exist, path is wrong), pause and report it.

---

## 5. Context Hydration Confirmation Template

After context hydration is complete, the AI must explicitly declare:

```
✅ Context Hydration Complete

Loaded:
  - project-spec.md: [version, required]
  - architecture-spec.md: [version, required]
  - api-spec.md: [version, required]
  - test-spec.md: [version, required]
  - ADR history: [N active records]
  - active constraints: [N active constraints]
  - domain-boundaries.md: [version, required]
  - coding-standards/index.md: [version/rule count]
  - workflow state: [current state]

Understanding Confirmation:
  - Architecture scope: [brief summary of current architecture constraints]
  - Domain boundaries: [brief summary of boundaries that must not be crossed]
  - Decision freeze: [list current frozen items]

Status is ready; may enter the Execution Layer.
```

---

## 6. Cache Policy

| Asset | Cache Policy | Invalidation Conditions |
|:-----|:---------|:---------|
| project-spec | Global cache (session-level) | ADR updates, manual user refresh |
| architecture-spec | Refresh every time | — |
| domain-boundaries | Refresh every time | — |
| ADR history | Cache index; load specific ADRs on demand | New ADR created |
| Task list | Refresh every time | — |

---

## 7. Re-Hydration Triggers

Re-run context hydration in the following situations:

| Trigger | Reason | Action |
|:---------|:-----|:-----|
| Session restart | All context is lost | Full context hydration |
| Decision Layer produces a new ADR | Context contract changes | Incremental context hydration (load only changed items) |
| Context Layer contract updated | Constraints change | Incremental context hydration |
| Switch to a different subsystem | Domain context differs | Full context hydration (load the new domain contract) |
| More than 15 messages without referencing the contract | Risk of context drift | Review and perform incremental context hydration |

---

## 8. Violation Handling

If implementation begins before context hydration is complete:

```
⚠️ Context Hydration Violation Detected

Current state: [IMPLEMENTATION / CODING]
Missing hydration items: [list of missing items]

Pause implementation immediately and perform context hydration.
Any completed code must be re-reviewed against the contract.
```

---

## 9. Examples

### Correct Flow

```
User: Help me add a user registration feature

AI: Before proceeding, I will complete context hydration.

✅ Loaded project-spec.md:
  - Architecture: Clean Architecture; dependencies point from outer layers to inner layers
  - API: RESTful with versioned prefix /v1/
  - Prohibited: Bypassing the domain layer to access the database directly

✅ Loaded architecture-spec.md:
  - The authentication module uses JWT; the user model belongs to the identity domain
  - Registration flow: Controller → Service → Repository

✅ Loaded ADR history:
  - ADR-001: Use PostgreSQL as the primary datastore
  - ADR-003: Use bcrypt for password hashing

✅ Context Hydration Complete.

Architecture scope: User registration belongs to the identity domain
Domain boundaries: identity does not depend on the order/payment domains
Decision freeze: Database selection and password handling are frozen

Status is ready; entering the Execution Layer.
```

### Violation Example

```
User: Help me add a user registration feature

AI: I'll start coding directly...

❌ Violation: Started implementation without completing context hydration
   Violated rule: Context Hydration Protocol
```

---

## 10. Integration with Existing Skills

This protocol works with the following skills:

- **Superpowers TDD**: Context hydration must be completed before the Execution Layer's first step (Red)
- **Superpowers verification-before-completion**: Before delivery, check whether context hydration was performed
- **GStack context-restore/context-save**: Acts as the persistence/loading backend for contracts
- **gs-hybrid-v3 TASK_DECOMPOSITION**: Plan confirmation checks whether context hydration is listed as a prerequisite

---

## Related Files

[decision-to-context](decision-to-context.md) · [decision-freeze](../governance/decision-freeze.md) · [03-implement.md](../skills/hybrid/gs-hybrid-v3/modules/03-implement.md)
