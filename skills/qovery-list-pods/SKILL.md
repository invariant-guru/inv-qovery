---
name: qovery-list-pods
description: List the pods of a service with their pods via the Qovery CLI (`qovery list-pods ...`). Use this skill whenever the user wants to run `qovery list-pods` from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Read this skill's references/commands.md for its exact flags before running it.
---

# qovery list-pods

List the pods of a service with their pods

## Subcommands

None — `qovery list-pods` is a leaf command. See its flags below.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery list-pods -h`)

```text
List the pods of a service with their pods

Usage:
  qovery list-pods [flags]

Flags:
  -h, --help   help for list-pods

Global Flags:
      --verbose   Verbose output
```

## Full reference

For the exact flags, args, and help text of `qovery list-pods` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
