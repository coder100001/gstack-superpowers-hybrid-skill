# Command Compatibility Shims

This directory contains backwards-compatible command files. The primary entry point for the hybrid workflow is [gs-hybrid-v3](../skills/hybrid/gs-hybrid-v3/SKILL.md), which uses the five phases `DEFINE → PLAN → IMPLEMENT → VALIDATE → SHIP`.

## Available command files

| Command file | Status | Replacement |
|---|---|---|
| `brainstorm.md` | Deprecated | `superpowers:brainstorming` |
| `write-plan.md` | Deprecated | `superpowers:writing-plans` |
| `execute-plan.md` | Deprecated | `superpowers:executing-plans` |

These command files are compatibility shims. They should not be used as the basis for new workflow behavior.

## Recommended usage

1. Use `gs-hybrid-v3` as the workflow entry point.
2. Let the skill router select the relevant Superpowers or GStack skill for the current phase.
3. Use harness-native skill invocation rather than maintaining a separate command taxonomy.

See [schema/skill-routes.yaml](../schema/skill-routes.yaml) for the machine-readable routing rules.
