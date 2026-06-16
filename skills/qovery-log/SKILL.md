---
name: qovery-log
description: Print your application logs via the Qovery CLI (`qovery log ...`). Use this skill whenever the user wants to run `qovery log` from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Read this skill's references/commands.md for its exact flags before running it.
---

# qovery log

Print your application logs

## Subcommands

None — `qovery log` is a leaf command. See its flags below.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery log -h`)

```text
Print your application logs

Usage:
  qovery log [flags]

Flags:
  -a, --application string    Application Name
  -n, --container string      Container Name
  -d, --database string       Database Name
      --environment string    Environment Name
  -h, --help                  help for log
  -j, --job string            Job Name
      --organization string   Organization Name
      --project string        Project Name
  -r, --raw                   display logs in raw format (json)

Global Flags:
      --verbose   Verbose output
```

## Full reference

For the exact flags, args, and help text of `qovery log` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
