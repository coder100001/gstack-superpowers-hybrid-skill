# Risk Deliberation Protocol

> **Layer**: Decision Layer · **Responsibility**: Multi-dimensional risk identification and mitigation review
> **Triggers**: L2+ tasks, high-risk changes, or user-requested risk review
> **Entry State**: REQUIREMENT_LOCK · **Exit State**: TASK_DECOMPOSITION

---

## 1. Review Dimensions

> **AI is an analysis engine, not a role-player.**
>
> This protocol defines **review dimensions**, not roles. The AI must output facts and risk assessments dimension by dimension and must not generate any simulated role dialogue.

Each risk review must cover the following five decision dimensions. Each dimension represents an independent area of concern.

| Dimension | Review Focus | Rejection Criteria |
|:-----|:---------|:---------|
| **Risk Identification Dimension** | Systematic risk identification, completeness of the risk register, analysis of relationships between risks | Proposals with insufficient risk identification |
| **Impact Assessment Dimension** | Impact scope assessment, business impact, user impact, financial impact | Proposals with inadequate impact assessment |
| **Mitigation Design Dimension** | Effectiveness, feasibility, and cost-effectiveness of mitigation measures; responsible owner | Proposals without effective mitigation measures |
| **Rollback Strategy Dimension** | Completeness of the rollback strategy, rollback cost, rollback time, data recovery | Proposals without a rollback strategy |
| **Monitoring Plan Dimension** | Monitoring plan, alert thresholds, early-warning mechanisms, emergency response | Proposals without monitoring |

---

## 2. Review Process

### 2.1 Upfront Inputs

Before starting the review, the following context must be loaded:
- Confirmed requirements document (from the DISCOVERY stage)
- Architecture design proposal
- Historical risk records
- Project constraint contract (project-spec)
- Dependency list

### 2.2 Review Steps

```
Step 1: Proposal Presentation (5 minutes)
  └─ The proposer presents the proposal, focusing on potential risk points

Step 2: Risk Identification (10 minutes)
  ├─ Brainstorm all possible risks
  ├─ Analyze relationships between risks
  └─ Build a risk dependency graph

Step 3: Risk Classification (1-2 minutes per risk)
  ├─ Assess probability of occurrence (High/Medium/Low)
  ├─ Assess impact severity (Critical/Major/Minor)
  └─ Determine risk level (Critical/Major/Minor)

Step 4: Mitigation and Rollback Design (3-5 minutes per risk)
  ├─ Design mitigation measures
  ├─ Design rollback strategies
  └─ Design monitoring plans

Step 5: Decision Vote
  ├─ Approved: Risks are manageable; move to TASK_DECOMPOSITION
  ├─ Conditional: Additional mitigation measures or a rollback strategy are required
  └─ Rejected: Risks are unmanageable; redesign the proposal
```

### 2.3 Review Rules

- Every risk must be clearly classified; ambiguous treatment is not allowed
- Critical risks must have both mitigation measures and a rollback strategy
- Major risks must have mitigation measures
- "Approved" requires complete mitigation and rollback plans for all Critical risks
- "Conditional" requires mitigation measures for Critical risks; the rollback strategy may be completed later
- "Rejected" is triggered whenever an unmanageable Critical risk exists
- All identified risks must be recorded during the review

---

## 3. Required Discussion Topics

### 3.1 Technical Risk
- Is the chosen technology mature? How active is the community?
- Are there unknown technical challenges?
- Performance risks? Scalability risks?
- Dependency risks? Stability of third-party services?
- Compatibility risks? Backward/forward compatibility?

### 3.2 Business Risk
- Impact on existing business processes?
- Compliance risks? Legal and regulatory requirements?
- Data privacy risks? Handling of sensitive data?
- Brand reputation risks?
- Partner risks?

### 3.3 Schedule Risk
- Are there critical-path risks?
- Resource risks? Personnel availability?
- Dependency delivery risks?
- Scope creep risks?
- Insufficient testing time risks?

### 3.4 Quality Risk
- Is test coverage sufficient?
- Code quality risks?
- Operational risks? Deployment complexity?
- Observability risks? Troubleshooting difficulty?
- Data consistency risks?

### 3.5 People Risk
- Knowledge concentration risks? Single points of dependency?
- Training risks? Learning curve?
- Team capability risks? Skill match?
- Staff turnover risks?

### 3.6 Security Risk
- Where are the trust boundaries?
- How large is the data exposure surface?
- Are authentication and authorization adequate?
- Are there common vulnerabilities?
- Is security auditing adequate?

### 3.7 Cost Risk
- Resource overspend risks?
- Operational cost growth risks?
- Opportunity cost risks?
- Budget adjustment risks?

---

## 4. Output Artifacts

Artifacts that must be produced after the review is complete:

```
1. Risk Decision Record (RDR)
   ├─ Title: [Date] <Risk Decision Name>
   ├─ Status: Approved | Deprecated | Superseded
   ├─ Context: Background of the risk review
   ├─ Risk Register: All identified risks and their classifications
   ├─ Mitigation Measures: Mitigation plan for each risk
   ├─ Rollback Strategy: Rollback plan for each risk
   └─ Monitoring Plan: Monitoring plan for each risk

2. Risk Register
   ├─ Risk ID: Unique identifier
   ├─ Risk Description: Clear description of the risk
   ├─ Risk Level: Critical/Major/Minor
   ├─ Probability: High/Medium/Low
   ├─ Impact: Critical/Major/Minor
   ├─ Mitigation Measures: Specific mitigation steps
   ├─ Owner: Who is responsible for mitigation
   ├─ Due Date: When mitigation must be completed
   ├─ Rollback Strategy: How to roll back
   ├─ Monitoring Metrics: What to monitor
   └─ Alert Threshold: When to alert

3. Review Conclusion Summary
   ├─ Decision: Approved / Conditional / Rejected
   ├─ Approval Conditions: (when Conditional) Specific conditions that must be met
   ├─ Key Risks: Top 5 risk list
   ├─ Contingency Plan: Emergency response process
   └─ Open Issues: Matters requiring further discussion
```

---

## 5. Red-Line Rules

Prohibited actions during the review:
- Ignoring or underestimating risks — all risks must be recorded
- Skipping rollback strategy design — Critical risks must have a rollback plan
- Using "it won't happen" to bypass risk analysis — assume the worst case
- Starting implementation before the review is complete — this is a state machine violation
- Substituting verbal consensus for a written RDR — all risk decisions must be recorded

---

**Related Files**: [architecture-review](./architecture-review.md) · [product-review](./product-review.md) · [decision-freeze](../../governance/decision-freeze.md)
