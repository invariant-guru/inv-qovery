# `qovery shell` — full command reference

Verbatim `-h` output for `qovery shell` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery shell`

```text
Connect to an application container

Usage:
  qovery shell [flags]

Examples:
qovery shell
qovery shell <qovery_console_service_url>
qovery shell --organization <organization_name> --project <project_name> --environment <environment_name> --service <service_name>
qovery shell --organization <organization_name> --project <project_name> --environment <environment_name> --service <service_name> --pod <pod_name> --container <container_name> --command <command>

Flags:
  -c, --command strings       command to launch inside the pod (default [sh])
      --container string      container name inside the pod
      --environment string    Environment Name
  -h, --help                  help for shell
      --organization string   Organization Name
  -p, --pod string            pod name where to exec into
      --project string        Project Name
      --service string        Service Name

Global Flags:
      --verbose   Verbose output
```

