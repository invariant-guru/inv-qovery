---
name: qovery-shell
description: Connect to an application container via the Qovery CLI (`qovery shell ...`). Use this skill whenever the user wants to run `qovery shell` from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Read this skill's references/commands.md for its exact flags before running it.
---

# qovery shell

Connect to an application container

## Subcommands

None — `qovery shell` is a leaf command. See its flags below.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery shell -h`)

```text
Connect to an application container

Usage:
  qovery shell [flags]

Examples:
qovery shell
qovery shell <qovery_console_service_url>
qovery shell --organization <organization_name> --project <project_name> --environment <environment_name> --service <service_name>
qovery shell --organization <organization_name> --project <project_name> --environment <environment_name> --service <service_name> --pod <pod_name> --container <container_name> --command <command>

Flags:
  -c, --command strings       command to launch inside the pod (default [sh])
      --container string      container name inside the pod
      --environment string    Environment Name
  -h, --help                  help for shell
      --organization string   Organization Name
  -p, --pod string            pod name where to exec into
      --project string        Project Name
      --service string        Service Name

Global Flags:
      --verbose   Verbose output
```

## Full reference

For the exact flags, args, and help text of `qovery shell` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
