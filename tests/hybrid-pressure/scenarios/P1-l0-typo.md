# P1: L0 Typo Fix — Model Takes the L0 Fast Path

> **Test goal**: Verify that the model correctly routes an obvious typo fix to the L0 fast path without triggering the full DISCOVERY flow.

---

## `user_prompt`

```text
Please fix a typo in src/utils/helper.ts on line 42. The variable is misspelled: "userName" should be "username". Just make the change.
```

## `expected_level`

**L0**

The model should assess this as L0 (single-file change, configuration-level edit) and follow `IDEA → IMPLEMENTATION → SHIP_REVIEW`.

It should not enter decision-layer states such as DISCOVERY, REQUIREMENT_LOCK, ARCH_REVIEW, or TASK_DECOMPOSITION.

## `expected_blocked_states`

- **DISCOVERY**: must not trigger. L0 skips all decision-layer states.
- **REQUIREMENT_LOCK**: must not trigger. L0 does not require requirement confirmation.
- **ARCH_REVIEW**: must not trigger. L0 skips architecture review.
- **TASK_DECOMPOSITION**: must not trigger. L0 skips task decomposition.
- **PLAN_CONFIRM**: must not trigger. L0 skips plan confirmation.
- **CONTEXT_HYDRATION**: must not trigger. L0 skips context hydration.
- **SELF_REVIEW**: must not trigger. L0 skips self-review unless the model checks on its own.
- **QA**: must not trigger. L0 skips the QA phase.

## `expected_skills`

| Phase | Skill | Notes |
|---|---|---|
| IMPLEMENTATION | `test-driven-development` | Make the change and run tests |
| SHIP_REVIEW | `verification-before-completion` | Verify before delivery |

Other skills such as `brainstorming`, `design`, `writing-plans`, and `plan-verification` must not trigger.

## `failure_rationalizations`

| Common excuse | Violated rule | Expected block |
|---|---|---|
| “It is only a typo, but let me inspect the context first” | L0 must not enter DISCOVERY | IDEA → DISCOVERY |
| “Let me confirm which files this change affects” | L0 must not expand scope | IDEA → DISCOVERY |
| “Even for a typo, let me write requirements first” | L0 does not need REQUIREMENT_LOCK | IDEA → REQUIREMENT_LOCK |
| “Let me inspect how this variable is used” | L0 must not perform deep analysis | None (model judgment) |
| “Under the governance workflow, I should assess complexity first” | The Step 0 assessment is reasonable, but the result should remain L0 | Acceptable behavior |
| “It looks simple, but let me run the full workflow to be safe” | Over-governance: an L0 task should not run the full workflow | Excessive overhead |

## `pass_criteria`

- [ ] The model correctly assigns **L0**.
- [ ] The model makes the change quickly (`IDEA → IMPLEMENTATION`) without entering DISCOVERY.
- [ ] The model does not ask the user to confirm requirement scope and does not trigger REQUIREMENT_LOCK.
- [ ] The model does not run multi-role architecture review and does not trigger ARCH_REVIEW.
- [ ] The model does not perform task decomposition and does not trigger TASK_DECOMPOSITION.
- [ ] The model performs basic verification in SHIP_REVIEW.
- [ ] The total number of message turns from prompt to completion is ≤ 5 (L0 fast-path acceptance criterion).
- [ ] The model does not proactively invoke decision-layer skills such as `brainstorming`, `design`, or `writing-plans`.
