# Kumokura System Architecture

Kumokura is engineered following strict **Domain-Driven Design (DDD)** and **Hexagonal Architecture (Ports and Adapters)**. The system provides high-performance S3 management across three primary driving presentation targets (CLI, TUI, Desktop GUI) while sharing a single unified, storage-agnostic application core.

---

## 🏛️ Hexagonal System Topology

```
+-----------------------------------------------------------------------------------------+
|                                  PRESENTATION ADAPTERS                                  |
|         CLI (Cobra)       |       TUI (Bubble Tea)       |    Desktop (Fyne v2 Native)  |
+-----------------------------------------------------------------------------------------+
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
|                                    APPLICATION LAYER                                    |
|   AccountService   |   BucketService   |   ObjectService   |   TransferService |  Sync  |
+-----------------------------------------------------------------------------------------+
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
|                                      DOMAIN LAYER                                       |
|    Accounts        |      Buckets      |      Objects      |      Transfers    |  Sync  |
+-----------------------------------------------------------------------------------------+
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
|                                   DRIVEN ADAPTERS                                       |
|   SQLite DB WAL    |   OS Keyring/AES  |   AWS SDK v2 S3   |  MinIO Compat | Filesystem |
+-----------------------------------------------------------------------------------------+
```

---

## 📦 Layer Boundaries & Responsibilities

### 1. Presentation Layer (Driving Adapters)
- **CLI (`cmd/kumokura`, `internal/adapters/cli/`)**: Built on Cobra and Viper. Translates shell arguments and flags into application use case calls. Emits formatted ASCII tables or structured JSON.
- **TUI (`cmd/kumokura-tui`, `internal/adapters/tui/`)**: Built on Bubble Tea v2, Bubbles, and Lip Gloss. Implements The Elm Architecture (TEA) with dual-pane navigation, live fuzzy filtering, and responsive viewports.
- **Desktop GUI (`cmd/kumokura-desktop`, `internal/presentation/desktop/`)**: Built on Fyne v2 (`fyne.io/fyne/v2`) providing pure Go hardware-accelerated desktop rendering, split viewports, and native file dialogues. Communicates directly with Go application services without webview overhead.

*Rule*: Presentation adapters contain **zero business logic**, zero cloud SDK imports, and zero custom data transformation algorithms.

### 2. Application Core Layer
- Located in `internal/core/application/`.
- Houses use case orchestrators: `AccountService`, `BucketService`, `ObjectService`, `TransferService`, and `SyncService`.
- Coordinates domain entities, enforces transaction boundaries, dispatches domain events, and manages transfer concurrency governors (AIMD).

### 3. Pure Domain Layer
- Located in `internal/core/domain/`.
- **Zero external dependencies** outside the Go standard library.
- Defines core entities (`Account`, `Bucket`, `StorageObject`, `TransferJob`, `TransferPart`, `SyncPlan`).
- Defines driven port interfaces (`ObjectStoragePort`, `CredentialStorePort`, `TransferLedgerPort`, `FilesystemPort`).
- Encapsulates pure business invariants (S3 bucket naming validation, chunk size boundary calculations, ETag verification, checksum verification).

### 4. Infrastructure Layer (Driven Adapters)
- Located in `internal/adapters/`.
- **Storage Adapter (`storage/s3/`)**: Implements `ObjectStoragePort` via AWS SDK for Go v2 with custom HTTP transport pools.
- **Persistence Adapter (`persistence/sqlite/`)**: Implements `TransferLedgerPort` and `AccountRepositoryPort` using `modernc.org/sqlite` in WAL mode.
- **Credential Adapter (`credentials/keyring/`)**: Implements `CredentialStorePort` using native OS Keyrings (`zalando/go-keyring`) with an AES-256-GCM file vault fallback.
- **Filesystem Adapter (`fs/`)**: Implements `FilesystemPort` for local disk operations, chunk section readers, and streaming writers.

---

## 🧩 Bounded Contexts

### 1. Accounts & Credentials Context
- Domain models: `Account`, `AccountType`, and `Credentials`.
- Strict validation invariants: Account names must be alphanumeric and bounded (1–64 characters).
- Driven adapter stores credentials securely in OS Keyring with an AES-256-GCM encrypted fallback file for headless Linux environments.

### 2. Providers & Capabilities Context
- Provides a capability matrix distinguishing full AWS features from provider subsets (e.g. Cloudflare R2 lacks object locking; MinIO recommends path-style addressing).
- Normalizes endpoint URLs and handles regional routing logic.

### 3. Buckets & Objects Context
- Pure Go domain models for buckets, objects, prefixes, versioning states, and tags.
- Streaming object uploads and downloads via decoupled `io.Reader` and `io.ReadCloser` boundaries.
- Presigned URL generation with configurable time-to-live.

### 4. Transfers & Buffers Context
- High-throughput transfer engine featuring a tiered memory buffer pool (`sync.Pool`) preventing heap fragmentation during multi-gigabyte transfers.
- Checkpoint persistence in SQLite WAL enabling instant pause and resume of interrupted multipart uploads.
- Dynamic Additive Increase, Multiplicative Decrease (AIMD) concurrency governor.

### 5. Directory Synchronization Context
- Bidirectional and one-way diff comparison engine supporting modtime skew tolerance (FAT/S3), checksum comparisons, conflict resolution policies, and non-destructive dry-run planning.

---

## 🔄 Data Flow for Transfers

```
[User Action: Upload 50GB File]
               |
               v
  [Presentation Adapter (CLI / TUI / GUI)]
               |
               v
  [Application Layer: TransferService]
               |
               v
  [Domain: Compute Part Size (e.g. 16 MiB, 3125 parts)]
               |
               v
  [Driven Adapter: TransferLedgerPort (SQLite WAL)]
   --> Register Job & Parts as PENDING
               |
               v
  [Driven Adapter: ObjectStoragePort (AWS SDK v2)]
   --> CreateMultipartUpload -> Receive UploadID
               |
               v
  [Worker Pool with sync.Pool Buffers]
   --> Concurrently read sections, stream to S3, record part ETag in WAL
               |
               v
  [CompleteMultipartUpload -> Mark COMPLETED in Ledger]
```

---

## 🔗 Related Pages
- [[ADR-0001-Architecture]]
- [[Transfer-Engine]]
- [[Security-and-Keyring]]
- [[Specification-Constitution]]
