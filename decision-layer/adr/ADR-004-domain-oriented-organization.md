# ADR-004: Domain-Oriented Organization

- **Status**: ✅ Active
- **Date**: 2025-11-22
- **Scope**: Entire project directory structure

## Context

As the number of skill modules and tool scripts grew (GStack had reached 61 tools), a flat directory structure made modules difficult to locate, blurred responsibility boundaries, tangled dependencies, and increased onboarding costs for new contributors.

## Decision

Organize modules by **functional domain (domain-oriented)**, divided into five domains:

- **Context Domain**: Context contracts (read-only, no business logic)
- **Orchestration Domain**: Workflow orchestration (complexity assessment / stage scheduling / skill routing)
- **Execution Domain**: Code implementation / test execution / documentation generation
- **Skills Domain**: Superpowers/GStack/Hybrid/Custom skill sets
- **Tools Domain**: Low-level tool scripts

## Consequences

- **Positive**: The directory structure is intuitive, and module responsibilities are clear at a glance
- **Positive**: Dependencies flow in one direction (outer layers depend on inner layers), eliminating circular dependencies
- **Positive**: New modules can quickly be placed in their proper domain
- **Negative**: Cross-domain communication requires explicit interface contracts
- **Negative**: Some modules may span multiple domain boundaries
