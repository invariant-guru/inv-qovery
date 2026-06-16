# `qovery enterprise-connection` — full command reference

Verbatim `-h` output for `qovery enterprise-connection` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery enterprise-connection`

```text
Manage enterprise connections

Usage:
  qovery enterprise-connection [flags]
  qovery enterprise-connection [command]

Available Commands:
  get            Get enterprise connection information
  group-mappings Manage enterprise connection group mappings
  update         Update enterprise connection information

Flags:
  -h, --help   help for enterprise-connection

Global Flags:
      --verbose   Verbose output

Use "qovery enterprise-connection [command] --help" for more information about a command.
```

### `qovery enterprise-connection get`

```text
Get enterprise connection information

Usage:
  qovery enterprise-connection get [flags]

Flags:
  -c, --connection string     Connection Name
  -h, --help                  help for get
  -o, --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

### `qovery enterprise-connection group-mappings`

```text
Manage enterprise connection group mappings

Usage:
  qovery enterprise-connection group-mappings [flags]
  qovery enterprise-connection group-mappings [command]

Available Commands:
  add         Add or modify an enterprise connection group mapping
  delete      Delete enterprise connection group mapping
  get         Get enterprise connection group mappings

Flags:
  -h, --help   help for group-mappings

Global Flags:
      --verbose   Verbose output

Use "qovery enterprise-connection group-mappings [command] --help" for more information about a command.
```

#### `qovery enterprise-connection group-mappings add`

```text
Add or modify an enterprise connection group mapping

Usage:
  qovery enterprise-connection group-mappings add [flags]

Flags:
  -c, --connection string        Connection Name
  -h, --help                     help for add
  -i, --idp-group-names string   Your IDP group names (comma separated)
  -o, --organization string      Organization Name
  -q, --qovery-role string       Qovery role name to target

Global Flags:
      --verbose   Verbose output
```

#### `qovery enterprise-connection group-mappings delete`

```text
Delete enterprise connection group mapping

Usage:
  qovery enterprise-connection group-mappings delete [flags]

Flags:
  -c, --connection string     Connection Name
  -h, --help                  help for delete
  -o, --organization string   Organization Name
  -q, --qovery-role string    Qovery role to target

Global Flags:
      --verbose   Verbose output
```

#### `qovery enterprise-connection group-mappings get`

```text
Get enterprise connection group mappings

Usage:
  qovery enterprise-connection group-mappings get [flags]

Flags:
  -c, --connection string     Connection Name
  -h, --help                  help for get
  -o, --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

### `qovery enterprise-connection update`

```text
Update enterprise connection information

Usage:
  qovery enterprise-connection update [flags]

Flags:
  -c, --connection string     Connection Name
  -r, --default-role string   Default Role
  -e, --enforce-group-sync    
  -h, --help                  help for update
  -o, --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

