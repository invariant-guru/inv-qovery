# `qovery environment` — full command reference

Verbatim `-h` output for `qovery environment` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery environment`

```text
Manage environments

Usage:
  qovery environment [flags]
  qovery environment [command]

Available Commands:
  cancel      Cancel an environment deployment
  clone       Clone an environment
  delete      Delete an environment
  deploy      Deploy an environment
  deployment  Manage environment deployments
  env         Manage environment variables and secrets
  list        List environments
  redeploy    Redeploy an environment
  stage       Manage deployment stages
  statuses    Get environment services statuses
  stop        Stop an environment
  update      Update an environment

Flags:
  -h, --help   help for environment

Global Flags:
      --verbose   Verbose output

Use "qovery environment [command] --help" for more information about a command.
```

### `qovery environment cancel`

```text
Cancel an environment deployment

Usage:
  qovery environment cancel [flags]

Flags:
      --environment string    Environment Name
  -f, --force                 Force cancel
  -h, --help                  help for cancel
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch environment status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery environment clone`

```text
Clone an environment

Usage:
  qovery environment clone [flags]

Flags:
      --apply-deployment-rule         Enable applying deployment rules on the new environment instead of having a pristine clone. Default: false
  -c, --cluster string                Cluster Name where to clone the environment
  -e, --environment string            Environment Name to clone
  -t, --environment-type string       Environment type for the new environment (DEVELOPMENT|STAGING|PRODUCTION)
  -h, --help                          help for clone
  -n, --new-environment-name string   New Environment Name
  -o, --organization string           Organization Name
  -p, --project string                Project Name
      --target-project string         Target Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery environment delete`

```text
Delete an environment

