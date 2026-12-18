# Installation Guide

This guide describes how to install and manage the hybrid skill bundle. The installation script copies the selected skill package into the directory used by your coding agent and records a backup before replacing an existing installation.

## Prerequisites

- macOS or Linux
- Bash
- `cp`, `mkdir`, `stat`, and `readlink`
- Git, when cloning the repository

## Quick installation

```bash
git clone https://github.com/coder100001/gstack-superpowers-hybrid-skill.git
cd gstack-superpowers-hybrid-skill
chmod +x scripts/*.sh

./scripts/install.sh install --agent codex
```

The default target for `--agent codex` is:

```text
~/.codex/skills/gs-hybrid-v3
```

Backups are stored beside the installation:

```text
~/.codex/skills/.gs-hybrid-v3-backups
```

## Supported targets

| Agent | Command | Default target |
|---|---|---|
| Codex | `./scripts/install.sh install --agent codex` | `~/.codex/skills/gs-hybrid-v3` |
| Claude Code | `./scripts/install.sh install --agent claude` | `~/.claude/skills/gs-hybrid-v3` |
| Trae | `./scripts/install.sh install --agent trae` | `~/.trae-cn/skills/gs-hybrid-v3` |
| Custom location | `./scripts/install.sh install --target /path/to/target` | Explicit `--target` path |

`--target` takes precedence over the path derived from `--agent`.

## Commands

```bash
./scripts/install.sh <command> [options]
```

| Command | Behavior |
|---|---|
| `install` | Copy the bundle to the target directory (default command) |
| `status` | Show the installation path, detected version, and skill counts |
| `validate` | Verify that required directories and files exist in the target |
| `backups` | List available backups and the latest backup link |
| `rollback` | Restore the latest backup over the target directory |
| `uninstall` | Back up and remove the target installation |

## Options

| Option | Description |
|---|---|
| `--agent codex\|claude\|trae` | Select the default target directory for an agent |
| `--target DIR` | Use an explicit target directory |
| `--no-backup` | Skip creating a backup during installation |
| `--dry-run` | Show planned actions without modifying files |
| `--force` | Replace an existing target without an extra confirmation prompt |
| `--verbose` / `-v` | Print additional diagnostic output |
| `--yes` / `-y` | Skip confirmation prompts |
| `--help` / `-h` | Show the script usage text |

## Examples

```bash
# Preview an installation
./scripts/install.sh install --agent codex --dry-run --verbose

# Install for Claude Code
./scripts/install.sh install --agent claude

# Install into a custom directory
./scripts/install.sh install --target ~/.config/my-agent/skills/gs-hybrid-v3

# Inspect, validate, and roll back
./scripts/install.sh status --agent codex
./scripts/install.sh validate --agent codex
./scripts/install.sh backups --agent codex
./scripts/install.sh rollback --agent codex
```

## Manual installation

For development or unusual environments, copy the repository to the target directory and make the scripts executable:

```bash
cp -R /path/to/gstack-superpowers-hybrid-skill /path/to/target
chmod +x /path/to/target/scripts/*.sh
```

The install script is preferred because it validates the source tree, creates a backup, copies the expected directories, and verifies the result.

## Verify an installation

```bash
./scripts/install.sh validate --agent codex
```

The validation checks that the core directories and entry files exist:

- `skills/`
- `decision-layer/`
- `context-layer/`
- `execution-layer/`
- `bridges/`
- `governance/`
- `skills/hybrid/gs-hybrid-v3/SKILL.md`
- `CLAUDE.md`
- `project-config.yml`

## Backup and rollback

Before replacing an existing installation, `install.sh` creates a timestamped backup and updates the `latest` symlink in the backup directory. To restore it:

```bash
./scripts/install.sh rollback --agent codex
```

Use `./scripts/install.sh backups --agent codex` to inspect available backups.

## Updating upstream skills

The installation script copies the bundle; it does not pull upstream changes. Use `scripts/sync-upstream.sh` in the repository when you want to refresh the bundled Superpowers and GStack skills. See [MAINTENANCE.md](MAINTENANCE.md) for the synchronization workflow.

## Troubleshooting

### "Permission denied"

Make the scripts executable:

```bash
chmod +x scripts/*.sh
```

### Target directory already exists

Preview or replace the installation:

```bash
./scripts/install.sh install --force --agent codex
```

The script still creates a backup unless `--no-backup` is supplied.

### Required directories are missing

Re-run the installation and validation:

```bash
./scripts/install.sh install --force --agent codex
./scripts/install.sh validate --agent codex
```

## Next steps

- [README](README.md)
- [Getting Started](docs/getting-started.md)
- [Architecture](docs/architecture.md)
- [Maintenance Guide](MAINTENANCE.md)
