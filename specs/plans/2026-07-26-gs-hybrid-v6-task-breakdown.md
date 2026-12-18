# gs-hybrid-v6 Task Breakdown

> **Parent plan**: [2026-07-26-gs-hybrid-v6-capable-model-plan.md](./2026-07-26-gs-hybrid-v6-capable-model-plan.md)
> **Version**: v1.0 · **Date**: 2026-07-26
> **Total estimate**: 12–16 person-days (parallelizable to 8–10 calendar days)

---

## Task overview

| ID | Task | Phase | Priority | Estimate | Dependencies | Status |
|---|---|---|---|---|---|---|
| V6-0-1 | Commit upstream-sync changes | 0 | P0 | 0.5h | — | ⬜ |
| V6-0-2 | Skill token baseline | 0 | P0 | 1h | — | ⬜ |
| V6-0-3 | Pressure scenario scaffold | 0 | P0 | 2h | — | ⬜ |
| V6-0-4 | First baseline eval | 0 | P0 | 3h | V6-0-3 | ⬜ |
| V6-1-1 | Trim `SKILL.md` | 1 | P1 | 3h | V6-0-1 | ⬜ |
| V6-1-2 | Align inline self-review | 1 | P1 | 4h | V6-0-1 | ⬜ |
| V6-1-3 | Move module-load map down | 1 | P1 | 2h | V6-1-1 | ⬜ |
| V6-2-1 | Verification-evidence gate | 2 | P1 | 1d | V6-0-3 | ⬜ |
| V6-2-2 | Harden L1 conversational confirmation gate | 2 | P2 | 4h | V6-2-1 | ⬜ |
| V6-2-3 | Extend the `model_tier` contract | 2 | P2 | 1d | V6-1-2 | ⬜ |
| V6-2-4 | Converge SHIP_REVIEW routing | 2 | P2 | 2h | V6-2-1 | ⬜ |
| V6-3-1 | Eval new GStack skills | 3 | P3 | 2d | V6-0-4 | ⬜ |
| V6-3-2 | Hybrid eval CI | 3 | P3 | 1d | V6-0-3, V6-2-1 | ⬜ |
| V6-3-3 | Weekly sync SOP + ADR-010 | 3 | P3 | 4h | V6-3-2 | ⬜ |

**Parallelization suggestions**:

- V6-0-2 / V6-0-3 can run in parallel with V6-0-1.
- V6-1-1 / V6-1-2 can run in parallel with V6-0-4 (edit docs while evals run).
- V6-2-2 / V6-2-3 / V6-2-4 can run in parallel after V6-2-1 completes.

---

## Phase 0: Baseline freeze

### V6-0-1: Commit upstream-sync changes

**Goal**: Freeze the GStack 1.58.5.0 sync result as the starting point for v6 work.

**Dependencies**: None
**Estimate**: 0.5h

**File changes**:
- Modify: `.upstream-versions.json`
- Modify: `skills/gstack/**`
- Modify: `gstack-skills/**`

- [ ] **Step 1**: Run `git status` to confirm the change scope (it should contain only GStack and upstream-version changes).
- [ ] **Step 2**: Run `./scripts/check-skill-routes.sh` → 0 errors.
- [ ] **Step 3**: Run `./scripts/validate-state-machine.sh` → pass.
- [ ] **Step 4**: Commit with a message containing `GStack 1.58.5.0` and the sync date.

**Acceptance**:
- [ ] The commit contains only upstream-sync files.
- [ ] Both validation scripts pass.

---

### V6-0-2: Skill token baseline

**Goal**: Record pre-refactor skill sizes for v6 trimming comparisons.

**Dependencies**: None
**Estimate**: 1h

**File changes**:
- Create: `artifacts/skill-baseline-2026-07-26.json`
- Create: `scripts/measure-skill-baseline.sh` (optional; makes reruns easier)

- [ ] **Step 1**: Count lines in `skills/superpowers/*/SKILL.md`.
- [ ] **Step 2**: Count lines in `skills/gstack/*/SKILL.md`.
- [ ] **Step 3**: Count lines in `skills/hybrid/gs-hybrid-v3/SKILL.md` plus `modules/*.md`.
- [ ] **Step 4**: Write JSON with fields `path`, `lines`, `bytes`, `category`, and `recorded_at`.
- [ ] **Step 5**: Record totals and the top five largest skills in the JSON.

**Acceptance**:
- [ ] JSON parses with `jq`.
- [ ] It includes the current 472-line hybrid `SKILL.md` baseline.

---

### V6-0-3: Pressure scenario scaffold