Usage:
  qovery environment delete [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch environment status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery environment deploy`

```text
Deploy an environment

Usage:
  qovery environment deploy [flags]

Flags:
      --applications string    Applications to deploy E.g. --applications app1:commit_id,app2:commit_id). If you omit the commit id, the same commit will be used
      --containers string      Containers to deploy E.g. --containers container1:image_tag,container2:image_tag). If you omit the image tag, the same image tag will be used
      --cronjobs string        Cronjobs to deploy E.g. --cronjobs cronjob1:git_commit_id,cronjob2:git_commit_id). If you omit the git commit id, the same version will be used
      --environment string     Environment Name
      --helms string           Helms to deploy E.g. --helms helm1:chart_version|git_commit_id,helm2:chart_version|git_commit_id). If you omit the chart version or git commit id, the same version will be used
  -h, --help                   help for deploy
      --lifecycles string      Lifecycle to deploy E.g. --lifecycles job1:image_tag|git_commit_id,job2:image_tag|git_commit_id). If you omit the git commit id or image tag, the same version will be used
      --organization string    Organization Name
      --project string         Project Name
      --services string        Services to deploy (JSON Format: https://api-doc.qovery.com/#tag/Environment-Actions/operation/deployAllServices)
      --skip-paused-services   Skip paused services: paused services won't be started / deployed
  -w, --watch                  Watch environment status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery environment deployment`

```text
Manage environment deployments

Usage:
  qovery environment deployment [flags]
  qovery environment deployment [command]

Available Commands:
  explain     Explain environment deployment -- give details about what happened during the deployment
  list        List environment deployments

Flags:
  -h, --help   help for deployment

Global Flags:
      --verbose   Verbose output

Use "qovery environment deployment [command] --help" for more information about a command.
```

#### `qovery environment deployment explain`

```text
Explain environment deployment -- give details about what happened during the deployment

Usage:
  qovery environment deployment explain [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for explain
      --id string             Deployment Id
      --level string          Show only: <all|stage|service|step|message> (default: all) (default "all")
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment deployment list`

```text
List environment deployments

Usage:
  qovery environment deployment list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery environment env`

```text
Manage environment variables and secrets

Usage:
  qovery environment env [flags]
  qovery environment env [command]

Available Commands:
  alias       Manage environment variable and secret aliases
  create      Create environment variable or secret
  delete      Delete environment variable or secret
  list        List environment variables
  override    Manage environment variable and secret overrides
  update      Update environment variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery environment env [command] --help" for more information about a command.
```

#### `qovery environment env alias`

```text
Manage environment variable and secret aliases

Usage:
  qovery environment env alias [flags]
  qovery environment env alias [command]

Available Commands:
  create      Create environment variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery environment env alias [command] --help" for more information about a command.
```

##### `qovery environment env alias create`

```text
Create environment variable or secret alias

Usage:
  qovery environment env alias create [flags]

Flags:
      --alias string          Environment variable or secret alias
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT> (default "ENVIRONMENT")

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment env create`

```text
Create environment variable or secret

Usage:
  qovery environment env create [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this env var <PROJECT|ENVIRONMENT> (default "ENVIRONMENT")
      --secret                This environment variable is a secret
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment env delete`

```text
Delete environment variable or secret

Usage:
  qovery environment env delete [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for delete
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment env list`

```text
List environment variables

Usage:
  qovery environment env list [flags]

Flags:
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

#### `qovery environment env override`

```text
Manage environment variable and secret overrides

Usage:
  qovery environment env override [flags]
  qovery environment env override [command]

Available Commands:
  create      Override environment variable or secret

Flags:
  -h, --help   help for override

Global Flags:
      --verbose   Verbose output

Use "qovery environment env override [command] --help" for more information about a command.
```

##### `qovery environment env override create`

```text
Override environment variable or secret

Usage:
  qovery environment env override create [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT> (default "ENVIRONMENT")
      --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment env update`

```text
Update environment variable or secret

Usage:
  qovery environment env update [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for update
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery environment list`

```text
List environments

Usage:
  qovery environment list [flags]

Flags:
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery environment redeploy`

```text
Redeploy an environment

Usage:
  qovery environment redeploy [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for redeploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch environment status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery environment stage`

```text
Manage deployment stages

Usage:
  qovery environment stage [flags]
  qovery environment stage [command]

Available Commands:
  create      Create deployment stage
  delete      Delete deployment stage
  edit        Edit deployment stage
  list        List deployment stages
  move        Move service into deployment stage
  skip        Skip service from environment-level deployments
  unskip      Unskip service from environment-level deployments

Flags:
  -h, --help   help for stage

Global Flags:
      --verbose   Verbose output

Use "qovery environment stage [command] --help" for more information about a command.
```

#### `qovery environment stage create`

```text
Create deployment stage

Usage:
  qovery environment stage create [flags]

Flags:
  -d, --description string    StageLevel Description
      --environment string    Environment Name
  -h, --help                  help for create
  -n, --name string           StageLevel Name
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment stage delete`

```text
Delete deployment stage

Usage:
  qovery environment stage delete [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for delete
  -n, --name string           StageLevel Name
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment stage edit`

```text
Edit deployment stage

Usage:
  qovery environment stage edit [flags]

Flags:
      --environment string       Environment Name
  -h, --help                     help for edit
  -n, --name string              StageLevel Name
      --new-description string   New StageLevel Description
      --new-name string          New StageLevel Name
      --organization string      Organization Name
      --project string           Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment stage list`

```text
List deployment stages

Usage:
  qovery environment stage list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment stage move`

```text
Move service into deployment stage

Usage:
  qovery environment stage move [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for move
  -n, --name string           ServiceLevel Name
      --organization string   Organization Name
      --project string        Project Name
  -s, --stage string          Target StageLevel Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment stage skip`

```text
Mark a service as skipped so it is excluded from environment-level bulk deployments while staying in its current stage. To reverse this, use 'environment stage unskip' or move the service to a different deployment stage, which automatically clears the skipped status.

Usage:
  qovery environment stage skip [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for skip
  -n, --name string           Service Name
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery environment stage unskip`

```text
Remove the skipped flag from a service so it is included again in environment-level bulk deployments.

Usage:
  qovery environment stage unskip [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for unskip
  -n, --name string           Service Name
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery environment statuses`

```text
Get environment services statuses

Usage:
  qovery environment statuses [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for statuses
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery environment stop`

```text
Stop an environment

Usage:
  qovery environment stop [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for stop
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch environment status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery environment update`

```text
Update an environment

Usage:
  qovery environment update [flags]

Flags:
  -e, --environment string    Environment Name
  -h, --help                  help for update
      --name string           New Environment Name
  -o, --organization string   Organization Name
  -p, --project string        Project Name
      --type string           Change Environment Type (DEVELOPMENT|STAGING|PRODUCTION)

Global Flags:
      --verbose   Verbose output
```

