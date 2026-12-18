---
hydration:
  asset: "shared-prohibitions"
  version: "1.0.0"
  updated: "2026-05-20"
  adr_ref: "ADR-001, ADR-007"
---

# Shared Prohibitions

> **Layer**: Context Layer · **Responsibility**: Definitions of shared prohibited patterns
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review

> **Single Source of Truth Declaration**: This file is the unified definition source for all prohibited patterns. Each spec file (project-spec, architecture-spec, constraints-spec, domain-boundaries, api-spec) references this file and must not redefine these prohibitions.

---

## 1. Code-Level Prohibitions

Applies to all code changes and is enforced by constraints-spec and coding-standards.

| ID | Prohibition | Description | Severity |
|------|--------|------|---------|
| CP-001 | Do not introduce circular dependencies | Modules must not form circular call chains | error |
| CP-002 | Do not use `any` / `interface{}` in public APIs | Public interfaces must have explicit type definitions | error |
| CP-003 | Do not swallow errors | All errors must be explicitly handled or propagated upward | error |
| CP-004 | Do not hardcode configuration values | Configuration must be managed through environment variables or configuration files | warning |
| CP-005 | Do not perform IO in constructors | Constructors should only initialize and must not perform side effects | warning |
| CP-006 | Do not use magic numbers | Constants must be named and commented | info |

---

## 2. Architecture-Level Prohibitions

Applies to architecture changes and is enforced by architecture-spec.

| ID | Prohibition | Description | Severity |
|------|--------|------|---------|
| AP-001 | Do not access across layers directly | Communication must go through layer interfaces | error |
| AP-002 | Do not allow the infrastructure layer to depend on the business layer | Dependency direction must be correct | error |
| AP-003 | Do not share internal state across modules | Modules must remain encapsulated | error |
| AP-004 | Do not use implicit module dependencies | All dependencies must be explicitly declared | warning |
| AP-005 | Do not bypass interfaces to call directly | Module capabilities must be accessed through public interfaces | error |

---

## 3. Security-Level Prohibitions

Applies to all security-related changes and is enforced by constraints-spec and api-spec.

| ID | Prohibition | Description | Severity |
|------|--------|------|---------|
| SP-001 | Do not hardcode secrets/tokens/passwords | Sensitive information must be obtained through environment variables or secret management services | error |
| SP-002 | Do not log PII | Personally identifiable information must not appear in logs | error |
| SP-003 | Do not execute unverified dynamic code | Prevents code injection attacks | error |
| SP-004 | Do not expose internal details in error responses | Error messages must not include stack traces, internal paths, etc. | error |
| SP-005 | Do not use insecure cryptographic algorithms | Must use industry standards such as AES-256, RSA-2048+ | error |
| SP-006 | Do not allow write operations without authentication | All write operations must require authentication | error |

---

## 4. Process-Level Prohibitions

Applies to the change process and is enforced by constraints-spec.

| ID | Prohibition | Description | Severity |
|------|--------|------|---------|
| PP-001 | Do not bypass the Decision Layer to execute L2+ changes directly | L2+ changes must undergo review | error |
| PP-002 | Do not skip user confirmation steps | Steps marked <HARD-GATE> must wait for user confirmation | error |
| PP-003 | Do not merge to the main branch without testing | All changes must pass tests | error |
| PP-004 | Do not break existing contracts | Interface changes must be backward compatible or versioned | error |

---

## 5. Cross-Domain-Level Prohibitions

Applies to changes across domain boundaries and is enforced by domain-boundaries.

| ID | Prohibition | Description | Severity |
|------|--------|------|---------|
| XP-001 | Do not directly call internal functions across domains | Must communicate through inter-domain interfaces | error |
| XP-002 | Do not share database schemas as cross-service contracts | Services must communicate through APIs | error |
| XP-003 | Do not break existing contracts | Domain interface changes must be backward compatible | error |

---

## 6. Collaboration-Level Prohibitions

Applies to team collaboration and is enforced by constraints-spec.

| ID | Prohibition | Description | Severity |
|------|--------|------|---------|
| CL-001 | Do not make architecture changes without communication | Architecture changes must be discussed in advance | warning |
| CL-002 | Do not ignore code review feedback | Review feedback must be addressed | warning |
| CL-003 | Do not submit incomplete features | Features must be complete and usable | error |
| CL-004 | Do not delete others' code without communication | Confirm with the original author before deleting code | warning |

---

## Usage

Each spec file references this file in its "Prohibited Patterns" section:

```markdown
## Prohibited Patterns

> See [shared-prohibitions.md](./shared-prohibitions.md) for shared prohibited patterns.
> This file lists only project/domain-specific prohibitions:

- [Project-specific forbidden item]
```

---

## Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-20 | Initial creation; consolidated from project-spec/architecture-spec/constraints-spec/domain-boundaries | AI | ADR-001, ADR-007 |

---

**Related Files**: [project-spec](./project-spec.md) · [architecture-spec](./architecture-spec.md) · [constraints-spec](./constraints-spec.md) · [domain-boundaries](./domain-boundaries.md) · [api-spec](./api-spec.md)
