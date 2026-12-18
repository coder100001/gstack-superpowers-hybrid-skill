# ADR-001: Initial Three-Layer Architecture Design

- **Status**: ✅ Active
- **Date**: 2025-11-22
- **Scope**: Entire project

## Context

The hybrid skill system needs a unified architecture framework to organize its growing skill modules, constraints, and execution workflows. Previously, the lack of clear architectural layering made module responsibilities ambiguous and dependencies tangled.

## Decision

Adopt the **three-layer architecture (Decision/Context/Execution) + Bridges + Governance** as the core architectural pattern:

- **Decision Layer**: Architecture decision records, change review, and architecture freeze control
- **Context Layer**: Constraint contracts, specification definitions, and runtime context
- **Execution Layer**: Plan execution, code implementation, and delivery verification
- **Bridges**: Inter-layer communication and data flow
- **Governance**: Compliance checks and execution safeguards

## Consequences

- **Positive**: Clear module responsibilities, explicit dependency direction, and improved maintainability
- **Positive**: Change impact can be assessed (L1/L2/L3 classification)
- **Negative**: Small changes must pass through layer routing, adding minor overhead
- **Negative**: New members must understand the three-layer conceptual model
