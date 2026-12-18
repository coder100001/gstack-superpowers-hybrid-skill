# ADR-010: AI Output Format Constraint System

## Status

Accepted (2026-05-25)

## Context

In the AI Engineering Governance System, AI output formats lack standardized constraints. This causes:

1. **Unpredictable output**: AI returns inconsistent formats at different stages
2. **Hard to automate**: Scripts cannot reliably parse AI output
3. **Integration difficulties**: External tools struggle to integrate with the governance system

## Decision

Introduce a **JSON Schema constraint system** to define standard formats for AI output:

### Schema Files

| Schema | Purpose | File |
|--------|---------|------|
| `gate-result` | Gate check result | `governance/schemas/gate-result.schema.json` |
| `transition-result` | State transition result | `governance/schemas/transition-result.schema.json` |
| `task-output` | Task output | `governance/schemas/task-output.schema.json` |
| `ai-response` | AI response | `governance/schemas/ai-response.schema.json` |

### Constraint Scope

1. **Gate check results**: `check-gates.sh` output must conform to `gate-result.schema.json`
2. **State transition output**: `transition.sh` output must conform to `transition-result.schema.json`
3. **Task outputs**: Output after task completion must conform to `task-output.schema.json`
4. **AI responses**: AI responses at any stage should conform to `ai-response.schema.json`

### Validation Mechanism

- **Automatic script validation**: `scripts/validate-schema.sh` provides automatic validation
- **Integration points**: Emit JSON in `check-gates.sh` and `transition.sh`

## Rationale

### Why Choose JSON Schema?

1. **Standardization**: JSON Schema is the industry standard for JSON data validation
2. **Tooling support**: Broad support across languages and tools
3. **Readability**: A schema is itself JSON, making it easy to read and maintain
4. **Extensibility**: Complex data structures and validation rules can be defined

### Why Store It in `governance/schemas/`?

1. Co-located with `state-machine.yaml` and `gates.yaml`, keeping governance files consistent
2. Convenient for `check-gates.sh` and `transition.sh` to reference
3. Clear separation of responsibilities: governance rules and schema definitions live in the same directory

## Consequences

### Positive

- AI output is predictable and parseable
- Scripts can automate processing of AI output
- External tools can integrate reliably

### Negative

- Schema definitions must be maintained
- AI output must conform to the schemas, which may increase output complexity
- Existing scripts must be modified to emit JSON

### Risks

- Incomplete schema definitions may cause validation failures
- Schema changes may affect existing output

## Options

### Option A: TypeScript Interface

- **Pros**: Stricter type checking
- **Cons**: Requires a TypeScript environment; not suitable for shell scripts

### Option B: YAML Structure

- **Pros**: Easier to read
- **Cons**: Less broad tool support than JSON Schema

### Option C: No Constraints

- **Pros**: Nothing to maintain
- **Cons**: Unpredictable output; difficult to automate

## Implementation

1. Create the `governance/schemas/` directory
2. Define 4 schema files
3. Create the `scripts/validate-schema.sh` validation script
4. Modify `check-gates.sh` to emit JSON
5. Modify `transition.sh` to emit JSON
6. Update `SKILL.md` with documentation for the schema constraints

## References

- [JSON Schema Specification](https://json-schema.org/specification.html)
- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-validation.html)
