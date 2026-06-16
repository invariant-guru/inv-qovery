# `qovery demo` — full command reference

Verbatim `-h` output for `qovery demo` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery demo`

```text
Try Qovery on your local machine

Usage:
  qovery demo [flags]
  qovery demo [command]

Available Commands:
  destroy     Remove k3s cluster with Qovery installed on your local machine
  up          Create a k3s kubernetes cluster with Qovery installed on your local machine

Flags:
  -h, --help   help for demo

Global Flags:
      --verbose   Verbose output

Use "qovery demo [command] --help" for more information about a command.
```

### `qovery demo destroy`

```text
Remove k3s cluster with Qovery installed on your local machine

Usage:
  qovery demo destroy [flags]

Flags:
  -c, --cluster-name string    The name of the cluster to destroy (default "local-demo-yann")
  -d, --delete-qovery-config   Delete the config on Qovery side as well (environments and associated cluster)
  -h, --help                   help for destroy

Global Flags:
      --verbose   Verbose output
```

### `qovery demo up`

```text
Create a k3s kubernetes cluster with Qovery installed on your local machine

Usage:
  qovery demo up [flags]

Flags:
  -c, --cluster-name string   The name of the cluster to create (default "local-demo-yann")
      --debug                 Enable debug mode
  -h, --help                  help for up

Global Flags:
      --verbose   Verbose output
```

