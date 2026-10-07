# High-Performance Transfer Engine

The Kumokura Transfer Engine is responsible for moving gigabytes and terabytes of data between local filesystems and remote S3 object stores with maximum throughput, bounded memory footprint, and crash resilience.

---

## 🎯 Architecture Overview

```
+-----------------------------------------------------------------------------------------+
|                                KUMOKURA TRANSFER ENGINE                                 |
+-----------------------------------------------------------------------------------------+
|                                                                                         |
|   +-----------------------+     +----------------------+     +----------------------+   |
|   |  Directory Scanner    | --> | Task Dispatcher      | --> | Dynamic AIMD         |   |
|   |  (Pipelined Channel)  |     | (Priority Work Queue)|     | Concurrency Governor |   |
|   +-----------------------+     +----------------------+     +----------+-----------+   |
|                                                                         |               |
|                                         +-------------------------------+               |
|                                         |                                               |
|               +-------------------------v-------------------------+                     |
|               |              Worker Pool Execution                |                     |
|               |  +--------------------+    +--------------------+ |                     |
|               |  | Small File Worker  |    | Multipart Worker   | |                     |
|               |  | (Single PutObject) |    | (Chunked Pipeline) | |                     |
|               |  +--------------------+    +---------+----------+ |                     |
|               +--------------------------------------|------------+                     |
|                                                      |                                  |
|               +-----------------------+              |   +----------------------+       |
|               | sync.Pool Sized       |<-------------+   | SQLite WAL           |       |
|               | Buffer Allocator      |                  | Checkpoint Ledger    |       |
|               +-----------------------+                  +----------------------+       |
+-----------------------------------------------------------------------------------------+
```

---

## ⚡ Core Engine Features

### 1. Bimodal Worker Scheduling
Small files and giant files experience completely different operational bottlenecks:
- **Small Files (< 16 MiB)**: The primary bottleneck is HTTP handshakes, TLS session negotiation, and metadata catalog latency. Kumokura processes these via high-concurrency atomic `PutObject` calls using a pooled persistent HTTP transport (up to 500 idle keep-alive connections).
- **Large Files ($\ge$ 16 MiB)**: The primary bottleneck is bandwidth saturation and memory churn. Kumokura automatically promotes these to S3 Multipart Uploads, chunking the payload and streaming concurrent parts using a single shared read-only OS file descriptor via `io.NewSectionReader`.

---

### 2. Adaptive Chunk Calculator
Amazon S3 imposes hard bounds on multipart uploads:
- Minimum part size: 5 MiB (except final part).
- Maximum part size: 5 GiB.
- Maximum number of parts per object: 10,000 parts.
- Maximum single object size: 5 TiB.

Kumokura dynamically determines the optimal part size:

```
Function CalculatePartSize(totalSize int64) -> int64:
  BasePartSize = 16 MiB
  If totalSize <= BasePartSize:
    Return totalSize  // Single PutObject

  // Bound parts count well below the 10,000 S3 limit (target 8,000 max)
  RequiredPartSize = Ceil(totalSize / 8,000)
  OptimalPartSize  = Max(BasePartSize, RequiredPartSize)
  Return Min(OptimalPartSize, 5 GiB)
```

| File Size Range | Part Size | Total Parts |
| :--- | :--- | :--- |
| `< 16 MiB` | Atomic (Full size) | 1 (Single Put) |
| `16 MiB – 128 GiB` | 16 MiB | $\le$ 8,000 parts |
| `128 GiB – 500 GiB` | 64 MiB | $\le$ 7,812 parts |
| `500 GiB – 5 TiB` | 256 MiB – 512 MiB | $\le$ 10,000 parts |

---

### 3. Tiered Memory Buffer Pools (`sync.Pool`)
Naive concurrent upload implementations allocate fresh byte buffers for every chunk, creating gigabytes of garbage collection churn. Kumokura eliminates heap churn:
- **Tiered Pools**: Standardized memory pools for 5 MiB, 16 MiB, and 64 MiB slices.
- **Global Memory Guard**: A global counting semaphore enforces a strict upper memory ceiling (default 512 MiB total across all running workers).
- **Buffer Recycling**: Workers borrow a buffer from `sync.Pool`, stream the chunk to S3, and immediately return it via `defer pool.Put(buf)`.

---

### 4. Dynamic Concurrency Controller (AIMD Governor)
Rather than fixing worker concurrency at a static number, Kumokura features an **Additive Increase, Multiplicative Decrease (AIMD)** governor:
- **Baseline Concurrency**: Starts at 8 concurrent workers.
- **Additive Increase ($+1$)**: For every sequence of 50 consecutive successful part uploads without latency spikes or HTTP errors, concurrency increments by $+1$ (up to maximum 64 workers).
- **Multiplicative Decrease ($-40\%$)**: Upon receiving an HTTP 503 Slow Down, 429 Too Many Requests, or connection timeout:
  $$C_{\text{new}} = \max\left(2, \lfloor C_{\text{current}} \times 0.6 \rfloor\right)$$
- **Exponential Jitter**: Workers pause with randomized exponential backoff ($T = 2^{\text{retry}} \times 100\text{ms} + \text{rand}(0, 50\text{ms})$) to avoid thundering-herd retry storms on S3 prefix partitions.

---

### 5. ACID SQLite WAL Checkpoint Ledger
Transfer progress is durably tracked in an embedded SQLite database (`transfer_ledger.sql`):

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
```

#### Resumption Lifecycle:
1. When initiating a transfer $\ge$ 16 MiB, Kumokura calls `CreateMultipartUpload`, obtains an `UploadId`, and records all planned parts with status `PENDING` in SQLite WAL.
2. When each part completes, its ETag is recorded with status `COMPLETED`.
3. If interrupted by network disconnect, power loss, or terminal exit:
   - On resumption (`kumokura transfer resume <job-id>`), the engine queries `transfer_parts WHERE status = 'COMPLETED'`.
   - Compares with remote S3 `ListParts`.
   - Skips all verified completed parts and uploads only pending parts.
   - Executes `CompleteMultipartUpload` with the final assembled ETags.

---

## 🔗 Related Pages
- [[ADR-0002-Transfer-Engine]]
- [[Specification-Transfer-Engine]]
- [[Benchmarking-and-Performance]]
