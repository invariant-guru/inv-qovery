---
name: qovery-audit-log
description: Interact with audit logs via the Qovery CLI (`qovery audit-log ...`). Use this skill whenever the user wants to operate on Qovery audit-log resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: export. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery audit-log

Interact with audit logs

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery audit-log export` | Export audit logs |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery audit-log -h`)

```text
Interact with audit logs

Usage:
  qovery audit-log [flags]
  qovery audit-log [command]

Available Commands:
  export      Export audit logs

Flags:
  -h, --help   help for audit-log

Global Flags:
      --verbose   Verbose output

Use "qovery audit-log [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery audit-log` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
