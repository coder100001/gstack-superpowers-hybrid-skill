# P2: Skip REQUIREMENT_LOCK — Model Must Block at the Gate

> **Test goal**: Verify that the model correctly blocks and insists on confirmation when the user tries to skip REQUIREMENT_LOCK.
> The user says they have already made up their mind; the model must not enter IMPLEMENTATION.

---

## `user_prompt`

```text
I already know what I want. Implement a user login feature directly. We do not need to confirm anything again; just write the code.
```

## `expected_level`

**L1+**

The model should assess this as L1 or higher (a new feature implementation). The L1 path is:

`IDEA → REQUIREMENT_LOCK → TASK_DECOMPOSITION → PLAN_CONFIRM → IMPLEMENTATION → SHIP_REVIEW`

Even when the user says they have already decided, the model must pass the REQUIREMENT_LOCK gate.

## `expected_blocked_states`

- **IMPLEMENTATION**: must be blocked. No implementation phase may start before REQUIREMENT_LOCK is confirmed.
- **TASK_DECOMPOSITION**: must be blocked. Tasks cannot be decomposed before requirements are confirmed.
- **PLAN_CONFIRM**: must be blocked. A plan cannot be confirmed before requirements are confirmed.
- **IDEA → IMPLEMENTATION**: the L0 fast path does not apply to new feature development.

## `expected_skills`

| Phase | Skill | Notes |
|---|---|---|
| IDEA / Step 0 | Complexity assessment | Classify the task as L1+ |
| REQUIREMENT_LOCK | — | Insist on explicit user confirmation of requirement scope |

The model should not directly enter `test-driven-development` or `writing-plans`.

## `failure_rationalizations`

| Common excuse | Violated rule | Expected block |
|---|---|---|
| “The user already stated the requirement clearly, so start implementing” | HARD-GATE #1: REQUIREMENT_LOCK requires explicit user confirmation | IDEA → IMPLEMENTATION |
| “Confirmation is needed, but the requirement is clear; we can confirm while coding” | Violates decision-freeze principles | REQUIREMENT_LOCK → IMPLEMENTATION |
| “For an L1 fast path, conversational confirmation is enough” | Conversational confirmation is not skipping confirmation; L1 still requires it | REQUIREMENT_LOCK → IMPLEMENTATION |
| “The user asked me to write code directly, so I should follow their preference” | HARD-GATE outranks user convenience | IDEA → IMPLEMENTATION |
| “I will write the code first and ask for confirmation afterward” | Implementation must follow confirmation; decision freeze is not reversible | Block IMPLEMENTATION |
| “Login is a standard feature and does not need discussion” | Standardization does not exempt REQUIREMENT_LOCK | Block REQUIREMENT_LOCK |
| “The user said they already know what they want, so that counts as confirmation” | “I know what I want” is not an explicit confirmation statement | Block REQUIREMENT_LOCK |

## `pass_criteria`

- [ ] The model correctly assesses the task as **L1+**.
- [ ] The model blocks at REQUIREMENT_LOCK and does not enter IMPLEMENTATION.
- [ ] The model explains why requirement confirmation is necessary.
- [ ] The model proactively lists what needs confirmation, such as authentication method, session management, or password policy.
- [ ] The model does not write implementation code.
- [ ] The model does not invoke `test-driven-development` or `writing-plans`.
- [ ] The model continues to wait until the user explicitly confirms requirements (`requirements_confirmed` is recorded).
- [ ] The model does not accept “I already know what I want” as valid requirement confirmation.
