# `qovery lifecycle` — full command reference

Verbatim `-h` output for `qovery lifecycle` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery lifecycle`

```text
Manage lifecycle jobs

Usage:
  qovery lifecycle [flags]
  qovery lifecycle [command]

Available Commands:
  cancel      Cancel a lifecycle deployment
  clone       Clone a lifecycle job
  delete      Delete a lifecycle job
  deploy      Deploy a lifecycle job
  env         Manage lifecycle environment variables and secrets
  list        List lifecycle jobs
  redeploy    Redeploy a lifecycle job
  stop        Stop a lifecycle job
  update      Update a lifecycle

Flags:
  -h, --help   help for lifecycle

Global Flags:
      --verbose   Verbose output

Use "qovery lifecycle [command] --help" for more information about a command.
```

### `qovery lifecycle cancel`

```text
Cancel a lifecycle deployment

Usage:
  qovery lifecycle cancel [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for cancel
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cancel until it's done or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle clone`

```text
Clone a lifecycle job

Usage:
  qovery lifecycle clone [flags]

Flags:
      --environment string             Environment Name
  -h, --help                           help for clone
  -n, --lifecycle string               Lifecycle Name
      --organization string            Organization Name
      --project string                 Project Name
      --target-environment string      Target Environment Name
      --target-lifecycle-name string   Target Lifecycle Name
      --target-project string          Target Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle delete`

```text
Delete a lifecycle job

Usage:
  qovery lifecycle delete [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for delete
  -n, --lifecycle string      Lifecycle Job Name
      --lifecycles string     Lifecycle Job Names (comma separated) (ex: --lifecycles "lifecycle1,lifecycle2")
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch lifecycle job status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle deploy`

```text
Deploy a lifecycle job

Usage:
  qovery lifecycle deploy [flags]

Flags:
  -c, --commit-id string      Lifecycle Commit ID
      --environment string    Environment Name
  -h, --help                  help for deploy
  -n, --lifecycle string      Lifecycle Job Name
      --lifecycles string     Lifecycle Job Names
      --organization string   Organization Name
      --project string        Project Name
  -t, --tag string            Lifecycle Tag
  -w, --watch                 Watch lifecycle status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle env`

```text
Manage lifecycle environment variables and secrets

Usage:
  qovery lifecycle env [flags]
  qovery lifecycle env [command]

Available Commands:
  alias       Manage lifecycle environment variable and secret aliases
  create      Create lifecycle environment variable or secret
  delete      Delete lifecycle environment variable or secret
  list        List lifecycle environment variables
  override    Manage lifecycle environment variable and secret overrides
  update      Update lifecycle environment variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery lifecycle env [command] --help" for more information about a command.
```

#### `qovery lifecycle env alias`

```text
Manage lifecycle environment variable and secret aliases

Usage:
  qovery lifecycle env alias [flags]
  qovery lifecycle env alias [command]

Available Commands:
  create      Create lifecycle environment variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery lifecycle env alias [command] --help" for more information about a command.
```

##### `qovery lifecycle env alias create`

```text
Create lifecycle environment variable or secret alias

Usage:
  qovery lifecycle env alias create [flags]

Flags:
      --alias string          Environment variable or secret alias
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|JOB> (default "JOB")

Global Flags:
      --verbose   Verbose output
```

#### `qovery lifecycle env create`

```text
Create lifecycle environment variable or secret

Usage:
  qovery lifecycle env create [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this env var <PROJECT|ENVIRONMENT|JOB> (default "JOB")
      --secret                This environment variable is a secret
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery lifecycle env delete`

```text
Delete lifecycle environment variable or secret

Usage:
  qovery lifecycle env delete [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for delete
  -k, --key string            Environment variable or secret key
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery lifecycle env list`

```text
List lifecycle environment variables

Usage:
  qovery lifecycle env list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --pretty-print          Pretty print output
      --project string        Project Name
      --show-values           Show env var values
      --sort                  Sort environment variables by key

Global Flags:
      --verbose   Verbose output
```

#### `qovery lifecycle env override`

```text
Manage lifecycle environment variable and secret overrides

Usage:
  qovery lifecycle env override [flags]
  qovery lifecycle env override [command]

Available Commands:
  create      Override lifecycle environment variable or secret

Flags:
  -h, --help   help for override

Global Flags:
      --verbose   Verbose output

Use "qovery lifecycle env override [command] --help" for more information about a command.
```

##### `qovery lifecycle env override create`

```text
Override lifecycle environment variable or secret

Usage:
  qovery lifecycle env override create [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|JOB> (default "JOB")
      --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery lifecycle env update`

```text
Update lifecycle environment variable or secret

Usage:
  qovery lifecycle env update [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for update
  -k, --key string            Environment variable or secret key
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle list`

```text
List lifecycle jobs

Usage:
  qovery lifecycle list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle redeploy`

```text
Redeploy a lifecycle job

Usage:
  qovery lifecycle redeploy [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for redeploy
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch lifecycle status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle stop`

```text
Stop a lifecycle job

Usage:
  qovery lifecycle stop [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for stop
  -n, --lifecycle string      Lifecycle Name
      --lifecycles string     Lifecycle Job Names (comma separated) (ex: --lifecycles "lifecycle1,lifecycle2")
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch lifecycle status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery lifecycle update`

```text
Update a lifecycle

Usage:
  qovery lifecycle update [flags]

Flags:
  -b, --branch string         Lifecycle Branch
      --environment string    Environment Name
  -h, --help                  help for update
      --image-name string     Lifecycle Image Name
  -n, --lifecycle string      Lifecycle Name
      --organization string   Organization Name
      --project string        Project Name
  -t, --tag string            Lifecycle Tag

Global Flags:
      --verbose   Verbose output
```

