# `qovery env` — full command reference

Verbatim `-h` output for `qovery env` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery env`

```text
Manage Environment Variables and Secrets

Usage:
  qovery env [command]

Available Commands:
  import      Import environment variables/secrets for a Qovery app
  parse       Parse environment variables and create .env (dot env) file

Flags:
  -h, --help   help for env

Global Flags:
      --verbose   Verbose output

Use "qovery env [command] --help" for more information about a command.
```

### `qovery env import`

```text
Import environment variables/secrets for a Qovery app

Usage:
  qovery env import [flags]

Flags:
  -h, --help   help for import
      --sort   Sort environment variables by key

Global Flags:
      --verbose   Verbose output
```

### `qovery env parse`

```text
Parse environment variables and create .env (dot env) file

Usage:
  qovery env parse [flags]

Flags:
  -h, --help          help for parse
  -j, --heroku-json   Parse environment variables from a Heroku JSON payload

Global Flags:
      --verbose   Verbose output
```

