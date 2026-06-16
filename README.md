# Qovery CLI Skills

A skill package for driving the [Qovery](https://www.qovery.com) command-line
interface. There is **one skill per root `qovery` command**, so an agent loads
only the slice of the CLI it needs for the task at hand.

- **Generated from** Qovery CLI `1.157.6`.
- **Source of truth:** the installed `qovery` binary. Re-run
  `tools/qovery/generate-qovery-skills.sh` to refresh after a CLI upgrade.
- Each skill bundles `references/commands.md` — the verbatim `-h` for that
  command and every subcommand — which the agent reads on demand for exact flags.

## Skills

| Skill | Purpose |
| --- | --- |
| [`qovery-api`](qovery-api/SKILL.md) | Make an authenticated HTTP request to the Qovery API. |
| [`qovery-application`](qovery-application/SKILL.md) | Manage applications |
| [`qovery-audit-log`](qovery-audit-log/SKILL.md) | Interact with audit logs |
| [`qovery-auth`](qovery-auth/SKILL.md) | Log in to Qovery |
| [`qovery-cluster`](qovery-cluster/SKILL.md) | Manage clusters |
| [`qovery-completion`](qovery-completion/SKILL.md) | Generate the autocompletion script for qovery for the specified shell. |
| [`qovery-console`](qovery-console/SKILL.md) | Opens the application in Qovery Console in your browser |
| [`qovery-container`](qovery-container/SKILL.md) | Manage containers |
| [`qovery-context`](qovery-context/SKILL.md) | Manage CLI context |
| [`qovery-cronjob`](qovery-cronjob/SKILL.md) | Manage cronjobs |
| [`qovery-database`](qovery-database/SKILL.md) | Manage databases |
| [`qovery-demo`](qovery-demo/SKILL.md) | Try Qovery on your local machine |
| [`qovery-enterprise-connection`](qovery-enterprise-connection/SKILL.md) | Manage enterprise connections |
| [`qovery-env`](qovery-env/SKILL.md) | Manage Environment Variables and Secrets |
| [`qovery-environment`](qovery-environment/SKILL.md) | Manage environments |
| [`qovery-helm`](qovery-helm/SKILL.md) | Manage helms |
| [`qovery-lifecycle`](qovery-lifecycle/SKILL.md) | Manage lifecycle jobs |
| [`qovery-list-commands`](qovery-list-commands/SKILL.md) | List all available commands with descriptions, aliases, args, and flags |
| [`qovery-list-pods`](qovery-list-pods/SKILL.md) | List the pods of a service with their pods |
| [`qovery-log`](qovery-log/SKILL.md) | Print your application logs |
| [`qovery-port-forward`](qovery-port-forward/SKILL.md) | Port forward a port to an application container |
| [`qovery-project`](qovery-project/SKILL.md) | Manage Project |
| [`qovery-service`](qovery-service/SKILL.md) | Manage services |
| [`qovery-shell`](qovery-shell/SKILL.md) | Connect to an application container |
| [`qovery-status`](qovery-status/SKILL.md) | Print the status of your application |
| [`qovery-terraform`](qovery-terraform/SKILL.md) | Manage terraform services |
| [`qovery-token`](qovery-token/SKILL.md) | Generate an API token |
| [`qovery-upgrade`](qovery-upgrade/SKILL.md) | UPGRADE performs an upgrade of the binary. For example: |
| [`qovery-version`](qovery-version/SKILL.md) | Print installed version of the Qovery CLI |
| [`qovery-webhook`](qovery-webhook/SKILL.md) | Manage webhooks |

## Agent & instruction

| Type | Name | Description |
| --- | --- | --- |
| Agent | [`qovery-agent`](agents/qovery-agent.md) | Drives the CLI. Read-only by default; confirms mutating commands; **refuses destructive commands unless explicitly authorized.** |
| Instruction | [`qovery-cli`](instructions/qovery-cli.md) | Embedded index of every skill + the agent, with the safety contract. |

## Safety

> **Every Qovery CLI command can be extremely harmful.** Treat the CLI as
> production access — commands can take down services, wipe databases, or destroy
> entire environments and clusters with their data.

The agent and instruction classify every command into three tiers:

| Tier | Examples | Behavior |
| --- | --- | --- |
| 🟢 Safe / read-only | `list`, `status`, `log`, `console`, `version` | Run freely. |
| 🟡 Mutating | `deploy`, `redeploy`, `stop`, `cancel`, `update`, env/secret set | Only on clear user intent; confirm + prefer `--watch`. |
| 🔴 Destructive | `delete`, `demo destroy`, `cluster delete`, token revoke, `api` DELETE | **Blocked unless the user explicitly authorizes the exact action on the exact resource.** |

Vague phrasing ("clean up", "get rid of", "reset") is never authorization to
delete. See [`agents/qovery-agent.md`](agents/qovery-agent.md) for the full contract.

## Conventions every skill shares

- Authenticate with `qovery auth`, or export `QOVERY_CLI_ACCESS_TOKEN` (from
  `qovery token`) for non-interactive use.
- Resource selectors (`--organization`, `--project`, `--environment`,
  `--application`, …) take **names**; omit them to use the current
  `qovery context`.
- `-w, --watch` blocks a mutating command until it completes; `--verbose` is a
  global debug flag.

## Install

```bash
invariant install qovery
```

Add a scope (`@your-handle/qovery`) once the package is published under one.

## License

MIT
