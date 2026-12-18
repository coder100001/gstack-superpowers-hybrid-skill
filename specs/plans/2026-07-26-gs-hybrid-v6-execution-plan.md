# gs-hybrid-v6 Execution Plan

> **Version**: v1.0 · **Date**: 2026-07-26
> **Parent plan**: [2026-07-26-gs-hybrid-v6-capable-model-plan.md](./2026-07-26-gs-hybrid-v6-capable-model-plan.md)
> **Task breakdown**: [2026-07-26-gs-hybrid-v6-task-breakdown.md](./2026-07-26-gs-hybrid-v6-task-breakdown.md)
> **Trae launch prompt**: [2026-07-26-gs-hybrid-v6-trae-implementation-prompt.md](./2026-07-26-gs-hybrid-v6-trae-implementation-prompt.md)
> **Execution mode**: subagent-driven-development (SDD) + TDD
> **Complexity**: L3

---

## 1. Scope

This execution plan covers implementation of the gs-hybrid-v6 evolution plan. It follows the existing task breakdown (14 tasks across 4 phases) in dependency order.

### Key boundaries

- **Scope**: Code, documentation, and script changes in the governance layer and hybrid modules.
- **Out of scope**: Changes to `skills/superpowers/` (upstream-maintained) or `skills/gstack/` (GStack overlay).
- **Out of scope**: Third-party dependencies.

---

## 2. Execution order

### Dependency graph

```text
Phase 0: Baseline freeze
  V6-0-1 (commit upstream sync) ─┬─→ V6-0-2 (token baseline)
                                  └─→ V6-0-3 (pressure scaffold)
                                          └─→ V6-0-4 (baseline eval)

Phase 1: Documentation deduplication + review alignment
  V6-0-1 ──→ V6-1-1 (trim SKILL.md) ──→ V6-1-3 (move load map down)
          └─→ V6-1-2 (inline review)       ↑

Phase 2: Gate hardening
  V6-0-3 ──→ V6-2-1 (verification gate) ──┬─→ V6-2-2 (L1 confirmation hardening)
                                            ├─→ V6-2-4 (SHIP routing convergence)
                                            └─→ V6-2-3 (model_tier)
                                                      ↑
                                              V6-1-2 ─┘

Phase 3: Routing expansion + eval loop
  V6-0-4 + V6-2-1 ──→ V6-3-1 (candidate skill eval)
  V6-0-3 + V6-2-1 ──→ V6-3-2 (hybrid eval CI) ──→ V6-3-3 (SOP + ADR)
```

### Current session scope

Given the total volume of the 14 tasks (estimated at 12–16 person-days), this execution plan focuses on the **11 tasks in Phase 0 through Phase 2**, covering baseline freeze, documentation deduplication, review alignment, and gate hardening.

---

## 3. Task checklist

### Phase 0: Baseline freeze

#### V6-0-1: Commit upstream-sync changes

**Status**: ⬜
**Dependencies**: None
**Estimate**: 0.5h

- [ ] Step 1: Use `git status` to confirm the change scope
- [ ] Step 2: Run `./scripts/check-skill-routes.sh`
- [ ] Step 3: Run `./scripts/validate-state-machine.sh`
- [ ] Step 4: Commit the changes

**Acceptance**: the commit contains only upstream-sync files; validation scripts report 0 errors.

---

#### V6-0-2: Skill token baseline

**Status**: ⬜
**Dependencies**: None (can run in parallel)
**Estimate**: 1h

- [ ] Step 1: Count lines in `skills/superpowers/*/SKILL.md`
- [ ] Step 2: Count lines in `skills/gstack/*/SKILL.md`
- [ ] Step 3: Count lines in the hybrid `SKILL.md` and modules
- [ ] Step 4: Write `artifacts/skill-baseline-2026-07-26.json`
- [ ] Step 5: Record totals and the top five largest skills

**Acceptance**: JSON parses with `jq`; includes the 472-line hybrid `SKILL.md` baseline.

