# Kumokura Project Constitution

## Preamble

Kumokura is an open-source, high-performance, cross-platform object storage client built in Go. It empowers software engineers, DevOps practitioners, and systems administrators to manage S3-compatible cloud storage through three primary modalities: a terminal command-line interface (CLI), an interactive terminal user interface (TUI), and a modern desktop graphical user interface (GUI).

To guarantee software durability, performance, maintainability, and architectural integrity over decades, all contributors and automated systems developing Kumokura MUST strictly adhere to the non-negotiable principles set forth in this Constitution.

---

## Article I: Non-Negotiable Core Principles

### Section 1: The Unified Core Rule
1. There is exactly ONE core engine in Kumokura. All domain logic, transfer coordination, directory scanning, checkpoint recovery, credential management, and cloud provider adapters live in the internal domain and application layer.
2. The CLI (`cmd/kumokura`), the TUI (`internal/adapters/tui`), and the GUI (`internal/presentation/desktop`) are thin primary driving adapters.
3. Under NO circumstances shall business logic, S3 API calls, transfer calculations, or credential handling be re-implemented inside UI components, Cobra command actions, or desktop widgets.

### Section 2: The Absolute No-Code-Comments Rule
1. **CRITICAL MANDATE**: Source code files MUST NOT contain inline source code comments, header comments, block comments, or explanatory annotations.
2. This applies unconditionally to:
   - Go source files (`*.go`)
   - SQL schema and migration files (`*.sql`)
   - Test files (`*_test.go`)
   - Configuration files (`*.yaml`, `*.json`)
3. Code MUST be self-documenting through clear, unambiguous domain nomenclature, well-defined types, short functions, and exhaustive test suites.
4. Architectural rationale, data structures, algorithms, and operational decisions MUST be documented thoroughly in Markdown documents (`wiki/`, `docs/`, `specs/`).

### Section 3: The Real-Implementation-Only Rule (Zero Stubs)
1. Kumokura prohibits placeholders, fake fallbacks, mock shims in production code, no-ops, and `TODO: implement later` shortcuts.
2. Every feature merged into Kumokura MUST be a complete, end-to-end working implementation that satisfies all acceptance criteria.
3. If an external dependency or platform API is unavailable, the code must return a typed, actionable error explaining the prerequisite rather than returning simulated data.

---

## Article II: DDD & Hexagonal Architecture Standards

Kumokura is structured strictly following Domain-Driven Design (DDD) and Hexagonal Architecture (Ports and Adapters):

```
+---------------------------------------------------------------------------------+
|                              DRIVING ADAPTERS                                   |
|   CLI (Cobra)         |       TUI (Bubble Tea)       |       GUI (Fyne v2)      |
+---------------------------------------------------------------------------------+
                                      |
                                      v
+---------------------------------------------------------------------------------+
|                             APPLICATION LAYER                                   |
|       Use Cases, Orchestrators, Transfer Coordinator, Account Service           |
+---------------------------------------------------------------------------------+
                                      |
                                      v
+---------------------------------------------------------------------------------+
|                                DOMAIN LAYER                                     |
|     Entities, Value Objects, Domain Events, Repository Interfaces, Services     |
+---------------------------------------------------------------------------------+
                                      ^
                                      |
+---------------------------------------------------------------------------------+
|                              DRIVEN ADAPTERS                                    |
|   AWS SDK v2 Adapter  |  SQLite WAL Ledger  |  OS Keyring  |  Local Filesystem  |
+---------------------------------------------------------------------------------+
```

### Section 1: Domain Layer Integrity
- Located in `internal/core/domain/`.
- Must have **ZERO external dependencies** outside the Go standard library.
- Defines core entities (`Account`, `Bucket`, `ObjectKey`, `ObjectMetadata`, `TransferJob`, `TransferPart`, `SyncPlan`).
- Defines driven port interfaces (`ObjectStoragePort`, `CredentialStorePort`, `TransferLedgerPort`, `FilesystemPort`).
- Encapsulates pure business invariants (S3 bucket naming validation, chunk size boundary calculations, ETag verification).

### Section 2: Application Layer
- Located in `internal/core/application/`.
- Coordinates domain entities and invokes driven ports to execute business use cases (`CreateBucketUseCase`, `TransferEngineService`, `SyncDirectoryUseCase`).
- Houses transaction boundaries, event dispatching, and AIMD transfer governors.

### Section 3: Driven Adapters
- Located in `internal/adapters/storage/s3/`, `internal/adapters/persistence/sqlite/`, `internal/adapters/credentials/keyring/`, `internal/adapters/fs/`.
- Implement domain port interfaces using concrete third-party libraries (`aws-sdk-go-v2`, `modernc.org/sqlite`, `zalando/go-keyring`).
- Third-party SDK structs and HTTP primitives MUST NEVER leak into the domain or application layers.

### Section 4: Driving Adapters
- CLI: `internal/adapters/cli/` and entrypoint `cmd/kumokura/`.
- TUI: `internal/adapters/tui/` adhering to Bubble Tea v2 / gh-dash visual paradigms.
- GUI: `internal/presentation/desktop/` implementing native Fyne v2 components.

---

## Article III: Performance & Engineering Standards

1. **Memory Discipline**:
   - High-throughput pipelines MUST NOT allocate arbitrary byte slices. All data buffers for uploads and downloads MUST utilize `sync.Pool`-managed buffers.
   - Streaming primitives (`io.Reader`, `io.Writer`, `io.SectionReader`) MUST be favored over loading full objects into RAM.
2. **Database Concurrency**:
   - Embedded SQLite databases MUST always operate with Write-Ahead Logging (`PRAGMA journal_mode=WAL;`), synchronous normal, and busy timeouts configured.
3. **Pure Presentation**:
   - TUI `View()` functions and desktop GUI widget bindings MUST be pure presentation functions with zero direct S3 I/O or state mutations outside designated worker goroutines.
4. **Resilience & Checkpointing**:
   - Any transfer exceeding the multipart threshold MUST record part state in the transfer ledger before initiating the network call.

---

## Article IV: Quality Assurance & Testing Rigor

1. **Unit Testing**:
   - All domain entities, value objects, and algorithms MUST have $\ge 90\%$ test coverage.
2. **Integration Testing**:
   - S3 port adapters MUST pass automated integration test suites executed against a containerized MinIO test server.
3. **TUI Automated Testing**:
   - Bubble Tea models MUST be tested using headless simulated `tea.Msg` queues (`tea.WindowSizeMsg`, `tea.KeyMsg`), verifying deterministic state transitions and responsive rendering without opening interactive terminals.
4. **GUI Automated Testing**:
   - Desktop GUI components and view models MUST be verified using automated Go unit tests in `internal/presentation/desktop/`.
5. **No Broken Windows**:
   - All builds, linters (`golangci-lint`), and tests MUST pass with zero warnings or errors prior to release tagging.
