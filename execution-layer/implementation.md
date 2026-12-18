# Implementation Rules

> **Layer**: Execution Layer · **Responsibility**: Constrained implementation
> **Prerequisite**: Context hydration complete (see [bridges/context-hydration.md](../bridges/context-hydration.md))
> **Prohibited**: Redesigning architecture, modifying domain boundaries, ignoring constraint rules, skipping tests

---

## 1. Role Definition

The Execution Layer is no longer responsible for "figuring out what to build"—that belongs to the Decision Layer.
The Execution Layer is responsible for only one thing: **strictly follow context contracts and complete implementation and testing to a high standard.**

```
Execution Layer is a disciplined executor, not a designer.
```

---

## 2. Required Inputs

| Input | Source | Purpose |
|:-----|:-----|:-----|
| Architecture decisions | ADR records | Guide module organization and code structure |
| Project constraints | project-spec | Constrain code style and design patterns |
| Task breakdown | tasks.md | Define implementation scope and acceptance criteria |
| Context contracts | context-layer/specs/ | Provide all boundaries and rules |

---

## 3. Implementation Flow

### 3.1 Standard Flow (TDD)

```
Step 1: Context hydration verification
  └─ Confirm all context contracts are loaded (invoke the context hydration protocol)

Step 2: Write tests first (Red)
  └─ Write failing tests based on acceptance criteria
  └─ Focus on one task at a time

Step 3: Minimal implementation (Green)
  └─ Write the minimum code needed to make the tests pass
  └─ "Refactoring along the way" is not allowed

Step 4: Refactor within the contract (Refactor)
  └─ Improve code quality within the allowed constraints
  └─ Tests still pass after refactoring

Step 5: Self-Review
  └─ Check item by item against the context contracts
  └─ Confirm that no constraints are violated
```

### 3.2 Fast Path (L1 Tasks)

```
Step 1: Context hydration verification
Step 2: Implement and test directly
Step 3: Self-review
```

---

## 4. Red Lines

### 4.1 Prohibited Actions
- Redesign the architecture (this is the Decision Layer's responsibility)
- Modify domain boundaries (these are Context Layer contracts)
- Ignore or bypass constraint rules
- Skip any testing step
- Introduce unapproved dependencies

### 4.2 Required Actions
- All public APIs must have unit test coverage
- All error paths must have corresponding test cases
- All configuration must be read through the configuration system (hardcoding is prohibited)
- All changes must pass linting and type checks

---

## 5. SDD File-Based Handoff (v5.0)

When executing a plan with `subagent-driven-development`, task context and reviews are passed through files instead of being embedded in prompts:

### 5.1 Task Brief (Task Text in a File)

The controller invokes a script to extract the full text of a single task from the plan into a file:

```bash
skills/superpowers/subagent-driven-development/scripts/task-brief PLAN_FILE TASK_NUMBER
```

Output: `.superpowers/sdd/task-<N>-brief.md`

The implementer subagent retrieves the full task context with a single `Read` call, avoiding token waste and truncation caused by prompt embedding.

### 5.2 Review Package (Review Diff in a File)

After implementation is complete, the controller invokes a script to generate a review package:

```bash
skills/superpowers/subagent-driven-development/scripts/review-package BASE HEAD
```

Output: `.superpowers/sdd/review-<base7>..<head7>.diff`

It includes the commit list, file change statistics, and the full diff (-U10 context). The reviewer subagent retrieves the complete review material with a single `Read` call.

### 5.3 SDD Workspace

All temporary SDD files are stored in `.superpowers/sdd/` and managed by the `sdd-workspace` script. The directory is ignored automatically via `.gitignore`, so it does not appear in `git status` or get committed accidentally.

```
.superpowers/sdd/
├── .gitignore          # Automatically ignores all files
├── task-1-brief.md     # Full text of Task 1
├── task-2-brief.md     # Full text of Task 2
├── review-abc1234..def5678.diff  # Review package
└── progress.md         # Progress Ledger (see §6)
```

### 5.4 Relationship to the Execution Layer

- **Task Brief** replaces task descriptions embedded in prompts → implementers are more accurate and miss fewer details
- **Review Package** replaces diffs embedded in prompts → reviewers see the complete changes
- **Controller non-interference**: The controller must not suppress reviewer findings or pre-assign severity ratings

---

## 6. Progress Ledger (v5.0)

During long-running tasks, the controller maintains a progress ledger in `.superpowers/sdd/progress.md`:

```markdown
# Progress Ledger

## Task Status
| Task | Status | Verdict | Notes |
|------|--------|---------|-------|
| Task 1 | ✅ done | PASS | spec: PASS, quality: PASS |
| Task 2 | ✅ done | PASS (fixed) | initial FAIL → fix → re-review PASS |
| Task 3 | 🔄 in progress | — | implementer running |
| Task 4 | ⏳ pending | — | blocked on Task 3 |

## Key Decisions
- Task 2: reviewer flagged missing error handling → fixed in commit def5678
```

**Purpose**:
- Checkpoint recovery: After a session interruption, the controller can recover progress by reading `progress.md`
- Progress visibility: Users can view the current execution status at any time
- Audit trail: Records each task's review verdict and fix history

---

## 7. Relationship to Superpowers TDD

This protocol works with Superpowers' [test-driven-development](../skills/superpowers/test-driven-development/SKILL.md) skill:

- This protocol defines the **boundaries of execution rules** (what may and may not be done)
- The TDD skill defines the **method for executing the process** (how to write tests and refactor)

**This protocol takes precedence over the specific guidance in the TDD skill**—if guidance from the TDD skill conflicts with this protocol's constraints, this protocol prevails.

---

## Related Files

[testing.md](./testing.md) · [review.md](./review.md) · [validation.md](./validation.md) · [context-hydration](../bridges/context-hydration.md) · [subagent-driven-development](../skills/superpowers/subagent-driven-development/SKILL.md)
