---
hydration:
  asset: "domain-boundaries"
  version: "1.1.0"
  updated: "2026-05-16"
  adr_ref: "ADR-008"
---

# Domain Boundaries

> **Layer**: Context Layer · **Responsibility**: Runtime contract for domain boundaries
> **Lifecycle**: Project-level, continuously active
> **Update Condition**: Updated only after Decision Layer review

---

## 1. Domain Division

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                       Hybrid Skills Domain Map                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌────────────────────┐  ┌────────────────────┐  ┌────────────────────┐      │
│  │  Context Domain    │  │  Orchestration     │  │  Execution Domain  │      │
│  │  (Context Contract)│  │  Domain (Workflow) │  │  (Delivery)        │      │
│  │                    │  │                    │  │                    │      │
│  │ - project-spec     │  │ - gs-hybrid-v3     │  │ - Code implement.  │      │
│  │ - architecture-spec│  │ - Complexity eval  │  │ - Test execution   │      │
│  │ - constraints-spec │  │ - Phase scheduling │  │ - Documentation    │      │
│  │ - domain-boundaries│  │ - Skill routing    │  │ - Deploy validation│      │
│  └────────────────────┘  └────────────────────┘  └────────────────────┘      │
│            │                        │                         │                │
│            └────────────────────────┼─────────────────────────┘                │
│                                     │                                          │
│  ┌──────────────────────────────────────────────────────────────────────────┐ │
│  │                       Skills Domain (Skill Sets)                          │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌────────────┐  │ │
│  │  │ Superpowers  │  │    GStack    │  │    Hybrid    │  │   Custom   │  │ │
│  │  │   skills     │  │   skills     │  │   skills     │  │   skills   │  │ │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └────────────┘  │ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌──────────────────────────────────────────────────────────────────────────┐ │
│  │                        Tools Domain (Tooling)                            │ │
│  │  - GStack tool scripts (61+)                                             │ │
│  │  - Browser automation                                                    │ │
│  │  - Code analysis tools                                                   │ │
│  │  - Project management scripts                                            │ │
│  └──────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Detailed Domain Definitions

### Context Domain
- **Responsibility**: Define project constraints, architecture standards, and domain boundaries
- **Location**: `context-layer/`
- **Core Modules**:
  - `specs/` - Contract specifications
- **External Interface**: Context hydration API
- **Dependencies**: None
- **Prohibited**:
  - Containing business logic
  - Directly calling other domains
  - Dynamically modifying contracts at runtime

### Orchestration Domain
- **Responsibility**: Complexity assessment, phase scheduling, and skill routing
- **Location**: `skills/hybrid/gs-hybrid-v3/`
- **Core Modules**:
  - Complexity assessment module
  - Phase scheduling module
  - Skill routing module
- **External Interface**: Main workflow entry point
- **Dependencies**: Context Domain, Skills Domain
- **Prohibited**:
  - Directly implementing specific skills
  - Bypassing Context constraints
  - Performing persistent operations

### Execution Domain
- **Responsibility**: Code implementation, test execution, documentation generation, and deployment verification
- **Location**: `execution-layer/` + project root
- **Core Modules**:
  - Code implementation engine
  - Test execution engine
  - Documentation generator
- **External Interface**: Implementation API
- **Dependencies**: Context Domain, Orchestration Domain, Skills Domain, Tools Domain
- **Prohibited**:
  - Committing directly without verification
  - Breaking the project structure
  - Bypassing contracts to execute

### Skills Domain
- **Responsibility**: Provide implementations of various skills
- **Location**: `skills/`
- **Subdomains**:
  - **Superpowers Subdomain**: Native AI engineering skills
  - **GStack Subdomain**: Browser automation and QA skills
  - **Hybrid Subdomain**: Hybrid orchestration skills
  - **Custom Subdomain**: User-defined skills
- **External Interface**: Unified SKILL.md interface
- **Dependencies**: Context Domain, Tools Domain
- **Prohibited**:
  - Direct dependencies between skills
  - Sharing internal state
  - Breaking skill isolation

