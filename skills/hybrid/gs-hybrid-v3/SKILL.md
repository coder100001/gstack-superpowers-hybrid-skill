---
name: "gs-hybrid-v3"
description: "AI Engineering Governance System — 5-state workflow (DEFINE→PLAN→IMPLEMENT→VALIDATE→SHIP). v7.0.0"
---

# AI Engineering Governance System v7.0.0

## 5-State Workflow

```
DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP
```

Each state is a work phase; transition conditions are listed in the hard-gate rules below.

### Fast Paths (by Complexity Level)

| Level | Path | Typical Scenarios |
|------|------|---------|
| L0 | DEFINE (minimal) → IMPLEMENT → SHIP | Single-file change (explicit governance exemption, not a bypass of gates) |
| L1 | DEFINE → PLAN (lightweight) → IMPLEMENT → SHIP | Small feature, bugfix |
| L2 | DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP | New feature, refactoring |
| L3 | Full workflow + multiple VALIDATE rounds | Architecture changes, cross-module impact |

See [01-define.md](modules/01-define.md) for complexity assessment.

### Transition Conditions (Hard Gates)

| Transition | Condition |
|------|------|
| DEFINE → PLAN | **User-confirmed requirements**. The spec file has been created and contains a user-confirmation marker. |
| PLAN → IMPLEMENT | **User-confirmed plan** + **context hydration complete**. The plan is confirmed, and architecture/constraint contracts are loaded. |
| IMPLEMENT → VALIDATE | **Code is verifiable**. Trigger self-review after implementation is complete. |
| VALIDATE → SHIP | **Verification evidence exists**. Evidence of passing tests and reviews must be reproducible. |

### What Each State Does

| State | Core Activities | Output |
|----|---------|------|
| DEFINE | Complexity assessment → requirement clarification → confirmation | spec file |
| PLAN | Solution design → task decomposition → confirmation | ADR + plan |
| IMPLEMENT | Context hydration → TDD implementation (decision freeze) | Code + tests |
| VALIDATE | Self-review → QA | Test report + review records |
| SHIP | Release checks → retrospective | Deliverables |

### Mandatory Blocking Rules (HARD GATE)

1. **Requirement confirmation** (DEFINE→PLAN): The user must explicitly confirm the requirements.
2. **Plan confirmation** (PLAN→IMPLEMENT): The user must confirm the execution plan.
3. **Context hydration** (IMPLEMENT entry): Context hydration must be completed before coding.
4. **Decision freeze** (during IMPLEMENT): Architecture/requirements/contracts must not be changed unilaterally.
5. **Verification evidence** (VALIDATE→SHIP): Reproducible evidence of passing tests must be provided.
6. **State skipping**: L2/L3 cannot skip intermediate states.
7. **Missing configuration**: The user must be prompted to supply it.

### Modules (Loaded by State)

| State | Module |
|----|------|
| DEFINE | [01-define.md](modules/01-define.md) |
| PLAN | [02-plan.md](modules/02-plan.md) |
| IMPLEMENT | [03-implement.md](modules/03-implement.md) |
| VALIDATE | [04-validate.md](modules/04-validate.md) |
| SHIP | [05-ship.md](modules/05-ship.md) |

### Routing

- Routing source of truth: `schema/skill-routes.yaml`
- Decision anchors: `brainstorming` → `writing-plans` → `test-driven-development` → `requesting-code-review` → `verification-before-completion`
- Quality/Ship: `gstack:qa`, `gstack:ship`

### Governance References

- State machine definition: `governance/state-machine.yaml` (used by the governance/CI layer)
- Gate details: `governance/gates.yaml`
- Decision freeze protocol: `governance/decision-freeze.md`
- Validation entry points: `scripts/validate-state-machine.sh`, `governance/check-gates.sh`

---

Version: v7.0.0 | Last updated: 2026-07-29
