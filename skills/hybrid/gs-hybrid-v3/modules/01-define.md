# 01 — DEFINE: Complexity Assessment + Requirement Clarification + Confirmation

> Load timing: At the DEFINE state entry. PLAN can begin only after this state ends and the user confirms the requirements.

## Complexity Classification

| Dimension | L1 Simple | L2 Medium | L3 Complex |
|------|---------|---------|---------|
| Changed files | < 3 | 3-8 | > 8 |
| Lines of new code | < 100 | 100-500 | > 500 |
| Interface changes | None | Added | Modified/deleted |
| Architectural impact | None | Local | Global |
| Risk level | Low | Medium | High |

**L0 criteria** (additional): 1 file, < 10 lines, plain-text/configuration changes only.

### Decision Tree

```
Architecture refactoring? → Yes → L3
Security/performance critical path? → Yes → L3
Files > 8? → Yes → L3
Lines of code > 500? → Yes → L3
Files ≥ 3? → Yes → New interface/module? → L2
Otherwise → L1 (L0 check: 1 file, < 10 lines)
```

## Workflow Paths by Level

| Level | Path |
|------|------|
| L0 | DEFINE (assessment only) → IMPLEMENT → SHIP |
| L1 | DEFINE → PLAN (lightweight) → IMPLEMENT → SHIP |
| L2 | DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP |
| L3 | DEFINE → PLAN → IMPLEMENT → VALIDATE (multiple rounds) → SHIP |

## Requirement Confirmation

Requirements for the DEFINE→PLAN transition:

1. Clarify the requirement scope and boundary conditions with the user
2. Produce a spec file (self-defined format, containing at least a requirements list)
3. **Explicit user confirmation** (confirmation in conversation + spec ## Approval section marker)
4. L0 is exempt from confirmation and proceeds directly to IMPLEMENT

### Assessment Output Template

```
## Complexity Assessment Report
- Added/Modified/Deleted files: X / X / X
- Estimated lines: XXX
- Impact analysis: [API/DB/configuration/deployment]
- Assessment conclusion: **L1/L2/L3**
```
