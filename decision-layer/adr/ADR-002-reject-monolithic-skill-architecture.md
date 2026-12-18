# ADR-002: Reject Monolithic Skill Architecture

- **Status**: ✅ Active
- **Date**: 2025-11-22
- **Scope**: skills/

## Context

The initial approach used a single large skill file to carry all functionality. This caused excessive context consumption in a single session (> 50KB of tokens), slow loading, and a requirement to re-validate the entire skill file whenever any part was modified.

## Decision

Reject the monolithic skill architecture in favor of a **modular skill architecture**:

- Skills are organized independently by domain into separate files
- Each skill file focuses on a single responsibility
- Skills communicate through explicit interfaces
- Skills are loaded on demand rather than all injected at once

## Consequences

- **Positive**: Context consumption is significantly reduced (single module < 10KB)
- **Positive**: Skills can be developed, tested, and iterated independently
- **Positive**: Local changes do not affect the whole system
- **Negative**: An additional skill routing and orchestration mechanism is required
- **Negative**: More files increase management complexity
