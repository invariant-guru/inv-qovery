# `qovery cluster` — full command reference

Verbatim `-h` output for `qovery cluster` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery cluster`

```text
Manage clusters

Usage:
  qovery cluster [flags]
  qovery cluster [command]

Available Commands:
  debug-pod   Launch a debug pod and attach to it
  deploy      Deploy a cluster
  get-token   Get token for a cluster ID
  install     Install Qovery on your cluster.
  kubeconfig  Retrieve kubeconfig with a cluster ID
  list        List clusters
  list-nodes  List cluster nodes
  lock        Lock a cluster
  locked      List locked clusters
  stop        Stop a cluster
  unlock      Unlock a cluster
  upgrade     Upgrade a cluster to next kubernetes version available for the cluster

Flags:
  -h, --help   help for cluster

Global Flags:
      --verbose   Verbose output

Use "qovery cluster [command] --help" for more information about a command.
```

### `qovery cluster debug-pod`

```text
Launch a debug pod and attach to it

Usage:
  qovery cluster debug-pod [flags]

Flags:
  -c, --cluster-id string        Cluster ID
  -p, --full-privilege           Start a full privileged debug pod which has access to host machine. 
  -h, --help                     help for debug-pod
  -n, --node-selector string     Specify a node selector for the debug pod to be started on
  -o, --organization-id string   Organization ID

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster deploy`

```text
Deploy a cluster

Usage:
  qovery cluster deploy [flags]

Flags:
  -n, --cluster string        Cluster Name
  -h, --help                  help for deploy
      --organization string   Organization Name
  -w, --watch                 Watch cluster status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster get-token`

```text
Get token for a cluster ID

Usage:
  qovery cluster get-token [flags]

Flags:
  -c, --cluster-id string   Cluster ID
  -h, --help                help for get-token

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster install`

```text
Install Qovery on your cluster.

Usage:
  qovery cluster install [flags]

Flags:
  -h, --help   help for install

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster kubeconfig`

```text
Retrieve kubeconfig with a cluster ID

Usage:
  qovery cluster kubeconfig [flags]

Flags:
  -c, --cluster-id string   Cluster ID
  -h, --help                help for kubeconfig

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster list`

```text
List clusters

Usage:
  qovery cluster list [flags]

Flags:
  -h, --help                  help for list
      --json                  JSON output
      --organization string   Organization Name

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster list-nodes`

```text
List cluster nodes

Usage:
  qovery cluster list-nodes [flags]

Flags:
  -c, --cluster-id string   Cluster ID
  -h, --help                help for list-nodes

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster lock`

```text
Lock a cluster

Usage:
  qovery cluster lock [flags]

Flags:
  -c, --cluster-id string   Cluster ID
  -h, --help                help for lock
  -r, --reason string       Reason
  -d, --ttl-in-days int32    Time-to-live (TTL) for the lock in days (1 to 5 days) (default -1)

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster locked`

```text
List locked clusters

Usage:
  qovery cluster locked [flags]

Flags:
  -h, --help                     help for locked
  -o, --organization-id string   Organization ID

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster stop`

```text
Stop a cluster

Usage:
  qovery cluster stop [flags]

Flags:
  -n, --cluster string        Cluster Name
  -h, --help                  help for stop
      --organization string   Organization Name
  -w, --watch                 Watch cluster status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster unlock`

```text
Unlock a cluster

Usage:
  qovery cluster unlock [flags]

Flags:
  -c, --cluster-id string   Cluster ID
  -h, --help                help for unlock

Global Flags:
      --verbose   Verbose output
```

### `qovery cluster upgrade`

```text
Upgrade a cluster to next kubernetes version available for the cluster

Usage:
  qovery cluster upgrade [flags]

Flags:
  -n, --cluster string        Cluster Name
  -h, --help                  help for upgrade
      --organization string   Organization Name
  -y, --skip-confirmation     Skip prompt confirmation if passed
  -w, --watch                 Watch cluster status until it's ready or an error occurs

Global Flags:
      --verbose   Verbose output
```

