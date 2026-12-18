---
hydration:
  asset: "constraints-spec"
  version: "1.1.0"
  updated: "2026-05-16"
  adr_ref: "ADR-007"
---

# General Constraints

> **Layer**: Context Layer · **Responsibility**: Runtime contract for general constraints
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review

---

## 1. Rejected Options Record

| Option Name | Rejection Reason | Rejection Date | Proposed By | ADR Reference |
|---------|---------|---------|-------|---------|
| Monolithic Skill Architecture | Excessive context consumption; slow loading | 2025-11-22 | Team | ADR-002 |
| Pure Superpowers Approach | Lacks browser automation and QA capabilities | 2025-11-22 | Team | ADR-003 |
| Pure GStack Approach | Lacks AI engineering methodology support | 2025-11-22 | Team | ADR-004 |
| One-Time Full Loading | Excessive context token consumption | 2026-01-19 | Team | ADR-005 |
| Fixed-Process Enforcement | Insufficient flexibility; inefficient for simple tasks | 2026-01-19 | Team | ADR-006 |

---

## 2. Identified Risk Constraints

### Technical Risks
- **Risk**: Upstream skill updates may break compatibility
  - **Constraint**: All updates must be verified through testing
  - **Mitigation**: Pin versions and sync on demand
  - **Monitoring**: `.upstream-versions.json` tracks versions

- **Risk**: Context token limit exceeded
  - **Constraint**: Load modules on demand; each module must be < 10KB
  - **Mitigation**: Modular design and on-demand context hydration
  - **Monitoring**: Periodically check module size

### Process Risks
- **Risk**: User confirmation steps block the process
  - **Constraint**: Confirmation is required only at key decision points
  - **Mitigation**: Explicitly mark <HARD-GATE>
  - **Monitoring**: Record confirmation time

### Quality Risks
- **Risk**: Skill invocation failures interrupt the process
  - **Constraint**: Every skill invocation must have a fallback
  - **Mitigation**: Exception handling module with rollback support
  - **Monitoring**: Failure-rate statistics

---

## 3. Performance Constraints

### Response Time
- **Complexity Assessment (Step 0)**: < 2s
- **Requirements Clarification (DISCOVERY)**: < 10s
- **Plan Authoring (TASK_DECOMPOSITION)**: < 15s
- **Code Implementation (IMPLEMENTATION)**: No hard limit; keep it responsive
- **Verification and Delivery (SHIP_REVIEW)**: < 20s

### Resource Consumption
- **Initial Context Load**: < 20KB of tokens
- **Peak Context Load**: < 30KB of tokens
- **Single Module Size**: < 10KB
- **Total Contract Size**: < 50KB

### Concurrency Capability
- **Supported Parallel Tasks**: 1 (single-user scenario)
- **Background Task Parallelism**: None (serial execution)
- **Tool Call Concurrency**: Limited by each tool's constraints

---

## 4. Security Constraints

### Code Security
- Do not hardcode secrets, tokens, or passwords
- Do not log PII (personally identifiable information)
- All external input must be validated
- Do not execute unverified dynamic code

### Data Security
- Sensitive configuration must be passed through environment variables
- Local data must not be uploaded to third-party services (unless explicitly authorized)
- Temporary files must be cleaned up
- Encryption algorithms must be industry-standard (AES-256, RSA-2048+)

### Access Control
- Skill invocations must stay within the authorized permission scope
- File operations are restricted to the working directory
- Network access must go through a proxy (if configured)
- Do not access system resources beyond your authorization

---

## 5. Maintainability Constraints

### Code Quality
- All code must be commented (key logic)
- Functions/modules must have a single responsibility
- Follow SOLID principles
- Avoid duplicate code (DRY principle)

### Documentation Requirements
- New features must update the corresponding documentation
- Architecture changes must have an ADR
- Interface changes must have a migration guide
- Every skill must have a SKILL.md

### Testing Requirements
- Core logic must have unit tests
- L2+ changes must have integration tests
- L3 changes must have end-to-end tests
- Test coverage target: core modules > 80%

---

## 6. Compatibility Constraints

### Backward Compatibility
- All public APIs must be backward compatible
- Incompatible changes must be versioned
- Deprecated features must be retained for at least 2 version cycles
- Deprecated APIs must have a clear migration path

### Platform Compatibility
- Support macOS (primary development platform)
- Support Linux (server environment)
- Windows support is best-effort (not guaranteed)
- Node.js version >= 18, Deno version >= 1.30

### Tool Compatibility
- Shell scripts compatible with Bash/Zsh
- Python scripts compatible with 3.8+
- All dependencies must be pinned in package.json

---

## 7. Collaboration Constraints

> **Complexity Classification**: The criteria for L1/L2/L3 are defined by [01-define.md](../../skills/hybrid/gs-hybrid-v3/modules/01-define.md) as the single source of truth. This section describes collaboration process requirements only.

### Version Control
- All changes must have a clear commit message
- L2+ changes must go through a PR
- L3 changes must be reviewed by multiple people
- The main branch must remain releasable

### Change Process
- L1: Direct commit → record
- L2: Design → confirm → implement → test → commit
- L3: Full process → multiple review rounds → confirm → implement → test → commit

### Communication
- Architecture decisions must be recorded in an ADR
- Risks must be identified and communicated in advance
- Issues must be reported promptly
- Knowledge must be shared in documentation

---

## 8. Prohibited Patterns

> See [shared-prohibitions.md](./shared-prohibitions.md) for shared prohibitions.
> This file lists only constraint-specific prohibitions:

- PP-001: Do not bypass the Decision Layer to execute L2+ changes directly
- PP-002: Do not skip user confirmation steps (<HARD-GATE>)
- PP-003: Do not merge to the main branch without testing
- PP-004: Do not break existing contracts
- CL-001: Do not make architecture changes without communication
- CL-002: Do not ignore code review feedback
- CL-003: Do not submit incomplete features
- CL-004: Do not delete others' code without communication

---

## 9. Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-16 | Initial creation | AI | ADR-007 |

---

**Related Files**: [project-spec](./project-spec.md) · [architecture-spec](./architecture-spec.md) · [domain-boundaries](./domain-boundaries.md)
