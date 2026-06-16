---
name: qovery-webhook
description: Manage webhooks via the Qovery CLI (`qovery webhook ...`). Use this skill whenever the user wants to operate on Qovery webhook resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: list, list-event. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery webhook

Manage webhooks

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery webhook list` | List webhooks |
| `qovery webhook list-event` | List webhook events |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery webhook -h`)

```text
Manage webhooks

Usage:
  qovery webhook [flags]
  qovery webhook [command]

Available Commands:
  list        List webhooks
  list-event  List webhook events

Flags:
  -h, --help   help for webhook

Global Flags:
      --verbose   Verbose output

Use "qovery webhook [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery webhook` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
