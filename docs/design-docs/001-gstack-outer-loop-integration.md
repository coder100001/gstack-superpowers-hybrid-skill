# Design Doc 001: GStack Outer-Loop Deep Integration Design

## Metadata
- **ID**: 001
- **Title**: GStack Outer-Loop Deep Integration Design
- **Status**: draft
- **Date**: 2026-05-15
- **Task**: gs-hybrid-v3 architecture upgrade — Superpowers inner-loop + gstack outer-loop dual-engine integration
- **Complexity**: L3
- **Parent**: None

---

## 1. Background and Motivation

### 1.1 Current State

The gs-hybrid-v3 v3.6 workflow is heavily biased toward the Superpowers inner loop. Of 8 registered gstack skills, only 2 are actually usable (`/qa`, `/design-review`), 2 referenced skills do not exist (`/cso`, `/ship`), and 5 skills are idle. In substance, the workflow is driven by a single Superpowers engine.

### 1.2 Problems

- Incomplete workflow: missing product decisions, deployment and release, browser verification, and post-hoc retrospective
- Wasted skills: 5 idle gstack skills + 2 dangling references
- Violates the original design intent: the project is positioned as "dual-engine" but is actually single-engine
- **No progressive-loading mechanism**: the full documentation is loaded at once, causing severe context waste

### 1.3 Drivers

The user's analysis document established the five-handoff theory for Superpowers + gstack:

```
Handoff 1: (gstack) Requirements and product diagnosis → /office-hours
Handoff 2: (Superpowers) Technical planning → brainstorming + writing-plans
Handoff 3: (gstack) Solution review → /plan-ceo-review + /plan-eng-review
Handoff 4: (Superpowers) Coding implementation → test-driven-development
Handoff 5: (gstack) Verification and delivery → /qa + /ship
```

The current workflow implements only Handoffs 2 and 4, and parts of Handoff 5.

---

## 2. Research and Current-State Analysis

### 2.1 Current Workflow Structure

See the v3.6 module files. Core problems:
- Irregular phase numbering (0.5a/0.5b/0.6/1/1.5→2-7)
- Inner-loop phases account for ~75%, outer-loop phases ~25%
- No context pruning mechanism
- No conflict-avoidance routing rules

### 2.2 Suitability of the 8 gstack Skills

| gstack Skill | Current Routing | Intended Routing | Status |
|-------------|:---:|------|:---:|
| `design` | ❌ | Phase 3 Design Doc | Idle |
| `design-consultation` | ❌ | Phase 2 Requirement Clarification | Idle |
| `design-html` | ❌ | Phase 5d Frontend Review | Idle |
| `design-review` | ✅ Phase 2.5 | Phase 5d Frontend Review | Routed |
| `design-shotgun` | ❌ | Phase 3 Design Doc | Idle |
| `gstack-browse` | ❌ | Phase 6 QA + Security | Idle |
| `qa` | ✅ Phase 4,7 | Phase 6 QA, Phase 9 Verification | Routed |
| `review` | ❌ | Phase 5b gstack Review | Idle |

### 2.3 Dangling References

| Reference | Location | Status |
|------|------|:---:|
| `/cso` | Phase 5 | Does not exist in gstack; must be replaced |
| `/ship` | Phase 7 | Does not exist in gstack; must be replaced |

---

## 3. Options

### Option A: Progressive Enhancement (Patching)

Add non-integer phases (3.5, 5.5) on top of the existing phase numbering without changing the existing structure.

**Pros**: Minimal changes, zero-risk migration
**Cons**: Bloated phases (14+), irregular numbering, no progressive loading, unclear dual tracks
**Recommendation**: ⭐⭐

---

### Option B: Dual-Track Refactoring (High Risk)

Inner-loop and outer-loop tracks run in parallel and intersect at handoff points.

**Pros**: Ideal architecture, clear mapping of the five handoff points
**Cons**: Extremely difficult for AI execution (jumping between tracks confuses context), large engineering effort, high rollback cost
**Recommendation**: ⭐

---

### Option C: Linear Enhancement + Progressive Loading (Recommended)

Keep a linear workflow, renumber with integers, embed the complete gstack outer loop, and add progressive loading and conflict-avoidance mechanisms.

**Pros**:
- Retains a linear structure, making AI execution controllable
- 100% routing for all 8 gstack skills
- One-to-one mapping of the five handoff points
- Progressive loading: only 2-3 modules in context at a time
- Explicit handoff language + conflict-avoidance routing rules

**Cons**:
- Medium migration cost for phase numbering
- SKILL.md needs to be rewritten

