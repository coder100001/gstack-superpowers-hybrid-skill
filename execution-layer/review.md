# Code Review Rules

> **Layer**: Execution Layer · **Responsibility**: Quality control + mandatory coding-rule validation
> **Prerequisites**: Tests passed (see [testing.md](./testing.md)), coding rules loaded (see [coding-standards/index.md](../context-layer/specs/coding-standards/index.md))
> **Prohibited**: Skipping reviews, superficial reviews, letting personal preference dominate
> **v5.0 Update**: Aligned with the Superpowers 6.0 SDD single task-reviewer dual-verdict model

---

## 0. SDD Task Review Mode (v5.0)

When executed via `subagent-driven-development`, review uses a single task-reviewer model:

- **One diff read, two verdicts**: spec compliance + code quality
- **File-based handoff**: The task brief is written to `.superpowers/sdd/task-N-brief.md`, and the review diff is written to `.superpowers/sdd/review-package-N.diff`
- **Progress Ledger**: Review results are recorded in `.superpowers/sdd/progress.md`, enabling checkpoint recovery
- **Non-interference**: The controller must not suppress reviewer findings or pre-assign severity ratings
- **Evidence requirement**: Every conclusion must be supported by a file + line number

> Detailed template: `skills/superpowers/subagent-driven-development/task-reviewer-prompt.md`
> Handoff scripts: `skills/superpowers/subagent-driven-development/scripts/`

---

## 1. Rule-Driven Review

Review no longer relies on a subjective checklist; instead, it checks **programmable rules in [coding-standards/index.md](../context-layer/specs/coding-standards/index.md) item by item**.

Review flow:

```
Rule-Driven Review Flow
  ├── Step 1: Load coding standards (`context-layer/specs/coding-standards/index.md`)
  ├── Step 2: Scan changed files by severity
  │     ├── error level → must fix (blocking)
  │     ├── warning level → recommended fix (non-blocking; record)
  │     └── info level → record as a note
  ├── Step 3: AI behavior red-line check (AI-R001 ~ AI-R008)
  ├── Step 4: Language-specific rule check (TS-* / GO-*)
  ├── Step 5: General rule check (SEC-* / DOC-* / ORG-*)
  ├── Step 6: Generate rule-check summary
  └── Step 7: If any error-level violations exist → review fails
```

### Review Pass Criteria

- All `error`-level violations have been fixed
- All `warning`-level violations have been recorded (deferral is acceptable, but the reason must be documented)
- All AI behavior red lines (AI-R*) pass
- All tests pass (see [testing.md](./testing.md))

---

## 2. Review Checklist

### 2.1 Coding Rule Checks (Required)

| Check Area | Rule Source | Minimum Requirement |
|:-------|:---------|:---------|
| AI behavior red lines | AI-R001 ~ AI-R008 | All pass |
| TypeScript rules | TS-* | 0 error |
| Go rules | GO-* | 0 error |
| Security rules | SEC-* | All rules are error-level |
| Documentation rules | DOC-* | All pass |
| Code organization | ORG-* | warning and below |

### 2.2 Context Contract Alignment
- [ ] Architecture Decision Records (ADR) are followed
- [ ] Domain boundary agreements are respected
- [ ] Project constraint specifications are met
- [ ] Consistency with the existing code style is maintained
- [ ] No unapproved dependencies are introduced

### 2.3 Test Coverage Verification
- [ ] New code has corresponding tests
- [ ] Tests cover primary paths
- [ ] Tests cover error paths
- [ ] Tests are clear and easy to read
- [ ] Tests can run independently

### 2.4 Architecture Compliance
- [ ] Module decomposition is reasonable
- [ ] Dependencies are clear
- [ ] No circular dependencies
- [ ] Meets layered architecture requirements (TS-A004)
- [ ] Configuration is externalized (no hardcoding)

---

## 3. Review Process

### 3.1 Self-Review
```
Must be completed before submission:
  ├─ Check each item in the review checklist
  ├─ Run rule-driven checks (generate a rule-check report)
  ├─ Run lint and type checks
  ├─ Ensure all tests pass
  └─ Write a clear commit message
```

### 3.2 Review Pass Criteria
- Coding rule checks: 0 error
- AI behavior red lines: all pass
- All comments resolved
- All CI checks pass
- No blocking issues

---

## 4. Red Lines

### 4.1 Never Merge
- ❌ Violates coding rules (unfixed error-level violations)
- ❌ Violates AI behavior red lines
- ❌ Violates context contracts
- ❌ Tests fail
- ❌ Security vulnerabilities exist
- ❌ Introduces unknown risks
- ❌ Code quality degrades significantly

### 4.2 Must Be Remediated
- ⚠️ Confusing naming (TS-N001/GO-N001)
- ⚠️ Excessive logic complexity (ORG004)
- ⚠️ Missing tests
- ⚠️ Improper error handling (TS-E001/GO-E001)
- ⚠️ Performance issues

---

## Related Files

[coding-standards/index.md](../context-layer/specs/coding-standards/index.md) · [implementation.md](./implementation.md) · [testing.md](./testing.md) · [validation.md](./validation.md)
