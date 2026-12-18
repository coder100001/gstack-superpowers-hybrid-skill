---
hydration:
  asset: "project-spec"
  version: "1.2.0"
  updated: "2026-05-16"
  adr_ref: "ADR-001, ADR-003"
---

# Project Constraints

> **Layer**: Context Layer · **Responsibility**: Runtime contract for project constraints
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

## 2. Allowed Dependencies

### Core Dependencies (Required)
- **Runtime**: Node.js >= 18 / Deno >= 1.30
- **Test Frameworks**: Jest / Playwright / Mocha
- **Build Tools**: On-demand selection; no mandatory requirement
- **Configuration Format**: JSON / YAML
- **Documentation Format**: Markdown

### Conditions for Introducing New Dependencies
- New dependencies must undergo architecture review
- Indirect dependencies must be checked for license compatibility
- Runtime dependencies with GPL-type licenses are prohibited
- Do not introduce new internal implementations when an existing alternative exists

### Dependency Management Rules
- Dependency versions must be pinned (lockfile)
- Periodic security scanning (dependency vulnerabilities)
- Major version upgrades are treated as L2+ changes

---

## 3. Domain Boundaries

```
Domain Map — see domain-boundaries.md for full details

Context Domain:     context-layer/    — context contracts (read-only, no business logic)
Orchestration Domain: gs-hybrid-v3    — workflow orchestration (complexity assessment/phase scheduling/skill routing)
Execution Domain:   execution-layer/  — code implementation/test execution/documentation generation
Skills Domain:      skills/           — Superpowers/GStack/Hybrid/Custom skill sets
Tools Domain:       gstack-skills/bin/, scripts/ — underlying tools
```

### Cross-Domain Communication Rules
- Communication between domains must use defined interfaces
- Direct cross-domain database access is prohibited
- Sharing internal models across domains is prohibited
- Dependencies between domains must be unidirectional

---

## 4. API Standards

### Design Standards
- API naming style: Uniform entry through SKILL.md
- Versioning strategy: Semantic versioning (MAJOR.MINOR.PATCH)
- Error format: Non-zero exit code + JSON error message
- Interface contract: Structured JSON preferred

### Compatibility
- All public APIs must be backward compatible
- Incompatible changes must be versioned
- Deprecated endpoints must be retained for at least 2 version cycles

---

## 5. Transaction Rules

### Transaction Boundaries
- Single skill invocation has no persistent transaction requirement
- Cross-skill orchestration has no distributed transactions

### Consistency
- Core contracts achieve strong consistency (persisted to files)
- Non-critical paths: eventual consistency
- Consistency strategy must be recorded in an ADR

---

## 6. Concurrency Rules

### Concurrency Model
- **Concurrency Primitives**: Single-threaded async (Node.js) / coroutines (Deno)
- **Shared State**: Passed through the filesystem or environment variables
- **Race Protection**: No shared mutable state

### Limits
- Normal tasks execute serially
- Background tasks have no parallelism
- Tool call concurrency is limited by each specific tool

---

## 7. Naming Rules

### Code
- **File Naming**: PascalCase (skill directories), kebab-case (configuration files)
- **Type Naming**: PascalCase
- **Function Naming**: camelCase
- **Variable Naming**: camelCase

### Resources
- **Skill Path**: `skills/<category>/<skill-name>/SKILL.md`
- **Configuration Keys**: kebab-case
- **ADR Path**: `decision-layer/adr/ADR-NNN-title.md`

---

## 8. Prohibited Patterns

> See [shared-prohibitions.md](./shared-prohibitions.md) for shared prohibitions.
> This file lists only project-specific prohibitions:

- XP-002: Do not share database schemas as cross-service contracts
- CP-005: Do not use implicit distributed transactions
- AP-002: Do not bypass the domain layer to operate on persistence directly
- AP-001: Do not let the frontend operate on the database directly

---

## 9. Project Adaptation Guide

> The constraint examples in this file are based on the Superpowers project itself. When using gs-hybrid-v3 to govern other projects, adapt it according to the following process.

### Adaptation Process

1. **Copy this file** as the project-specific `project-spec.md`
2. **Replace the following sections** to match the target project:
   - §1 Architecture Style — Replace with the target project's architecture pattern (e.g., Clean Architecture / Microservices / Monolith)
   - §2 Allowed Dependencies — Replace with the target project's language/framework/toolchain
   - §3 Domain Boundaries — Replace with the target project's domain decomposition
   - §6 Concurrency Rules — Replace with the target project's concurrency model (e.g., goroutine / async-await / thread pool)
   - §7 Naming Rules — Replace with the target project's naming conventions (e.g., snake_case / camelCase)
3. **Review Prohibited Patterns** (§8) — Keep shared prohibitions and add project-specific prohibitions
4. **Confirm the adapted spec through Decision Layer review**

### General Constraints That Must Be Retained

Regardless of project differences, the following constraints must not be removed:
- Dependency versions must be pinned
- Do not swallow errors
- Do not hardcode secrets/tokens
- Do not introduce circular dependencies
- Public APIs must be backward compatible
- Incompatible changes must be versioned

---

## 10. Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-17 | Populated actual content from template | AI | ADR-001, ADR-002, ADR-003, ADR-004 |

---

**Related Files**: [architecture-spec](./architecture-spec.md) · [constraints-spec](./constraints-spec.md) · [domain-boundaries](./domain-boundaries.md)
