---
name: qovery-api
description: Make an authenticated HTTP request to the Qovery API. via the Qovery CLI (`qovery api ...`). Use this skill whenever the user wants to run `qovery api` from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Read this skill's references/commands.md for its exact flags before running it.
---

# qovery api

Make an authenticated HTTP request to the Qovery API.

## Subcommands

None — `qovery api` is a leaf command. See its flags below.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery api -h`)

```text
Make an authenticated HTTP request to the Qovery API.

EXAMPLES

  # List organizations
  $ qovery api organization

  # Get a specific organization
  $ qovery api organization/<id>

  # List projects in current organization (from context)
  $ qovery api organization/{organizationId}/project

  # Get current environment's services (fully from context)
  $ qovery api organization/{organizationId}/project/{projectId}/environment/{environmentId}/service

  # Create an organization using --field
  $ qovery api organization --field name=my-org --field plan=FREE

  # Pipe body from stdin
  $ echo '{"name":"my-org","plan":"FREE"}' | qovery api organization --input -

  # Send a JSON file as body
  $ qovery api organization/<id>/project --input - < body.json

  # Delete a resource
  $ qovery api organization/<id> --method DELETE

  # Show response headers
  $ qovery api organization --include

  # Add a custom header
  $ qovery api organization -H "X-Request-Id: abc123"

  # Use a staging environment
  $ QOVERY_API_URL=https://staging.api.qovery.com qovery api organization

Usage:
  qovery api <endpoint> [flags]

Flags:
  -f, --field stringArray    Add a key=value pair to the JSON body (repeatable, smart type coercion)
  -H, --header stringArray   Additional request headers in 'Key: Value' format (repeatable)
  -h, --help                 help for api
  -i, --include              Print HTTP response status and headers before body
      --input string         Body: '-' for stdin (pipe JSON to command)
  -X, --method string        HTTP method (GET, POST, PUT, PATCH, DELETE)

Global Flags:
      --verbose   Verbose output
```

## Full reference

For the exact flags, args, and help text of `qovery api` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
