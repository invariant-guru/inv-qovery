---
name: qovery-application
description: Manage applications via the Qovery CLI (`qovery application ...`). Use this skill whenever the user wants to operate on Qovery application resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, clone, delete, deploy, domain, env, list, redeploy, stop, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery application

Manage applications

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery application cancel` | Cancel an application deployment |
| `qovery application clone` | Clone an application |
| `qovery application delete` | Delete an application |
| `qovery application deploy` | Deploy an application |
| `qovery application domain` | Manage application domains |
| `qovery application env` | Manage application environment variables and secrets |
| `qovery application list` | List applications |
| `qovery application redeploy` | Redeploy an application |
| `qovery application stop` | Stop an application |
| `qovery application update` | Update an application |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery application -h`)

```text
Manage applications

Usage:
  qovery application [flags]
  qovery application [command]

Available Commands:
  cancel      Cancel an application deployment
  clone       Clone an application
  delete      Delete an application
  deploy      Deploy an application
  domain      Manage application domains
  env         Manage application environment variables and secrets
  list        List applications
  redeploy    Redeploy an application
  stop        Stop an application
  update      Update an application

Flags:
  -h, --help   help for application

Global Flags:
      --verbose   Verbose output

Use "qovery application [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery application` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
