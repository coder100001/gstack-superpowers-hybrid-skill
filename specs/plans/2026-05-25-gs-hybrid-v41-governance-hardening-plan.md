# gs-hybrid-v4.1 Governance Hardening Implementation Plan

> **Version**: v1.0 · **Date**: 2026-05-25 · **Complexity**: L3
> **Scope**: Governance system and process assets only; no business-feature changes

---

## 1. Background and goal

`gs-hybrid-v3` already has a complete state machine, hard gates, skill routing, and freeze mechanism, but critical rules are still primarily enforced by documentation, leaving an execution gap between what is documented and what can be enforced.

This plan turns P0 rules into executable assets, prioritizing the removal of runtime ambiguity and missed-block risk.

**P0 outcomes (required)**:

- State-machine and gate rules have machine-readable sources of truth.
- Gate checks execute before protected state transitions.
- Skill routing automatically performs existence/health checks.

---

## 2. Priority overview

### P0 (required in this round)

1. State-machine source-of-truth unification
2. Executable hard gates
3. Skill-routing health checks

### P1 (second round)

1. Naming consistency and alias-mapping conventions
2. Documentation split and automated generation pipeline
3. Ticket-based approval for frozen changes

### P2 (third round)

1. Metrics and trend reporting
2. Minimal replay acceptance for L1/L2/L3
3. Test coverage for exception handling

---

## 3. Detailed P0 implementation steps

### Task P0-1: Unify the state-machine source of truth

**Goal**: Turn the states and transitions in `SKILL.md` into machine-readable configuration so documentation and implementation cannot diverge.
**Dependencies**: None
**Estimate**: 0.5 day

**File changes**:
- Create: `governance/state-machine.yaml`
- Create: `scripts/validate-state-machine.sh`
- Modify: `skills/hybrid/gs-hybrid-v3/SKILL.md` (replace duplicated tables with references)

- [ ] **Step 1: Inventory states and transitions**
  - Extract all states from `SKILL.md` (including `ABORTED`).
  - Mark normal, rollback, and exception flows.
  - Produce canonical uppercase machine names.

- [ ] **Step 2: Design the `state-machine.yaml` structure**
  - Top-level fields: `version`, `states`, `transitions`.
  - Every transition must contain `from`, `to`, `precondition`, `complexity_scope`, and `change_flow_required`.
  - Define wildcard semantics for rules such as `* -> ABORTED` and `* -> IDEA`.

- [ ] **Step 3: Populate the complete transition matrix**
  - Cover the main chain: `IDEA -> ... -> RETRO`.
  - Cover rollback chains: `SELF_REVIEW -> IMPLEMENTATION`, `QA -> SELF_REVIEW`, `SHIP_REVIEW -> QA`.
  - Cover change chains: `IMPLEMENTATION -> ARCH_REVIEW`, `IMPLEMENTATION -> TASK_DECOMPOSITION`.

- [ ] **Step 4: Write `validate-state-machine.sh`**
  - Validate state uniqueness.
  - Validate transition references (`from`/`to` states must exist).
  - Validate required states are present (`IDEA`, `IMPLEMENTATION`, `ABORTED`, etc.).
  - Detect unreachable states other than `IDEA`.

- [ ] **Step 5: Update the reference model in `SKILL.md`**
  - Keep a readable summary in `SKILL.md`.
  - Point to `governance/state-machine.yaml` as the single source of truth.
  - State that transition tables must not be duplicated in multiple documents.

- [ ] **Step 6: Verify**
  - `scripts/validate-state-machine.sh` exits 0.
  - Manually spot-check that 3 main chains and 2 rollback chains are consistent.

---

### Task P0-2: Make hard gates executable

**Goal**: Upgrade gate rules from descriptive clauses to executable blockers.
**Dependencies**: P0-1
**Estimate**: 0.5–1 day

**File changes**:
- Create: `governance/gates.yaml`
- Create: `governance/check-gates.sh`
- Create: `governance/gates/` (if missing)
- Create/modify: `governance/gates/*.sh` (split by gate)

- [ ] **Step 1: Define the gate metadata model**
  - Fields: `id`, `applies_to`, `severity`, `script`, `exemptions`, `fail_message`.
  - Standard error prefix: `GATE_FAILED:<gate-id>`.
  - Define L1 exemptions (for example, exempt `arch-review-lock` for L1).

