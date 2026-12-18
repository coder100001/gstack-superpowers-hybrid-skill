# Three-Layer Architecture Restructure Plan

> **Version**: v1.0 · **Date**: 2026-05-16 · **Complexity**: L2

---

## 1. Background and goal

The current repository organizes Superpowers (14 skills), GStack (50+ skills), and Hybrid (1 skill) by **source** rather than by **responsibility**. This causes:

- Decision logic and execution logic to be mixed in the same skill file.
- Context contracts (specs/constraints) to lack an enforcement mechanism.
- Discussions to jump directly to coding without a formal Decision Artifact → Context Layer → Execution handoff chain.

**Goal of this refactor**: move the repository from source-based classification to responsibility-based layering:

```text
Old: skills/superpowers/xxx + skills/gstack/xxx → by source
New: decision-layer/ + context-layer/ + execution-layer/ → by responsibility
```

---

## 2. Old skill → new layer mapping

| Layer | Responsibility | Mapped old skills | New components |
|---|---|---|---|
| **Decision Layer** | Multi-role review, option decisions, trade-off analysis | `plan-ceo-review`, `plan-eng-review`, `plan-design-review`, `plan-devex-review`, `cso`, `office-hours`, `design-shotgun` | 4 review protocols (architecture/product/risk/tradeoff) |
| **Context Layer** | Context persistence, spec contracts, boundary enforcement | `context-restore`, `context-save`, `learn`, `document-generate`, `document-release` | 4 contract specs + 1 hydration protocol |
| **Execution Layer** | Constrained execution, testing, verification | `test-driven-development`, `requesting-code-review`, `verification-before-completion`, `qa`, `systematic-debugging` | 4 execution-rule files |
| **Bridges** | Inter-layer transfer and transformation | None (new responsibility) | `decision-to-context`, `context-to-execution` |
| **Governance** | Cross-layer rule enforcement | `freeze`, `guard`, `careful` | `decision-freeze` |

---

## 3. File creation list

### Priority P0 (user-specified — must ship in the first batch)

| # | File path | Responsibility |
|---|---|---|
| P0-1 | `decision-layer/reviews/architecture-review.md` | Multi-role architecture review protocol |
| P0-2 | `context-layer/specs/project-spec.md` | Runtime project-constraint contract |
| P0-3 | `bridges/context-hydration.md` | Context hydration protocol |

### Priority P1 (recommended second batch)

| # | File path | Responsibility |
|---|---|---|
| P1-1 | `decision-layer/reviews/product-review.md` | Product-perspective review |
| P1-2 | `decision-layer/reviews/risk-review.md` | Risk-perspective review |
| P1-3 | `decision-layer/reviews/tradeoff-review.md` | Trade-off review |
| P1-4 | `context-layer/specs/architecture-spec.md` | Architecture-constraint contract |
| P1-5 | `context-layer/specs/constraints-spec.md` | Constraint-list contract |
| P1-6 | `context-layer/specs/domain-boundaries.md` | Domain-boundary contract |
| P1-7 | `bridges/context-hydration.md` | Context-loading protocol |
| P1-8 | `execution-layer/implementation.md` | Constrained-execution rules |
| P1-9 | `execution-layer/testing.md` | Testing rules |
| P1-10 | `execution-layer/review.md` | Execution-layer review rules |
| P1-11 | `execution-layer/validation.md` | Execution-layer validation rules |
| P1-12 | `bridges/decision-to-context.md` | Decision-to-context conversion protocol |
| P1-13 | `governance/decision-freeze.md` | Decision-freeze rules |

### Priority P2 (existing-asset changes)

| # | File path | Change |
|---|---|---|
| P2-1 | `skills/hybrid/gs-hybrid-v3/SKILL.md` | Add the three-layer routing table and map old skills to the new layers |
| P2-2 | `README.md` | Update the core concept to the three-layer architecture |

---

## 4. Boundary conditions and risk assessment

| Risk | Likelihood | Mitigation |
|---|---|---|
| New directories conflict with old skill directories, leaving the AI unsure what to read | Medium | Make the old-to-new mapping explicit in the `SKILL.md` routing table |
| Users expect old skill files to be deleted | Low | Keep backward compatibility; do not delete old files, only mark them deprecated |
| New files duplicate content from old skills | Medium | Keep P0 files focused on the protocol layer rather than prompts, avoiding overlapping responsibilities |
| Batch confirmation produces partial work | High | Make the three P0 files independently deliverable without depending on P1 |

---

## 5. Rollback plan

If the three-layer structure causes confusion, roll back as follows:

1. Delete the newly added `decision-layer/`, `context-layer/`, `execution-layer/`, `bridges/`, and `governance/` directories.
2. Restore the `SKILL.md` routing table to the v3.7 version.
3. Restore `README.md` to the previous version.

---

## 6. Complete file list for this document

```text
Files that may be created:
decision-layer/
  reviews/
    architecture-review.md   (P0-1)
    product-review.md        (P1-1)
    risk-review.md           (P1-2)
    tradeoff-review.md       (P1-3)

context-layer/
  specs/
    project-spec.md          (P0-2)
    architecture-spec.md     (P1-4)
    constraints-spec.md      (P1-5)
    domain-boundaries.md     (P1-6)
  hydration/
    hydration.md             (P1-7)

execution-layer/
  implementation.md          (P1-8)
  testing.md                 (P1-9)
  review.md                  (P1-10)
  validation.md              (P1-11)

bridges/
  decision-to-context.md     (P1-12)
  context-hydration.md       (P0-3)

governance/
  decision-freeze.md         (P1-13)
```

---

## 7. Acceptance criteria

- [ ] The three P0 files are created and independently deliverable.
- [ ] Each file focuses on a responsibility system rather than a prompt.
- [ ] Old skill directories are unaffected (backward compatible).
- [ ] P0 files can be mounted directly into the `gs-hybrid-v3` routing table.
