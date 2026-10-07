# Specification: Command-Line Interface (CLI)

- **Spec ID**: SPEC-006
- **Status**: Verified & Implemented
- **Bounded Context**: Primary Driving Adapter (CLI)

---

## 1. Objective & Requirements

Provide a POSIX-compliant, scriptable, Unix-friendly command-line interface for Kumokura (`kumokura`). The CLI acts strictly as an adapter invoking the Hexagonal Application Services, ensuring zero duplicate logic.

### Core CLI Design Principles:
1. **Composability**: Support standard Unix pipes (`|`), standard output redirection, and exit codes (0 for success, non-zero for errors).
2. **Output Formats**: Support `--format text` (default human-readable tables) and `--format json` (machine-readable structured output for `jq`).
3. **Quiet Mode**: `--quiet` / `-q` suppresses non-essential progress output, printing only entity identifiers or error messages.
4. **Shell Completion**: Built-in autocompletion generator for Bash, Zsh, Fish, and PowerShell.

---

## 2. Command Hierarchy & Sub-Commands

```
kumokura
├── version
├── completion [bash|zsh|fish|powershell]
├── account
│   ├── add [--name --provider --endpoint --region --access-key --secret-key]
│   ├── list [--format json|table]
│   ├── remove <name>
│   ├── set-default <name>
│   └── test [name]
├── bucket
│   ├── list [--format json|table]
│   ├── create <bucket-name> [--region]
│   ├── delete <bucket-name> [--force]
│   ├── info <bucket-name>
│   └── versioning <bucket-name> [--enable|--suspend]
├── object
│   ├── ls s3://<bucket>/[prefix] [--recursive] [--format json|table]
│   ├── cp <source> <target> [--concurrency] [--dry-run]
│   ├── mv <source> <target>
│   ├── rm s3://<bucket>/<key> [--recursive] [--force]
│   ├── presign s3://<bucket>/<key> [--expires 1h] [--method GET|PUT]
│   ├── meta get|set s3://<bucket>/<key>
│   └── tag get|set|rm s3://<bucket>/<key>
├── transfer
│   ├── list [--status queued|running|completed|failed]
│   ├── resume <job-id>
│   ├── pause <job-id>
│   └── cancel <job-id>
├── sync <source> <target> [--delete] [--dry-run] [--strategy modtime|size|checksum] [--exclude <pattern>]
└── tui (launches interactive terminal dashboard)
```

---

## 3. Global Flags

| Flag | Shorthand | Type | Description | Default |
| :--- | :--- | :--- | :--- | :--- |
| `--profile` | `-p` | string | Account/profile name to use for command execution | Default account |
| `--region` | `-r` | string | S3 region override | Profile region |
| `--endpoint` | `-e` | string | Custom endpoint URL override | Profile endpoint |
| `--format` | `-f` | string | Output format (`table`, `json`, `yaml`, `csv`) | `table` |
| `--verbose` | `-v` | bool | Enable debug logging output to stderr | `false` |
| `--quiet` | `-q` | bool | Suppress non-essential output | `false` |
| `--no-color` | | bool | Disable ANSI colored output | Auto-detected |

---

## 4. Acceptance Criteria & Validation

1. **Pure Delegation**: All Cobra command action functions (`RunE`) parse CLI flags, construct application DTOs, invoke the application service, and format the returned DTO to stdout. Zero S3 SDK calls exist in CLI command files.
2. **JSON Output Compliance**: Running `kumokura bucket list -f json` prints valid JSON parsable by `jq -e '.[] | .name'`.
3. **Exit Code Semantics**:
   - `0`: Operation succeeded.
   - `1`: General runtime error or network failure.
   - `2`: Invalid CLI flags or usage error.
   - `3`: Entity not found (bucket or object does not exist).
   - `4`: Access denied / authentication error.
4. **Interactive Prompts in Shell**: Deleting a bucket without `--force` prompts for confirmation when stdin is an interactive TTY, but fails immediately with an error when stdin is non-interactive.
