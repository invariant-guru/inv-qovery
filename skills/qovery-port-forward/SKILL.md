---
name: qovery-port-forward
description: Port forward a port to an application container via the Qovery CLI (`qovery port-forward ...`). Use this skill whenever the user wants to run `qovery port-forward` from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Read this skill's references/commands.md for its exact flags before running it.
---

# qovery port-forward

Port forward a port to an application container

## Subcommands

None — `qovery port-forward` is a leaf command. See its flags below.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery port-forward -h`)

```text
Port forward a port to an application container

Usage:
  qovery port-forward [flags]

Flags:
  -h, --help           help for port-forward
      --pod string     pod name where to forward traffic
  -p, --port strings   port that will be forwarded. Can be specified multiple time. Format "local_port:remote_port" i.e: 8080:80

Global Flags:
      --verbose   Verbose output
```

## Full reference

For the exact flags, args, and help text of `qovery port-forward` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