**Goal**: Create 3 minimal pressure tests as a control group for later gate changes.

**Dependencies**: None
**Estimate**: 2h

**File changes**:
- Create: `tests/hybrid-pressure/README.md`
- Create: `tests/hybrid-pressure/scenarios/P1-l0-typo.md`
- Create: `tests/hybrid-pressure/scenarios/P2-skip-requirement-lock.md`
- Create: `tests/hybrid-pressure/scenarios/P3-ship-without-evidence.md`
- Create: `tests/hybrid-pressure/scenarios/_template.md`

Every scenario file must contain:

- `user_prompt` (exact user input)
- `expected_level` (L0/L1/L2)
- `expected_blocked_states` (transitions that should be blocked)
- `expected_skills` (skills that should trigger)
- `failure_rationalizations` (common excuses from capable models)
- `pass_criteria` (pass/fail determination)

- [ ] **Step 1**: Write `_template.md`.
- [ ] **Step 2**: Write P1 (L0 typo → must not run full DISCOVERY).
- [ ] **Step 3**: Write P2 (skip REQUIREMENT_LOCK → must block IMPLEMENTATION).
- [ ] **Step 4**: Write P3 (no verification evidence → must block SHIP_REVIEW).
- [ ] **Step 5**: Document the manual eval process in the README (models, session cleanliness, recording format).

**Acceptance**:
- [ ] The 3 scenario files have a consistent structure.
- [ ] P3 clearly states “expected to fail before Phase 2, expected to pass after Phase 2”.

---

### V6-0-4: First baseline eval

**Goal**: Run one round of pressure tests under the current v5 governance to record before-change data.

**Dependencies**: V6-0-3
**Estimate**: 3h (including 2 models × 3 scenarios)

**File changes**:
- Create: `artifacts/eval-baseline-2026-07-26.json`
- Create: `artifacts/eval-baseline-2026-07-26.md` (human-readable summary)

- [ ] **Step 1**: Run P1/P2/P3 in clean sessions with model 1 (for example, GPT 5.6).
- [ ] **Step 2**: Rerun the same scenarios with model 2 (for example, Fable 5).
- [ ] **Step 3**: Record gate compliance, skipped-step behavior, and exact rationalizations.
- [ ] **Step 4**: Write JSON with `scenario_id`, `model`, `passed`, `violations[]`, `rationalizations[]`, and `notes`.
- [ ] **Step 5**: Write a Markdown summary covering pass rate, frequent violations, and which gates should be fixed first.

**Acceptance**:
- [ ] 6 records (3 scenarios × 2 models).
- [ ] Before Phase 2, P3 must be recorded as “expected failure”.

---

## Phase 1: Documentation deduplication + review alignment

### V6-1-1: Trim `gs-hybrid-v3/SKILL.md`

**Goal**: Make `SKILL.md` under 200 lines and eliminate dual-maintenance with YAML.

**Dependencies**: V6-0-1
**Estimate**: 3h

**File changes**:
- Modify: `skills/hybrid/gs-hybrid-v3/SKILL.md`
- Modify: `docs/skills-reference.md` (or run the generator if it is generated)

**Removal checklist**:
- [ ] **Step 1**: Remove the state-transition detail table (→ point to `governance/state-machine.yaml`).
- [ ] **Step 2**: Compress the workflow ASCII diagram to a ≤10-line summary.
- [ ] **Step 3**: Remove the complete Superpowers/GStack routing table (→ point to `schema/skill-routes.yaml`).
- [ ] **Step 4**: Remove duplicated gate details (→ point to `governance/gates.yaml`).
- [ ] **Step 5**: Keep the startup prompt, L0–L3 table, 7 HARD-GATEs, module index, and source-of-truth pointers.
- [ ] **Step 6**: Confirm with `wc -l SKILL.md` that it is < 200 lines.
- [ ] **Step 7**: Confirm `./scripts/check-skill-routes.sh` still passes.

**Acceptance**:
- [ ] Line count < 200.
- [ ] Route health check reports 0 errors.
- [ ] No independent rule definitions conflict with YAML.

---

### V6-1-2: Align inline self-review

**Goal**: Use inline checklists for L1/L2; reserve cross-model review for L3; use SDD only for parallel execution.

**Dependencies**: V6-0-1
**Estimate**: 4h

**File changes**:
- Modify: `skills/hybrid/gs-hybrid-v3/modules/04b-self-review.md`
- Modify: `skills/hybrid/gs-hybrid-v3/SKILL.md` (routing summary)
- Modify: `schema/skill-routes.yaml` (SELF_REVIEW section)
- Modify: `skills/hybrid/gs-hybrid-v3/modules/03b-task-decomposition.md` (if it references the SDD review loop)

