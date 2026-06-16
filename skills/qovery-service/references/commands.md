# `qovery service` — full command reference

Verbatim `-h` output for `qovery service` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery service`

```text
Manage services

Usage:
  qovery service [flags]
  qovery service [command]

Available Commands:
  deploy      Deploy a service (application, container, database, job, or helm)
  list        List services

Flags:
  -h, --help   help for service

Global Flags:
      --verbose   Verbose output

Use "qovery service [command] --help" for more information about a command.
```

### `qovery service deploy`

```text
Deploy a service by automatically detecting its type.
This command works with applications, containers, databases, jobs (cronjobs and lifecycle), and helm charts.

The --version parameter accepts:
  - Git commit IDs (for applications, git-based jobs, git-based helms)
  - Container image tags (for containers, image-based jobs)
  - Helm chart versions (for helm repository charts)

For helm charts, you can also specify:
  - --values-override-version: Git commit ID for helm values override

Examples:
  qovery service deploy -n my-app --version abc123
  qovery service deploy -n my-container --version v1.2.3
  qovery service deploy -n my-database
  qovery service deploy -n my-helm-repo --version 1.2.3
  qovery service deploy -n my-helm-git --version abc123
  qovery service deploy -n my-helm --version 1.2.3 --values-override-version def456
  qovery service deploy --services "service1,service2,service3"

Usage:
  qovery service deploy [flags]

Flags:
      --environment string               Environment Name
  -h, --help                             help for deploy
      --organization string              Organization Name
      --project string                   Project Name
  -n, --service string                   Service Name
      --services string                  Service Names (comma separated) Example: --services "svc1,svc2,svc3"
      --values-override-version string   Helm values override version (git commit ID)
  -v, --version string                   Version (git commit ID, image tag, or chart version)
  -w, --watch                            Watch service status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery service list`

```text
List services

Usage:
  qovery service list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --jira                  Atlassian Jira output
      --json                  JSON output
      --markdown              Markdown output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

