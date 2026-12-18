# 02 — PLAN: Solution Design + Task Decomposition + Confirmation

> Load timing: After the DEFINE→PLAN transition. Before this state ends, IMPLEMENT can begin only after the user confirms the plan.

## Architecture Review

L2: 2-dimension review (Product + Architect). L3: 5 dimensions (+Security+Operations+DX).

Review focus:
- Option comparison (≥ 2 options) and rationale for the choice
- Technology selection trade-offs
- Impact of API/data structure changes
- Performance/security considerations

Produce an ADR (Architecture Decision Record) in a self-defined format, containing: title, status, date, context, decision, and consequences.

## Task Decomposition

Decompose requirements into executable tasks:

### Decomposition Method

1. **Input**: spec file (requirements list + acceptance criteria + boundary conditions)
2. **Feature extraction**: each REQ/NFR ID maps to one or more feature points
3. **Ordering**: topologically sort by dependency relationships (output a dependency graph)
4. **Task granularity**: each task can be committed and tested independently. Typical granularity: 1-5 files, 30-100 lines
5. **Each task includes**:
   - File paths (to the file level)
   - Change scope (add/modify/delete)
   - Acceptance criteria (IDs from the spec's acceptance criteria)
   - Test requirements (unit/integration/E2E)
   - Estimated effort
6. **Cross-cutting concerns**: logging, monitoring, permissions, internationalization—handle them uniformly at the top level rather than spreading them across each task

### Acceptance Criteria Mapping

Each task's acceptance criteria map directly to `AC-*` IDs in the spec:
```
Task 1: Implement the user login endpoint
  AC-001: Return a token when correct credentials are entered
  AC-002: Return 401 when an incorrect password is entered
  AC-003: Lock the account for 15 minutes after 5 consecutive failures
```

### Task Type Classification

| Type | Description | Typical Size |
|------|------|---------|
| Data layer | Data models, storage logic | 1-2 files |
| Business layer | Core business logic | 2-5 files |
| Interface layer | API/Controller | 1-3 files |
| Tests | Test cases | 2-5 files |
| Configuration/Deployment | Non-functional changes | 1 file |

### Dependency Graph Rules

- Data layer → Business layer → Interface layer (one-way)
- Tests depend on the corresponding implementation task
- No circular dependencies (if any exist, split them into independent modules)

## Plan Confirmation

Requirements for the PLAN→IMPLEMENT transition:

1. Complete ADR (brief for L2, complete for L3)
2. Decomposed task list + dependency graph
3. **User confirmation of the execution plan** (confirmation in conversation)
4. L0/L1 simplifications: L0 has no plan; L1 has only a task list + one confirmation
