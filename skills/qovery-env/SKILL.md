---
name: qovery-env
description: Manage Environment Variables and Secrets via the Qovery CLI (`qovery env ...`). Use this skill whenever the user wants to operate on Qovery env resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: import, parse. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery env

Manage Environment Variables and Secrets

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery env import` | Import environment variables/secrets for a Qovery app |
| `qovery env parse` | Parse environment variables and create .env (dot env) file |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery env -h`)

```text
Manage Environment Variables and Secrets

Usage:
  qovery env [command]

Available Commands:
  import      Import environment variables/secrets for a Qovery app
  parse       Parse environment variables and create .env (dot env) file

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery env [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery env` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
