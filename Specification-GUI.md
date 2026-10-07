# Specification: Desktop Graphical User Interface (GUI)

- **Spec ID**: SPEC-008
- **Status**: Verified & Implemented
- **Bounded Context**: Primary Driving Adapter (GUI)

---

## 1. Objective & Requirements

Provide a responsive desktop application built with Fyne v2 (`fyne.io/fyne/v2`). The desktop GUI provides visual ergonomics, fast object browsing, detail inspection, and real-time transfer telemetry while communicating cleanly with the Go Hexagonal core.

### Key Capabilities:
1. **Multi-Account Profile Switcher**:
   - Visual profile management modal: add, edit, test connection, and delete accounts.
   - Provider templates for AWS, Cloudflare R2, MinIO, Wasabi, Backblaze B2.
2. **Object Storage Workspace**:
   - Split-view navigation: Left sidebar bucket tree + Right main object explorer.
   - Virtual folder breadcrumb bar with click-to-navigate.
   - File table view & grid thumbnail view modes.
   - Drag-and-drop upload zone: drag files or folders from OS desktop directly into bucket table to trigger upload.
   - Multi-select actions: download multiple objects, batch delete, generate batch presigned links.
3. **Transfer Drawer & Real-Time Telemetry**:
   - Slide-out bottom/side transfer manager panel.
   - Live speed gauges (MB/s), total progress percentage, active multipart part chips.
   - Pause, resume, and cancel transfer controls.
   - Persistent transfer history loaded from SQLite WAL ledger.
4. **Desktop Integration**:
   - Native OS file dialogs (`runtime.OpenFileDialog`, `runtime.OpenDirectoryDialog`, `runtime.SaveFileDialog`).
   - Native OS completion notifications.
   - Dark / Light / System auto-detecting color themes.

---

## 2. Architecture & IPC Bridge

```
+-----------------------------------------------------------------------------------------+
|                                NATIVE FYNE V2 DESKTOP GUI                               |
+-----------------------------------------------------------------------------------------+
|                                                                                         |
|   +---------------------------------------------------------------------------------+   |
|   | Views / Widgets: AccountSelect, BucketList, ObjectTable, DetailsCard, Transfers |   |
|   +---------------------------------------------------------------------------------+   |
|                                            |                                            |
|                                  In-Memory Event Dispatch                               |
|                                            v                                            |
|   +---------------------------------------------------------------------------------+   |
|   |                           NATIVE PRESENTATION ADAPTER                           |   |
|   |                        `internal/presentation/desktop`                          |   |
|   +---------------------------------------------------------------------------------+   |
|                                            |                                            |
+-----------------------------------------------------------------------------------------+
                                            |
                                            v
+-----------------------------------------------------------------------------------------+
|                                APPLICATION CONTAINER                                    |
|             BucketService, TransferEngineService, AccountService                        |
+-----------------------------------------------------------------------------------------+

---

## 3. Desktop Application Architecture

```go
type DesktopApp struct {
    container *bootstrap.AppContainer
    fyneApp   fyne.App
    window    fyne.Window

    accounts        []*accountDomain.Account
    selectedAccount *accountDomain.Account
    buckets         []bucketDomain.Bucket
    selectedBucket  string
    objects         []objectDomain.Object
    jobs            []transferDomain.TransferJob
}
```
---

## 4. Acceptance Criteria & Validation

1. **Lightweight Idle Footprint**: Idle memory consumption stays under 60MB RAM across all supported operating systems.
2. **Native Drag-and-Drop**: Dragging a 10GB file from macOS Finder or Windows Explorer triggers `QueueUploads` in Go and initiates chunked multipart transfer.
3. **Zero Plaintext Credentials in UI**: The UI never stores unencrypted secrets; credentials entered are passed through Go domain services and persisted directly to OS Keyring.
4. **Automated GUI Unit Tests**: Automated unit tests exercise desktop app initialization, account switching, object filtering, and formatting.
