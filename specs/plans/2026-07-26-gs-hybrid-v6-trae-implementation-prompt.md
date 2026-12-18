# gs-hybrid-v6 — Trae IMPLEMENTATION Prompt

> **Purpose**: Paste the execution block below into Trae CN to start Phase 0–2 implementation.
> **Prerequisite**: `execution-plan` §6 is confirmed (`PLAN_CONFIRM` + `CONTEXT_HYDRATION` + decision freeze).

---

## Execution block (copy into Trae)

```text
hybrid enters IMPLEMENTATION and executes the confirmed plan.

## Plan (SSOT, read in this order)

1. specs/plans/2026-07-26-gs-hybrid-v6-execution-plan.md
2. specs/plans/2026-07-26-gs-hybrid-v6-task-breakdown.md
3. Parent plan (read-only): specs/plans/2026-07-26-gs-hybrid-v6-capable-model-plan.md

## Prerequisites (verify in the first 60 seconds before execution)

- PLAN_CONFIRM: execution-plan §6 is checked → treat as user confirmed
- CONTEXT_HYDRATION: P0 specs/ADRs/constraints are loaded; decision freeze is active
- Explicitly Read: skills/superpowers/using-superpowers/SKILL.md (Trae session-start paths may fail; do not rely on automatic bootstrap)
- Before entering IMPLEMENTATION, run:
  ./governance/check-gates.sh --from CONTEXT_HYDRATION --to IMPLEMENTATION --level L3
  If the gate fails → BLOCKED; report the reason and do not guess a workaround

## Frozen items (do not change during IMPLEMENTATION)

- Confirmed requirement scope, architecture decisions, API contracts, and domain boundaries
- If a change is required → stop IMPLEMENTATION, return to Decision Layer, and wait for user confirmation

## Scope

- Phase 0–2 only: V6-0-1 through V6-2-4 (11 tasks)
- Do not modify: skills/superpowers/** or skills/gstack/** content (upstream-maintained)
- Do not start Phase 3 (V6-3-*) unless the user explicitly asks

## V6-0-4 special rule (prevent fabrication)

- In this session: complete the eval record structure (JSON/MD templates + README guidance)
- Mark the 6 cross-model runs (3 scenarios × 2 models) as MANUAL, write them to artifacts, and note “pending manual sessions”
- Do not fabricate passed/violations data

## Execution method: subagent-driven-development (this session)

1. Load superpowers:subagent-driven-development and follow its workflow strictly
2. Check progress at startup:
   cat .superpowers/sdd/progress.md 2>/dev/null || echo "(no ledger; starting at V6-0-1)"
   Do not rerun tasks already completed in the ledger
3. For each task:
   a. scripts/task-brief <plan file> <task number or ID>
   b. Dispatch implementer (brief path + report path + global constraints)
   c. Execute the task-breakdown steps and acceptance criteria (not every task requires TDD; run failing tests first only for tasks explicitly marked TDD)
   d. scripts/review-package → dispatch task-reviewer (brief + report + review package)
   e. If the reviewer rejects → dispatch one fix → review again
   f. On pass, update .superpowers/sdd/progress.md:
      Task V6-x-x: complete (commits <base>..<head>, review clean)
4. Dependency order: follow the task-breakdown dependency graph; V6-0-2 and V6-0-3 may run in parallel with V6-0-1
5. After every task touching YAML/scripts/routing, run:
   ./scripts/check-skill-routes.sh
   ./scripts/validate-state-machine.sh

## Git commit policy

- After each task passes review: git add the relevant files, write a commit message, and list the proposed commit and message in the report
- Do not automatically git commit or git push; wait until I explicitly say “commit”
- V6-0-1's commit must contain only upstream-sync files (see task-breakdown V6-0-1)

## Wrap-up (after all tasks complete)

1. SELF_REVIEW (L3): perform a full self-review against the plan and frozen items
2. QA (required for L3): summarize tests and validation
3. superpowers:verification-before-completion: prove that acceptance criteria are met
4. The final report must include:
   - Completed task list and ledger summary
   - Files changed, grouped by task
   - Commands/tests run and their results
   - Items not verified / MANUAL / BLOCKED
   - Pending commit list awaiting my confirmation (if any)

## Behavior rules

- Follow plan steps strictly; do not skip acceptance criteria
- On a blocker: stop immediately and provide evidence (command output / gate result / missing file); do not guess
- Do not stop at “should I continue?” unless truly BLOCKED and a decision is required
- An MCP status of Errored does not block this plan; use Trae native Read/Shell/Glob
```

---

## Usage

| Step | Action |
|---|---|
| 1 | Open this repository in Trae: `gstack-superpowers-hybrid-skill` |
| 2 | In a new or resumed session, paste the execution block above |
| 3 | Recommended model: capable tier (`execution-plan` is L3) |
| 4 | The six V6-0-4 eval runs must be completed manually in separate clean sessions |

## Relationship to execution-plan

- This prompt is a **Trae launch wrapper** for `execution-plan`; it does not replace the plan itself.
- Task details and acceptance criteria follow `task-breakdown`.
- Conflict precedence: `task-breakdown` > `execution-plan` > this prompt.

## Change history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-07-26 | Initial version: scope, SDD handoff, V6-0-4 MANUAL, gates, commit policy |
