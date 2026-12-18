# 05 — SHIP: Release Checks + Retrospective

> Load timing: After the VALIDATE→SHIP transition.

## Release Checks (SHIP_REVIEW)

VALIDATE→SHIP transition prerequisite: **verification evidence exists** (reproducible evidence such as passing test reports and review records).

### Checklist

- [ ] All tests pass (output saved in `artifacts/verification/`)
- [ ] Self-review report complete (L2+)
- [ ] QA passed (L3)
- [ ] spec/plan/ADR match the final implementation
- [ ] CHANGELOG updated
- [ ] No unconfirmed technical debt
- [ ] Commit message compliant

### Available Skills

- `verification-before-completion` — Evidence-first verification
- `gstack:ship` — Release checklist + PR creation

## Retrospective (RETRO)

Mandatory only for L3. Produce a retrospective record:

### Retrospective Focus Areas

- Process retrospective (decision quality at each level, execution efficiency)
- Data (requirement clarification rate, review pass rate, rework rate)
- What went well + what needs improvement + improvement actions
- Process optimization suggestions

### Retrospective Template

```
## Process Retrospective
- DEFINE: ...
- PLAN: ...
- IMPLEMENT: ...
- VALIDATE: ...
- SHIP: ...

## What Went Well / What Needs Improvement
1. ...

## Improvement Actions
1. ... (Time: ...)
```