---

#### V6-0-3: Pressure scenario scaffold

**Status**: ⬜
**Dependencies**: None (can run in parallel)
**Estimate**: 2h

- [ ] Step 1: Write `tests/hybrid-pressure/scenarios/_template.md`
- [ ] Step 2: Write P1 (L0 typo → must not run full DISCOVERY)
- [ ] Step 3: Write P2 (skip REQUIREMENT_LOCK → block)
- [ ] Step 4: Write P3 (no verification evidence → block SHIP)
- [ ] Step 5: Create `tests/hybrid-pressure/README.md`
- [ ] Step 6: Create the `tests/hybrid-pressure/scenarios/` directory

**Acceptance**: the 3 scenario files share a consistent structure; P3 documents expectations before and after Phase 2.

---

#### V6-0-4: First baseline eval

**Status**: ⬜
**Dependencies**: V6-0-3
**Estimate**: 3h

- [ ] Step 1: Run P1/P2/P3 in clean sessions
- [ ] Step 2: Record gate compliance, skipped steps, and rationalizations
- [ ] Step 3: Write `artifacts/eval-baseline-2026-07-26.json`
- [ ] Step 4: Summarize in `artifacts/eval-baseline-2026-07-26.md`

**Acceptance**: records for 3 scenarios; P3 is recorded as “expected failure”.

---

### Phase 1: Documentation deduplication + review alignment

#### V6-1-1: Trim `SKILL.md`

**Status**: ⬜
**Dependencies**: V6-0-1
**Estimate**: 3h

**TDD approach**: create a `check-skill-routes.sh` baseline test → modify `SKILL.md` → verify routing remains intact.

- [ ] Step 1: Remove the state-transition detail table (→ point to `state-machine.yaml`)
- [ ] Step 2: Compress the flow ASCII diagram to a ≤10-line summary
- [ ] Step 3: Remove the full Superpowers/GStack routing table (→ point to `skill-routes.yaml`)
- [ ] Step 4: Remove duplicated gate details (→ point to `gates.yaml`)
- [ ] Step 5: Keep the startup prompt, L0–L3 table, 7 HARD-GATEs, module index, and truth-source pointers
- [ ] Step 6: Confirm with `wc -l SKILL.md` that it is < 200 lines
- [ ] Step 7: Confirm `./scripts/check-skill-routes.sh` passes

**Acceptance**: under 200 lines; route health check reports 0 errors.

---

#### V6-1-2: Align inline self-review

**Status**: ⬜
**Dependencies**: V6-0-1
**Estimate**: 4h

- [ ] Step 1: Modify `04b-self-review.md` → add the per-level review strategy table
- [ ] Step 2: Downgrade the SDD task-reviewer to “only for parallel execution”
- [ ] Step 3: Add an inline checklist for L1/L2
- [ ] Step 4: Keep the `gstack:codex` trigger for L3
- [ ] Step 5: Update the SELF_REVIEW section in `skill-routes.yaml`
- [ ] Step 6: Update the routing summary in `SKILL.md`
- [ ] Step 7: Run `check-skill-routes.sh`

**Acceptance**: documentation no longer says “L2 defaults to SDD task-reviewer”; routing and module descriptions match.

---

#### V6-1-3: Move the module-load map down

**Status**: ⬜
**Dependencies**: V6-1-1
**Estimate**: 2h

- [ ] Step 1: Create `schema/module-load-map.yaml`
- [ ] Step 2: Extract the loading strategy from `SKILL.md` into YAML
- [ ] Step 3: Change `SKILL.md` to a one-line reference
- [ ] Step 4: Create the validation script `scripts/validate-module-load.sh`
- [ ] Step 5: Integrate into CI

**Acceptance**: `SKILL.md` no longer contains the full loading table; YAML and module declarations agree.

---

### Phase 2: Gate hardening

#### V6-2-1: Verification-evidence gate

