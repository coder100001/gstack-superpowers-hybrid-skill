# Agent Enforcement Governance System — Design Spec

> **Complexity**: L3 | **Status**: Approved (ARCH_REVIEW unanimous across all 5 dimensions)
> **Layer**: Governance (new; parallel to Decision/Context/Execution)

## Problem

gstack-superpowers-hybrid-skill defines seven HARD-GATEs (requirement locking, task confirmation, context hydration, decision freeze, prohibition on skipping states, etc.), but they are all natural-language text—an agent may choose to comply after reading them, and nothing blocks it if it does not.

Existing enforcement mechanisms:
- **Superpowers Layer**: Text only (HARD-GATEs, MUSTs, Red Flags tables), with zero executable enforcement
- **GStack Layer**: PreToolUse hooks (`check-freeze.sh` / `check-careful.sh`) that intercept tool calls at runtime
- **CI Layer**: Schema validation, link checks, and project integrity checks—does not verify process compliance

**Gap**: There is no executable process-level enforcement—nothing verifies that the agent completes DISCOVERY before coding, and nothing detects violations of decision freeze.

## Scope

Add a `governance/` layer, parallel to the existing three layers, to provide executable enforcement for process compliance.

### Architecture Overview

```
governance/
├── machine.json               # State-machine topology definition
├── gates.json                  # Gate rule definitions
├── gates/
│   ├── requirement-lock.sh     # Gate 1: Are requirements locked?
│   ├── context-hydration.sh    # Gate 2: Is context hydrated?
│   ├── decision-freeze.sh      # Gate 3: Are decisions frozen?
│   └── test-presence.sh        # Gate 4: Do tests exist?
├── transition.sh               # Transition dispatcher ← single entry point
└── state-journal/              # Audit log directory (gitignored)

scripts/
├── guard-decision-freeze.sh    # CI hard guard: ADRs + implementation in same PR → block
├── guard-test-presence.sh      # CI soft check: code changes without tests → warn
└── aggregate-journal.sh        # Aggregate journal output into a process timeline
```

### Core Flow

```
agent calls transition.sh <from> <to> in any state
  → read machine.json to validate transition legality
  → read gates.json to check whether the target state has a gate
  → invoke the corresponding gates/<gate>.sh
  → write a record to state-journal/
```

### State Machine Topology

12 states: 9 main workflow states + ABORTED + IDEA (rollback target) + wildcard state

```
IDEA → DISCOVERY → REQUIREMENT_LOCK → ARCH_REVIEW
  → TASK_DECOMPOSITION → CONTEXT_HYDRATION → IMPLEMENTATION
  → SELF_REVIEW → QA → SHIP_REVIEW → RETRO
```

**Wildcard Transition Rules** (rules with `from: "*"` in `machine.json`):
- `* → ABORTED`: Any state can transition to ABORTED (for abnormal process termination)
- `* → IDEA`: Any state can roll back to IDEA (for decision freeze rollback; requires `reason: decision_freeze_rollback`)

These two wildcard rules are not counted among the 10 sequential transitions of the main workflow; they handle abnormal and rollback scenarios.

Key transition points bound to gates:
- → CONTEXT_HYDRATION: gate=context-hydration
- → IMPLEMENTATION: gate=decision-freeze
- → SELF_REVIEW: gate=test-presence
- → REQUIREMENT_LOCK: gate=requirement-lock

### Gate Definitions (4 gates)

| Gate | Trigger Point | Check | Failure Handling |
|------|--------|---------|---------|
| requirement-lock | → REQUIREMENT_LOCK | Spec file exists and contains a user confirmation marker | exit 1 + fix suggestion |
| context-hydration | → CONTEXT_HYDRATION | Whether the 4 P0 spec files exist | exit 1 + list of missing files |
| decision-freeze | → IMPLEMENTATION | ADRs/specs have not been modified since ARCH_REVIEW | exit 1 + list of violating files |
| test-presence | → SELF_REVIEW | New code has corresponding test files | exit 1 + list of missing tests |

### CI Guards

| Guard | Level | Blocking | Detection Logic |
|------|------|------|---------|
| guard-decision-freeze.sh | CI | **Yes** | ADRs/specs + implementation code in the same PR → error |
| guard-test-presence.sh | CI | No | Implementation files > 0 and test files = 0 → warning |

### Audit Log

- Each session has its own file under state-journal/
- Each record: timestamp, from, to, level, gates_passed, reason
- Gitignored; zero merge conflicts

## Non-Goals

- Do not implement a PreToolUse hook (do not intercept tool calls)
- Do not enforce gates at runtime (the agent can skip transition.sh, but CI provides a backstop)
- Do not track the journal in git
- Do not modify the existing three-layer structure

## Approval

Approved by user on 2026-05-19.

## Acceptance Criteria

1. transition.sh correctly validates transitions and invokes gates → exit 0/1
2. guard-decision-freeze.sh blocks ADRs + implementation in the same PR → CI error
3. All 4 gate scripts can run independently → exit 0/1
4. aggregate-journal.sh outputs a formatted timeline
