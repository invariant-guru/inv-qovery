# Qovery CLI

Drive the [Qovery](https://www.qovery.com) platform from the terminal via the
`qovery` CLI. There is **one skill per root `qovery` command**, so load only the
slice you need. For hands-on operation with safety gating, activate the
**`qovery-agent`** agent.

## This Package Contains

| Item | Type | When to use |
|------|------|-------------|
| `qovery-cli` | Instruction | You're reading it. Index + safety contract, embedded in context. |
| `qovery-agent` | Agent | Activate to operate the CLI safely (read-only by default, refuses destructive commands). |
| `qovery-api` | Skill | Make an authenticated HTTP request to the Qovery API. |
| `qovery-application` | Skill | Manage applications. |
| `qovery-audit-log` | Skill | Interact with audit logs. |
| `qovery-auth` | Skill | Log in to Qovery. |
| `qovery-cluster` | Skill | Manage clusters. |
| `qovery-completion` | Skill | Generate the shell autocompletion script. |
| `qovery-console` | Skill | Open a service in the Qovery Console in your browser. |
| `qovery-container` | Skill | Manage containers. |
| `qovery-context` | Skill | Manage the CLI context (current org/project/environment). |
| `qovery-cronjob` | Skill | Manage cronjobs. |
| `qovery-database` | Skill | Manage databases. |
| `qovery-demo` | Skill | Try Qovery on a local k3s cluster. |
| `qovery-enterprise-connection` | Skill | Manage enterprise connections. |
| `qovery-env` | Skill | Manage environment variables and secrets. |
| `qovery-environment` | Skill | Manage environments. |
| `qovery-helm` | Skill | Manage helm services. |
| `qovery-lifecycle` | Skill | Manage lifecycle jobs. |
| `qovery-list-commands` | Skill | List all commands with descriptions, aliases, args, flags. |
| `qovery-list-pods` | Skill | List the pods of a service. |
| `qovery-log` | Skill | Print application logs. |
| `qovery-port-forward` | Skill | Port-forward a local port to an application container. |
| `qovery-project` | Skill | Manage projects. |
| `qovery-service` | Skill | Manage services (app, container, database, job, helm). |
| `qovery-shell` | Skill | Open a shell into an application container. |
| `qovery-status` | Skill | Print the status of a service. |
| `qovery-terraform` | Skill | Manage terraform services. |
| `qovery-token` | Skill | Generate an API token. |
| `qovery-upgrade` | Skill | Upgrade the Qovery CLI binary. |
| `qovery-version` | Skill | Print the installed CLI version. |
| `qovery-webhook` | Skill | Manage webhooks. |

> **Partial installs:** Some items above may not be present in your `.claude`
> folder. Invariant lets users install only a subset of a package. Use what's
> available and refer to the table to understand what each item does.

## Auth & context

```bash
qovery auth                       # interactive login
export QOVERY_CLI_ACCESS_TOKEN=…  # non-interactive / CI (from `qovery token`)
qovery context                    # inspect/set current org/project/environment
```

Resource selectors (`--organization`, `--project`, `--environment`,
`--application`, …) take **names**; omit them to use the current context. Add
`--verbose` to debug, `-w/--watch` to block a mutating command until it finishes.

## Safety contract — read before running anything

> **Every Qovery CLI command can be extremely harmful.** Treat the CLI as
> production access: commands can take down services, wipe databases, or destroy
> whole environments and clusters with their data.

Classify each command before running it:

| Tier | Examples | Behavior |
|------|----------|----------|
| 🟢 **Safe / read-only** | `list`, `status`, `log`, `list-pods`, `console`, `context` (read), `version`, `api` GET | Run freely. |
| 🟡 **Mutating** | `deploy`, `redeploy`, `restart`, `stop`, `cancel`, `update`, `create`, `clone`, env/secret **set**, `context set`, `token`, `port-forward`, `shell` | Only on clear user intent. State the command + target, prefer `--watch`, then run. `stop`/`cancel` = downtime. |
| 🔴 **Destructive — BLOCKED by default** | `delete` (application/container/cronjob/database/environment/helm/lifecycle/terraform), `demo destroy`, `cluster delete`, deleting vars/secrets, revoking a token, `api` DELETE | **Never run unless the user explicitly authorizes it.** |

**The rule:** Never run a `delete` / `remove` / `destroy` command — or anything
that irreversibly loses data or resources — unless the user **explicitly stated
the destructive verb on the specific resource** (e.g. "delete the `staging`
environment"). Vague phrasing ("clean up", "get rid of", "reset") is **not**
authorization — ask instead. Even when authorized, echo the exact command, name
the blast radius, confirm, and never add `--force` on your own initiative.

## Examples

```bash
# 🟢 safe — list apps in an environment
qovery application list --environment prod

# 🟡 mutating — deploy after confirming intent
qovery application deploy --application api --watch

# 🔴 destructive — only after the user explicitly says "delete X"
# DESTRUCTIVE: permanently deletes environment 'staging' and all its services + data.
qovery environment delete --environment staging
```

Before constructing any command you haven't run, read the relevant skill's
`references/commands.md` for exact flags.

## Checklist

- [ ] Authenticated (`qovery auth` or `QOVERY_CLI_ACCESS_TOKEN`) and scope set
      via `qovery context`.
- [ ] Loaded the skill for the target command and read its `references/commands.md`.
- [ ] Classified the command 🟢 / 🟡 / 🔴.
- [ ] For 🟡: stated command + target, used `--watch` for mutations.
- [ ] For 🔴: refused unless explicitly authorized; echoed blast radius + confirmed.
- [ ] Did not guess missing selectors or add `--force` unprompted.

For safety-gated, hands-on operation, activate the **`qovery-agent`** agent.