**Recommendation**: ⭐⭐⭐⭐⭐

---

## 4. Option Comparison Summary

| Option | Implementation Difficulty | Risk | Recommendation |
|------|:---:|:---:|:---:|
| A: Progressive Enhancement | Low | Low | ⭐⭐ |
| B: Dual-Track Refactoring | Extremely High | High | ⭐ |
| **C: Linear Enhancement + Progressive Loading** | **Medium** | **Medium** | **⭐⭐⭐⭐⭐** |

---

## 5. Detailed Design for the Recommended Option: Option C (10 Phases, 5 Handoffs, Progressive Loading)

### 5.1 Full View of the New Workflow

```
Phase 0: Complexity Assessment + Product Diagnosis                      [Hybrid + GStack]
    │  0a: Complexity Assessment (L1/L2/L3)
    │  0b: Product Diagnosis [GStack: /office-hours]  ← Handoff 1
    │      Explicit handoff: "Next, brainstorming will explore the technical solution"
    ▼
Phase 1: Requirement Clarification                                      [Superpowers]
    │  [Superpowers: brainstorming]
    │  Socratic progressive questioning → option exploration → design presentation
    │  [Optional: gstack: design-consultation provides a design-consultation perspective]
    │
    ▼
Phase 2: Design Doc Writing + Solution Review 🔴 HARD-GATE               [Hybrid]
    │  2a: Design Doc [Superpowers: design + gstack: design-shotgun]
    │  2b: Spec self-review (placeholders/consistency/scope/ambiguity)
    │  2c: Solution review confirmation 🔴 HARD-GATE (option comparison table + AI recommendation + user confirmation)
    │
    ▼ User confirms solution
Phase 3: Structured Plan Writing                                        [Superpowers + Hybrid]
    │  [Superpowers: writing-plans]
    │  + gs-hybrid enhancements: Spec→Task decomposition / 5 template categories / dependency graph / cross-cutting concerns
    │  + gs-hybrid additions: risk assessment / boundary conditions / rollback strategy
    │
    ▼
Phase 4: Plan Verification and Confirmation 🔴 HARD-GATE                [Hybrid]
    │  8-item verification checklist + user confirmation
    │  Explicit handoff: "Review passed; next, the GStack CEO will review the solution"
    │
    ▼ User confirms execution
Phase 5: Role-Based Solution Review                                     [GStack]
    │  5a: CEO review [GStack: /plan-ceo-review]  ← Handoff 3
    │      Business and product perspective: user experience, anti-cheat, expiration policy, etc.
    │  5b: Engineering review [GStack: /plan-eng-review]
    │      Engineering perspective: architectural soundness, technical risk, scalability
    │  5c: gstack code review [GStack: review] (optional, supplementary perspective)
    │  5d: Frontend review [GStack: /design-review] (frontend projects only)
    │
    │  Explicit handoff: "Review passed; next, proceed to QA test strategy review"
    ▼
Phase 6: QA + Security Review [GStack] (mandatory for L3)               [GStack]
    │  6a: QA test strategy [GStack: /qa]
    │  6b: Browser verification [GStack: gstack-browse] (frontend/Web only)
    │  6c: Security review [GStack: review/specialists/security + manual]
    │      Fix the /cso dangling reference
    │
    │  Explicit handoff: "All reviews passed; begin TDD coding"
    ▼
Phase 7: TDD Coding                                                     [Superpowers]
    │  [Superpowers: test-driven-development]    ← Handoff 4
    │  Red→Green→Refactor loop
    │  [Optional: subagent-driven-development for parallel development]
    │
    │  ⚠ GStack intervention timing:
    │    When the user enters /qa to test the browser UI → force-switch to the GStack domain
    │    After testing is complete, switch back to the TDD workflow
    │
    ▼
Phase 8: Code Review                                                    [Superpowers + GStack]
    │  8a: Superpowers code-review [requesting-code-review]
    │      Independent context, static analysis + engineering standards
    │  8b: GStack functional verification [GStack: /qa]
    │      Verify behavior in a real runtime environment
    │
    │  Explicit handoff: "Code review passed; ready to deploy"
    ▼
Phase 9: Verification and Deployment                                    [GStack] ← Handoff 5
    │  9a: QA acceptance testing [GStack: /qa]
    │  9b: Deploy to production [project configuration DEPLOY_COMMAND]
    │      Fix the /ship dangling reference; use the project's custom deploy command
    │
    ▼
Phase 10: Retrospective Summary [GStack] (recommended for L3)           [GStack]
    │  Review meeting: what went well / what needs improvement / action plan
    │  Update processes, checklists, and templates
    │
    ▼
  Complete ✅
```

