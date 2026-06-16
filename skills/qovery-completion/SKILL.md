---
name: qovery-completion
description: Generate the autocompletion script for qovery for the specified shell. via the Qovery CLI (`qovery completion ...`). Use this skill whenever the user wants to operate on Qovery completion resources from the command line — even if they don't literally say "qovery", as long as they mean the Qovery platform. Covers the subcommands: bash, fish, powershell, zsh. Read this skill's references/commands.md for the exact flags of every subcommand before constructing a command.
---

# qovery completion

Generate the autocompletion script for qovery for the specified shell.

## Subcommands

| Command | Purpose |
| --- | --- |
| `qovery completion bash` | Generate the autocompletion script for bash |
| `qovery completion fish` | Generate the autocompletion script for fish |
| `qovery completion powershell` | Generate the autocompletion script for powershell |
| `qovery completion zsh` | Generate the autocompletion script for zsh |

Groups that themselves list `Available Commands:` are nested further — see references/commands.md for the full tree.

## Selecting resources & auth

- Authenticate once with `qovery auth` (interactive) or export `QOVERY_CLI_ACCESS_TOKEN` from `qovery token` for non-interactive/CI use.
- Most commands accept resource selectors by **name**: `--organization`, `--project`, `--environment`, and a resource flag (e.g. `--application`, `--container`, `--database`). Omit any selector to fall back to the current CLI context — inspect/set it with `qovery context`.
- Add `--verbose` (global flag) when you need to debug what the CLI is doing.
- Many mutating commands accept `-w, --watch` to block until the operation finishes — prefer it when the user wants confirmation the action completed.

## Command help (`qovery completion -h`)

```text
Generate the autocompletion script for qovery for the specified shell.
See each sub-command's help for details on how to use the generated script.

Usage:
  qovery completion [command]

Available Commands:
  bash        Generate the autocompletion script for bash
  fish        Generate the autocompletion script for fish
  powershell  Generate the autocompletion script for powershell
  zsh         Generate the autocompletion script for zsh

Flags:
  -h, --help   help for completion

Global Flags:
      --verbose   Verbose output

Use "qovery completion [command] --help" for more information about a command.
```

## Full reference

For the exact flags, args, and help text of `qovery completion` **and every subcommand**, read [references/commands.md](references/commands.md). Always consult it before building a command you haven't run before — flag names and defaults are authoritative there.
