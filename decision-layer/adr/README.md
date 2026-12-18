# ADR Index

> **Layer**: Decision Layer · **Responsibility**: Architecture Decision Record Index
> **Update Rule**: Update whenever an architecture review produces a new ADR

---

## Active ADRs

| ADR | Title | Date | Status | Scope |
|:----|:-----|:-----|:-----|:---------|
| ADR-001 | Initial Three-Layer Architecture Design | 2025-11-22 | ✅ Active | Entire project |
| ADR-002 | Reject Monolithic Skill Architecture | 2025-11-22 | ✅ Active | skills/ |
| ADR-003 | Hybrid Superpowers + GStack Integration | 2025-11-22 | ✅ Active | Skill system |
| ADR-004 | Domain-Oriented Organization | 2025-11-22 | ✅ Active | Entire project directory structure |
| ADR-005 | Progressive Loading Strategy | 2026-01-19 | ✅ Active | context-layer |
| ADR-006 | Flexible Workflow Routing (L1/L2/L3) | 2026-01-19 | ✅ Active | End-to-end workflow |
| ADR-007 | Context Hydration Protocol | 2026-01-19 | ✅ Active | context-layer, bridges |
| ADR-008 | Formal Definition of Domain Boundaries | 2026-05-16 | ✅ Active | context-layer/specs/domain-boundaries.md |

---

## ADR Storage

The full content of each ADR is stored in `decision-layer/adr/ADR-NNN-title.md`. This file is an index for quick lookup and status tracking.

Full ADR lifecycle: Create → Review → Approve/Reject → Implement → Roll Back (if needed)

---

**Related Files**: [architecture-review](../reviews/architecture-review.md) · [decision-to-context](../../bridges/decision-to-context.md) · [decision-freeze](../../governance/decision-freeze.md)
