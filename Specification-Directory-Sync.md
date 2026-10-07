# Specification: Directory Synchronization Engine

- **Spec ID**: SPEC-005
- **Status**: Verified & Implemented
- **Bounded Context**: Synchronization Engine Core

---

## 1. Objective & Requirements

Provide directory synchronization capabilities between local filesystems and remote S3 buckets (or between two S3 buckets), supporting one-way sync, bidirectional sync, and exact mirror modes.

### Key Capabilities:
1. **Sync Directions**:
   - `local-to-remote`: Synchronize local folder tree to remote S3 bucket prefix.
   - `remote-to-local`: Synchronize remote S3 bucket prefix to local folder tree.
   - `bidirectional`: Synchronize two-way changes resolving conflicts based on configured policy.
2. **Comparison Strategies**:
   - `size-only`: Fast comparison checking byte size equality.
   - `modtime-and-size`: Checks modification timestamp and size (standard default).
   - `checksum`: Validates MD5 / SHA256 / S3 ETag hash matching.
3. **Operational Modes**:
   - Standard Sync: Copies new and updated files; does NOT delete destination files.
   - Mirror (`--delete`): Deletes files in destination that do not exist in source.
   - Dry Run (`--dry-run`): Generates a complete change manifest without performing modifications.
4. **Conflict Resolution Policies**:
   - `newer-wins` (default): Overwrites with the latest modification timestamp.
   - `larger-wins`: Overwrites with the larger file size.
   - `source-wins`: Always overwrite destination.
   - `manual`: Emit conflict error and prompt user in TUI/GUI.
5. **Pattern Filtering**:
   - Support `--include` and `--exclude` glob patterns (e.g. `*.log`, `.git/*`, `node_modules/**`).

---

## 2. Sync Diff Domain Model

```go
type SyncAction string

const (
    SyncActionCreate SyncAction = "CREATE"
    SyncActionUpdate SyncAction = "UPDATE"
    SyncActionDelete SyncAction = "DELETE"
    SyncActionSkip   SyncAction = "SKIP"
)

type SyncItem struct {
    RelativePath string
    SourceSize   int64
    SourceMod    time.Time
    DestSize     int64
    DestMod      time.Time
    Action       SyncAction
    Reason       string
}

type SyncPlan struct {
    Items       []SyncItem
    TotalCreate int
    TotalUpdate int
    TotalDelete int
    TotalSkip   int
    BytesToSync int64
}
```

---

## 3. Port Interfaces

### Driving Application Service: `SyncService`
```go
type SyncService interface {
    PlanSync(ctx context.Context, req SyncRequest) (SyncPlan, error)
    ExecuteSync(ctx context.Context, plan SyncPlan, opts SyncOptions) (<-chan SyncProgress, error)
}
```

---

## 4. Acceptance Criteria & Validation

1. **Dry-Run Non-Destructiveness**: Running `kumokura sync --dry-run` produces an identical diff manifest to real execution while writing zero bytes to disk or remote buckets.
2. **Mirror Mode Accuracy**: When `--delete` is enabled, files present on destination but missing from source are added as `SyncActionDelete` items. When `--delete` is omitted, extra destination files are preserved.
3. **ModTime Skew Tolerance**: Files whose modification times differ by less than 1 second (FAT / S3 timestamp truncation window) and have identical sizes are marked `SKIP`.
4. **Zero-Diff Optimization**: Running sync on two identical trees returns a `SyncPlan` with 0 operations and completes in sub-second time.
