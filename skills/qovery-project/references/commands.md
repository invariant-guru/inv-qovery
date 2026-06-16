# `qovery project` — full command reference

Verbatim `-h` output for `qovery project` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery project`

```text
Manage Project

Usage:
  qovery project [command]

Available Commands:
  env         Manage project variables and secrets
  list        List projects

Flags:
  -h, --help   help for project

Global Flags:
      --verbose   Verbose output

Use "qovery project [command] --help" for more information about a command.
```

### `qovery project env`

```text
Manage project variables and secrets

Usage:
  qovery project env [flags]
  qovery project env [command]

Available Commands:
  alias       Manage project variable and secret aliases
  create      Create project variable or secret
  delete      Delete project variable or secret
  list        List project variables
  update      Update project variable or secret

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery project env [command] --help" for more information about a command.
```

#### `qovery project env alias`

```text
Manage project variable and secret aliases

Usage:
  qovery project env alias [flags]
  qovery project env alias [command]

Available Commands:
  create      Create project variable or secret alias

Flags:
  -h, --help   help for alias

Global Flags:
      --verbose   Verbose output

Use "qovery project env alias [command] --help" for more information about a command.
```

##### `qovery project env alias create`

```text
Create project variable or secret alias

Usage:
  qovery project env alias create [flags]

Flags:
      --alias string          Project variable or secret alias
  -h, --help                  help for create
  -k, --key string            Project variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery project env create`

```text
Create project variable or secret

Usage:
  qovery project env create [flags]

Flags:
  -h, --help                  help for create
  -k, --key string            Project variable or secret key
      --organization string   Organization Name
      --project string        Project Name
      --secret                This Project variable is a secret
  -v, --value string          Project variable or secret value

Global Flags:
      --verbose   Verbose output
```

#### `qovery project env delete`

```text
Delete project variable or secret

Usage:
  qovery project env delete [flags]

Flags:
  -h, --help                  help for delete
  -k, --key string            Project variable or secret key
      --organization string   Organization Name
      --project string        Project Name

Global Flags:
      --verbose   Verbose output
```

#### `qovery project env list`

```text
List project variables

Usage:
  qovery project env list [flags]

Flags:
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

#### `qovery project env update`

```text
Update project variable or secret

Usage:
  qovery project env update [flags]

Flags:
  -h, --help                  help for update
  -k, --key string            Project variable or secret key
      --organization string   Organization Name
      --project string        Project Name
  -v, --value string          Project variable or secret value

Global Flags:
      --verbose   Verbose output
```

### `qovery project list`

```text
List projects

Usage:
  qovery project list [flags]

Flags:
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

