# Documentation Maintenance (v7.0)

This guide keeps documentation aligned with the implemented workflow and scripts.

## Objective

Prevent documentation drift: the prose should describe the same behavior that the skill, routing, and governance scripts enforce.

## Sources of truth

The following files take precedence over narrative documentation:

| Area | Source |
|---|---|
| Skill entry and phase summary | `skills/hybrid/gs-hybrid-v3/SKILL.md` |
| Phase modules | `skills/hybrid/gs-hybrid-v3/modules/` |
| Module filename registry | `schema/module-registry.yaml` |
| State-to-module loading | `schema/module-load-map.yaml` |
| Governance state machine | `governance/state-machine.yaml` |
| Gate definitions | `governance/gates.yaml` |
| Skill routing | `schema/skill-routes.yaml` |
| Runtime context contract | `governance/context-contract.yaml` |

If a narrative document conflicts with one of these files, fix the narrative document.

## Documentation workflow

1. Update the relevant source-of-truth file first.
2. Regenerate generated documentation:

   ```bash
   ./scripts/generate-skills-reference.sh
   ```

3. Run the consistency checks:

   ```bash
   ./scripts/validate-project.sh
   ./scripts/validate-skills.sh
   ./scripts/resolve-module-refs.sh --check
   ./scripts/validate-module-load.sh
   ./scripts/validate-state-machine.sh
   ./scripts/yaml2json.sh --check
   ```

4. Update narrative guides:
   - `README.md`
   - `INSTALL.md`
   - `docs/getting-started.md`
   - `docs/architecture.md`
   - `docs/glossary.md`
   - `MAINTENANCE.md`
   - `skills/README.md`

5. Re-check local links and run the validation commands again.

## Writing constraints

- Keep `SKILL.md` thin; do not duplicate full state or gate tables.
- Do not hard-code volatile counts or example validation output in narrative docs.
- Point to YAML/schema files instead of copying machine rules.
- Treat `docs/skills-reference.md` and `docs/route-health.md` as generated artifacts.
- Use English for user-facing documentation, skill instructions, and contract descriptions.
- When translating behavior-shaping skill prompts or contracts, preserve semantics, commands, IDs, and gate conditions; behavioral changes still require evaluation evidence and review.
- Keep version scopes distinct: product/skill version, governance schema version, and upstream bundle version are separate.

## Version scopes

| Version | Location |
|---|---|
| Product and skill version | `project-config.yml`, `skills/hybrid/gs-hybrid-v3/SKILL.md` |
| Governance state machine and gate schema | `governance/state-machine.yaml`, `governance/gates.yaml` |
| GStack upstream bundle | `gstack-skills/VERSION` |

## Minimum acceptance criteria

Documentation is considered aligned when:

- The core validation scripts pass.
- `docs/skills-reference.md` has been regenerated.
- `README.md`, `docs/getting-started.md`, `docs/architecture.md`, and `INSTALL.md` match the current entry points and commands.
- There are no references to removed modules, obsolete installation paths, or stale workflow terminology.
- Known validation failures are either fixed or explicitly documented.
