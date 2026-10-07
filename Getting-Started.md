# Getting Started with Kumokura

Kumokura (雲蔵) is a high-performance, cross-platform S3 storage manager written in Go. This guide walks you through installation, building the binaries, configuring your first storage accounts, and launching the CLI, TUI, and Desktop GUI interfaces.

---

## 📦 Prerequisites & System Requirements

- **Go**: 1.24+ (Toolchain 1.26 recommended)
- **CGO**: Required for native GUI compilation (OpenGL/Wayland/X11 headers on Linux). Zero CGO required for CLI and TUI if needed.
- **No Node.js or npm required**: Desktop GUI is 100% native Go using Fyne v2.
- **Supported Operating Systems**:
  - Linux (amd64, arm64) — Wayland & X11 supported (libGL, Wayland/X11)
  - macOS (Apple Silicon, Intel) — macOS 11+
  - Windows 10 / 11 (amd64)

---

## 🛠️ Building from Source

Clone the repository and compile the binaries:

```bash
git clone https://github.com/sekai-labs/kumokura.git
cd kumokura

# Build all release binaries using Makefile:
make build

# Or compile individually with standard Go toolchain:
go build -o bin/kumokura ./cmd/kumokura
go build -o bin/kumokura-tui ./cmd/kumokura-tui
go build -tags wayland -o bin/kumokura-desktop ./cmd/kumokura-desktop

To install `kumokura` into your system `$GOPATH/bin`:

```bash
go install ./cmd/kumokura
go install ./cmd/kumokura-tui
```

---

## 🔑 Adding Storage Accounts

Kumokura stores all credentials securely using your operating system's native keyring (macOS Keychain, Windows Credential Manager, or Linux Secret Service) with zero plaintext disk leakage.

### 1. Amazon Web Services (AWS S3)

```bash
kumokura account add \
  --name aws-prod \
  --type AWS \
  --region us-east-1 \
  --access-key AKIAIOSFODNN7EXAMPLE \
  --secret-key wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

### 2. MinIO (Local or Self-Hosted)

```bash
kumokura account add \
  --name local-minio \
  --type MinIO \
  --endpoint http://127.0.0.1:9000 \
  --path-style \
  --access-key minioadmin \
  --secret-key minioadmin
```

### 3. Cloudflare R2

```bash
kumokura account add \
  --name r2-assets \
  --type CloudflareR2 \
  --endpoint https://<ACCOUNT_ID>.r2.cloudflarestorage.com \
  --region auto \
  --access-key <R2_ACCESS_KEY_ID> \
  --secret-key <R2_SECRET_ACCESS_KEY>
```

### 4. Wasabi Hot Cloud Storage

```bash
kumokura account add \
  --name wasabi-backup \
  --type Wasabi \
  --endpoint https://s3.us-central-1.wasabisys.com \
  --region us-central-1 \
  --access-key <WASABI_ACCESS_KEY> \
  --secret-key <WASABI_SECRET_KEY>
```

### 5. Verify Account Connectivity

```bash
kumokura account test aws-prod
```

---

## 🚀 Choosing Your Interface

### 1. Command-Line Interface (CLI)
Ideal for shell scripts, cron jobs, and terminal automation.

```bash
# List all buckets
kumokura bucket list

# Mirror sync a directory
kumokura sync ./build s3://my-bucket/web/ --delete
```
*See the full [[CLI-Reference]] for syntax and flag details.*

### 2. Terminal User Interface (TUI)
Dual-pane, keyboard-driven dashboard inspired by `gh-dash` and `mc`.

```bash
kumokura-tui
# Or via CLI sub-command:
kumokura tui
```
*See the full [[TUI-Guide]] for keyboard navigation and layout details.*

### 3. Desktop Graphical Interface (GUI)
Full native Fyne v2 desktop workstation consuming <60MB RAM.

```bash
kumokura-desktop
```
*See the full [[Desktop-GUI-Guide]] for drag-and-drop operations and telemetry visualizers.*

---

## 📖 Next Steps

- Explore [[Architecture]] to understand Kumokura's Hexagonal Design.
- Review [[Transfer-Engine]] to see how multi-part chunking and buffer pools maximize bandwidth.
- Check [[Provider-Compatibility]] for cloud-specific capabilities.