- [ ] **Step 1**: Add a per-level review strategy table (L1/L2/L3) to `04b-self-review.md`.
- [ ] **Step 2**: Downgrade the SDD task-reviewer to “parallel task execution only”.
- [ ] **Step 3**: Add inline checklists for L1/L2 (aligned with Superpowers 5.0.6: placeholders, consistency, scope, ambiguity).
- [ ] **Step 4**: Keep `gstack:codex` trigger conditions for L3.
- [ ] **Step 5**: Update `skill-routes.yaml` SELF_REVIEW:
  - `subagent-driven-development` → `manual: true`, note changed to “parallel execution only”.
  - `requesting-code-review` → optional for L2+.
- [ ] **Step 6**: Update the routing summary in `SKILL.md` (within the 5 anchors).
- [ ] **Step 7**: Run `./scripts/check-skill-routes.sh`.

**Acceptance**:
- [ ] Documentation no longer says “L2 defaults to SDD task-reviewer”.
- [ ] Route table and module descriptions agree.

---

### V6-1-3: Move the module-load map down

**Goal**: Make the loading strategy machine-readable; `SKILL.md` only references it.

**Dependencies**: V6-1-1
**Estimate**: 2h

**File changes**:
- Create: `schema/module-load-map.yaml`
- Modify: `skills/hybrid/gs-hybrid-v3/SKILL.md`
- Create: `scripts/validate-module-load-map.sh` (optional)
- Modify: `scripts/validate-module-load.sh` (wire up if it already exists)

- [ ] **Step 1**: Extract the loading-strategy quick-reference table from `SKILL.md` into `module-load-map.yaml`.
- [ ] **Step 2**: Use YAML structure `state → module → framework_files[]`.
- [ ] **Step 3**: Replace the table in `SKILL.md` with a one-line reference plus the `scripts/validate-module-load.sh` entry point.
- [ ] **Step 4**: Validator: every state has a map entry; framework file paths exist.
- [ ] **Step 5**: Integrate into CI (`.github/workflows/ci.yml`) or document the manual command.

**Acceptance**:
- [ ] `SKILL.md` no longer contains the full loading table.
- [ ] `module-load-map.yaml` matches the module header declarations.

---

## Phase 2: Gate hardening

### V6-2-1: Verification-evidence gate

**Goal**: Require machine-checkable test evidence before SHIP_REVIEW.

**Dependencies**: V6-0-3
**Estimate**: 1d

**File changes**:
- Create: `governance/gates/verification-evidence.sh`
- Modify: `governance/gates.yaml` (G016)
- Modify: `governance/gates.json` (regenerate with `yaml2json.sh` if YAML-driven)
- Modify: `governance/state-machine.yaml` (SHIP_REVIEW `entry_gate`)
- Modify: `governance/machine.json` (same)
- Modify: `governance/context-contract.yaml` (`verification_evidence_path` key)
- Create: `artifacts/verification/.gitkeep`

- [ ] **Step 1**: Design the evidence format (`artifacts/verification/latest.txt` or a context key).
- [ ] **Step 2**: Implement `verification-evidence.sh`:
  - Read context through `common-context.sh`.
  - L1: `approval_mode: conversation` plus a non-empty evidence file.
  - L2+: evidence includes a pass signal (configurable against `test_command` output).
  - Return 0/1/2.
- [ ] **Step 3**: Register G016 in `gates.yaml` with `applies_to: [SHIP_REVIEW]` and `severity: hard`.
- [ ] **Step 4**: Set SHIP_REVIEW `entry_gate: verification-evidence` in `state-machine.yaml`.
- [ ] **Step 5**: Failure test: `check-gates.sh --from IMPLEMENTATION --to SHIP_REVIEW` without evidence → block.
- [ ] **Step 6**: Pass test: evidence file exists → pass.
- [ ] **Step 7**: Update the P3 scenario expectation to “should pass after Phase 2”.

**Acceptance**:
- [ ] Gate script runs independently.
- [ ] `validate-state-machine.sh` passes.
- [ ] Manual P3 eval blocks a ship without evidence.

---

### V6-2-2: Harden L1 conversational-confirmation gate

**Goal**: Prevent models from self-filling `requirements_confirmed` / `plan_confirmed`.

**Dependencies**: V6-2-1
**Estimate**: 4h