### Tools Domain
- **Responsibility**: Provide underlying tool support
- **Location**: `gstack-skills/bin/`, `scripts/`
- **Core Tools**:
  - GStack toolset (61+)
  - Project management scripts
  - Event hooks
- **External Interface**: Command-line interface
- **Dependencies**: None (independently runnable)
- **Prohibited**:
  - Depending on higher-level domains
  - Modifying project contracts
  - Performing unauthorized operations

---

## 3. Isolation Rules

### Domain Isolation
- Each domain independently maintains its own state
- Domains communicate through explicit interfaces
- Direct access to internal data between domains is prohibited
- Changes within a domain do not affect other domains

### Skill Isolation
- Each skill runs independently
- Skills do not share in-memory state
- Skills pass data through files/standard IO
- A skill failure does not affect other skills

### Tool Isolation
- Tools are independently executable
- Tools are configured through command-line arguments
- Tools output structured data
- Tools have no persistent side effects (unless explicitly specified)

---

## 4. Cross-Domain Communication

### Communication Principles
- All cross-domain communication must go through defined interfaces
- Communication data must be structured (JSON preferred)
- Communication must have explicit contracts
- Communication must be logged

### Context → Other Domains
- **Method**: File reading (contract loading)
- **Contract**: Standard Markdown format
- **Direction**: Unidirectional, read-only
- **Frequency**: Loaded at initialization

### Orchestration → Skills
- **Method**: Skill invocation (per SKILL.md contract)
- **Contract**: Parameter/output definitions
- **Direction**: Unidirectional request-response
- **Frequency**: On demand

### Orchestration → Execution
- **Method**: Plan handoff + callbacks
- **Contract**: PLAN.md format
- **Direction**: Bidirectional (plan dispatch + status feedback)
- **Frequency**: Continuous during the task

### Skills → Tools
- **Method**: Command-line invocation
- **Contract**: CLI arguments + exit codes
- **Direction**: Unidirectional request-response
- **Frequency**: On demand

---

## 5. Data Flow Specifications

### Data Flow Direction
```
User input
    ↓
Orchestration (complexity assessment)
    ↓
Skills (invoked on demand)
    ↓
Execution (code implementation)
    ↓
Deliver output
```

### Data Contracts
- **ADR**: `decision-layer/adr/ADR-NNN-title.md`
- **Implementation Plan**: `specs/plans/PLAN-XXX.md`
- **Intermediate State**: Temporary files (standard location)
- **Final Output**: Project files + reports

### Data Consistency
- All data changes must be traceable
- Critical data must be versioned
- Data formats must be backward compatible
- Data cleanup must be explicit

---

## 6. Prohibited Patterns

> See [shared-prohibitions.md](./shared-prohibitions.md) for shared prohibitions.
> This file lists only domain-boundary-specific prohibitions:

- XP-001: Do not bypass interfaces to directly access another domain's internals
- XP-002: Do not share in-memory state across domains
- XP-003: Do not directly modify data across domains

---

## 7. Domain Evolution Rules

### Adding a Domain
- Must be approved by the Decision Layer
- Must define responsibilities and boundaries clearly
- Must define interface contracts
- Must update this document

### Modifying a Domain

> **Complexity Classification**: The criteria for L1/L2/L3 are defined by [01-define.md](../../skills/hybrid/gs-hybrid-v3/modules/01-define.md) as the single source of truth. This section describes the scope of impact of domain changes only.
- L1: Internal optimization with no interface impact
- L2: Interface changes, backward compatible
- L3: Architecture refactoring with global impact

### Deprecating a Domain
- Must have a clear migration path
- Must be retained for at least 2 version cycles
- Must notify all users
- Must update all related documentation

---

## 8. Contract Change History

| Date | Change | Author | ADR Reference |
|:----|:---------|:-------|:---------|
| 2026-05-16 | Initial creation | AI | ADR-008 |

---

**Related Files**: [project-spec](./project-spec.md) · [architecture-spec](./architecture-spec.md) · [constraints-spec](./constraints-spec.md)
