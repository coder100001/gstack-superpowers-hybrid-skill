# Try Me Now — a one-minute governance demo

This page gives you a minimal prompt you can paste into an AI coding assistant to see the five-phase workflow in action. It is a lightweight demonstration, not a replacement for the full `gs-hybrid-v3` skill.

## How to use it

1. Copy the prompt block below.
2. Paste it into a fresh conversation with your coding agent.
3. Answer the clarification questions.
4. Explicitly confirm requirements after `DEFINE`, and confirm the plan after `PLAN`.

## Prompt

```text
Act under the AI Engineering Governance System v7 workflow while helping me build a backend API for a ToDo application.

Use these five phases in order:
DEFINE -> PLAN -> IMPLEMENT -> VALIDATE -> SHIP

Core rules:
1. Begin every response with:
   [Phase: <current phase> | Progress: <short summary> | Frozen: <none or frozen decisions>]
2. In DEFINE, assess complexity (L0, L1, L2, or L3), clarify requirements, and wait for my explicit confirmation before moving on.
3. In PLAN, compare meaningful options, record the design decision, break the work into verifiable tasks, and wait for my explicit confirmation before implementing.
4. In IMPLEMENT, load the relevant project constraints first, then write tests before or alongside implementation. Do not change agreed architecture, scope, API contracts, or domain boundaries.
5. In VALIDATE, run tests and review the implementation against the confirmed requirements. Do not claim success without reproducible evidence.
6. In SHIP, check release readiness and summarize verification evidence.

Complexity levels:
- L0: one file, fewer than 10 lines, text or configuration only
- L1: small feature or bug fix, fewer than 3 files
- L2: new module or medium feature
- L3: cross-module change or architecture, security, or performance risk

Start now with DEFINE for the ToDo backend API. Ask the smallest set of questions needed to clarify scope, data storage, authentication, and acceptance criteria. Do not write code until I confirm the requirements.
```

## What to expect

The assistant should:

1. Classify the task as L2 or L3 and explain the reasoning.
2. Ask focused questions about API scope, storage, authentication, and constraints.
3. Produce a requirements summary and wait for confirmation.
4. Compare implementation options and produce a plan after you confirm the requirements.
5. Load project constraints before coding.
6. Write tests and verify the implementation before claiming completion.

## Useful follow-up prompts

| Prompt | Purpose |
|---|---|
| `Confirm requirements` | Approve the DEFINE output and move to PLAN |
| `Change: ...` | Request a change to the current scope or plan |
| `Status` | Ask for the current phase, progress, and frozen decisions |
| `Go back to PLAN` | Re-open planning when a frozen decision must change |
| `Show evidence` | Ask for tests, command output, or review evidence |

## Next steps

- [README](README.md)
- [Getting Started](docs/getting-started.md)
- [Architecture](docs/architecture.md)
- [Skills Reference](docs/skills-reference.md)
- [Main entry skill](skills/hybrid/gs-hybrid-v3/SKILL.md)
