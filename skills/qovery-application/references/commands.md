# `qovery application` — full command reference

Verbatim `-h` output for `qovery application` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery application`

```text
Manage applications

Usage:
  qovery application [flags]
  qovery application [command]

Available Commands:
  cancel      Cancel an application deployment
  clone       Clone an application
  delete      Delete an application
  deploy      Deploy an application
  domain      Manage application domains
  env         Manage application environment variables and secrets
  list        List applications
  redeploy    Redeploy an application
  stop        Stop an application
  update      Update an application

Flags:
  -h, --help   help for application

Global Flags:
      --verbose   Verbose output

Use "qovery application [command] --help" for more information about a command.
```

### `qovery application cancel`

```text
Cancel an application deployment

Usage:
  qovery application cancel [flags]

Flags:
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for cancel
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch cancel until it's done or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery application clone`

```text
Clone an application

Usage:
  qovery application clone [flags]

Flags:
  -n, --application string               Application Name
      --environment string               Environment Name
  -h, --help                             help for clone
      --organization string              Organization Name
      --project string                   Project Name
      --target-application-name string   Target Application Name
      --target-environment string        Target Environment Name
      --target-project string            Target Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery application delete`

```text
Delete an application

Usage:
  qovery application delete [flags]

Flags:
  -n, --application string    Application Name
      --applications string   Application Names (comma separated) Example: --applications "app1,app2,app3"
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch application status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery application deploy`

```text
Deploy an application

Usage:
  qovery application deploy [flags]

Flags:
  -n, --application string    Application Name
      --applications string   Application Names (comma separated) Example: --applications "app1,app2,app3"
  -c, --commit-id string      Application Commit ID
      --environment string    Environment Name
  -h, --help                  help for deploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch application status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery application domain`

```text
Manage application domains

Usage:
  qovery application domain [flags]
  qovery application domain [command]

Available Commands:
  create      Create application custom domain
  delete      Delete application custom domain
  edit        Edit application custom domain
  list        List application domains

Flags:
  -h, --help   help for domain

Global Flags:
      --verbose   Verbose output

Use "qovery application domain [command] --help" for more information about a command.
```

#### `qovery application domain create`

```text
Create application custom domain

Usage:
  qovery application domain create [flags]

Flags:
  -n, --application string            Application Name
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

#### `qovery application domain delete`

```text
Delete application custom domain

Usage:
  qovery application domain delete [flags]

Flags:
  -n, --application string    Application Name
      --domain string         Custom Domain <subdomain.domain.tld>
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery application domain edit`

```text
Edit application custom domain

Usage:
  qovery application domain edit [flags]

Flags:
  -n, --application string            Application Name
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

#### `qovery application domain list`

```text
List application domains

Usage:
  qovery application domain list [flags]

Flags:
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery application env`

```text
Manage application environment variables and secrets

Usage:
  qovery application env [flags]
  qovery application env [command]

Available Commands:
  alias       Manage application environment variable and secret aliases
  create      Create application environment variable or secret
  delete      Delete application environment variable or secret
  list        List application environment variables
  override    Manage application environment variable and secret overrides
  update      Update application environment variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery application env [command] --help" for more information about a command.
```

#### `qovery application env alias`

```text
Manage application environment variable and secret aliases

Usage:
  qovery application env alias [flags]
  qovery application env alias [command]

Available Commands:
  create      Create application environment variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery application env alias [command] --help" for more information about a command.
```

##### `qovery application env alias create`

```text
Create application environment variable or secret alias

Usage:
  qovery application env alias create [flags]

Flags:
      --alias string          Environment variable or secret alias
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|APPLICATION> (default "APPLICATION")

Global Flags:
      --verbose   Verbose output
```

#### `qovery application env create`

```text
Create application environment variable or secret

Usage:
  qovery application env create [flags]

Flags:
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this env var <PROJECT|ENVIRONMENT|APPLICATION> (default "APPLICATION")
      --secret                This environment variable is a secret
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery application env delete`

```text
Delete application environment variable or secret

Usage:
  qovery application env delete [flags]

Flags:
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for delete
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery application env list`

```text
List application environment variables

Usage:
  qovery application env list [flags]

Flags:
  -n, --application string    Application Name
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

#### `qovery application env override`

```text
Manage application environment variable and secret overrides

Usage:
  qovery application env override [flags]
  qovery application env override [command]

Available Commands:
  create      Override application environment variable or secret

Flags:
  -h, --help   help for override

Global Flags:
      --verbose   Verbose output

Use "qovery application env override [command] --help" for more information about a command.
```

##### `qovery application env override create`

```text
Override application environment variable or secret

Usage:
  qovery application env override create [flags]

Flags:
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for create
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --scope string          Scope of this alias <PROJECT|ENVIRONMENT|APPLICATION> (default "APPLICATION")
      --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery application env update`

```text
Update application environment variable or secret

Usage:
  qovery application env update [flags]

Flags:
  -n, --application string    Application Name
      --environment string    Environment Name
  -h, --help                  help for update
  -k, --key string            Environment variable or secret key
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Environment variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery application list`

```text
List applications

Usage:
  qovery application list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

### `qovery application redeploy`

```text
Redeploy an application

Usage:
  qovery application redeploy [flags]

Flags:
  -n, --application string    Application Name
  -c, --commit-id string      Application Commit ID
      --environment string    Environment Name
  -h, --help                  help for redeploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch application status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery application stop`

```text
Stop an application

Usage:
  qovery application stop [flags]

Flags:
  -n, --application string    Application Name
      --applications string   Application Names (comma separated) Example: --applications "app1,app2,app3"
  -c, --commit-id string      Application Commit ID
      --environment string    Environment Name
  -h, --help                  help for stop
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch application status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery application update`

```text
Update an application

Usage:
  qovery application update [flags]

Flags:
  -n, --application string    Application Name
      --auto-deploy           Application Auto Deploy
      --branch string         Application Git Branch
      --environment string    Environment Name
  -h, --help                  help for update
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

