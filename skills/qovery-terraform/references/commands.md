# `qovery terraform` — full command reference

Verbatim `-h` output for `qovery terraform` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery terraform`

```text
Manage terraform services

Usage:
  qovery terraform [flags]
  qovery terraform [command]

Available Commands:
  delete         Delete terraform resources
  force-unlock   Force unlock terraform state file
  list           List terraform services
  migrate-state  Migrate terraform state to new backend
  plan           Run terraform plan (dry-run)
  plan-and-apply Deploy terraform (plan and apply)
  setup-backend  Generate a Terraform backend configuration file that can be used to access your tf-state

Flags:
  -h, --help   help for terraform

Global Flags:
      --verbose   Verbose output

Use "qovery terraform [command] --help" for more information about a command.
```

### `qovery terraform delete`

```text
Delete terraform resources and remove from Qovery.

By default, this will execute 'terraform destroy' to delete all resources
managed by this terraform service, then remove the service from Qovery.

Use --skip-destroy to keep the infrastructure resources but remove the
Qovery configuration. This is useful when you want to manage the resources
outside of Qovery or import them into another system.

Use --resources-only to delete the infrastructure resources but keep the
Qovery configuration. This is useful when you want to clean up resources
while keeping the terraform service definition in Qovery.

Usage:
  qovery terraform delete [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
      --resources-only        Delete resources only (keep Qovery configuration)
      --skip-destroy          Skip terraform destroy (keep resources, only remove from Qovery)
  -n, --terraform string      Terraform Name
      --terraforms string     Terraform Names (comma separated) Example: --terraforms "tf1,tf2,tf3"
  -w, --watch                 Watch terraform status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery terraform force-unlock`

```text
Force unlock terraform state file when it's stuck.

This command will execute 'terraform force-unlock' on the specified terraform service(s).
Use this when a state lock is preventing operations and you're certain no other
operations are running.

Usage:
  qovery terraform force-unlock [flags]

Flags:
  -c, --commit-id string      Git Commit ID (optional, defaults to deployed commit)
      --environment string    Environment Name
  -h, --help                  help for force-unlock
      --organization string   Organization Name
      --project string        Project Name
  -n, --terraform string      Terraform Name
      --terraforms string     Terraform Names (comma separated) Example: --terraforms "tf1,tf2,tf3"
  -w, --watch                 Watch terraform status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery terraform list`

```text
List terraform services

Usage:
  qovery terraform list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery terraform migrate-state`

```text
Migrate terraform state to a new backend configuration.

This command will execute 'terraform init -migrate-state' on the specified
terraform service(s). Use this when changing backend configuration (e.g.,
moving from local state to S3, or changing S3 bucket).

Make sure to update your terraform backend configuration before running
this command.

Usage:
  qovery terraform migrate-state [flags]

Flags:
  -c, --commit-id string      Git Commit ID (optional, defaults to deployed commit)
      --environment string    Environment Name
  -h, --help                  help for migrate-state
      --organization string   Organization Name
      --project string        Project Name
  -n, --terraform string      Terraform Name
      --terraforms string     Terraform Names (comma separated) Example: --terraforms "tf1,tf2,tf3"
  -w, --watch                 Watch terraform status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery terraform plan`

```text
Run terraform plan (dry-run)

Usage:
  qovery terraform plan [flags]

Flags:
  -c, --commit-id string      Git Commit ID (optional, defaults to deployed commit)
      --environment string    Environment Name
  -h, --help                  help for plan
      --organization string   Organization Name
      --project string        Project Name
  -n, --terraform string      Terraform Name
      --terraforms string     Terraform Names (comma separated) Example: --terraforms "tf1,tf2,tf3"
  -w, --watch                 Watch terraform status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery terraform plan-and-apply`

```text
Deploy terraform (plan and apply)

Usage:
  qovery terraform plan-and-apply [flags]

Flags:
  -c, --commit-id string      Git Commit ID (optional, defaults to deployed commit)
      --environment string    Environment Name
  -h, --help                  help for plan-and-apply
      --organization string   Organization Name
      --project string        Project Name
  -n, --terraform string      Terraform Name
      --terraforms string     Terraform Names (comma separated) Example: --terraforms "tf1,tf2,tf3"
  -w, --watch                 Watch terraform status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery terraform setup-backend`

```text
Generate a Terraform backend configuration file that can be used to access your tf-state

Usage:
  qovery terraform setup-backend [flags]

Flags:
  -h, --help               help for setup-backend
  -t, --terraform string   Terraform UUID. If not provided, the CLI will use the service context

Global Flags:
      --verbose   Verbose output
```

