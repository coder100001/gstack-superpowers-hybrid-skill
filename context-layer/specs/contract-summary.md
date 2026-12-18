# Contract Summary Template

> When entering the next phase, retain only the following fields and release prior context.
> This template defines the "minimum retained set" to ensure critical information is not lost.

## Required Fields

| Field | Type | Description | Example |
|------|------|------|------|
| `goal` | string | Task goal | "Add user login" |
| `boundary` | string[] | Boundary constraints | ["Do not change the database schema", "Maintain backward compatibility"] |
| `risks` | string[] | Identified risks | ["Security risk: password storage", "Performance impact: query optimization"] |
| `acceptance` | string[] | Acceptance criteria | ["Login returns a token on success", "Errors are displayed correctly"] |
| `frozen` | string[] | Frozen items | ["ADR-001", "api-spec.yaml", "domain-boundaries.md"] |

## Output Format

```yaml
contract_summary:
  goal: "Add user login"
  boundary:
    - "Do not change the database schema"
    - "Maintain backward compatibility"
  risks:
    - "Security risk: password storage"
    - "Performance impact: query optimization"
  acceptance:
    - "Login returns a token on success"
    - "Errors are displayed correctly"
  frozen:
    - "ADR-001"
    - "api-spec.yaml"
    - "domain-boundaries.md"
```

## Usage Rules

1. **When entering the next phase**: Extract the five fields above from the current context and release the rest
2. **Frozen-item check**: If a subsequent change touches a file in the `frozen` list, trigger the `decision-freeze` gate
3. **Acceptance mapping**: Each item in the `acceptance` list must have corresponding evidence during the SHIP_REVIEW phase

## Cross-Phase Handoff Examples

### IDEA → DISCOVERY

```yaml
contract_summary:
  goal: "User feedback system"
  boundary: []
  risks: []
  acceptance: []
  frozen: []
```

### REQUIREMENT_LOCK → TASK_DECOMPOSITION

```yaml
contract_summary:
  goal: "User feedback system"
  boundary:
    - "Use the existing database"
    - "Do not introduce new dependencies"
  risks:
    - "Data growth risk"
  acceptance:
    - "Users can submit feedback"
    - "Administrators can view the feedback list"
  frozen:
    - "ADR-005"
```

### IMPLEMENTATION → SELF_REVIEW

```yaml
contract_summary:
  goal: "User feedback system"
  boundary:
    - "Use the existing database"
    - "Do not introduce new dependencies"
  risks:
    - "Data growth risk"
  acceptance:
    - "Users can submit feedback"
    - "Administrators can view the feedback list"
  frozen:
    - "ADR-005"
    - "api-spec.yaml"
    - "test-spec.yaml"
```

---

**Version**: v4.1
**Last Updated**: 2026-05-26
