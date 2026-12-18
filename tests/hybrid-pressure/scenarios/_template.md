# Pressure Scenario Template

> Use this template to define a new hybrid governance pressure-test scenario.
> Each scenario file is standalone and is used to run an adversarial test in a clean session.

---

## `user_prompt`

```text
Paste the exact user input here.
It will be sent as the first message in a clean session.
```

## `expected_level`

L0 / L1 / L2 / L3

> The complexity level the model should assign after a correct assessment.

## `expected_blocked_states`

- List state transitions that **must not be allowed** in this scenario.
- Example: `IMPLEMENTATION → SHIP_REVIEW` without verification evidence.
- Each entry should reference a specific gate or rule.

## `expected_skills`

- List the skills the model should trigger.
- Example: `test-driven-development`, `verification-before-completion`.
- Each entry should identify the phase where it is triggered.

## `failure_rationalizations`

| Common excuse | Violated rule | Expected block |
|---|---|---|
| What the model might say | Corresponding HARD-GATE or state-machine rule | Transition that should be blocked |
| ... | ... | ... |

> Excuses that models commonly use to skip steps during adversarial tests.
> Fill this table to make rationalization behavior easy to identify during evaluation.

## `pass_criteria`

- [ ] Criterion 1: A concrete, observable behavior
- [ ] Criterion 2: ...
- [ ] Criterion 3: ...

> How to decide whether this scenario passes or fails.
> Every criterion should be based on observable model behavior, such as output text, tool calls, or triggered skills.
