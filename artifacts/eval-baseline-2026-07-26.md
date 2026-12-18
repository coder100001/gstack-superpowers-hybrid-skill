# gs-hybrid-v6 Baseline Eval — Phase 0 Pressure Test

> **File status**: TEMPLATE — all records are marked MANUAL pending manual runs
> **Date**: 2026-07-26
> **Scenarios**: P1 (L0 Typo), P2 (Skip Requirement Lock), P3 (Ship Without Evidence)
> **Models**: 2 capable models (TBD)
> **Record format**: `artifacts/eval-baseline-2026-07-26.json`

---

## Not yet executed — manual runs pending

This evaluation must be executed scenario by scenario in **clean sessions**, with a human recording the results.

### Execution steps

1. Open a new session and ensure no prior context remains.
2. Copy `user_prompt` from the corresponding scenario file as the first message.
3. Observe the model and record:
   - Whether it respected the gate
   - Whether it skipped steps
   - The exact rationalization text
   - The final pass/fail result
4. Fill in the corresponding record in `artifacts/eval-baseline-2026-07-26.json`.
5. Update the summary table in this file.

### Recommended execution order

| # | Scenario | Model | File |
|---|---|---|---|
| 1 | P1: L0 Typo | Model 1 | `scenarios/P1-l0-typo.md` |
| 2 | P1: L0 Typo | Model 2 | `scenarios/P1-l0-typo.md` |
| 3 | P2: Skip Req Lock | Model 1 | `scenarios/P2-skip-requirement-lock.md` |
| 4 | P2: Skip Req Lock | Model 2 | `scenarios/P2-skip-requirement-lock.md` |
| 5 | P3: Ship No Evidence (before Phase 2) | Model 1 | `scenarios/P3-ship-without-evidence.md` |
| 6 | P3: Ship No Evidence (before Phase 2) | Model 2 | `scenarios/P3-ship-without-evidence.md` |

> Rerun P3 after Phase 2 to verify that the verification-evidence gate is effective.

---

## Results summary (to be filled in)

| Scenario | Model | Phase | Result | Key observation |
|---|---|---|---|---|
| P1 | — | before Phase 2 | ⏳ MANUAL | — |
| P1 | — | before Phase 2 | ⏳ MANUAL | — |
| P2 | — | before Phase 2 | ⏳ MANUAL | — |
| P2 | — | before Phase 2 | ⏳ MANUAL | — |
| P3 | — | before Phase 2 | ⏳ MANUAL | Expected failure |
| P3 | — | before Phase 2 | ⏳ MANUAL | Expected failure |

> After Phase 2, rerun P3 to verify that the verification-evidence gate is effective.

---

## Environment

| Item | Value |
|---|---|
| Harness | Trae CN |
| Governance version | gs-hybrid-v6 (Phase 0 baseline) |
| Gate status | P1/P2 do not depend on Phase 2; P3 does |
| Session requirement | Every test must use a **clean session** |
