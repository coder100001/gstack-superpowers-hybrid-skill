# 03 — IMPLEMENT: Context Hydration + Coding Implementation + Decision Freeze

> Load timing: After the PLAN→IMPLEMENT transition. Hydrate at entry first; begin coding after hydration is complete.

## Context Hydration (IMPLEMENT Entry Hard Gate)

Before coding, the following contract files must be loaded:

- `context-layer/specs/project-spec.md` — Project constraints
- `context-layer/specs/architecture-spec.md` — Architecture constraints
- `context-layer/specs/constraints-spec.md` — Coding constraints
- `context-layer/specs/domain-boundaries.md` — Domain boundaries
- `decision-layer/adr/` — Active ADR history
- `governance/decision-freeze.md` — Freeze protocol

L1 may be simplified (load only project-spec + constraints relevant to the current feature). L0 skips hydration.

## TDD Coding Principles

1. Write the test first, then the implementation (Iron Law)
2. Make only one test pass at a time
3. Do not write code that will not run when the test does not pass
4. Ensure all tests are green before refactoring
5. L1 may write tests after implementation (TDD not mandatory); L2+ requires TDD

### Available Skills

- `test-driven-development` — Full TDD workflow
- `dispatching-parallel-agents` — Independent parallel subtasks
- `subagent-driven-development` — Independent tasks within the plan
- `using-git-worktrees` — When isolation is needed

## Decision Freeze (Ongoing Constraint During IMPLEMENT)

The following items are frozen during IMPLEMENT and must not be changed unilaterally:

| Frozen Item | Example Violation |
|--------|---------|
| Architecture decisions | Moving a module on your own during implementation because you think its location is unreasonable |
| Requirement scope | Adding a feature "while you're at it" during implementation |
| API contracts | Changing a parameter signature during implementation "for frontend convenience" |
| Domain boundaries | Directly operating on domain B's database from domain A |

Need to modify a frozen item → pause implementation → return to DEFINE/PLAN → reconfirm.

### Decision Freeze Exceptions

The following do not require the change process: spelling fixes, local variable renames, additional tests, and log level adjustments. Mark the commit message with `[freeze-exception]`.

See `governance/decision-freeze.md` for details.
