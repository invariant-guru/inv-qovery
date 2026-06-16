---
name: qovery-demo
description: Try Qovery on your local machine via the Qovery CLI (`qovery demo ...`). Use this skill whenever the user wants to operate on Qovery demo resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: destroy, up. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery demo

Try Qovery on your local machine

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery demo destroy` | Remove k3s cluster with Qovery installed on your local machine |
| `qovery demo up` | Create a k3s kubernetes cluster with Qovery installed on your local machine |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery demo -h`)

```text
Try Qovery on your local machine

Usage:
  qovery demo [flags]
  qovery demo [command]

Available Commands:
  destroy     Remove k3s cluster with Qovery installed on your local machine
  up          Create a k3s kubernetes cluster with Qovery installed on your local machine

Flags:
  -h, --help   help for demo

Global Flags:
      --verbose   Verbose output

Use "qovery demo [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery demo` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