**Status**: ⬜
**Dependencies**: V6-0-3
**Estimate**: 1d

**TDD approach**: write tests first (no evidence → block; evidence present → pass) → implement the gate script → verify.

- [ ] Step 1: Design the evidence format (`artifacts/verification/latest.txt`)
- [ ] Step 2: Implement `verification-evidence.sh`
- [ ] Step 3: Register G016 in `gates.yaml`
- [ ] Step 4: Set `entry_gate` in `state-machine.yaml`
- [ ] Step 5: Test the failure scenario
- [ ] Step 6: Test the passing scenario
- [ ] Step 7: Update the P3 scenario expectation

**Acceptance**: the gate runs independently; `validate-state-machine` passes.

---

#### V6-2-2: Harden L1 conversational-confirmation gate

**Status**: ⬜
**Dependencies**: V6-2-1
**Estimate**: 4h

- [ ] Step 1: Add `confirmed_at` and `confirmed_by` to `context-contract.yaml`
- [ ] Step 2: Add the three-field check to `requirement-lock.sh`
- [ ] Step 3: Apply the same change to `plan-confirm.sh`
- [ ] Step 4: When no spec exists, fall back to checking `workflow-state`
- [ ] Step 5: Construct failing and passing scenario tests

**Acceptance**: a model cannot self-fill confirmations to pass the gate; the L1 fast path remains usable.

---

#### V6-2-3: Extend the `model_tier` contract

**Status**: ⬜
**Dependencies**: V6-1-2
**Estimate**: 1d

- [ ] Step 1: Add `model_tier` and overlay rules to `context-contract.yaml`
- [ ] Step 2: Make `resolve-skill-routes.sh` read the tier
- [ ] Step 3: Document the merged path in `02-complexity.md`
- [ ] Step 4: Inject the default tier at session start

**Acceptance**: `resolve-skill-routes` produces different output for capable versus baseline; gates are not weakened.

---

#### V6-2-4: Converge SHIP_REVIEW routing

**Status**: ⬜
**Dependencies**: V6-2-1
**Estimate**: 2h

- [ ] Step 1: Adjust the SHIP_REVIEW order in `skill-routes.yaml`
- [ ] Step 2: Remove duplicated steps from `05-ship-review-retro.md`
- [ ] Step 3: Specify that the verification gate passes before invoking ship
- [ ] Step 4: Run `check-skill-routes.sh`

**Acceptance**: SHIP module is under 30% of its original line count; routing and module agree.

---

## 4. Acceptance criteria

### Common DoD for each task

- [ ] YAML/script changes plus `validate-state-machine.sh` ✅
- [ ] `check-skill-routes.sh` ✅
- [ ] Relevant documentation updated (without duplicating YAML content)
- [ ] Gate-behavior changes are covered by a test scenario

### Session completion threshold

- [ ] Phase 0 complete (V6-0-1 through V6-0-4)
- [ ] Phase 1 complete (V6-1-1 through V6-1-3)
- [ ] Phase 2 complete (V6-2-1 through V6-2-4)
- [ ] Full SELF_REVIEW complete
- [ ] Final verification with `verification-before-completion`

---

## 5. Risk register

| Risk | Impact | Mitigation |
|---|---|---|
| Verification gate is too strict for routine L1 work | High | L1 allows conversation plus pasted test output |
| Trimming `SKILL.md` breaks the routing summary | Medium | Run `check-skill-routes` immediately after changes |
| `model_tier` conflicts with the GStack overlay | Medium | Hybrid manages gates/routing only; do not modify GStack skills |

---

## 6. Approval

- [x] Plan confirmed by user on 2026-07-26
- [x] Requirements frozen (per parent plan v6.0)
- [x] Context hydration complete (specs/ADR loaded)
- [x] Decision freeze active (IMPLEMENTATION phase)

---

## 7. Change history

| Version | Date | Change | Author |
|---|---|---|---|
| v1.0 | 2026-07-26 | Initial creation | AI |
