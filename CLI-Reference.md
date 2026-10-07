# CLI Reference Manual

Kumokura provides a POSIX-compliant, scriptable command-line interface (`kumokura`) designed for automation, scripting, and developer workflows.

---

## 📌 Global Syntax

```bash
kumokura [command] [subcommand] [flags]
```

### Global Flags

| Flag | Shorthand | Type | Description | Default |
| :--- | :--- | :--- | :--- | :--- |
| `--account` / `--profile` | `-p` | `string` | Target storage account name to execute against | Default account |
| `--region` | `-r` | `string` | S3 region override | Account region |
| `--endpoint` | `-e` | `string` | Custom endpoint URL override | Account endpoint |
| `--format` | `-f` | `string` | Output format: `table`, `json`, `yaml`, `csv` | `table` |
| `--json` | | `bool` | Convenience shortcut for `--format json` | `false` |
| `--verbose` | `-v` | `bool` | Enable detailed debug output to stderr | `false` |
| `--quiet` | `-q` | `bool` | Suppress non-essential output (IDs or errors only) | `false` |
| `--no-color` | | `bool` | Disable ANSI color sequences in output | Auto-detected |

### Exit Codes

| Code | Meaning |
| :--- | :--- |
| `0` | Success |
| `1` | General runtime error or network failure |
| `2` | Invalid CLI flags or usage syntax |
| `3` | Entity not found (bucket or object does not exist) |
| `4` | Access denied or authentication error |

---

## 📂 Command Hierarchy

### `account` — Manage Accounts & Credentials

Manage S3-compatible cloud storage accounts and secure credentials.

#### Subcommands:
- `kumokura account list [--format json|table]`: List all registered storage accounts.
- `kumokura account add --name <name> --type <type> [flags]`: Register a new storage account.
- `kumokura account remove <name>`: Remove an existing account and delete keys from OS Keyring.
- `kumokura account set-default <name>`: Set the default active account for CLI/TUI/GUI.
- `kumokura account test <name>`: Perform connectivity check against the endpoint.

#### Examples:
```bash
# Add AWS account
kumokura account add --name prod-aws --type AWS --region us-east-1 \
  --access-key AKIA... --secret-key ...

# Add MinIO instance with path-style addressing
kumokura account add --name local-minio --type MinIO --endpoint http://127.0.0.1:9000 \
  --path-style --access-key minioadmin --secret-key minioadmin

# Test connectivity
kumokura account test prod-aws

# List accounts in JSON
kumokura account list --json | jq '.[].name'
```

---

### `bucket` — Bucket Governance

Manage S3 buckets, view statistics, and configure versioning.

#### Subcommands:
- `kumokura bucket list [--format json|table]`: List all accessible buckets.
- `kumokura bucket create <name> [--region <region>]`: Create a new bucket.
- `kumokura bucket delete <name> [--force]`: Delete a bucket. If `--force` is supplied, recursively purges all objects first.
- `kumokura bucket info <name>`: Inspect bucket region, creation date, and versioning state.
- `kumokura bucket versioning <name> [enable|suspend]`: Toggle bucket versioning.

#### Examples:
```bash
# List all buckets
kumokura bucket list

# Create a bucket in eu-central-1
kumokura bucket create logs-archive-2026 --region eu-central-1

# Enable versioning
kumokura bucket versioning logs-archive-2026 enable

# Delete a bucket safely (interactive prompt if TTY)
kumokura bucket delete logs-archive-2026 --force
```

---

### `object` — Object Operations

Browse virtual folder hierarchies, upload, download, move, delete, and inspect S3 objects.

#### Subcommands:
- `kumokura object list <bucket> [--prefix <prefix>] [--recursive]`: List objects and virtual directory prefixes.
- `kumokura object get <bucket> <remote-key> <local-path>`: Download object from S3.
- `kumokura object put <bucket> <remote-key> <local-path>`: Upload local file to S3.
- `kumokura object copy <src-bucket> <src-key> <dst-bucket> <dst-key>`: Server-side object copy.
- `kumokura object move <src-bucket> <src-key> <dst-bucket> <dst-key>`: Move object within or between buckets.
- `kumokura object delete <bucket> <key> [--recursive] [--force]`: Delete object or folder prefix.
- `kumokura object presign <bucket> <key> [--expires <duration>] [--method GET|PUT]`: Generate a presigned URL.
- `kumokura object meta <bucket> <key>`: View user metadata (`x-amz-meta-*`) and HTTP headers.
- `kumokura object tag [get|set|rm] <bucket> <key>`: Manage S3 object tags.

#### Examples:
```bash
# Browse directory prefix
kumokura object list assets-bucket --prefix images/thumbnails/

# Upload large file (automatically promotes to multipart)
kumokura object put assets-bucket releases/v2.4.0.tar.gz ./dist/v2.4.0.tar.gz

# Download file
kumokura object get assets-bucket releases/v2.4.0.tar.gz /tmp/v2.4.0.tar.gz

# Generate a 1-hour presigned download URL
kumokura object presign assets-bucket invoices/2026-10.pdf --expires 1h

# Generate a presigned upload URL
kumokura object presign assets-bucket incoming/report.csv --expires 30m --method PUT
```

---

### `sync` — Directory Synchronization Engine

High-performance one-way or bidirectional directory tree synchronization with dry-run planning.

#### Subcommands:
- `kumokura sync <source> <destination> [flags]`

#### Flags:
- `--dry-run`: Plan and print the diff operations without modifying files.
- `--delete`: Delete files in destination that do not exist in source (Mirror mode).
- `--strategy <modtime|size|checksum>`: Comparison heuristic (default `modtime`).
- `--conflict <newer-wins|larger-wins|source-wins|manual>`: Conflict resolution policy.
- `--exclude <pattern>`: Exclude glob patterns (repeatable, e.g. `--exclude "*.tmp"`).
- `--include <pattern>`: Include glob patterns.

#### Examples:
```bash
# Dry run sync preview
kumokura sync ./dataset s3://archive-bucket/dataset/ --dry-run

# Exact mirror sync with exclusion filters
kumokura sync ./dataset s3://archive-bucket/dataset/ \
  --delete \
  --exclude ".git/**" \
  --exclude "*.tmp" \
  --strategy checksum
```

---

### `transfer` — Transfer Queue Management

Inspect and control background transfer operations registered in the SQLite WAL ledger.

#### Subcommands:
- `kumokura transfer list [--status queued|running|completed|failed]`: List jobs.
- `kumokura transfer resume <job-id>`: Resume an interrupted multipart upload from its checkpoint.
- `kumokura transfer pause <job-id>`: Pause an active multipart upload.
- `kumokura transfer cancel <job-id>`: Cancel and clean up multipart upload.

---

### `tui` — Terminal Dashboard

Launch the interactive dual-pane Terminal User Interface directly from the CLI.

```bash
kumokura tui
```

---

### `completion` — Shell Autocompletion

Generate shell autocompletion scripts for your shell:

```bash
# Bash
source <(kumokura completion bash)

# Zsh
kumokura completion zsh > "${fpath[1]}/_kumokura"

# Fish
kumokura completion fish | source
```
