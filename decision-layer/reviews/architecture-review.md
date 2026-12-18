# Architecture Deliberation Protocol

> **Layer**: Decision Layer · **Responsibility**: Multi-dimensional architecture review
> **Triggers**: L2+ tasks, architecture changes, or user-requested review
> **Entry State**: REQUIREMENT_LOCK · **Exit State**: TASK_DECOMPOSITION

---

## Important Note

> **AI is an analysis engine, not a role-player.**
>
> This protocol defines **review dimensions**, not roles. The AI must output facts and risk assessments dimension by dimension and must not generate any simulated role dialogue.

---

## 1. Review Dimensions

Each architecture review must cover the following five decision dimensions. Each dimension represents an independent area of concern.

| Dimension | Review Focus | Rejection Criteria |
|:-----|:---------|:---------|
| **Product Dimension** | Business value alignment, user impact scope, requirements coverage completeness, ROI reasonableness | Proposals that conflict with product goals |
| **Architect Dimension** | Clarity of module boundaries, correctness of dependency direction, reasonableness of technology choices, completeness of interface contracts | Proposals that violate architectural principles |
| **Performance Dimension** | Throughput estimates, latency budgets, caching strategy, potential bottlenecks, resource consumption | Proposals that do not meet performance constraints |
| **Security Dimension** | Trust boundary definition, data exposure surface, authentication and authorization model, sensitive information handling | Proposals that introduce security risks |
| **Operations Dimension** | Deployment complexity, rollback feasibility, monitoring coverage, migration cost, dependency availability | Proposals that are not operationally viable |

### Tiered Review Rules

> **Complexity Levels**: [01-define.md](../../skills/hybrid/gs-hybrid-v3/modules/01-define.md) is the single source of truth for the L1/L2/L3 classification criteria. This section defines the rules for activating review dimensions.

Different complexity levels activate different sets of dimensions:

| Level | Required Dimensions | Optional Dimensions | Notes |
|:-----|:---------|:---------|:-----|
| **L1** | Product, Architect | — | Fast review; 2 dimensions are sufficient |
| **L2** | Product, Architect, Performance | Security, Operations | 3 dimensions required; activate the relevant dimensions when security or operations are involved |
| **L3** | All 5 dimensions | — | Full-dimension review; none may be omitted |

> **Activation Rule**: If an L2 task involves user data, external APIs, or deployment changes, the Security and Operations dimensions automatically become required.

---

## 2. Review Process

### 2.1 Upfront Inputs

Before starting the review, the following context must be loaded:
- Confirmed requirements document (from the DISCOVERY stage)
- Project constraint contract (project-spec)
- Active ADR history
- Change scope boundaries

### 2.2 Review Steps

```
Step 1: Proposal Presentation
  └─ Present the design proposal, including architecture diagrams, module boundaries, and data flow

Step 2: Dimension-by-Dimension Assessment (each dimension produces an independent output)
  ├─ Product Dimension: Does this proposal solve the right problem?
  ├─ Architect Dimension: Are module boundaries reasonable? Are there circular dependencies?
  ├─ Performance Dimension: Are there performance bottlenecks? What is the caching strategy?
  ├─ Security Dimension: Where are the trust boundaries? How is data protected?
  └─ Operations Dimension: How will it be deployed? How will it be rolled back? How will it be monitored?

Step 3: Risk Registration
  └─ Each dimension reports identified risks and their severity (Critical/Major/Minor)

Step 4: Decision Vote
  ├─ Approved: The proposal passes and moves to TASK_DECOMPOSITION
  ├─ Conditional: The proposal passes conditionally and must resolve the highlighted risks
  └─ Rejected: The proposal is rejected and must be redesigned
```

### 2.3 Review Rules

- Each dimension must produce an independent conclusion; dimensions cannot substitute for one another
- "Approved" requires that no dimension has a Critical risk
- "Conditional" requires that no dimension has an architectural objection, with only specific, fixable issues remaining
- "Rejected" is triggered if any dimension casts a veto
- Implementation details must not be discussed during the review

---

## 3. Required Discussion Topics

### 3.1 Scalability
- Can the system scale horizontally?
- Which components will become bottlenecks?
- Will the architecture still hold if data volume grows 10x/100x?

### 3.2 Failure Recovery
- Where are the single points of failure?
- What is the degradation strategy?
- How is data consistency guaranteed during failures?

### 3.3 Migration Impact
- How can the existing system migrate smoothly?
- Is data migration required? What is the migration plan?
- Is the rollback path clear?

### 3.4 Compatibility
- What is the backward compatibility strategy?
- What is the API versioning approach?
- How compatible are interfaces with external systems?

### 3.5 Data Consistency
- Eventual consistency or strong consistency?
- What is the distributed transaction approach?
- What is the data conflict resolution strategy?

### 3.6 Infrastructure Cost
- Resource estimates (compute/storage/bandwidth)
- Cost growth curve
- Are there more economical alternatives?

### 3.7 Observability
- Coverage of logs, metrics, and traces
- Key alert thresholds
- Is the troubleshooting path clear?

---

## 4. Output Artifacts

Artifacts that must be produced after the review is complete:

```
1. Architecture Decision Record (ADR)
   ├─ Title: [Date] <Architecture Decision Name>
   ├─ Status: Approved | Deprecated | Superseded
   ├─ Context: The problem requiring a decision
   ├─ Proposal: Description of the selected proposal
   ├─ Rejected Options: Alternative proposals and reasons for rejection
   ├─ Risks: Identified risks and mitigation measures
   └─ Rollback Strategy: How to roll back this decision

2. Review Conclusion Summary
   ├─ Decision: Approved / Conditional / Rejected
   ├─ Approval Conditions: (when Conditional) Specific conditions that must be met
   ├─ Risk Register: Risk records from all dimensions
   └─ Open Issues: Matters requiring further discussion
```

---

## 5. Red-Line Rules

Prohibited actions during the review:
- Discussing concrete code implementation — that is the responsibility of the Execution Layer
- Skipping a required review dimension for the current level — L1 requires at least 2 dimensions, L2 at least 3 dimensions, and L3 all 5 dimensions
- Using "build first, optimize later" to bypass a rejection — architectural issues must be resolved during the review
- Starting coding before the review is complete — this is a state machine violation
- Substituting verbal consensus for a written ADR — all decisions must be recorded

---

**Related Files**: [ADR-001](../../decision-layer/adr/ADR-001-initial-architecture-framework.md) · [project-spec](../../context-layer/specs/project-spec.md) · [context-hydration](../../bridges/context-hydration.md)
