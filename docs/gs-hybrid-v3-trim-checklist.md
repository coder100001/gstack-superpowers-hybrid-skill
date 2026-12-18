# gs-hybrid-v3 Trim Checklist

This checklist keeps the hybrid skill entry point thin and prevents duplicated machine rules.

## Keep in `SKILL.md`

- The five-phase workflow summary.
- Module loading map.
- Hard boundary summary.
- One readable routing summary.
- Links to truth-source files and validation commands.
- Links to exception and rollback guidance.

## Keep outside `SKILL.md`

- Full state transition tables → `governance/state-machine.yaml`
- Detailed gate rules → `governance/gates.yaml`
- Per-state skill routing → `schema/skill-routes.yaml`
- Phase-specific instructions → `skills/hybrid/gs-hybrid-v3/modules/`
- Duplicated descriptions of decision freeze or context hydration → corresponding layer and bridge documents
- Repeated examples and long explanatory prose

## Validation

```bash
./scripts/validate-project.sh
./scripts/validate-skills.sh
./scripts/resolve-module-refs.sh --check
./scripts/validate-module-load.sh
./scripts/validate-state-machine.sh
./scripts/yaml2json.sh --check
```

## Acceptance criteria

- No duplicated machine-rule tables in `SKILL.md`.
- Every `@mod(...)` reference resolves through `schema/module-registry.yaml`.
- Module loading matches `schema/module-load-map.yaml`.
- Core validation commands pass.
- Any route-health diagnostics are reviewed and either fixed or explicitly documented.
