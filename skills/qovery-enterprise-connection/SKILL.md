---
name: qovery-enterprise-connection
description: Manage enterprise connections via the Qovery CLI (`qovery enterprise-connection ...`). Use this skill whenever the user wants to operate on Qovery enterprise-connection resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: get, group-mappings, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery enterprise-connection

Manage enterprise connections

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery enterprise-connection get` | Get enterprise connection information |
| `qovery enterprise-connection group-mappings` | Manage enterprise connection group mappings |
| `qovery enterprise-connection update` | Update enterprise connection information |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery enterprise-connection -h`)

```text
Manage enterprise connections

Usage:
  qovery enterprise-connection [flags]
  qovery enterprise-connection [command]

Available Commands:
  get            Get enterprise connection information
  group-mappings Manage enterprise connection group mappings
  update         Update enterprise connection information

Flags:
  -h, --help   help for enterprise-connection

Global Flags:
      --verbose   Verbose output

Use "qovery enterprise-connection [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery enterprise-connection` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
