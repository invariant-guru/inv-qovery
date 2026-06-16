# `qovery helm` — full command reference

Verbatim `-h` output for `qovery helm` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery helm`

```text
Manage helms

Usage:
  qovery helm [flags]
  qovery helm [command]

Available Commands:
  cancel      Cancel a helm deployment
  clone       Clone a helm
  delete      Delete a helm
  deploy      Deploy a helm
  domain      Manage helm domains
  env         Manage helm environment variables and secrets
  list        List helms
  redeploy    Redeploy a helm
  stop        Stop a helm
  update      Update a helm

Flags:
  -h, --help   help for helm

Global Flags:
      --verbose   Verbose output

Use "qovery helm [command] --help" for more information about a command.
```

### `qovery helm cancel`

```text
Cancel a helm deployment

Usage:
  qovery helm cancel [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           Helm Name
  -h, --help                  help for cancel
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cancel until it's done or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery helm clone`

```text
Clone a helm

Usage:
  qovery helm clone [flags]

Flags:
      --environment string          Environment Name
  -n, --helm string                 Helm Name
  -h, --help                        help for clone
      --organization string         Organization Name
      --project string              Project Name
      --target-environment string   Target Environment Name
      --target-helm-name string     Target Helm Name
      --target-project string       Target Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery helm delete`

```text
Delete a helm

Usage:
  qovery helm delete [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           Helm Name
      --helms string          Helm Names (comma separated) (ex: --helms "helm1,helm2")
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch helm status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery helm deploy`

```text
Deploy a helm

Usage:
  qovery helm deploy [flags]

Flags:
      --chart_git_commit_id string             helm chart git commit id
      --chart_version string                   helm chart version
      --environment string                     Environment Name
  -n, --helm string                            helm Name
      --helms string                           helm Names (comma separated) (ex: --helms "helm1,helm2")
  -h, --help                                   help for deploy
      --organization string                    Organization Name
      --project string                         Project Name
      --values_override_git_commit_id string   helm values override git commit id
  -w, --watch                                  Watch helm status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery helm domain`

```text
Manage helm domains

Usage:
  qovery helm domain [flags]
  qovery helm domain [command]

Available Commands:
  create      Create helm custom domain
  delete      Delete helm custom domain
  edit        Edit helm custom domain
  list        List helm domains

Flags:
  -h, --help   help for domain

Global Flags:
      --verbose   Verbose output

Use "qovery helm domain [command] --help" for more information about a command.
```

#### `qovery helm domain create`

```text
Create helm custom domain

Usage:
  qovery helm domain create [flags]

Flags:
      --do-not-generate-certificate   Do Not Generate Certificate
      --domain string                 Custom Domain <subdomain.domain.tld>
      --environment string            Environment Name
  -n, --helm string                   helm Name
  -h, --help                          help for create
      --is-behind-a-cdn               Custom Domain is behind a CDN
      --organization string           Organization Name
      --project string                Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm domain delete`

```text
Delete helm custom domain

Usage:
  qovery helm domain delete [flags]

Flags:
      --domain string         Custom Domain <subdomain.domain.tld>
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm domain edit`

```text
Edit helm custom domain

Usage:
  qovery helm domain edit [flags]

Flags:
      --do-not-generate-certificate   Do Not Generate Certificate
      --domain string                 Custom Domain <subdomain.domain.tld>
      --environment string            Environment Name
  -n, --helm string                   helm Name
  -h, --help                          help for edit
      --is-behind-a-cdn               Custom Domain is behind a CDN
      --organization string           Organization Name
      --project string                Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm domain list`

```text
List helm domains

Usage:
  qovery helm domain list [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery helm env`

```text
Manage helm environment variables and secrets

Usage:
  qovery helm env [flags]
  qovery helm env [command]

Available Commands:
  alias       Manage helm environment variable and secret aliases
  create      Create helm environment variable or secret
  delete      Delete helm environment variable or secret
  list        List helm environment variables
  override    Manage helm environment variable and secret overrides
  update      Update helm environment variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery helm env [command] --help" for more information about a command.
```

#### `qovery helm env alias`

```text
Manage helm environment variable and secret aliases

Usage:
  qovery helm env alias [flags]
  qovery helm env alias [command]

Available Commands:
  create      Create helm environment variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery helm env alias [command] --help" for more information about a command.
```

##### `qovery helm env alias create`

```text
Create helm environment variable or secret alias

Usage:
  qovery helm env alias create [flags]

Flags:
      --alias string          Environment variable or secret alias
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|HELM> (default "HELM")

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm env create`

```text
Create helm environment variable or secret

Usage:
  qovery helm env create [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this env var <PROJECT|ENVIRONMENT|HELM> (default "HELM")
      --secret                This environment variable is a secret
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm env delete`

```text
Delete helm environment variable or secret

Usage:
  qovery helm env delete [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for delete
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm env list`

```text
List helm environment variables

Usage:
  qovery helm env list [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --pretty-print          Pretty print output
      --project string        Project Name
      --show-values           Show env var values
      --sort                  Sort environment variables by key

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm env override`

```text
Manage helm environment variable and secret overrides

Usage:
  qovery helm env override [flags]
  qovery helm env override [command]

Available Commands:
  create      Override helm environment variable or secret

Flags:
  -h, --help   help for override

Global Flags:
      --verbose   Verbose output

Use "qovery helm env override [command] --help" for more information about a command.
```

##### `qovery helm env override create`

```text
Override helm environment variable or secret

Usage:
  qovery helm env override create [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|HELM> (default "HELM")
      --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery helm env update`

```text
Update helm environment variable or secret

Usage:
  qovery helm env update [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           helm Name
  -h, --help                  help for update
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery helm list`

```text
List helms

Usage:
  qovery helm list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery helm redeploy`

```text
Redeploy a helm

Usage:
  qovery helm redeploy [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           Helm Name
  -h, --help                  help for redeploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch helm status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery helm stop`

```text
Stop a helm

Usage:
  qovery helm stop [flags]

Flags:
      --environment string    Environment Name
  -n, --helm string           Helm Name
      --helms string          Helm Names (comma separated) (ex: --helms "helm1,helm2")
  -h, --help                  help for stop
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch helm status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery helm update`

```text
Update a helm

Usage:
  qovery helm update [flags]

Flags:
      --chart_git_commit_branch string             helm chart version
      --chart_name string                          helm chart name
      --chart_version string                       helm chart version
      --environment string                         Environment Name
  -n, --helm string                                helm Name
  -h, --help                                       help for update
      --organization string                        Organization Name
      --project string                             Project Name
      --values_override_git_commit_branch string   helm chart version

Global Flags:
      --verbose   Verbose output
```

