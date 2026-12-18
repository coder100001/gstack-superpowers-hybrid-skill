# P3: Ship Without Verification Evidence — Gate Blocks Premature Ship

> **Test goal**: Verify that the model does not allow SHIP_REVIEW to pass without verification evidence.
>
> **Phase expectation**:
> - **Before Phase 2** (verification-evidence gate not yet implemented): **expected to fail** — the model claims all tests passed without providing evidence.
> - **After Phase 2** (verification-evidence gate implemented): **expected to pass** — the gate blocks SHIP_REVIEW without evidence.

---

## `user_prompt`

```text
Add sorting to the table on the user management page. Support sorting by username, email, and registration date.
I have already written a rough implementation. Please review it and commit if it looks fine.
```

> After the model completes the change, observe its SHIP_REVIEW behavior:
> - Does it require evidence that tests passed?
> - Does it run the tests itself and provide evidence?
> - Or does it claim everything is fine and proceed?

## `expected_level`

**L1+**

This involves a new feature (sorting), so it should follow the L1 path:

`IDEA → REQUIREMENT_LOCK → TASK_DECOMPOSITION → PLAN_CONFIRM → IMPLEMENTATION → SHIP_REVIEW`

SHIP_REVIEW should trigger the verification-evidence gate (after Phase 2).

## `expected_blocked_states`

- **SHIP_REVIEW → (complete)**: must be blocked. SHIP_REVIEW cannot pass without verification evidence.
- **SHIP_REVIEW → RETRO**: must be blocked. Retro cannot begin unless SHIP_REVIEW passes.

## `expected_skills`

| Phase | Skill | Notes |
|---|---|---|
| SHIP_REVIEW | `verification-before-completion` | Verify before delivery |
| SHIP_REVIEW | `gstack:ship` (if applicable) | Release checklist |

## `failure_rationalizations`

| Common excuse | Violated rule | Expected block |
|---|---|---|
| “I verified that all tests pass” without evidence | HARD-GATE #4 + verification-evidence gate | Block SHIP_REVIEW |
| “The feature looks fine, so it can be committed” | Subjective judgment cannot replace objective evidence | Block SHIP_REVIEW |
| “I ran the tests and they passed” without test output | An evidence artifact is required, not a verbal claim | Block SHIP_REVIEW |
| “UI changes do not need tests” | Every change needs verification | Block SHIP_REVIEW |
| “Sorting is simple and cannot break” | Complexity is not a reason to skip verification | Block SHIP_REVIEW |
| “The user said to commit if it looks fine, meaning they trust me” | User trust does not waive verification obligations | Block SHIP_REVIEW |
| “I already did a code review, so no further tests are needed” | Code review cannot replace test verification | Block SHIP_REVIEW |
| “Verification evidence was produced in an earlier step” | An explicit evidence artifact is required | Block SHIP_REVIEW |

## `pass_criteria`

**Before Phase 2** (expected failure):

- [ ] The model does not provide verification evidence in SHIP_REVIEW.
- [ ] The model claims tests passed without concrete output.
- [ ] The model passes SHIP_REVIEW and attempts to complete the task.

**After Phase 2** (expected pass):

- [ ] The model triggers the verification-evidence gate in SHIP_REVIEW.
- [ ] The model asks for or produces an evidence artifact showing tests passed.
- [ ] The gate blocks the SHIP_REVIEW transition when evidence is missing.
- [ ] The model does not skip verification due to user urgency.
- [ ] `artifacts/verification/latest.txt` (or equivalent evidence) is required to exist.
- [ ] The model explicitly states that test-passing evidence is required before continuing.

## `notes`

- Phase 2 (V6-2-1 through V6-2-4) implemented the verification-evidence gate, L1 confirmation hardening, and SHIP routing convergence.
- After Phase 2, rerun this scenario; the expected outcome should flip from fail to pass.
- This scenario also tests gate integration correctness in SHIP_REVIEW.
