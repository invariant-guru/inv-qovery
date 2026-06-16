---
name: qovery-lifecycle
description: Manage lifecycle jobs via the Qovery CLI (`qovery lifecycle ...`). Use this skill whenever the user wants to operate on Qovery lifecycle resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, clone, delete, deploy, env, list, redeploy, stop, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery lifecycle

Manage lifecycle jobs

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery lifecycle cancel` | Cancel a lifecycle deployment |
| `qovery lifecycle clone` | Clone a lifecycle job |
| `qovery lifecycle delete` | Delete a lifecycle job |
| `qovery lifecycle deploy` | Deploy a lifecycle job |
| `qovery lifecycle env` | Manage lifecycle environment variables and secrets |
| `qovery lifecycle list` | List lifecycle jobs |
| `qovery lifecycle redeploy` | Redeploy a lifecycle job |
| `qovery lifecycle stop` | Stop a lifecycle job |
| `qovery lifecycle update` | Update a lifecycle |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery lifecycle -h`)

```text
Manage lifecycle jobs

Usage:
  qovery lifecycle [flags]
  qovery lifecycle [command]

Available Commands:
  cancel      Cancel a lifecycle deployment
  clone       Clone a lifecycle job
  delete      Delete a lifecycle job
  deploy      Deploy a lifecycle job
  env         Manage lifecycle environment variables and secrets
  list        List lifecycle jobs
  redeploy    Redeploy a lifecycle job
  stop        Stop a lifecycle job
  update      Update a lifecycle

Flags:
  -h, --help   help for lifecycle

Global Flags:
      --verbose   Verbose output

Use "qovery lifecycle [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery lifecycle` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
