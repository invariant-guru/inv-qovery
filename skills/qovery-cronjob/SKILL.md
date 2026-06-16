---
name: qovery-cronjob
description: Manage cronjobs via the Qovery CLI (`qovery cronjob ...`). Use this skill whenever the user wants to operate on Qovery cronjob resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: cancel, clone, delete, deploy, env, list, redeploy, stop, update. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery cronjob

Manage cronjobs

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery cronjob cancel` | Cancel a cronjob deployment |
| `qovery cronjob clone` | Clone a cronjob |
| `qovery cronjob delete` | Delete a cronjob |
| `qovery cronjob deploy` | Deploy a cronjob |
| `qovery cronjob env` | Manage cronjob environment variables and secrets |
| `qovery cronjob list` | List cronjobs |
| `qovery cronjob redeploy` | Redeploy a cronjob |
| `qovery cronjob stop` | Stop a cronjob |
| `qovery cronjob update` | Update a cronjob |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery cronjob -h`)

```text
Manage cronjobs

Usage:
  qovery cronjob [flags]
  qovery cronjob [command]

Available Commands:
  cancel      Cancel a cronjob deployment
  clone       Clone a cronjob
  delete      Delete a cronjob
  deploy      Deploy a cronjob
  env         Manage cronjob environment variables and secrets
  list        List cronjobs
  redeploy    Redeploy a cronjob
  stop        Stop a cronjob
  update      Update a cronjob

Flags:
  -h, --help   help for cronjob

Global Flags:
      --verbose   Verbose output

Use "qovery cronjob [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery cronjob` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
