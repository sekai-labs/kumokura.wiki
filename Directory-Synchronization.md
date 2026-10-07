# Directory Synchronization Engine

Kumokura includes a built-in, high-performance directory synchronization engine capable of syncing file hierarchies between local disks and S3 buckets (or between two S3 buckets).

---

## 🚀 Core Capabilities

1. **Flexible Sync Directions**:
   - `local-to-remote`: Mirror or update local folder tree to remote S3 prefix.
   - `remote-to-local`: Pull remote S3 prefix down to local directory tree.
   - `bidirectional`: Synchronize two-way changes resolving conflicts based on configurable policies.

2. **Operation Modes**:
   - **Standard Sync**: Copies new and modified files; leaves non-existing files untouched.
   - **Exact Mirror (`--delete`)**: Deletes files in destination that no longer exist in the source directory.
   - **Dry Run (`--dry-run`)**: Generates a detailed operation execution manifest without performing any modifications.

3. **Comparison Strategies**:
   - `modtime` (default): Checks modification timestamp and size. Includes a 1-second timestamp skew tolerance to accommodate filesystem precision variations (e.g., FAT vs. Ext4 vs. S3 ISO timestamps).
   - `size-only`: Rapid heuristic comparing file byte lengths only.
   - `checksum`: Computes and compares MD5, SHA256, or S3 multipart ETags.

---

## ⚙️ Three-Way Diff Planning Algorithm

The synchronization engine models differences using a lightweight operation graph:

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
```

```
[Local File Tree]                  [Remote S3 Prefix]
       |                                   |
       v                                   v
[Fast Local Scanner]              [Paginated ListObjectsV2]
       \                                   /
        \                                 /
         v                               v
       [Three-Way Diff Engine & Comparator]
                        |
                        +---> Respects --exclude / --include globs
                        +---> Checks modtime / size / checksum
                        +---> Applies conflict resolution policy
                        |
                        v
                 [Sync Execution Plan]
                  - CREATE: 142 items
                  - UPDATE: 12 items
                  - DELETE: 4 items (if --delete enabled)
                  - SKIP:   8,420 items
                        |
                        v
          [Pipelined Concurrent Transfer Engine]
```

---

## 🛡️ Conflict Resolution Policies

When running in bidirectional sync mode or when files have been modified concurrently on both ends:

| Policy | Behavior |
| :--- | :--- |
| `newer-wins` (default) | Compares timestamps and selects the file with the most recent modification time. |
| `larger-wins` | Overwrites with the file containing the larger byte size. |
| `source-wins` | Source file always overrides destination regardless of timestamps. |
| `manual` | Halts with a typed conflict error; prompts user in TUI/GUI to select the keeper. |

---

## 🔍 Pattern Filtering

Kumokura supports standard Unix glob syntax for selective synchronization:

```bash
kumokura sync ./project-repo s3://my-backup/repo/ \
  --exclude ".git/**" \
  --exclude "node_modules/**" \
  --exclude "*.tmp" \
  --exclude "*.log" \
  --include "*.env.production"
```

---

## 🔗 Related Pages
- [[Specification-Directory-Sync]]
- [[Transfer-Engine]]
- [[CLI-Reference]]