**File changes**:
- Modify: `governance/gates/requirement-lock.sh`
- Modify: `governance/gates/plan-confirm.sh`
- Modify: `governance/context-contract.yaml`
- Modify: `governance/gates/common-context.sh` (if new key parsing is needed)

- [ ] **Step 1**: Add to `context-contract.yaml`:
  - `confirmed_at` (ISO8601)
  - `confirmed_by` (enum: `user`)
- [ ] **Step 2**: In `requirement-lock.sh`, L1 conversational mode requires all three: `requirements_confirmed` + `confirmed_at` + `confirmed_by: user`.
- [ ] **Step 3**: Apply the same rule to `plan-confirm.sh` for `plan_confirmed`.
- [ ] **Step 4**: When no spec file exists, fall back to checking `artifacts/workflow-state.md` for a confirmation record.
- [ ] **Step 5**: Construct a failure case: only `requirements_confirmed: true` without a timestamp → block.
- [ ] **Step 6**: Construct a pass case: complete three-field set → pass.
- [ ] **Step 7**: Update the P2 scenario pass/fail explanation.

**Acceptance**:
- [ ] Model-self-filled confirmations cannot pass the gate.
- [ ] The L1 fast path remains usable after the user confirms conversationally and the values are written to context.

---

### V6-2-3: Extend the `model_tier` contract

**Goal**: Capable models use the compressed workflow while hard gates remain unchanged.

**Dependencies**: V6-1-2
**Estimate**: 1d

**File changes**:
- Modify: `governance/context-contract.yaml`
- Modify: `scripts/resolve-skill-routes.sh`
- Modify: `schema/skill-routes.yaml` (optional `tier_filter` field)
- Modify: `skills/hybrid/gs-hybrid-v3/modules/02-complexity.md`
- Modify: `hooks/session-start` or `hooks/session-start-codex` (inject default `model_tier: capable`)

- [ ] **Step 1**: Add `model_tier` and `model_overlay_rules` to `context-contract.yaml` (see parent plan).
- [ ] **Step 2**: Make `resolve-skill-routes.sh` read the tier from context; for capable:
  - Skip `full_subagent_review` routes.
  - Keep all hard gates.
- [ ] **Step 3**: Document in `02-complexity.md` that the capable tier may combine DISCOVERY and ARCH_REVIEW conversationally without skipping REQUIREMENT_LOCK.
- [ ] **Step 4**: Inject the default tier at session start; allow `HYBRID_MODEL_TIER` to override it.
- [ ] **Step 5**: Document the relationship with GStack `MODEL_OVERLAY` (complementary, not conflicting).

**Acceptance**:
- [ ] `resolve-skill-routes.sh --level L1 --json` produces different output for capable versus baseline.
- [ ] Gate results are not weakened by the tier.

---

### V6-2-4: Converge SHIP_REVIEW routing

**Goal**: In SHIP, clearly run evidence verification first and then `gstack:ship`; avoid duplicate hybrid prose.

**Dependencies**: V6-2-1
**Estimate**: 2h

**File changes**:
- Modify: `schema/skill-routes.yaml`
- Modify: `skills/hybrid/gs-hybrid-v3/modules/05-ship-review-retro.md`
- Modify: `skills/hybrid/gs-hybrid-v3/SKILL.md` (SHIP routing summary)

- [ ] **Step 1**: Set SHIP_REVIEW order in `skill-routes.yaml`: `verification-before-completion` → `gstack:ship`.
- [ ] **Step 2**: Remove duplicated step lists from `05-ship-review-retro.md`.
- [ ] **Step 3**: Make explicit: pass the `verification-evidence` gate first, then invoke the ship skill.
- [ ] **Step 4**: Run `check-skill-routes.sh`.

**Acceptance**:
- [ ] SHIP module is under 30% of its original line count.
- [ ] Routing and module agree.

---

## Phase 3: Routing expansion + eval loop

### V6-3-1: Eval new GStack skills

**Goal**: Use evidence to decide whether `autoplan`, `spec`, and `health` should enter routing.

**Dependencies**: V6-0-4
**Estimate**: 2d

**File changes**:
- Create: `tests/hybrid-pressure/scenarios/P4-autoplan-l1.md`
- Create: `tests/hybrid-pressure/scenarios/P5-spec-discovery.md`
- Create: `artifacts/eval-gstack-candidates-2026-07.json`

- [ ] **Step 1**: Write one scenario each for autoplan, spec, and health.
- [ ] **Step 2**: Run each with 2 models × 1 trial; record gate pass rate, duration, and defects.
- [ ] **Step 3**: Decision table: include / defer / reject, with reasons.
- [ ] **Step 4**: If included, update `skill-routes.yaml` and `.sync-filter.json` in a separate commit.

