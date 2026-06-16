# `qovery container` — full command reference

Verbatim `-h` output for `qovery container` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery container`

```text
Manage containers

Usage:
  qovery container [flags]
  qovery container [command]

Available Commands:
  cancel      Cancel a container deployment
  clone       Clone a container
  create      Create a container service
  delete      Delete a container
  deploy      Deploy a container
  domain      Manage container domains
  env         Manage container environment variables and secrets
  list        List containers
  redeploy    Redeploy a container
  registry    Manage container registries
  stop        Stop a container
  update      Update a container

Flags:
  -h, --help   help for container

Global Flags:
      --verbose   Verbose output

Use "qovery container [command] --help" for more information about a command.
```

### `qovery container cancel`

```text
Cancel a container deployment

Usage:
  qovery container cancel [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for cancel
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cancel until it's done or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery container clone`

```text
Clone a container

Usage:
  qovery container clone [flags]

Flags:
  -n, --container string               Container Name
      --environment string             Environment Name
  -h, --help                           help for clone
      --organization string            Organization Name
      --project string                 Project Name
      --target-container-name string   Target Container Name
      --target-environment string      Target Environment Name
      --target-project string          Target Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery container create`

```text
Create a container service

Usage:
  qovery container create [flags]

Flags:
  -n, --container string      Container Name
      --cpu int32             CPU in millicores (e.g. 500 = 0.5 vCPU) (default 500)
      --environment string    Environment Name
  -h, --help                  help for create
      --image-name string     Container Image Name
      --json                  JSON output
      --max-instances int32   Maximum number of running instances (default 1)
      --memory int32          Memory in MB (default 512)
      --min-instances int32   Minimum number of running instances (default 1)
      --organization string   Organization Name
  -p, --port int32            Container Port (0 = no port exposed)
      --project string        Project Name
      --registry string       Container Registry ID
  -t, --tag string            Container Image Tag

Global Flags:
      --verbose   Verbose output
```

### `qovery container delete`

```text
Delete a container

Usage:
  qovery container delete [flags]

Flags:
  -n, --container string      Container Name
      --containers string     Container Names (comma separated) (ex: --containers "container1,container2")
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch container status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery container deploy`

```text
Deploy a container

Usage:
  qovery container deploy [flags]

Flags:
  -n, --container string      Container Name
      --containers string     Container Names (comma separated) (ex: --containers "container1,container2")
      --environment string    Environment Name
  -h, --help                  help for deploy
      --organization string   Organization Name
      --project string        Project Name
  -t, --tag string            Container Tag
  -w, --watch                 Watch container status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery container domain`

```text
Manage container domains

Usage:
  qovery container domain [flags]
  qovery container domain [command]

Available Commands:
  create      Create container custom domain
  delete      Delete container custom domain
  edit        Edit container custom domain
  list        List container domains

Flags:
  -h, --help   help for domain

Global Flags:
      --verbose   Verbose output

Use "qovery container domain [command] --help" for more information about a command.
```

#### `qovery container domain create`

```text
Create container custom domain

Usage:
  qovery container domain create [flags]

Flags:
  -n, --container string              Container Name
      --do-not-generate-certificate   Do Not Generate Certificate
      --domain string                 Custom Domain <subdomain.domain.tld>
      --environment string            Environment Name
  -h, --help                          help for create
      --is-behind-a-cdn               Custom Domain is behind a CDN
      --organization string           Organization Name
      --project string                Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery container domain delete`

```text
Delete container custom domain

Usage:
  qovery container domain delete [flags]

Flags:
  -n, --container string      Container Name
      --domain string         Custom Domain <subdomain.domain.tld>
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery container domain edit`

```text
Edit container custom domain

Usage:
  qovery container domain edit [flags]

Flags:
  -n, --container string              Container Name
      --do-not-generate-certificate   Do Not Generate Certificate
      --domain string                 Custom Domain <subdomain.domain.tld>
      --environment string            Environment Name
  -h, --help                          help for edit
      --is-behind-a-cdn               Custom Domain is behind a CDN
      --organization string           Organization Name
      --project string                Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery container domain list`

```text
List container domains

Usage:
  qovery container domain list [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery container env`

```text
Manage container environment variables and secrets

Usage:
  qovery container env [flags]
  qovery container env [command]

Available Commands:
  alias       Manage container environment variable and secret aliases
  create      Create container environment variable or secret
  delete      Delete container environment variable or secret
  list        List container environment variables
  override    Manage container environment variable and secret overrides
  update      Update container environment variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery container env [command] --help" for more information about a command.
```

#### `qovery container env alias`

```text
Manage container environment variable and secret aliases

Usage:
  qovery container env alias [flags]
  qovery container env alias [command]

Available Commands:
  create      Create container environment variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery container env alias [command] --help" for more information about a command.
```

##### `qovery container env alias create`

```text
Create container environment variable or secret alias

Usage:
  qovery container env alias create [flags]

Flags:
      --alias string          Environment variable or secret alias
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|CONTAINER> (default "CONTAINER")

Global Flags:
      --verbose   Verbose output
```

#### `qovery container env create`

```text
Create container environment variable or secret

Usage:
  qovery container env create [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this env var <PROJECT|ENVIRONMENT|CONTAINER> (default "CONTAINER")
      --secret                This environment variable is a secret
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery container env delete`

```text
Delete container environment variable or secret

Usage:
  qovery container env delete [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for delete
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery container env list`

```text
List container environment variables

Usage:
  qovery container env list [flags]

Flags:
  -n, --container string      Container Name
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

#### `qovery container env override`

```text
Manage container environment variable and secret overrides

Usage:
  qovery container env override [flags]
  qovery container env override [command]

Available Commands:
  create      Override container environment variable or secret

Flags:
  -h, --help   help for override

Global Flags:
      --verbose   Verbose output

Use "qovery container env override [command] --help" for more information about a command.
```

##### `qovery container env override create`

```text
Override container environment variable or secret

Usage:
  qovery container env override create [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|CONTAINER> (default "CONTAINER")
      --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery container env update`

```text
Update container environment variable or secret

Usage:
  qovery container env update [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for update
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery container list`

```text
List containers

Usage:
  qovery container list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery container redeploy`

```text
Redeploy a container

Usage:
  qovery container redeploy [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for redeploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch container status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery container registry`

```text
Manage container registries

Usage:
  qovery container registry [flags]
  qovery container registry [command]

Available Commands:
  list        List container registries

Flags:
  -h, --help   help for registry

Global Flags:
      --verbose   Verbose output

Use "qovery container registry [command] --help" for more information about a command.
```

#### `qovery container registry list`

```text
List container registries

Usage:
  qovery container registry list [flags]

Flags:
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

### `qovery container stop`

```text
Stop a container

Usage:
  qovery container stop [flags]

Flags:
  -n, --container string      Container Name
      --containers string     Container Names (comma separated) (ex: --containers "container1,container2")
      --environment string    Environment Name
  -h, --help                  help for stop
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch container status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery container update`

```text
Update a container

Usage:
  qovery container update [flags]

Flags:
  -n, --container string      Container Name
      --environment string    Environment Name
  -h, --help                  help for update
      --image-name string     Container Image Name
      --organization string   Organization Name
      --project string        Project Name
      --tag string            Container Tag

Global Flags:
      --verbose   Verbose output
```

