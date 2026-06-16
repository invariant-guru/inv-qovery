---
name: qovery-environment
description: Manage environments via the Qovery CLI (`qovery environment ...`). Use this skill whenever the user wants to operate on Qovery environment resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, clone, delete, deploy, deployment, env, list, redeploy, stage, statuses, stop, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery environment

Manage environments

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery environment cancel` | Cancel an environment deployment |
| `qovery environment clone` | Clone an environment |
| `qovery environment delete` | Delete an environment |
| `qovery environment deploy` | Deploy an environment |
| `qovery environment deployment` | Manage environment deployments |
| `qovery environment env` | Manage environment variables and secrets |
| `qovery environment list` | List environments |
| `qovery environment redeploy` | Redeploy an environment |
| `qovery environment stage` | Manage deployment stages |
| `qovery environment statuses` | Get environment services statuses |
| `qovery environment stop` | Stop an environment |
| `qovery environment update` | Update an environment |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery environment -h`)

```text
Manage environments

Usage:
  qovery environment [flags]
  qovery environment [command]

Available Commands:
  cancel      Cancel an environment deployment
  clone       Clone an environment
  delete      Delete an environment
  deploy      Deploy an environment
  deployment  Manage environment deployments
  env         Manage environment variables and secrets
  list        List environments
  redeploy    Redeploy an environment
  stage       Manage deployment stages
  statuses    Get environment services statuses
  stop        Stop an environment
  update      Update an environment

Flags:
  -h, --help   help for environment

Global Flags:
      --verbose   Verbose output

Use "qovery environment [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery environment` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
