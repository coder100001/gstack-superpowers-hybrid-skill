# ADR-007: Context Hydration Protocol

- **Status**: ✅ Active
- **Date**: 2026-01-19
- **Scope**: context-layer, bridges

## Context

During execution, missing context (missing constraints, architecture rules, or domain boundary information) frequently led to poor decisions or output that did not conform to project standards. Agents executing complex tasks can easily forget or overlook earlier context constraints.

## Decision

Implement a **mandatory pre-execution hydration mechanism (Context Hydration Protocol)**:

- The corresponding context module must be loaded before execution
- Hydration content includes: constraint contracts + architecture specifications + domain boundaries
- Hydration is passed through the Bridges layer
- Checkpoints are placed at key hydration points to ensure context completeness

## Consequences

- **Positive**: Execution quality improves, reducing rework caused by missing context
- **Positive**: Project standards are followed more consistently
- **Negative**: Introduces an additional hydration loading step (< 2s overhead)
- **Negative**: Hydration content must match the execution stage precisely
