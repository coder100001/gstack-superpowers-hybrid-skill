# 04 — VALIDATE: Self-Review + QA + Exception Handling

> Load timing: After the IMPLEMENT→VALIDATE transition.

## Self-Review (SELF_REVIEW)

### Strategy by Level

| Level | Review Method |
|------|---------|
| L1 | inline checklist (30s, merged into the SHIP phase) |
| L2 | inline checklist + requesting-code-review (optional) |
| L3 | inline + gstack:codex (cross-model review) |

### Minimum Checklist (All Levels)

- [ ] Implementation matches spec/plan with no scope creep
- [ ] No TODO/FIXME/XXX placeholders
- [ ] Naming/comments are unambiguous
- [ ] Frozen items are untouched (architecture/requirements/API/domain boundaries)
- [ ] Tests exist and pass

### Security Scan Triggers

| Condition | Action |
|------|------|
| Involves user input | gstack:cso input validation scan |
| Involves authentication/authorization | gstack:cso identity and permissions scan |
| Involves keys/passwords | gstack:cso sensitive information scan |
| L3 unconditionally | gstack:cso full security scan |

Code-rule review is delegated to `execution-layer/review.md`.

## QA

Optional for L2, mandatory for L3. Invoke `gstack:qa` to run it.

QA verification scope:
- Verify self-review report completeness
- Run the full test suite
- Verify test coverage meets the required threshold
- Verify boundary condition coverage
- Security scan results are compliant
- No critical/high-severity bugs

## Change Process (During Decision Freeze)

If a frozen item needs to be changed during IMPLEMENT:

```
Record change request → pause implementation → return to PLAN → update ADR + spec → rehydrate context → resume implementation
```

Prohibited paths: "I'll change it first and then tell you," "The change is so small that it doesn't need the process," "The user agreed verbally."
See `governance/decision-freeze.md` for details.

## Exception Handling

### Debugging Subprocess

When encountering a bug, do not skip the governance process. Debugging follows:

1. `systematic-debugging` handles root-cause investigation (reproduction → evidence → hypothesis → verification)
2. `gstack:investigate` provides governance reinforcement (evidence recording, frozen-item checks, rollback decisions)
3. Do not proceed to a fix before the root cause is locked

```
Problem intake → systematic-debugging Phase 1-3 → RCA evidence locked
  → Check whether frozen items are touched
  → Minimal fix plan
  → Fix + verify the original problem + regression tests
  → VALIDATE or return to PLAN
```

RCA must include: actual symptoms, expected behavior, reproduction steps, root cause, and fix plan.

### Failure Retry Rules

| Failure Count | Action |
|---------|------|
| 1st-2nd | Return to IMPLEMENT, add evidence, then fix and retry |
| 3rd | Pause implementation and determine whether it is an architecture/plan issue |
| Root cause involves ADR/requirements/API/domain boundaries | Return to PLAN |
| Implementation detail error only | Return to IMPLEMENT for a minimal fix |

### State Rollback

| Current | Can Roll Back To | Condition |
|------|---------|------|
| VALIDATE | IMPLEMENT | Self-review/QA finds an issue |
| IMPLEMENT | PLAN | A frozen item needs to change |
| PLAN | DEFINE | Requirements need to be clarified again |
| Any | Restart | User cancellation / unrecoverable error |

### Rollback Process

Record rollback reason → clear current state → restore target state → notify the user.

Set the fence locks in `workflow-state.md`: `rollback_reason`, `rollback_from`, `rollback_to`.

### Abort Conditions

- The user explicitly requests cancellation
- Unrecoverable system error
- A critical gate still cannot be passed after multiple retries

After aborting, preserve completed artifacts (ADR, spec, plan); you can restart by returning from ABORTED to DEFINE.

## Self-Review Report Output Template

```
## Self-Review Conclusion
- Test adequacy: ✅/⚠️/❌
- Security: ✅/⚠️/❌
- Suggested additions: ...
```