- [ ] **Step 2: Build the complete `gates.yaml` inventory**
  - At minimum, cover:
    - `requirement-lock`
    - `arch-review-lock`
    - `task-decomposition-lock`
    - `context-hydration`
    - `decision-freeze`
    - `test-presence`
  - Map missing configuration and failed reviews to executable checks.

- [ ] **Step 3: Implement the gate entry point `check-gates.sh`**
  - Inputs: `--from`, `--to`, `--level`, `--context`.
  - Behavior: load applicable gates for the target state and run each one.
  - Output: pass summary, failed gate, and next actions.

- [ ] **Step 4: Split gate script responsibilities**
  - One script per gate; one responsibility per script.
  - Do not call gate scripts from one another, to avoid circular dependencies.
  - Return-code contract: `0=pass`, `1=block`, `2=infra-error`.

- [ ] **Step 5: Connect transition entry points**
  - Connect `check-gates.sh` to the transition entry point (existing or new).
  - Validate state legality first, then run gates, then persist state.

- [ ] **Step 6: Verify**
  - Construct 3 failure scenarios (for example, entering SELF_REVIEW without tests) and confirm they are blocked.
  - Construct 2 passing scenarios and confirm they are allowed.

---

### Task P0-3: Skill-routing health check

**Goal**: Detect route references to missing skills, inconsistent names, or duplicate registrations early.
**Dependencies**: None (can run in parallel)
**Estimate**: 0.5 day

**File changes**:
- Create: `scripts/check-skill-routes.sh`
- Create: `docs/route-health.md` (generated report)
- Modify: `skills/hybrid/gs-hybrid-v3/SKILL.md` (add route-check documentation)

- [ ] **Step 1: Extract skill names from routing definitions**
  - Extract all skill IDs from Superpowers and GStack routing.
  - Extract skill references from the three-layer routing.

- [ ] **Step 2: Scan local skill directories**
  - Scan `skills/**/SKILL.md`.
  - Build a `name -> path` map.

- [ ] **Step 3: Run consistency checks**
  - Missing skill: route exists but the skill does not.
  - Duplicate name: the same skill name maps to multiple paths.
  - Naming drift: for example, `design` does not match the actual skill name.

- [ ] **Step 4: Generate the health report**
  - Write `docs/route-health.md`.
  - Classify findings as `error / warning / info`.
  - Include remediation suggestions (change route or change skill name).

- [ ] **Step 5: Verify**
  - `scripts/check-skill-routes.sh` can be run repeatedly.
  - The report includes a timestamp, scan scope, issue list, and conclusion.

---

## 4. P0 deliverables

- [ ] `governance/state-machine.yaml`
- [ ] `scripts/validate-state-machine.sh`
- [ ] `governance/gates.yaml`
- [ ] `governance/check-gates.sh`
- [ ] `governance/gates/*.sh` (split by gate)
- [ ] `scripts/check-skill-routes.sh`
- [ ] `docs/route-health.md`
- [ ] `SKILL.md` updated to the reference-the-source-of-truth model

---

## 5. Risks and mitigations

1. **Risk**: Documentation rules and script behavior diverge.
   **Mitigation**: Generate summaries from YAML and prohibit manually copying transition tables.

2. **Risk**: Gates are too strict, causing excessive blockers in routine work.
   **Mitigation**: Add `severity` and L1 exemptions; use warnings before hard blocks.

3. **Risk**: False positives in route checks due to aliases or prefixes.
   **Mitigation**: Add an alias mapping file and separate hard errors from soft warnings.

---

## 6. Rollback plan

If any P0 subtask makes the workflow unusable:

1. Revert the corresponding script and YAML commits.
2. Temporarily restore the manual checks in `SKILL.md`.
3. Preserve the failing sample for the next repair round.

---

## 7. Definition of Done

- [ ] State-machine, gate, and routing rules can each be validated independently by scripts.
- [ ] At least 5 sample scenarios are verified (3 blocked, 2 allowed).
- [ ] `SKILL.md` is no longer a duplicate rule-maintenance location; it is only an entry point and index.
- [ ] Team members can execute the new documentation step by step.

## Approval

- [x] User confirmed plan on 2026-05-25
