# Validation Rules

> **Layer**: Execution Layer · **Responsibility**: Delivery acceptance
> **Prerequisite**: Code review passed (see [review.md](./review.md))
> **Prohibited**: Skipping acceptance, lowering standards, shipping with known defects
> **Blocking Rule**: Any P0 item that does not pass = entry to SHIP_REVIEW is prohibited

---

## 1. User Acceptance Criteria (UAT)

### 1.1 Functional Acceptance (P0 — Blocking)

| Acceptance Item | Pass Criteria | Blocking Level |
|:-------|:---------|:---------|
| Requirement completeness | 100% of features listed in REQUIREMENT_LOCK are implemented | P0 blocking |
| User flow usability | All critical user paths pass end-to-end | P0 blocking |
| Edge case handling | Boundary inputs such as nulls, out-of-range values, and concurrency do not crash and return defined error codes | P0 blocking |
| Error message clarity | Error messages include actionable remediation guidance (not just "Error") | P1 advisory |
| User experience conformance | UI/UX matches design mockups (if any), with deviation ≤ 5% | P2 optimization |

### 1.2 Acceptance Process

```
Preparation → Execution → Sign-off
   ↓            ↓           ↓
Environment setup  Test case execution  Acceptance report
Data preparation   Issue logging        Delivery confirmation
```

---

## 2. Quality Validation

### 2.1 Quality Metrics (P0 — Blocking)

| Metric | Threshold | Measurement Method | Blocking Level |
|:-----|:-----|:---------|:---------|
| Documentation reference integrity | 100% (0 broken references) | `validate-project.sh` | P0 blocking |
| Standards compliance | 0 error-level violations | coding-standards rule check | P0 blocking |
| Test coverage | ≥ minimum threshold defined in test-spec.md | Coverage tool (see test-spec §2) | P0 blocking |
| AI behavior red lines | AI-R001~R008 all pass | SELF_REVIEW output | P0 blocking |
| Skill trigger precision | No false triggers | Test verification | P1 advisory |
| File integrity | No missing references | Reference check | P1 advisory |

### 2.2 Quality Validation Checks

- Documentation validation: `validate-project.sh` passes = reference integrity meets the requirement
- Skill validation: modules load + routing is correct
- Standards validation: coding-standards rule check has 0 error
- Integrity validation: `validate-skills.sh` passes

---

## 3. Security Validation

### 3.1 Security Checks (Graded by Trigger Condition)

| Check Item | Pass Criteria | Trigger Condition | Blocking Level |
|:-------|:---------|:---------|:---------|
| Input validation complete | All external entry points have validation logic | All changes | P0 blocking |
| Authentication and authorization correct | Write operations require authentication; permission checks cannot be bypassed | Changes involving authentication/authorization code | P0 blocking |
| Sensitive data encrypted | Keys/tokens/PII do not appear in logs or responses | Changes involving sensitive data | P0 blocking |
| No injection vulnerabilities | SQL/command/path injection scan: 0 Critical | Changes involving database/command execution | P0 blocking |
| No XSS/CSRF | Frontend input/output encoding is correct | Changes involving frontend rendering | P1 advisory |
| No known dependency vulnerabilities | `npm audit` / `go vuln`: 0 Critical/High | All changes | P0 blocking |
| Error messages do not leak information | Error responses contain no stack traces/SQL/file paths | All changes | P1 advisory |

### 3.2 Security Testing Trigger Matrix

| Change Type | SAST | Dependency Scan | DAST | Penetration Test |
|:---------|:----:|:--------:|:----:|:--------:|
| L1 general change | Optional | Required | Not required | Not required |
| L2 change involving authentication/authorization | Required | Required | Optional | Not required |
| L2 change involving data storage | Required | Required | Optional | Not required |
| L3 security-sensitive system | Required | Required | Required | Required |

---

## 4. Deployment Validation

### 4.1 Pre-Deployment Checks (P0 — Blocking)

| Check Item | Pass Criteria | Blocking Level |
|:-------|:---------|:---------|
| All tests pass | Full CI test suite has 0 failures | P0 blocking |
| Code review complete | SELF_REVIEW output has 0 error | P0 blocking |
| Release documentation complete | CHANGELOG + migration guide (if there are breaking changes) | P0 blocking |
| Rollback plan prepared | Rollback steps are documented and executable | P1 advisory |
| Monitoring and alerting configured | Key metrics have alert rules | P1 advisory |

### 4.2 Deployment Process

```
1. Pre-release environment validation
   ├─ Functional regression testing: 100% of critical paths pass
   ├─ Performance validation: response time ≤ 120% of baseline
   └─ Security scan: 0 Critical/High vulnerabilities

2. Canary release
   ├─ 10% traffic for ≥ 15 minutes
   ├─ Monitor key metrics: error rate < 1%, P99 latency < 150% of baseline
   └─ Gradually expand: 10% → 50% → 100%

3. Full rollout
   ├─ Monitor continuously for ≥ 30 minutes
   ├─ Log tracking: no abnormal increase in ERROR-level logs
   └─ Anomaly alerting: automatically trigger rollback conditions
```

### 4.3 Post-Deployment Validation (P0 — Blocking)

| Validation Item | Pass Criteria | Blocking Level |
|:-------|:---------|:---------|
| System starts normally | Health check endpoint returns 200 | P0 blocking |
| Critical functionality works | Smoke tests for critical user paths pass | P0 blocking |
| Performance metrics normal | Response time ≤ 120% of baseline | P1 advisory |
| No error logs | No abnormal increase in ERROR-level logs | P1 advisory |
| Monitoring data normal | Key metrics are within the normal range | P1 advisory |

---

## 5. Acceptance and Delivery

### 5.1 Delivery Criteria

| Criterion | Evaluation Method |
|:-----|:---------|
| All P0 items pass | All quantitative conditions are met |
| ≥ 80% of P1 items pass | 20% of P1 items are allowed to have known limitations, but they must be documented |
| P2 items as needed | Does not block delivery |

### 5.2 Deliverables

| Deliverable | Format | Required |
|:-------|:-----|:-----|
| Acceptance test report | Markdown with pass/fail details | Required |
| Coverage report | Coverage tool output | Required |
| Security scan report | SAST/dependency scan output | Required for L2+ |
| Deployment runbook | Markdown with rollback steps | Required for L2+ |
| Performance test report | Benchmark comparison data | Required for L3 |

---

## 6. Exception Handling

### 6.1 Issue Classification

| Level | Definition | Response Time | Blocking Level |
|:-----|:-----|:---------|:---------|
| P0 | System unavailable / data loss / security vulnerability | Immediate | Blocks delivery |
| P1 | Core functionality impaired / severe performance degradation | Within 1h | Blocks delivery |
| P2 | Functionality impaired but has a workaround | Within 4h | Non-blocking; record |
| P3 | Usability issue / optimization suggestion | Within 24h | Non-blocking; record |

### 6.2 Rollback Triggers

| Trigger Condition | Decision Criteria | Action |
|:---------|:---------|:-----|
| P0/P1 issue | Cannot be fixed within 30 minutes | Roll back immediately |
| Severe performance degradation | Response time > 200% of baseline | Roll back immediately |
| Security issue exposed | Critical vulnerability is exploited | Roll back immediately |
| Data anomaly | Data inconsistency or loss | Roll back immediately |

---

## Related Files

[implementation.md](./implementation.md) · [testing.md](./testing.md) · [review.md](./review.md) · [test-spec](../context-layer/specs/test-spec.md)
