# Custom Skills

Use this directory for project-specific or experimental extensions. Upstream synchronization does not overwrite `skills/custom/`.

## Create a custom skill

1. Create a directory under `skills/custom/`, for example `my-workflow/`.
2. Add a `SKILL.md` file with valid front matter and instructions.
3. Optionally add an `extends.md` file describing how the skill relates to an upstream skill.

Example layout:

```text
custom/
└── my-workflow/
    ├── SKILL.md          # Skill definition
    ├── extends.md        # Optional extension notes
    └── templates/        # Optional templates
```

## Extend an upstream skill

Add an `extends` field to the front matter:

```markdown
---
name: my-brainstorming
description: Custom brainstorming workflow for this project
extends: brainstorming
---
```

The `name` must be unique, and `description` should state when the skill should be triggered.

## Activate an override

Configure a replacement in `overrides/skill-overrides.json`:

```json
{
  "replacements": {
    "brainstorming": "custom/my-brainstorming"
  }
}
```

## Validate custom skills

After adding or changing a skill:

```bash
./scripts/validate-skills.sh
./scripts/generate-skills-reference.sh
```

Keep `SKILL.md` concise and avoid duplicating machine rules that belong in `schema/` or `governance/`.
