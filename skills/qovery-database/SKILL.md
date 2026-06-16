---
name: qovery-database
description: Manage databases via the Qovery CLI (`qovery database ...`). Use this skill whenever the user wants to operate on Qovery database resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, delete, deploy, list, redeploy, stop. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery database

Manage databases

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery database cancel` | Cancel a database deployment |
| `qovery database delete` | Delete a database |
| `qovery database deploy` | Deploy a database |
| `qovery database list` | List databases |
| `qovery database redeploy` | Redeploy a database |
| `qovery database stop` | Stop a database |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery database -h`)

```text
Manage databases

Usage:
  qovery database [flags]
  qovery database [command]

Available Commands:
  cancel      Cancel a database deployment
  delete      Delete a database
  deploy      Deploy a database
  list        List databases
  redeploy    Redeploy a database
  stop        Stop a database

Flags:
  -h, --help   help for database

Global Flags:
      --verbose   Verbose output

Use "qovery database [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery database` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
