# `qovery database` — full command reference

Verbatim `-h` output for `qovery database` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery database`

```text
Manage databases

Usage:
  qovery database [flags]
  qovery database [command]

Available Commands:
  cancel      Cancel a database deployment
  delete      Delete a database
  deploy      Deploy a database
  list        List databases
  redeploy    Redeploy a database
  stop        Stop a database

Flags:
  -h, --help   help for database

Global Flags:
      --verbose   Verbose output

Use "qovery database [command] --help" for more information about a command.
```

### `qovery database cancel`

```text
Cancel a database deployment

Usage:
  qovery database cancel [flags]

Flags:
  -h, --help   help for cancel

Global Flags:
      --verbose   Verbose output
```

### `qovery database delete`

```text
Delete a database

Usage:
  qovery database delete [flags]

Flags:
  -n, --database string       Database Name
      --databases string      Database Names (comma separated) Example: --databases "db1,db2"
      --environment string    Environment Name
  -h, --help                  help for delete
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch database status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery database deploy`

```text
Deploy a database

Usage:
  qovery database deploy [flags]

Flags:
  -n, --database string       Database Name
      --databases string      Database Names (comma separated) (ex: --databases "database1,database2")
      --environment string    Environment Name
  -h, --help                  help for deploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch database status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery database list`

```text
List databases

Usage:
  qovery database list [flags]

Flags:
      --environment string    Environment Name
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name
      --project string        Project Name
      --show-credentials      Show Credentials

Global Flags:
      --verbose   Verbose output
```

### `qovery database redeploy`

```text
Redeploy a database

Usage:
  qovery database redeploy [flags]

Flags:
  -n, --database string       Database Name
      --environment string    Environment Name
  -h, --help                  help for redeploy
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch database status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery database stop`

```text
Stop a database

Usage:
  qovery database stop [flags]

Flags:
  -n, --database string       Database Name
      --databases string      Database Names (comma separated) Example: --databases "db1,db2"
      --environment string    Environment Name
  -h, --help                  help for stop
      --organization string   Organization Name
      --project string        Project Name
  -w, --watch                 Watch database status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

