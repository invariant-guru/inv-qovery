# `qovery cronjob` — full command reference

Verbatim `-h` output for `qovery cronjob` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery cronjob`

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

### `qovery cronjob cancel`

```text
Cancel a cronjob deployment

Usage:
  qovery cronjob cancel [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for cancel
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cancel until it's done or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob clone`

```text
Clone a cronjob

Usage:
  qovery cronjob clone [flags]

Flags:
  -n, --cronjob string               Cronjob Name
      --environment string           Environment Name
  -h, --help                         help for clone
      --organization string          Organization Name
      --project string               Project Name
      --target-cronjob-name string   Target Cronjob Name
      --target-environment string    Target Environment Name
      --target-project string        Target Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob delete`

```text
Delete a cronjob

Usage:
  qovery cronjob delete [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --cronjobs string       Cronjob Names (comma separated) (ex: --cronjobs "cron1,cron2")
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cronjob status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob deploy`

```text
Deploy a cronjob

Usage:
  qovery cronjob deploy [flags]

Flags:
  -c, --commit-id string      Cronjob Commit ID
  -n, --cronjob string        Cronjob Name
      --cronjobs string       Cronjob Names (comma separated) (ex: --cronjobs "cron1,cron2")
      --environment string    Environment Name
  -h, --help                  help for deploy
      --organization string   Organization Name
      --project string        Project Name
  -t, --tag string            Cronjob Tag
  -w, --watch                 Watch cronjob status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob env`

```text
Manage cronjob environment variables and secrets

Usage:
  qovery cronjob env [flags]
  qovery cronjob env [command]

Available Commands:
  alias       Manage cronjob environment variable and secret aliases
  create      Create cronjob environment variable or secret
  delete      Delete cronjob environment variable or secret
  list        List cronjob environment variables
  override    Manage cronjob environment variable and secret overrides
  update      Update cronjob environment variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery cronjob env [command] --help" for more information about a command.
```

#### `qovery cronjob env alias`

```text
Manage cronjob environment variable and secret aliases

Usage:
  qovery cronjob env alias [flags]
  qovery cronjob env alias [command]

Available Commands:
  create      Create cronjob environment variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery cronjob env alias [command] --help" for more information about a command.
```

##### `qovery cronjob env alias create`

```text
Create cronjob environment variable or secret alias

Usage:
  qovery cronjob env alias create [flags]

Flags:
      --alias string          Environment variable or secret alias
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|JOB> (default "JOB")

Global Flags:
      --verbose   Verbose output
```

#### `qovery cronjob env create`

```text
Create cronjob environment variable or secret

Usage:
  qovery cronjob env create [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this env var <PROJECT|ENVIRONMENT|JOB> (default "JOB")
      --secret                This environment variable is a secret
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery cronjob env delete`

```text
Delete cronjob environment variable or secret

Usage:
  qovery cronjob env delete [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for delete
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery cronjob env list`

```text
List cronjob environment variables

Usage:
  qovery cronjob env list [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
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

#### `qovery cronjob env override`

```text
Manage cronjob environment variable and secret overrides

Usage:
  qovery cronjob env override [flags]
  qovery cronjob env override [command]

Available Commands:
  create      Override cronjob environment variable or secret

Flags:
  -h, --help   help for override

Global Flags:
      --verbose   Verbose output

Use "qovery cronjob env override [command] --help" for more information about a command.
```

##### `qovery cronjob env override create`

```text
Override cronjob environment variable or secret

Usage:
  qovery cronjob env override create [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|JOB> (default "JOB")
      --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery cronjob env update`

```text
Update cronjob environment variable or secret

Usage:
  qovery cronjob env update [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for update
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob list`

```text
List cronjobs

Usage:
  qovery cronjob list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob redeploy`

```text
Redeploy a cronjob

Usage:
  qovery cronjob redeploy [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for redeploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cronjob status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob stop`

```text
Stop a cronjob

Usage:
  qovery cronjob stop [flags]

Flags:
  -n, --cronjob string        Cronjob Name
      --cronjobs string       Cronjob Names (comma separated) (ex: --cronjobs "cron1,cron2")
      --environment string    Environment Name
  -h, --help                  help for stop
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cronjob status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cronjob update`

```text
Update a cronjob

Usage:
  qovery cronjob update [flags]

Flags:
  -b, --branch string         Cronjob Branch
  -n, --cronjob string        Cronjob Name
      --environment string    Environment Name
  -h, --help                  help for update
      --image-name string     Cronjob Image Name
      --organization string   Organization Name
      --project string        Project Name
  -t, --tag string            Cronjob Tag

Global Flags:
      --verbose   Verbose output
```

