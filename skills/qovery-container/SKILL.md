---
name: qovery-container
description: Manage containers via the Qovery CLI (`qovery container ...`). Use this skill whenever the user wants to operate on Qovery container resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, clone, create, delete, deploy, domain, env, list, redeploy, registry, stop, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery container

Manage containers

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery container cancel` | Cancel a container deployment |
| `qovery container clone` | Clone a container |
| `qovery container create` | Create a container service |
| `qovery container delete` | Delete a container |
| `qovery container deploy` | Deploy a container |
| `qovery container domain` | Manage container domains |
| `qovery container env` | Manage container environment variables and secrets |
| `qovery container list` | List containers |
| `qovery container redeploy` | Redeploy a container |
| `qovery container registry` | Manage container registries |
| `qovery container stop` | Stop a container |
| `qovery container update` | Update a container |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery container -h`)

```text
Manage containers

Usage:
  qovery container [flags]
  qovery container [command]

Available Commands:
  cancel      Cancel a container deployment
  clone       Clone a container
  create      Create a container service
  delete      Delete a container
  deploy      Deploy a container
  domain      Manage container domains
  env         Manage container environment variables and secrets
  list        List containers
  redeploy    Redeploy a container
  registry    Manage container registries
  stop        Stop a container
  update      Update a container

Flags:
  -h, --help   help for container

Global Flags:
      --verbose   Verbose output

Use "qovery container [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery container` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
