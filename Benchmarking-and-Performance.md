# Benchmarking & Performance Methodology

To validate that Kumokura matches and outperforms industry-standard tools like `s5cmd`, `rclone`, and AWS CLI, our automated performance test suite in `tests/performance/` follows a standardized, reproducible protocol.

---

## 🏎️ Performance Goals & Bottlenecks

High-throughput object storage operations face unique bottlenecks distinct from local disk I/O:

1. **Network Latency & Round-Trip Time (RTT)**:
   - S3 operations are bounded by HTTPS handshakes and TLS session negotiation.
   - Performing synchronous serial requests over high-latency WAN connections cripples throughput (e.g., uploading 10,000 50KB files serially at 50ms RTT yields a theoretical maximum of only ~20 files/sec, or ~1 MB/s, regardless of available 10Gbps bandwidth).
   - Kumokura addresses this with **pipelined directory scanning** and **persistent HTTP keep-alive connection pools** (500 idle connections).

2. **Garbage Collection (GC) Pressure & Allocation Churn**:
   - Naive worker pools allocate arbitrary byte slices (`make([]byte, partSize)`) per worker.
   - At 64 concurrent 16MB part uploads, this churns 1GB of memory per pipeline wave, triggering Go GC stop-the-world pauses.
   - Kumokura eliminates this via **`sync.Pool` tiered buffers** and a global memory ceiling semaphore.

3. **Rate Limiting & HTTP 503 Slow Down**:
   - Aggressive fixed concurrency causes S3 providers to return HTTP 503 Slow Down or 429 Too Many Requests.
   - Kumokura uses an **AIMD (Additive Increase, Multiplicative Decrease)** concurrency governor with exponential jitter.

4. **Crash Recovery on Multi-Gigabyte Payloads**:
   - Checkpoint-based WAL ledger enables instant resumption without re-transferring already uploaded parts.

---

## 📊 Standard Workload Definitions

| Workload | Dataset Profile | Primary Bottleneck Tested | Target Metric |
| :--- | :--- | :--- | :--- |
| **Workload A (Many Small Files)** | 10,000 files $\times$ 10 KiB (~100 MiB total) | Directory scanner throughput, HTTP connection reuse, metadata latency | $\ge$ 500 objects/sec |
| **Workload B (Medium Mixed Dataset)** | 1,000 files $\times$ 1 MiB + 100 files $\times$ 10 MiB (~2 GiB total) | Bimodal worker scheduling, memory stability | $\ge$ 400 MB/s (10Gbps link) |
| **Workload C (Single Giant File)** | 1 file $\times$ 10 GiB | Multipart chunking, buffer pool reuse, AIMD governor | Saturate link, $\le$ 512 MB RSS |
| **Workload D (Directory Sync Simulation)**| 5,000 remote / 5,000 local files (500 mod, 200 del, 300 new)| Fast listing, ETag comparison, minimal diff computation | Diff completed in $< 1.5$s |

---

## 🧪 Test Environment Architecture

```
+-----------------------------------------------------------------------------------------+
|                               BENCHMARK HARNESS RUNNER                                  |
+-----------------------------------------------------------------------------------------+
|                                             |                                           |
|       Local Isolated MinIO Server           |           Public Cloud Endpoints          |
|       - Docker container pinned to CPU cores|           - AWS S3 (us-east-1)            |
|       - Linux tc-netem simulated latency    |           - Cloudflare R2                 |
|         (20ms RTT, 100 Mbps - 10 Gbps)      |           - Wasabi Hot Cloud Storage      |
+-----------------------------------------------------------------------------------------+
```

### Metrics Monitored:
- **Wall-Clock Duration (s)**: Total elapsed time from invocation to completion.
- **Throughput (MB/s & Objects/s)**: Effective payload bandwidth.
- **Peak RSS Memory (MB)**: Maximum resident set size recorded via Go runtime `memstats`.
- **Allocations per Operation (allocs/op)**: Measured via `go test -benchmem`.

---

## 📈 Running the Benchmarks

To execute the automated performance test suite locally:

```bash
# Run automated performance tests
go test -v -tags wayland ./tests/performance/...

# Run specific throughput or memory test cases
go test -v -tags wayland -run TestPerformanceHighConcurrencyThroughput ./tests/performance/...
```

---

## 🔗 Related Pages
- [[Transfer-Engine]]
- [[Research-and-Competitor-Analysis]]
- [[ADR-0002-Transfer-Engine]]
