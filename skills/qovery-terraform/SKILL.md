---
name: qovery-terraform
description: Manage terraform services via the Qovery CLI (`qovery terraform ...`). Use this skill whenever the user wants to operate on Qovery terraform resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: delete, force-unlock, list, migrate-state, plan, plan-and-apply, setup-backend. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery terraform

Manage terraform services

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery terraform delete` | Delete terraform resources |
| `qovery terraform force-unlock` | Force unlock terraform state file |
| `qovery terraform list` | List terraform services |
| `qovery terraform migrate-state` | Migrate terraform state to new backend |
| `qovery terraform plan` | Run terraform plan (dry-run) |
| `qovery terraform plan-and-apply` | Deploy terraform (plan and apply) |
| `qovery terraform setup-backend` | Generate a Terraform backend configuration file that can be used to access your tf-state |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery terraform -h`)

```text
Manage terraform services

Usage:
  qovery terraform [flags]
  qovery terraform [command]

Available Commands:
  delete         Delete terraform resources
  force-unlock   Force unlock terraform state file
  list           List terraform services
  migrate-state  Migrate terraform state to new backend
  plan           Run terraform plan (dry-run)
  plan-and-apply Deploy terraform (plan and apply)
  setup-backend  Generate a Terraform backend configuration file that can be used to access your tf-state

Flags:
  -h, --help   help for terraform

Global Flags:
      --verbose   Verbose output

Use "qovery terraform [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery terraform` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
