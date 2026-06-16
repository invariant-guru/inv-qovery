# `qovery webhook` — full command reference

Verbatim `-h` output for `qovery webhook` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery webhook`

```text
Manage webhooks

Usage:
  qovery webhook [flags]
  qovery webhook [command]

Available Commands:
  list        List webhooks
  list-event  List webhook events

Flags:
  -h, --help   help for webhook

Global Flags:
      --verbose   Verbose output

Use "qovery webhook [command] --help" for more information about a command.
```

### `qovery webhook list`

```text
List webhooks

Usage:
  qovery webhook list [flags]

Flags:
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

### `qovery webhook list-event`

```text
List webhook events

Usage:
  qovery webhook list-event [flags]

Flags:
  -h, --help                  help for list-event
      --json                  JSON output
      --organization string   Organization Name
      --webhook-id string     Webhook ID (UUID)

Global Flags:
      --verbose   Verbose output
```

