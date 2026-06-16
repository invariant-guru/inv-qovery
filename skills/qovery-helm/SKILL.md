---
name: qovery-helm
description: Manage helms via the Qovery CLI (`qovery helm ...`). Use this skill whenever the user wants to operate on Qovery helm resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, clone, delete, deploy, domain, env, list, redeploy, stop, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery helm

Manage helms

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery helm cancel` | Cancel a helm deployment |
| `qovery helm clone` | Clone a helm |
| `qovery helm delete` | Delete a helm |
| `qovery helm deploy` | Deploy a helm |
| `qovery helm domain` | Manage helm domains |
| `qovery helm env` | Manage helm environment variables and secrets |
| `qovery helm list` | List helms |
| `qovery helm redeploy` | Redeploy a helm |
| `qovery helm stop` | Stop a helm |
| `qovery helm update` | Update a helm |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery helm -h`)

```text
Manage helms

Usage:
  qovery helm [flags]
  qovery helm [command]

Available Commands:
  cancel      Cancel a helm deployment
  clone       Clone a helm
  delete      Delete a helm
  deploy      Deploy a helm
  domain      Manage helm domains
  env         Manage helm environment variables and secrets
  list        List helms
  redeploy    Redeploy a helm
  stop        Stop a helm
  update      Update a helm

Flags:
  -h, --help   help for helm

Global Flags:
      --verbose   Verbose output

Use "qovery helm [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery helm` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
