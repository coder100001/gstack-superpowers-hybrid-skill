# ADR-009: Governance Hardening - YAML Truth Source Migration

> **Status**: Approved
> **Date**: 2026-05-25
> **Complexity**: L3

---

## Context

`gs-hybrid-v3` currently has a complete state machine, Hard Gates, skill routing, and freeze mechanism, but critical rules are still primarily enforced through documentation, creating an execution gap between "readable" and "strongly verifiable."

Existing governance assets:
- `governance/machine.json` - State machine definition (JSON format)
- `governance/gates.json` - Gate definitions (JSON format)
- `governance/transition.sh` - State transition script
- `governance/gates/*.sh` - 6 Gate scripts
- `schema/skill-routes.yaml` - Skill routing table

## Decision

Convert P0 rules into executable assets and use YAML as the source of truth:

1. **Unify the state machine source of truth**: Create `governance/state-machine.yaml` + `scripts/validate-state-machine.sh`
2. **Make Hard Gates executable**: Create `governance/gates.yaml` + `governance/check-gates.sh`
3. **Skill routing health checks**: Create `scripts/check-skill-routes.sh` + `docs/route-health.md`

**Migration strategy**: Keep the existing JSON files as backups and add YAML as the source of truth.

## Options

| Option | Rejection Reason |
|--------|------------------|
| Delete JSON directly and keep only YAML | High migration risk; requires validation during a transition period |
| Do not migrate formats; only strengthen validation | Format inconsistency (JSON vs YAML) increases maintenance cost |
| Use a database to store the state machine | Over-engineered; adds a dependency |

## Trade-offs

| Risk | Severity | Mitigation |
|------|----------|------------|
| YAML and JSON semantics diverge | Minor | Validation scripts compare the two files |
| Gates are too strict and block normal workflows | Minor | Severity classification + L1 exemption |
| Routing checks produce false positives | Minor | Alias mapping + error/warning separation |

## Rollback Strategy

1. Delete the newly added YAML files and scripts
2. Restore `machine.json` and `gates.json` as the sources of truth
3. Keep the failure samples for the next round of fixes

## Approval

- **Decision**: Approved
- **Approval Conditions**: None
- **Risk Register**: 3 Minor-level risks, all with mitigation measures
- **Open Issues**: None

---

**Related Files**: [ADR-001](ADR-001-initial-architecture-framework.md) · [ADR-007](ADR-007-context-hydration-protocol.md)