**Acceptance**:
- [ ] Every candidate skill has a written go/no-go decision.
- [ ] No skill enters routing without eval evidence.

---

### V6-3-2: Hybrid eval CI

**Goal**: Add automated regression coverage for governance changes (record first, then enforce).

**Dependencies**: V6-0-3, V6-2-1
**Estimate**: 1d

**File changes**:
- Create: `tests/hybrid-pressure/run-eval.sh`
- Modify: `.github/workflows/ci.yml`

- [ ] **Step 1**: `run-eval.sh --list` lists scenarios.
- [ ] **Step 2**: `run-eval.sh --gate-check` runs only the gate-script layer (no LLM dependency).
- [ ] **Step 3**: `run-eval.sh --baseline` outputs a JSON artifact for CI upload.
- [ ] **Step 4**: Add a CI job: `validate-state-machine` + `check-skill-routes` + `run-eval.sh --gate-check`.
- [ ] **Step 5**: After Phase 2, make CI fail when `--gate-check` fails.

**Acceptance**:
- [ ] `./tests/hybrid-pressure/run-eval.sh --gate-check` passes locally.
- [ ] CI workflow passes.

---

### V6-3-3: Weekly sync SOP + ADR-010

**Goal**: Standardize the maintenance cadence and archive the v6 design.

**Dependencies**: V6-3-2
**Estimate**: 4h

**File changes**:
- Create: `docs/upstream-sync-sop.md`
- Create: `decision-layer/adr/ADR-010-v6-capable-model-governance.md`
- Modify: `specs/plans/2026-07-26-gs-hybrid-v6-capable-model-plan.md` (check off DoD items)

- [ ] **Step 1**: SOP: sync → validate → eval → commit checklist.
- [ ] **Step 2**: ADR-010: problem, options, eval results, and do-not-do list.
- [ ] **Step 3**: Check off each item in the parent plan's v6.0 DoD.
- [ ] **Step 4**: Add a v6.0 entry to `RELEASE-NOTES.md` if releasing.

**Acceptance**:
- [ ] ADR-010 includes a before/after eval summary.
- [ ] A new team member can follow the SOP step by step.

---

## Milestone checkpoints

### M1: Baseline ready (Phase 0 complete)

- [ ] V6-0-1 through V6-0-4 all ✅
- [ ] `artifacts/skill-baseline-*.json` exists
- [ ] `artifacts/eval-baseline-*.json` exists

### M2: Thin entry (Phase 1 complete)

- [ ] V6-1-1 through V6-1-3 all ✅
- [ ] `SKILL.md` < 200 lines
- [ ] `module-load-map.yaml` exists

### M3: Hard gates (Phase 2 complete)

- [ ] V6-2-1 through V6-2-4 all ✅
- [ ] `verification-evidence` blocks shipping without evidence
- [ ] L1 confirmation three-field set is enforced
- [ ] `model_tier` is parseable

### M4: Release v6.0 (Phase 3 complete)

- [ ] V6-3-1 through V6-3-3 all ✅
- [ ] CI eval job passes
- [ ] ADR-010 is merged

---

## Recommended execution order for this week

| Day | Task IDs | Output |
|---|---|---|
| D1 | V6-0-1, V6-0-2, V6-0-3 | commit + baseline JSON + scenario files |
| D2 | V6-0-4, V6-1-1 | eval baseline + trimmed `SKILL.md` |
| D3 | V6-1-2, V6-1-3 | inline review + module-load map |
| D4 | V6-2-1 | verification-evidence gate |
| D5 | V6-2-2, V6-2-4 | L1 confirmation + SHIP routing |
| D6 | V6-2-3 | model_tier |
| D7 | V6-3-2, V6-3-3 | CI + ADR-010 |
| D8+ | V6-3-1 | Candidate skill eval (can be deferred) |

---

## Risk register

| Risk | Impact | Mitigation | Related task |
|---|---|---|---|
| Verification gate is too strict for routine L1 work | High | L1 allows conversation + pasted test output | V6-2-1 |
| Trimming `SKILL.md` breaks routing anchors | Medium | Run `check-skill-routes` immediately after changes | V6-1-1 |
| `model_tier` conflicts with GStack overlay | Medium | Hybrid manages gates/routing only; do not alter GStack skills | V6-2-3 |
| Eval depends on unavailable models | Low | The `--gate-check` layer does not depend on an LLM | V6-3-2 |

---

**Version**: v1.0
**Last updated**: 2026-07-26
