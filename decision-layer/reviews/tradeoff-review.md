# Tradeoff Deliberation Protocol

> **Layer**: Decision Layer · **Responsibility**: Multi-dimensional review of alternatives and technology selection
> **Triggers**: L2+ tasks, multiple candidate options, or user-requested selection review
> **Entry State**: REQUIREMENT_LOCK · **Exit State**: TASK_DECOMPOSITION

---

## 1. Review Dimensions

> **AI is an analysis engine, not a role-player.**
>
> This protocol defines **review dimensions**, not roles. The AI must output facts and risk assessments dimension by dimension and must not generate any simulated role dialogue.

Each tradeoff review must cover the following five decision dimensions. Each dimension represents an independent area of concern.

| Dimension | Review Focus | Rejection Criteria |
|:-----|:---------|:---------|
| **Technical Evaluation Dimension** | Technology maturity, technology stack fit, learning curve, community support | Proposals with excessive technical risk |
| **Cost Analysis Dimension** | Development cost, operational cost, licensing fees, long-term cost | Proposals with excessive cost |
| **Time Assessment Dimension** | Development time, learning time, migration time, delivery cycle | Proposals that cannot meet the time constraints |
| **Risk Assessment Dimension** | Risk comparison, uncertainty, maintainability, scalability | Proposals with excessive risk |
| **Future Viability Dimension** | Evolution capability, technical debt, vendor lock-in, ecosystem | Proposals lacking future viability |

---

## 2. Review Process

### 2.1 Upfront Inputs

Before starting the review, the following context must be loaded:
- Confirmed requirements document (from the DISCOVERY stage)
- Detailed descriptions of all candidate options
- Architectural constraints
- Project constraint contract (project-spec)
- Technology selection history

### 2.2 Review Steps

```
Step 1: Option Presentation (3 minutes per option)
  └─ Present each candidate option in turn, including its core idea, pros, and cons

Step 2: Multi-Dimensional Comparison (15-20 minutes)
  ├─ Build a comparison matrix
  ├─ Score each dimension independently
  └─ Identify key trade-offs

Step 3: Sensitivity Analysis (10 minutes)
  ├─ Which assumptions matter most?
  ├─ How do conclusions change if assumptions change?
  └─ Performance under worst-case conditions

Step 4: Preference Clarification (5 minutes)
  ├─ Which constraints are hard constraints?
  ├─ Which are soft constraints?
  └─ Prioritize them

Step 5: Decision Vote
  ├─ Selected: Select an option and move to TASK_DECOMPOSITION
  ├─ Hybrid: Combine the strengths of multiple options
  └─ Defer: More information or prototype validation is needed
```

### 2.3 Review Rules

- At least 2 candidate options are required to conduct a tradeoff review
- Each option must clearly list its pros and cons
- A consistent scoring standard must be used
- Hard constraints must be satisfied; soft constraints may be traded off
- "Selected" requires a clear winning option
- "Hybrid" requires the feasibility of the combined option to be validated
- "Defer" requires specifying what additional information or validation method is needed
- Pre-determining the conclusion is prohibited during the review

---

## 3. Required Discussion Topics

### 3.1 Technical Comparison
- Technology maturity comparison?
- Performance comparison (throughput/latency/resource consumption)?
- Scalability comparison?
- Maintainability comparison?
- Fit with the existing technology stack?
- Learning curve comparison?
- Community activity and ecosystem?

### 3.2 Cost Comparison
- Development cost comparison (person-days/person-months)?
- Operational cost comparison?
- Licensing fee comparison?
- Total long-term cost comparison?
- Cost growth curve comparison?
- Opportunity cost comparison?

### 3.3 Time Comparison
- Development time comparison?
- Learning time comparison?
- Migration time comparison?
- Delivery cycle comparison?
- Time risk comparison?

### 3.4 Risk Comparison
- Technical risk comparison?
- Vendor lock-in risk comparison?
- Project risk comparison?
- Security risk comparison?
- Risk mitigation difficulty comparison?

### 3.5 Future-proofing
- Technology evolution capability comparison?
- Technical debt comparison?
- Ecosystem development trends?
- Exit cost comparison?
- Degree of standardization comparison?

### 3.6 Tradeoff Analysis
- What must be given up?
- What must be upheld?
- Is there a third way?
- What is the core strength of each option?
- What is the fatal flaw of each option?

### 3.7 Validation Strategy
- Is a POC needed?
- Is performance testing needed?
- Is a security audit needed?
- What are the time and cost of validation?
- What are the validation success criteria?

---

## 4. Output Artifacts

Artifacts that must be produced after the review is complete:

```
1. Tradeoff Decision Record (TDR)
   ├─ Title: [Date] <Selection Decision Name>
   ├─ Status: Approved | Deprecated | Superseded
   ├─ Context: The selection problem requiring a decision
   ├─ Candidate Options: List of all options considered
   ├─ Comparison Matrix: Multi-dimensional comparison table
   ├─ Decision Rationale: Why this option was chosen
   ├─ Key Trade-offs: What compromises were made
   ├─ Rejected Options: Why the other options were rejected
   └─ Future Evolution: Possible future adjustment directions

2. Comparison Matrix
   ├─ Evaluation Dimensions: Technology/Cost/Time/Risk/Future Viability
   ├─ Weights: Importance weight of each dimension
   ├─ Option A Score: Score for each dimension
   ├─ Option B Score: Score for each dimension
   ├─ ...: Scores for other options
   └─ Weighted Total: Weighted total score for each option

3. Review Conclusion Summary
   ├─ Decision: Selected / Hybrid / Defer
   ├─ Selected Option: The final option chosen
   ├─ Decision Rationale: Core basis for the decision
   ├─ Key Trade-offs: Main compromises
   ├─ Validation Plan: (when Defer) Validation approach
   └─ Open Issues: Matters requiring further discussion
```

---

## 5. Red-Line Rules

Prohibited actions during the review:
- Conducting a review with only one option — at least two candidate options are required
- Pre-determining the conclusion — objectivity must be maintained
- Ignoring an evaluation dimension — all five dimensions are required
- Substituting "personal preference" for data — decisions must be evidence-based
- Starting implementation before the review is complete — this is a state machine violation
- Substituting verbal consensus for a written TDR — all technology selection decisions must be recorded

---

**Related Files**: [architecture-review](./architecture-review.md) · [risk-review](./risk-review.md) · [project-spec](../../context-layer/specs/project-spec.md)
