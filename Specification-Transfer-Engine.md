# Specification: High-Performance Transfer Engine

- **Spec ID**: SPEC-004
- **Status**: Verified & Implemented
- **Bounded Context**: Transfer Execution Core

---

## 1. Objective & Requirements

The Transfer Engine is the core computational engine responsible for moving gigabytes and terabytes of data between local filesystems and remote S3 object stores. It matches the throughput of dedicated utilities like `s5cmd` and `rclone` while guaranteeing memory boundedness and crash resilience.

### Functional Requirements:
1. High-throughput file uploads (local to S3) and downloads (S3 to local).
2. Automatic promotion to S3 Multipart Upload for files $\ge 16\text{ MiB}$.
3. Dynamic concurrency adjustment (AIMD) based on real-time network throughput and throttling feedback.
4. Memory-bounded buffer pooling via `sync.Pool` with a strict configurable RAM ceiling.
5. SQLite WAL-backed checkpointing for multi-part uploads with seamless resume after interruption.
6. Real-time telemetry streaming: bytes transferred, instantaneous throughput (MB/s), active part status, percentage complete, ETA.
7. Bandwidth throttling using a token-bucket rate limiter.
8. Recursive directory upload and download handling.

---

## 2. Domain Model & Ledger Schema

```
+---------------------------------------------------------------------------------+
|                                  TransferJob                                    |
+---------------------------------------------------------------------------------+
| - ID: string (UUIDv4)                                                           |
| - Direction: TransferDirection (Upload, Download)                               |
| - SourcePath: string                                                            |
| - TargetBucket: string                                                          |
| - TargetKey: string                                                             |
| - TotalBytes: int64                                                             |
| - TransferredBytes: int64                                                       |
| - UploadID: string (S3 Multipart Upload ID, if applicable)                      |
| - PartSize: int64                                                               |
| - TotalParts: int                                                               |
| - Status: JobStatus (Queued, Running, Paused, Completed, Failed, Cancelled)     |
| - ErrorMessage: string                                                          |
| - CreatedAt: time.Time                                                          |
| - UpdatedAt: time.Time                                                          |
+---------------------------------------------------------------------------------+

+---------------------------------------------------------------------------------+
|                                  TransferPart                                   |
+---------------------------------------------------------------------------------+
| - JobID: string                                                                 |
| - PartNumber: int                                                               |
| - ByteOffset: int64                                                             |
| - Size: int64                                                                   |
| - ETag: string                                                                  |
| - Status: PartStatus (Pending, InFlight, Completed, Failed)                     |
| - Retries: int                                                                  |
+---------------------------------------------------------------------------------+
```

### SQLite WAL Ledger Schema (`transfer_ledger.sql`):
```sql
CREATE TABLE IF NOT EXISTS transfer_jobs (
    id TEXT PRIMARY KEY,
    direction TEXT NOT NULL,
    source_path TEXT NOT NULL,
    target_bucket TEXT NOT NULL,
    target_key TEXT NOT NULL,
    total_bytes INTEGER NOT NULL,
    upload_id TEXT,
    part_size INTEGER NOT NULL,
    total_parts INTEGER NOT NULL,
    status TEXT NOT NULL,
    error_message TEXT,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);

CREATE TABLE IF NOT EXISTS transfer_parts (
    job_id TEXT NOT NULL,
    part_number INTEGER NOT NULL,
    byte_offset INTEGER NOT NULL,
    part_size INTEGER NOT NULL,
    etag TEXT,
    status TEXT NOT NULL,
    retries INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (job_id, part_number),
    FOREIGN KEY (job_id) REFERENCES transfer_jobs(id) ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_transfer_parts_lookup ON transfer_parts(job_id, status);
```

---

## 3. Transfer Engine Workflow & State Machine

```
[Start Transfer Request]
           |
           v
[Check Total Size]
    |               |
    | < 16 MiB      | >= 16 MiB
    v               v
[Single PutObject]  [Calculate Part Size & Parts Count]
    |               |
    |               v
    |         [Register Job & Parts in SQLite WAL]
    |               |
    |               v
    |         [CreateMultipartUpload -> get UploadID]
    |               |
    |               v
    |         [Worker Pool pulls Part Tasks]
    |           - Acquire sync.Pool buffer
    |           - Read SectionReader chunk
    |           - UploadPart HTTP call
    |           - Record ETag in SQLite WAL
    |           - Release buffer back to sync.Pool
    |               |
    |               v
    |         [All Parts Completed?]
    |               | YES
    |               v
    |         [CompleteMultipartUpload with assembled ETags]
    |               |
    v               v
[Mark Job COMPLETED in Ledger]
```

---

## 4. Port Interfaces

### Driven Port: `TransferLedgerPort`
```go
type TransferLedgerPort interface {
    CreateJob(ctx context.Context, job TransferJob, parts []TransferPart) error
    UpdateJobStatus(ctx context.Context, jobID string, status JobStatus, err string) error
    UpdatePartCompleted(ctx context.Context, jobID string, partNumber int, etag string) error
    GetJob(ctx context.Context, jobID string) (TransferJob, []TransferPart, error)
    ListActiveJobs(ctx context.Context) ([]TransferJob, error)
    DeleteJob(ctx context.Context, jobID string) error
}
```

### Driving Port: `TransferEngineService`
- `QueueUpload(ctx, srcLocalPath, targetBucket, targetKey, opts) (JobID, error)`
- `QueueDownload(ctx, srcBucket, srcKey, destLocalPath, opts) (JobID, error)`
- `ResumeJob(ctx, jobID) error`
- `PauseJob(ctx, jobID) error`
- `CancelJob(ctx, jobID) error`
- `SubscribeProgress(ctx, jobID) (<-chan ProgressEvent, error)`

---

## 5. Acceptance Criteria & Validation

1. **Crash Resume Integrity**: If a 1GB file upload is killed halfway, invoking `ResumeJob` reads the SQLite ledger, skips all existing parts, and finishes uploading the remaining parts with a valid final object MD5/ETag.
2. **Memory Ceiling Guarantee**: Uploading an 8GB file with 64 concurrency does not exceed the configured maximum buffer memory (512 MiB total RSS allocation).
3. **Throttling Resilience**: If S3 responds with HTTP 503 Slow Down, the engine triggers exponential backoff, reduces concurrency via AIMD, and retries the part up to 5 times before failing.
4. **Zero-Byte Uploads**: Uploading a 0-byte file succeeds via `PutObject` without error.
