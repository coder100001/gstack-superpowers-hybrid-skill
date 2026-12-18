---
hydration:
  asset: "architecture-spec"
  version: "1.1.0"
  updated: "2026-05-16"
  adr_ref: "ADR-001"
---

# Architecture Constraints

> **Layer**: Context Layer · **Responsibility**: Runtime contract for architecture constraints
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review

---

## 1. Architecture Style

- **Architecture Pattern**: Layered Architecture + Hybrid Integration Pattern
- **Module Organization**: Organized by functional domain (Domain-oriented)
- **Dependency Direction**: Outer layers depend on inner layers; the domain layer is independent; implementations depend on abstractions
- **State Management**: Distributed state; each layer maintains its own state and communicates through contracts
- **Process Model**: Single-process, multi-stage orchestration with on-demand module loading

---

## 2. Layered Architecture Definition

### Context Layer
- **Responsibility**: Provide project constraints and context contracts
- **Location**: `context-layer/`
- **External Interface**: Context hydration interface
- **Dependencies**: No external runtime dependencies
- **Prohibited**: Containing business logic

### Decision Layer
- **Responsibility**: Review decisions, architecture review, and change control
- **Location**: `decision-layer/`
- **External Interface**: Review interface
- **Dependencies**: Context Layer
- **Prohibited**: Directly performing implementation

### Execution Layer
- **Responsibility**: Execute plans, implement code, and deliver results
- **Location**: `execution-layer/`
- **External Interface**: Implementation interface
- **Dependencies**: Context Layer + Decision Layer
- **Prohibited**: Bypassing constraints and executing directly

---

## 3. Module Division Rules

### Skill Module Categories
- **Superpowers**: `skills/superpowers/` - Native AI engineering skills
- **GStack**: `skills/gstack/` - Browser automation and QA skills
- **Hybrid**: `skills/hybrid/` - Hybrid orchestration skills
- **Custom**: `skills/custom/` - User-defined skills

### Tool Module Categories
- **GStack Tools**: `gstack-skills/bin/` - Low-level tool scripts
- **Scripts**: `scripts/` - Project management scripts
- **Hooks**: `hooks/` - Event hooks

### Documentation Module Categories
- **ADR**: `decision-layer/adr/` - Architecture Decision Records
- **Plans**: `specs/plans/` - Implementation plans
- **Specs**: `context-layer/specs/` - Contract specifications

---

## 4. Dependency Direction Constraints

### Unidirectional Dependency Principle
- Context → Decision → Execution, one-way dependency
- Execution must not depend directly on Decision
- Decision must not bypass Context

### Abstraction Dependency Principle
- Implementations depend on interfaces, not concrete implementations
- Domain models do not depend on infrastructure
- Infrastructure depends on domain definitions

### Dependency Injection Principle
- Dependencies are injected via constructors or parameters
- Do not hardcode dependency paths
- Configuration drives dependency selection

---

## 5. Technology Selection Standards

### Required Technologies
- **Runtime**: Node.js / Deno
- **Configuration**: JSON / YAML
- **Documentation**: Markdown

### Allowed Technologies
- **Frontend**: HTML5, CSS3, JavaScript, TypeScript
- **Tools**: Shell, Python, Go
- **Testing**: Jest, Playwright, Mocha

### Prohibited Technologies
- Closed-source proprietary frameworks
- Unverified experimental technologies
- Technologies that conflict with the project architecture

---

## 6. Interface Standards

### Skill Interface Standards
- Unified entry point: `SKILL.md`
- Metadata: name, description, parameters, outputs
- Execution mode: sync/async declaration

### Tool Interface Standards
- Command-line interface: `--help` must be supported
- Input/output: structured JSON preferred
- Error handling: non-zero exit code + error message

### Internal Communication Standards
- Data format: JSON
- Contract version: semantic versioning
- Compatibility: backward-compatibility guarantee

---

## 7. Architecture Evolution Rules

> **Complexity Classification**: The criteria for L1/L2/L3 are defined by [01-define.md](../../skills/hybrid/gs-hybrid-v3/modules/01-define.md) as the single source of truth. This section describes the architecture evolution process only.

### Evolution Process
- L1: Execute directly and record afterward
- L2: Design review → confirm → execute
- L3: Full process → multiple review rounds → confirm → execute

### Architecture Freeze
- Major changes require Decision Layer approval before execution
- Architecture-level changes are prohibited during a freeze
- Unfreezing requires an explicit record of the reason

---

## 8. Prohibited Architecture Patterns

> See [shared-prohibitions.md](./shared-prohibitions.md) for shared prohibitions.
> This file lists only architecture-specific prohibitions:

- AP-001: Do not access across layers directly
- AP-002: Do not allow infrastructure to depend on business logic
- AP-005: Do not bypass interfaces to call directly

---

## 9. Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-16 | Initial creation | AI | ADR-001 |

---

**Related Files**: [project-spec](./project-spec.md) · [constraints-spec](./constraints-spec.md) · [domain-boundaries](./domain-boundaries.md)
