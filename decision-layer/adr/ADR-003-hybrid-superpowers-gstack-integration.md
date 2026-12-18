# ADR-003: Hybrid Superpowers + GStack Integration

- **Status**: ✅ Active
- **Date**: 2025-11-22
- **Scope**: Skill system

## Context

The pure Superpowers approach provides a complete AI engineering methodology (requirements analysis, planning, TDD, and debugging) but lacks browser automation and QA capabilities. The pure GStack approach has a powerful browser automation and testing toolchain but lacks the methodological support of AI engineering skills. Each approach has its strengths and blind spots.

## Decision

Adopt a **hybrid integration approach** that combines the Superpowers and GStack skill systems complementarily:

- Superpowers provides the AI engineering methodology (brainstorming, writing-plans, TDD, debugging)
- GStack provides browser automation and QA capabilities
- A Hybrid orchestration layer coordinates both systems
- Each system retains its independent skill directory structure

## Consequences

- **Positive**: Covers the full lifecycle from requirements to delivery
- **Positive**: Reuses existing work from two mature systems
- **Negative**: Naming and stylistic differences between the two systems must be reconciled
- **Negative**: An additional orchestration layer is required for unified coordination
