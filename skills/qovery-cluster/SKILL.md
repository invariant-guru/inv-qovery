---
name: qovery-cluster
description: Manage clusters via the Qovery CLI (`qovery cluster ...`). Use this skill whenever the user wants to operate on Qovery cluster resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: debug-pod, deploy, get-token, install, kubeconfig, list, list-nodes, lock, locked, stop, unlock, upgrade. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery cluster

Manage clusters

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery cluster debug-pod` | Launch a debug pod and attach to it |
| `qovery cluster deploy` | Deploy a cluster |
| `qovery cluster get-token` | Get token for a cluster ID |
| `qovery cluster install` | Install Qovery on your cluster. |
| `qovery cluster kubeconfig` | Retrieve kubeconfig with a cluster ID |
| `qovery cluster list` | List clusters |
| `qovery cluster list-nodes` | List cluster nodes |
| `qovery cluster lock` | Lock a cluster |
| `qovery cluster locked` | List locked clusters |
| `qovery cluster stop` | Stop a cluster |
| `qovery cluster unlock` | Unlock a cluster |
| `qovery cluster upgrade` | Upgrade a cluster to next kubernetes version available for the cluster |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery cluster -h`)

```text
Manage clusters

Usage:
  qovery cluster [flags]
  qovery cluster [command]

Available Commands:
  debug-pod   Launch a debug pod and attach to it
  deploy      Deploy a cluster
  get-token   Get token for a cluster ID
  install     Install Qovery on your cluster.
  kubeconfig  Retrieve kubeconfig with a cluster ID
  list        List clusters
  list-nodes  List cluster nodes
  lock        Lock a cluster
  locked      List locked clusters
  stop        Stop a cluster
  unlock      Unlock a cluster
  upgrade     Upgrade a cluster to next kubernetes version available for the cluster

Flags:
  -h, --help   help for cluster

Global Flags:
      --verbose   Verbose output

Use "qovery cluster [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery cluster` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
