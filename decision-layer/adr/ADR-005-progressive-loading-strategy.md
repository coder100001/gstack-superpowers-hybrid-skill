# ADR-005: Progressive Loading Strategy

- **Status**: ✅ Active
- **Date**: 2026-01-19
- **Scope**: context-layer

## Context

Loading all skills and context modules at once caused excessive initial token consumption (> 50KB), slow session startup, and wasted context window space on many unused modules, degrading agent response quality.

## Decision

Adopt an **on-demand progressive loading** strategy:

- Initial loading includes only core routing and complexity assessment modules (< 20KB of tokens)
- Modules are loaded dynamically at runtime based on the complexity assessment result
- Each module is strictly limited to < 10KB
- Peak context is capped at < 30KB of tokens

## Consequences

- **Positive**: Initial load time is significantly reduced
- **Positive**: The context window is used efficiently, reducing waste
- **Positive**: Supports expansion to a larger skill library
- **Negative**: Introduces the complexity of runtime dynamic loading
- **Negative**: Implicit dependency delays may arise between modules
