# Decision-to-Context Bridge

> **Layer**: Bridges · **Direction**: Decision Layer → Context Layer
> **Trigger**: When architecture deliberation is complete and an ADR has been produced
> **Mandatory Output**: Deliberation conclusions must be converted into executable context contracts

---

## 1. Responsibilities

This bridge protocol converts Decision Layer deliberation outputs into consumable Context Layer contracts. Deliberation produces "judgments," whereas execution must receive "rules."

```
Decision Layer                 Context Layer
─────────────────────────────────────────────
Deliberation conclusion        ──→      project-spec update
ADR                            ──→      architecture-spec update
Rejected alternative + reason  ──→      constraints-spec addition
Identified risk + mitigation   ──→      domain-boundaries addition
Rollback strategy              ──→      ADR record
```

---

## 2. Conversion Rules

### 2.1 ADR → Architecture Spec

| ADR Content | Converts To | Example |
|:---------|:-------|:-----|
| Technology selection | "Technology Stack" section in architecture-spec | ADR-003: Use PostgreSQL → update the database section of architecture-spec |
| Module decomposition | Domain definitions in domain-boundaries | ADR-004: User domain is independent → add an identity domain to domain-boundaries |
| Dependency direction | "Dependency Direction" rule in project-spec | ADR-005: Domain layer does not depend on infrastructure → update the dependency direction section of project-spec |

### 2.2 Rejected Alternatives → Constraints

Rejected alternatives must be recorded in constraints-spec as "confirmed alternatives not adopted":

```
Rejected Alternatives (from Architecture Deliberation [date]):

1. [Option A]
   ├─ Rejection reason: [reason]
   ├─ Decision maker: [decision dimension]
   └─ Reconsiderable if conditions change: [Yes/No]

2. [Option B]
   ├─ Rejection reason: [reason]
   ├─ Decision maker: [decision dimension]
   └─ Reconsiderable if conditions change: [Yes/No]
```

### 2.3 Risks → Constraint Rules

Identified risks are converted into executable constraint rules:

| Risk | Converts To | Storage Location |
|:-----|:-------|:---------|
| Database connection leaks | "All database operations must use a connection pool" | constraints-spec |
| Unauthorized access | "All API endpoints must pass through permission middleware" | Security section of project-spec |
| Cache penetration | "Hot data must be preloaded; caching null values is prohibited" | constraints-spec |

### 2.4 Rollback Strategy → ADR

Each ADR must include a Rollback Strategy section to ensure decisions are reversible:

```
## Rollback Strategy

- Rollback trigger: [conditions that trigger a rollback]
- Rollback steps: [1. 2. 3. ...]
- Rollback impact: [which modules/users are affected by the rollback]
- Rollback verification: [how to confirm the rollback succeeded]
```

---

## 3. Conversion Checklist

After each bridge completes, verify every item:

```
□ All Approved options have been written to the Architecture Spec
□ All Rejected options have been recorded in the Constraints Spec (with reasons)
□ Every ADR includes a complete rollback strategy
□ Identified risks have been converted into constraint rules
□ Boundary conditions raised during deliberation have been added to Domain Boundaries
□ Version numbers for all Artifacts have been updated
□ Old Artifact versions have been archived (not deleted)
```

---

## 4. Output Example

```
Architecture Deliberation [2026-05-16] - User Auth Module
├── Status: Conditional Approved
├── Conditions: Resolve the token refresh risk raised by the Security dimension

Conversion result:
├── Added ADR-010: JWT + Refresh Token dual-token approach
│   ├── Written to: architecture-spec.md §Authentication Module
│   └── Rollback: Switch back to the Session approach; existing tokens must be migrated
├── Rejection record: Session approach
│   ├── Reason: Insufficient scalability; multiple services must share a session store
│   └── Written to: constraints-spec.md §Rejected Alternatives
├── Risk → Constraint:
│   ├── "token refresh race" → constraints-spec adds concurrent refresh protection rules
│   └── "access token leakage" → project-spec adds minimum token lifetime rules
└── Boundary addition:
    └── "Third-party OAuth integration belongs to the identity domain" → confirm in domain-boundaries

Bridge status: ✅ Complete
```

---

## 5. Completeness Validation

Verify that Decision Layer outputs have been fully converted into context contracts:

| Check | Criterion | Failure Handling |
|:-------|:-----|:---------|
| All ADRs written | Each ADR corresponds to one contract change | Add omitted ADRs |
| All rejections recorded | constraints-spec is consistent with deliberation conclusions | Add omitted rejection records |
| Risks converted to constraints | Each risk corresponds to one constraint rule | Add omitted conversions |
| Complete rollback strategy | Each ADR has a rollback section | Add omitted rollback strategies |

---

## Related Files

[architecture-review](../decision-layer/reviews/architecture-review.md) · [context-hydration](../bridges/context-hydration.md) · [decision-freeze](../governance/decision-freeze.md)
