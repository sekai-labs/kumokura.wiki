# Kumokura Wiki

Welcome to the official technical documentation and architectural reference for **Kumokura (雲蔵)** — the high-performance, cross-cloud S3 storage manager written in Go featuring unified CLI, TUI, and Desktop GUI interfaces.

---

## 🌟 Executive Summary

Kumokura is built from the ground up on **Domain-Driven Design (DDD)** and **Hexagonal Architecture (Ports and Adapters)**. It resolves the classic trade-offs of cloud storage tooling by sharing a single, storage-agnostic, memory-bounded Go application core across three presentation surfaces:

1. **CLI (`kumokura`)**: POSIX-compliant, scriptable Unix utility with formatted tables and JSON outputs for automation.
2. **TUI (`kumokura-tui` / `kumokura tui`)**: Dual-pane keyboard-driven terminal dashboard inspired by `mc` and `gh-dash`, built with Bubble Tea v2 and Lip Gloss.
3. **Desktop GUI (`kumokura-desktop`)**: Full native desktop workstation built with Fyne v2 (`fyne.io/fyne/v2`), consuming `< 60MB RAM` on idle.

---

## 📚 Complete Wiki Navigation

### 🚀 Getting Started & Guides
* **[[Getting-Started]]**: Quickstart, installation, binary builds, and initial setup.
* **[[CLI-Reference]]**: Comprehensive command-line syntax, global flags, and scripting guide.
* **[[TUI-Guide]]**: Bubble Tea terminal user interface navigation, dual panes, and hotkeys.
* **[[Desktop-GUI-Guide]]**: Native Fyne v2 desktop interface manual, dual navigation, inspector, and transfer drawers.
* **[[Provider-Compatibility]]**: Cloud matrix for AWS, MinIO, Cloudflare R2, Wasabi, Backblaze B2, Ceph, and DigitalOcean.

### ⚙️ Core Architecture & Engines
* **[[Architecture]]**: System architecture, Ports & Adapters, and bounded contexts overview.
* **[[Transfer-Engine]]**: Bimodal pipelines, adaptive chunking, `sync.Pool` memory boundedness, and AIMD concurrency.
* **[[Directory-Synchronization]]**: One-way, mirror (`--delete`), and bidirectional sync diff algorithms.
* **[[Security-and-Keyring]]**: Zero-plaintext OS Keyring vault and AES-256-GCM fallback encryption.
* **[[Benchmarking-and-Performance]]**: Automated performance test suite and benchmarks against `s5cmd`, `rclone`, and AWS CLI.
* **[[Research-and-Competitor-Analysis]]**: Detailed comparative analysis and market breakdown.

### 📐 Technical Specifications
* **[[Specification-Constitution]]**: Core project principles, zero-stub rule, and engineering standards.
* **[[Specification-Account-Management]]**: Profile models, validation rules, and credential sources (SPEC-001).
* **[[Specification-Storage-Providers]]**: Provider presets, endpoint expansion, and address styles (SPEC-002).
* **[[Specification-Bucket-and-Object-Ops]]**: Bucket lifecycle, object streaming, and presigned URLs (SPEC-003).
* **[[Specification-Transfer-Engine]]**: Multipart state machine, ledger schema, and crash resumption (SPEC-004).
* **[[Specification-Directory-Sync]]**: Three-way tree comparison, conflict policies, and filters (SPEC-005).
* **[[Specification-CLI]]**: Command hierarchy, exit codes, and stdout contracts (SPEC-006).
* **[[Specification-TUI]]**: The Elm Architecture (TEA), viewports, and focus routing (SPEC-007).
* **[[Specification-GUI]]**: Native Fyne v2 desktop architecture, event routing, and hardware rendering (SPEC-008).

### 🏛️ Architecture Decision Records (ADRs)
* **[[ADR-0001-Architecture]]**: Domain-Driven Design & Hexagonal Architecture adoption.
* **[[ADR-0002-Transfer-Engine]]**: Transfer & Sync Engine architecture and crash-resilient WAL ledger.
* **[[ADR-0003-TUI-Design]]**: Terminal user interface architecture inspired by `gh-dash`.
* **[[ADR-0004-Desktop-GUI]]**: Native desktop GUI architecture utilizing Fyne v2.

### 📊 Project Tracking
* **[[Project-Status]]**: Component verification matrix and implementation sign-off.

---

## ⚡ Quick Architecture Diagram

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

*Kumokura is open-source under the MIT License. Developed by Sekai Labs.*
