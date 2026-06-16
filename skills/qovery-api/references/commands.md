# `qovery api` — full command reference

Verbatim `-h` output for `qovery api` and all nested subcommands.
Generated from Qovery CLI 1.157.6. Do not edit by hand — re-run `tools/qovery/generate-qovery-skills.sh`.

## `qovery api`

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

