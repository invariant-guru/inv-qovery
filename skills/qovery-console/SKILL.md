---
name: qovery-console
description: Opens the application in Qovery Console in your browser via the Qovery CLI (`qovery console ...`). Use this skill whenever the user wants to run `qovery console` from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Read this skill's references/commands.md for its exact flags before running it.
---

# qovery console

Opens the application in Qovery Console in your browser

## Subcommands

None — `qovery console` is a leaf command. See its flags below.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery console -h`)

```text
Opens the application in Qovery Console in your browser

Usage:
  qovery console [flags]

Flags:
  -h, --help   help for console

Global Flags:
      --verbose   Verbose output
```

## Full reference

For the exact flags, args, and help text of `qovery console` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
