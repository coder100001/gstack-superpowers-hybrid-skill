# ADR-006: Flexible Workflow Routing (L1/L2/L3)

- **Status**: ✅ Active
- **Date**: 2026-01-19
- **Scope**: End-to-end workflow

## Context

Enforcing a fixed workflow meant that simple tasks (such as renaming a variable) still had to go through the full requirements analysis, planning, review, implementation, and verification process, which was inefficient. Users reported that "even small changes take half a day."

## Decision

Use **complexity-based flexible routing** instead of enforcing a fixed workflow:

- **L1**: Single-file change with no architectural impact → execute directly and document afterward
- **L2**: Multi-file change with local architectural impact → design review → confirmation → execution
- **L3**: Cross-module change with global architectural impact → full workflow → multiple rounds of review → confirmation → execution
- Complexity is determined and routed automatically during the Step 0 assessment phase

## Consequences

- **Positive**: Simple tasks are significantly faster, reducing unnecessary workflow overhead
- **Positive**: Complex tasks retain sufficient review and verification steps
- **Negative**: Complexity classification criteria require ongoing calibration
- **Negative**: L1 changes may skip necessary steps if misclassified
