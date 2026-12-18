# Decision Freeze Protocol

> **Layer**: Governance · **Responsibility**: Enforce cross-layer decision freeze
> **Scope**: All Execution Layer activities
> **Consequence of Violation**: Pause implementation immediately and return to the Decision Layer

---

## 1. Frozen Scope

Once the workflow enters the **IMPLEMENTATION** state, the following are frozen:

| Frozen Item | Frozen Content | Violation Example |
|:-------|:---------|:---------|
| **Architecture Decisions** | Module decomposition, dependency direction, technology selection | During implementation, discovering that "this module doesn't belong here" and moving it yourself |
| **Requirements Scope** | Feature list, non-functional requirements, boundary conditions | During implementation, thinking "let's just add this feature while we're at it" |
| **API Contracts** | Interface signatures, data formats, versioning strategy | During implementation, modifying API parameters for "frontend convenience" |
| **Domain Boundaries** | Responsibilities of each domain, isolation rules, cross-domain communication | During implementation, directly accessing Domain B's database from Domain A |

---

## 2. Freeze Lifecycle

```
Decision  ──→  Context  ──→  Execution
Layer          Layer          Layer
│                              │
│  ┌───────────────────────────┤
│  │  Freeze begins             │
│  │  (entering IMPLEMENTATION) │
│  │                            │
│  │  Freeze in effect          │
│  │  The following are         │
│  │  immutable:                │
│  │  · Architecture decisions  │
│  │  · Requirements scope      │
│  │  · API contracts           │
│  │  · Domain boundaries       │
│  │                            │
│  │  Freeze lifted             │
│  │  (entering SHIP_REVIEW)    │
└──┘                           └──
```

### Freeze Start and End

- **Start**: When entering the IMPLEMENTATION state
- **End**: When entering the SHIP_REVIEW state (deliverables are finalized)

During the freeze, all implementation must strictly follow the frozen context contracts.

---

## 3. Change Process

If a frozen item needs to be modified during the freeze, the following formal process must be followed:

```
Change needed
    │
    ▼
[1] Record the change request
    ├─ Change item: [Architecture decision / Requirements scope / API contract / Domain boundary]
    ├─ Current state: [current content of the frozen item]
    ├─ Desired change: [what it should be changed to]
    └─ Change rationale: [why the change is needed]
    │
    ▼
[2] Pause implementation
    ├─ Mark all affected files as "pending-review"
    └─ Record current implementation progress
    │
    ▼
[3] Return to Decision Layer
    ├─ Re-deliberate using the architecture-review protocol
    ├─ Change exceeds original requirements → re-trigger DISCOVERY
    ├─ Architecture tweak only → trigger incremental deliberation (2-3 dimensions)
    └─ Deliberation must include a change impact assessment
    │
    ▼
[4] Update Context Layer
    ├─ Update the corresponding spec files
    ├─ Add an ADR recording the change
    └─ Mark affected implementation files
    │
    ▼
[5] Re-run context hydration
    ├─ Load the updated context contracts
    ├─ Confirm the scope of impact
    └─ Assess whether existing implementation needs to be redone
    │
    ▼
[6] Resume implementation
    └─ Continue from the point affected by the change
```

### Prohibited Change Paths

```
❌ "I'll make the change first and tell you later"
    → Violates the decision freeze policy

❌ "This change is small, so it doesn't need to go through the process"
    → There is no size exception; all changes to frozen items must go through the formal process

❌ "The user verbally agreed"
    → A written ADR record is required
```

---

## 4. Change Assessment Matrix

| Change Type | Severity | Dimensions Requiring Re-Review | Estimated Time |
|:---------|:---------|:------------|:---------|
| API parameter additions/removals | Minor | Architect + Product | < 30min |
| Internal module refactoring | Minor | Architect | < 30min |
| Dependency direction modification | Major | All 5 dimensions | 1-2h |
| Introducing a new external dependency | Major | Architect + Security + Operations | 1h |
| Requirements scope expansion | Critical | Product + Architect + return to DISCOVERY | 2-4h |
| Domain boundary redefinition | Critical | All 5 dimensions + return to DISCOVERY | 4h+ |

---

## 5. Violation Handling

Process for handling a detected freeze violation:

```
1. Mark the violation immediately
   ├─ File: [violating file path]
   ├─ Frozen item: [modified frozen item]
   ├─ Change: [actual change made]
   └─ Changed by: [AI / Human]

2. Roll back the violating change
   ├─ Use git revert to revert the violating commit
   ├─ Or manually restore the modified content
   └─ Mark the file status as "rollback-complete"

3. Record the violation
   ├─ Violation type: [process violation / content violation]
   ├─ Severity: [Warning / Violation / Critical]
   └─ Corrective action: [how to prevent recurrence]

4. Trigger the change process (if the change is truly necessary)
   └─ Follow the change process in Section 3 formally
```

---

## 6. Exceptions

The following changes do not require the decision freeze change process:

| Exception Type | Description | Limits |
|:---------|:-----|:-----|
| Spelling/comment corrections | Text errors that do not affect behavior | No more than 3 occurrences |
| Local variable renaming | Function scope only | Does not change public API |
| Adding test cases | Does not change the behavior of the code under test | Modifying test framework configuration is prohibited |
| Log level adjustments | Does not change log content or format | info/debug levels only |

All exceptions must be marked with `[freeze-exception]` in the commit message.

---

## 7. Trigger Conditions (Execution Layer Feedback)

The Execution Layer must pause implementation and follow the change process in the following situations:

| Trigger Scenario | Example | Severity |
|:---------|:-----|:---------|
| Architecture decision infeasible | The technical approach selected by the ADR encounters unforeseen obstacles in actual implementation | Major |
| Constraint conflicts with implementation | A project-spec rule prevents a legitimate requirement from being implemented | Major |
| Missing constraint discovered | During implementation, a required but undefined constraint rule is discovered | Minor |
| Domain boundary ambiguous | The division of responsibilities between two domains becomes a gray area during implementation | Major |
| Requirements scope deviation | During implementation, the user's actual needs are found to be inconsistent with the documented record | Critical |
| Performance/security violation | After implementation, a chosen approach is found to have performance or security risks | Major |

---

## 8. Change Request Template

When implementation is blocked, a change request must be created using the following template:

```
## Execution Feedback - [Date]

### Trigger Scenario
[Describe the specific problem encountered during implementation]

### Current Decision/Constraint
[Cite the specific ADR / spec clause]

### Proposed Change
[Propose how the decision or constraint should be changed]

### Rationale
1. [Reason 1: specific technical obstacle]
2. [Reason 2: conflict with actual assumptions]

### Impact Assessment
- Completed code volume: [files/lines]
- Code volume requiring rework: [estimate]
- Impact scope: [list of modules/files]
- Recommended approach: [redo / adapt / forward-fix only]

### Severity
[Minor / Major / Critical]
```

---

## 9. Approval Path

After a change request is submitted, different approval paths apply based on severity:

### Approvers

| Severity | Approver | Approval Deadline | Timeout Handling |
|:---------|:-------|:---------|:---------|
| Minor | Architect (single approver) | 4h | Automatically escalate to Major |
| Major | Architect + Product Owner | 8h | Automatically escalate to Critical |
| Critical | Full Decision Layer deliberation | 24h | Pause implementation and wait for the user's decision |

### Approval Process

```
Change request submitted
    │
    ▼
[1] Determine severity (according to §7 trigger scenarios)
    │
    ├─ Minor → Architect-only approval
    │          ├─ Approved → update Context Layer → re-run context hydration → resume implementation
    │          └─ Rejected → record rejection reason → continue with the original approach or involve the user
    │
    ├─ Major → Joint approval by Architect + Product Owner
    │          ├─ Approved → incremental deliberation (2-3 dimensions) → update Context Layer → re-run context hydration
    │          └─ Rejected → record rejection reason → continue with the original approach or involve the user
    │
    └─ Critical → Full Decision Layer deliberation
                 ├─ Approved → full deliberation (5 dimensions) → update Context Layer → full context hydration
                 └─ Rejected → record rejection reason → user decision (accept the original approach / adjust requirements)
```

### Automatic Escalation Rules

- If Minor is not approved within 4h → automatically escalate to Major and notify the Product Owner
- If Major is not approved within 8h → automatically escalate to Critical and trigger full Decision Layer deliberation
- If Critical is not approved within 24h → pause implementation and wait for an explicit user decision

---

## Related Files

[architecture-review](../decision-layer/reviews/architecture-review.md) · [context-hydration](../bridges/context-hydration.md) · [ADR-001](../decision-layer/adr/ADR-001-initial-architecture-framework.md)
