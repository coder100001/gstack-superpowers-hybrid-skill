# Product Deliberation Protocol

> **Layer**: Decision Layer · **Responsibility**: Multi-dimensional product review
> **Triggers**: L2+ tasks, product feature changes, or user-requested product review
> **Entry State**: REQUIREMENT_LOCK · **Exit State**: TASK_DECOMPOSITION

---

## 1. Review Dimensions

> **AI is an analysis engine, not a role-player.**
>
> This protocol defines **review dimensions**, not roles. The AI must output facts and risk assessments dimension by dimension and must not generate any simulated role dialogue.

Each product review must cover the following five decision dimensions. Each dimension represents an independent area of concern.

| Dimension | Review Focus | Rejection Criteria |
|:-----|:---------|:---------|
| **Business Value Dimension** | Business value alignment, market competitiveness, strategic priority, long-term planning | Proposals that deviate from product strategy |
| **User Impact Dimension** | User impact scope, user experience, usability, accessibility | Proposals that harm user interests |
| **Scope Management Dimension** | Scope reasonableness, feature necessity, minimum viability, dependencies | Proposals whose scope is too large or too small |
| **ROI Dimension** | Return on investment, cost estimates, benefit projections, opportunity cost | Proposals with unreasonable ROI |
| **Timeline Dimension** | Timeline planning, milestone setting, delivery cadence, resource fit | Proposals with unreasonable schedules |

---

## 2. Review Process

### 2.1 Upfront Inputs

Before starting the review, the following context must be loaded:
- Confirmed requirements document (from the DISCOVERY stage)
- Product roadmap
- User research data
- Competitive analysis
- Project constraint contract (project-spec)

### 2.2 Review Steps

```
Step 1: Proposal Presentation (5 minutes)
  └─ The proposer presents the product proposal, including the value proposition, target users, and feature scope

Step 2: Dimension-by-Dimension Inquiry (3-5 minutes per dimension)
  ├─ Business Value Dimension: How does this proposal support product strategy? How large is the market opportunity?
  ├─ User Impact Dimension: Who are the target users? What are their pain points? What is the user experience?
  ├─ Scope Management Dimension: Is the scope reasonable? Which features are MVP features? Which can be deferred?
  ├─ ROI Dimension: What is the development cost? What is the expected return? What is the payback period?
  └─ Timeline Dimension: Is the timeline reasonable? How are milestones set?

Step 3: Value-Risk Matrix
  └─ Assess the value and implementation difficulty of each feature, then prioritize them

Step 4: Decision Vote
  ├─ Approved: The proposal passes and moves to TASK_DECOMPOSITION
  ├─ Conditional: The proposal passes conditionally and requires scope or priority adjustments
  └─ Rejected: The proposal is rejected and requires redefining the product direction
```

### 2.3 Review Rules

- Each dimension must produce an independent conclusion; dimensions cannot substitute for one another
- "Approved" requires that no dimension has a Critical-level objection
- "Conditional" requires that no dimension has a principled objection, with only details needing adjustment
- "Rejected" is triggered if any dimension casts a veto
- Technical implementation details must not be discussed during the review

---

## 3. Required Discussion Topics

### 3.1 Business Value
- What core problem does this solve?
- How will success be measured? What are the key metrics?
- Does it enhance or replace existing business processes?
- Does it align with the company's long-term strategic goals?

### 3.2 User Impact
- Who are the target user groups? What are their personas?
- How severe are the user pain points?
- What is the adoption barrier? What is the learning curve?
- Will users need to migrate? What is the migration cost?

### 3.3 Scope Management
- What are the MVP features?
- Which features are core, and which are nice-to-have?
- Where are the scope boundaries? How will scope creep be prevented?
- What are the dependencies? What are the prerequisites?

### 3.4 ROI
- Estimated development cost (person-days/person-months)?
- Estimated operational cost?
- Expected returns (direct/indirect)?
- Payback period?
- What is the opportunity cost? What will be lost if this is not done?

### 3.5 Timeline
- What are the key milestones?
- What is the delivery cadence? How long are the iteration cycles?
- Are resources sufficient? Is additional staffing needed?
- How much risk buffer time is there?
- How will delays be handled?

### 3.6 Market
- Who are the competitors? What is our differentiation?
- Is the market timing right?
- Is there a first-mover advantage?
- What are the barriers to entry?

### 3.7 Data
- What data needs to be collected?
- How will A/B testing be conducted?
- What are the success metrics?
- How will data analysis and feedback be handled?

---

## 4. Output Artifacts

Artifacts that must be produced after the review is complete:

```
1. Product Decision Record (PDR)
   ├─ Title: [Date] <Product Decision Name>
   ├─ Status: Approved | Deprecated | Superseded
   ├─ Context: The problem requiring a decision
   ├─ Proposal: Description of the selected proposal
   ├─ Rejected Options: Alternative proposals and reasons for rejection
   ├─ Value Proposition: Core value and measurement metrics
   ├─ Scope Definition: MVP and follow-up plans
   └─ Success Criteria: Quantifiable success metrics

2. Review Conclusion Summary
   ├─ Decision: Approved / Conditional / Rejected
   ├─ Approval Conditions: (when Conditional) Specific conditions that must be met
   ├─ Priority Matrix: Feature value-difficulty matrix
   ├─ Roadmap: Milestones and delivery plan
   └─ Open Issues: Matters requiring further discussion
```

---

## 5. Red-Line Rules

Prohibited actions during the review:
- Discussing concrete technical implementation — that is the responsibility of architecture review
- Skipping a decision dimension — all five dimensions are required (L3); L2 requires at least 3
- Using "we'll deal with it later" to bypass scope management — scope must be clarified during the review
- Starting design before the review is complete — this is a state machine violation
- Substituting verbal consensus for a written PDR — all decisions must be recorded

---

**Related Files**: [architecture-review](./architecture-review.md) · [project-spec](../../context-layer/specs/project-spec.md) · [ADR-001](../../decision-layer/adr/ADR-001-initial-architecture-framework.md)