### 5.2 Complexity-Level Applicability Matrix

| Phase | Name | L1 | L2 | L3 | Owner |
|-------|------|:--:|:--:|:--:|--------|
| 0 | Complexity Assessment + Product Diagnosis | ✅ | ✅ | ✅ | Hybrid + GStack |
| 1 | Requirement Clarification | ✅ | ✅ | ✅ | Superpowers |
| 2 | Design Doc + Solution Review 🔴 | 🔴 | 🔴 | 🔴 | Hybrid |
| 3 | Structured Plan | ✅ | ✅ | ✅ | Superpowers + Hybird |
| 4 | Plan Verification and Confirmation 🔴 | 🔴 | 🔴 | 🔴 | Hybrid |
| 5 | Role-Based Solution Review | ⚪ | ✅ | ✅ | GStack |
| 6 | QA + Security Review | ⚪ | ⚪ | 🔴 | GStack |
| 7 | TDD Coding | ✅ | ✅ | ✅ | Superpowers |
| 8 | Code Review | ✅ | ✅ | ✅ | Superpowers + GStack |
| 9 | Verification and Deployment | ✅ | ✅ | ✅ | GStack |
| 10 | Retrospective Summary | ⚪ | ⚪ | 🟡 | GStack |

> L1 simplified path: `0 → 1 → 2 (simplified) → 3 → 4 → 7 → 9` (7 phases)
> L2 standard path: `0 → 1 → 2 → 3 → 4 → 5 → 7 → 8 → 9` (9 phases)
> L3 full path: all 10 phases

### 5.3 Mapping of the Five Handoff Points

| Handoff | Phase | From | To | Handoff Language |
|:---:|:---:|-----|-----|---------|
| Handoff 1 | Phase 0b→1 | GStack /office-hours | Superpowers brainstorming | "Requirement diagnosis complete; next, brainstorming will explore the technical solution" |
| Handoff 2 | Phase 1→2 | Superpowers brainstorming | Hybrid Design Doc | "Requirements are clarified; begin writing the Design Doc" |
| Handoff 3 | Phase 4→5 | Hybrid Plan Confirmation | GStack /plan-ceo-review | "Plan confirmed; next, the GStack CEO will conduct a role-based solution review" |
| Handoff 4 | Phase 6→7 | GStack QA Review | Superpowers TDD | "All reviews passed; begin TDD coding" |
| Handoff 5 | Phase 8→9 | Superpowers+GStack Review | GStack /qa+/ship | "Code review passed; ready to deploy" |

### 5.4 Progressive Loading Mechanism (Core Addition)

```
Initial load: SKILL.md entry + loading rules (~1K tokens)
         ↓
Phase 0:  Load modules/00-complexity.md + gstack /office-hours (~4K)
         ↓ Unload Phase 0 module
Phase 1:  Load modules/01-brainstorming.md + Superpowers brainstorming (~6K)
         ↓ Unload brainstorming
Phase 2:  Load modules/02-design-doc.md + gstack design-shotgun (~5K)
         ↓ Unload Design Doc module
Phase 3:  Load modules/03-plan.md + Superpowers writing-plans + hybrid enhancements (~10K)
         ↓ Unload Plan module
Phase 4:  Load modules/04-plan-review.md (~3K)
         ↓
Phase 5:  Load modules/05-gstack-review.md + GStack /plan-ceo/eng-review (~8K)
         ↓ Unload GStack review module
Phase 6:  Load modules/06-qa-security.md + GStack /qa + security (~8K)
         ↓
Phase 7:  Load modules/07-coding.md + Superpowers TDD (~8K)
         ↓
Phase 8:  Load modules/08-code-review.md + Superpowers + GStack (~6K)
         ↓
Phase 9:  Load modules/09-deploy.md + GStack /qa+/ship (~5K)
         ↓
Phase 10: Load modules/10-retro.md (~3K)
```

**Key principles**:
- Keep only **2-3 key modules** in context at any time
- At the end of each phase, **you must unload** the previous phase's module (mark context-switch points with "explicit handoff language")
- Keep total token consumption at 15K-30K, far below the 100K+ of full loading

### 5.5 Conflict-Avoidance Routing Rules (Core Addition)

