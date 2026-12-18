# ADR-008: Formal Definition of Domain Boundaries

- **Status**: ✅ Active
- **Date**: 2026-05-16
- **Scope**: context-layer/specs/domain-boundaries.md

## Context

Multiple domains coexisted without clearly defined boundaries, leading in practice to frequent unauthorized cross-domain access, implicit dependencies, and overlapping responsibilities. For example, the Skills Domain directly called internal functions in the Tools Domain, and the Orchestration Domain contained business logic.

## Decision

Formally define domain boundaries and isolation rules:

- Each domain maintains its own state independently and communicates through explicit interfaces
- Cross-domain communication must use structured data (JSON preferred)
- Domains are prohibited from sharing internal state or directly accessing internal data
- Each domain's "prohibited" rules must be explicitly written into its domain contract
- Adding or modifying a domain requires approval from the Decision Layer

## Consequences

- **Positive**: Domain responsibilities are clear, and unauthorized access is eliminated
- **Positive**: Domains can evolve independently, localizing the impact of changes
- **Positive**: There is a clear process for adding new domains
- **Negative**: Strict isolation rules increase the design cost of cross-domain communication
- **Negative**: Boundary violations require additional governance checks