```
Routing decision process:

1. Does the user input contain an explicit gstack slash command (/qa, /office-hours, /plan-ceo-review)?
   ├─ Yes → unconditionally route to gstack and load the corresponding skill
   └─ No ↓

2. Do the instruction keywords match both Superpowers and GStack?
   ├─ Yes → check domain ownership
   │   ├─ code-quality domain → Superpowers (e.g., review|audit|check)
   │   └─ browser-testing domain → GStack (e.g., /qa|test|verify)
   └─ No → use the uniquely matching skill

3. Ambiguous instruction (e.g., "review my code")?
   ├─ Default → Superpowers code-review
   └─ Prompt the user: "For browser functional testing, use /qa"

4. User insists?
   └─ Explicitly enter /qa → use GStack unconditionally
```

### 5.6 Dangling Reference Fixes

| Dangling Reference | Fix |
|---------|---------|
| `/cso` (formerly Phase 5) | Replace with gstack `review/specialists/security` + gs-hybrid security manual, routed to Phase 6c |
| `/ship` (formerly Phase 7) | Replace with project configuration `DEPLOY_COMMAND`, routed to Phase 9b. When gstack later ships `ship`, it can be substituted directly |

### 5.7 Full Routing of Idle Skills

| Skill | Routing Location | Usage |
|------|---------|---------|
| `design` | Phase 2a | Auxiliary design output for Design Doc |
| `design-consultation` | Phase 1 | Design-consultation perspective |
| `design-html` | Phase 5d | HTML prototype generation |
| `design-shotgun` | Phase 2a | Automatically generate variants of multiple options |
| `gstack-browse` | Phase 6b, Phase 9a | Browser automation verification, screenshots |
| `review` | Phase 5c | Code review from a gstack engineering perspective |

---

## 6. Risk Assessment and Mitigation

| Risk | Probability | Impact | Mitigation |
|------|------|------|----------|
| Confusion during the Phase 0→10 numbering migration | Medium | Medium | Provide a v3.6→v4.0 migration cross-reference table; retain comments showing the old numbering |
| Full rewrite of SKILL.md introduces bugs | Medium | Medium | Rewrite progressively by module and independently verify each module for consistency |
| AI fails to unload modules correctly under progressive loading | High | High | Mandate explicit handoff language at the end of every phase; handoff language is a hard signal |
| `/office-hours` does not exist in gstack | High | High | Design Phase 0b as an "optional recommendation" that does not block the workflow; provide a manual diagnosis fallback process |
| The L1 workflow is still too long with 10 phases | Low | Low | L1 runs only 7 phases, skipping 5, 6, and 10 |
| gstack skill behavior does not meet expectations | Medium | Medium | Provide a fallback (manual alternative) for each gstack phase |

---

## 7. Impact Scope

### 7.1 Affected Files

| File | Change |
|------|------|
| `SKILL.md` | Full rewrite: new 10-phase workflow + progressive-loading rules |
| `modules/01-intro.md` | Rewrite: new phase routing table, configuration extensions, conflict-avoidance rules |
| `modules/02-complexity.md` | Rewrite: new classification matrix |
| `03a-phase-0-06.md` → `03-phase-0-2.md` | Rewrite: Phases 0-2 |
| `03b-phase-1.md` → `04-phase-3-4.md` | Rewrite: Phases 3-4 Plan + verification |
| `04a-phase-2-3.md` → `05-phase-5.md` | Rewrite: Phase 5 role-based solution review |
| `04b-phase-4-5.md` → `06-phase-6.md` | Rewrite: Phase 6 QA + security |
| `05-phase-6-7.md` → `07-phase-7-8.md` | Rewrite: coding + code review |
| Add `08-phase-9.md` | Verification and deployment |
| Add `09-phase-10.md` | Retrospective summary |
| `06-workflows.md` | Update: new commands added |
| `07-handling.md` | Update: conflict-avoidance arbitration rules |
| `docs/*` | Update in sync |

### 7.2 New Project Configuration

| Configuration Item | Description | Example |
|-------|------|------|
| `DEPLOY_COMMAND` | Deployment command | `npm run deploy` |
| `BROWSER_TEST_COMMAND` | Browser test command | `npm run test:e2e` |

---

## 8. Open Questions

- [ ] Does `/office-hours` exist in the gstack registry? If not, what is the fallback plan for Phase 0b?
- [ ] Do `/plan-ceo-review` and `/plan-eng-review` exist in gstack?
- [ ] Version number: v3.7 (minor) or v4.0 (major)? v4.0 is recommended (phase-numbering changes are a breaking change)
- [ ] Do gstack's `design` and Superpowers' `brainstorming` design steps have functional overlap? What is the arbitration rule when they overlap?
- [ ] Should Phase 5 (role-based solution review) be merged with Phase 6 (QA + security)? Both belong to the GStack domain

---
**Status**: draft
