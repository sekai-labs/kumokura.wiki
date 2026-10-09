# Kumokura Desktop GUI Guide

The Kumokura Desktop GUI is a lightweight, cross-platform native workstation application built with **Fyne v2** (`fyne.io/fyne/v2`). Consuming **< 60MB RAM** at idle, it provides full native desktop performance, pure Go integration, and zero webview or npm dependencies.

---

## Launching the Desktop GUI

# Build and launch the native desktop application:
make build
./bin/kumokura-desktop

# Or run directly via Go:
go run -tags wayland ./cmd/kumokura-desktop

---

## User Interface Overview

```
+-----------------------------------------------------------------------------------------+
| [Accounts v]  s3://assets-production/images/2026/          [Search Objects...] [Theme] | <- Header
+-----------------------+-------------------------------------------------+---------------+
| ACCOUNTS & BUCKETS    | OBJECT EXPLORER                                 | DETAILS       |
| v AWS Production      | [Upload] [Download] [New Folder] [Delete]       | Name: logo.png|
|   > assets-production |                                                 | Size: 450 KB  |
|   > backups-daily     | Name               Size     Storage   Modified  | ETag: "a1b2c" |
|   > public-web        | [DIR] thumbnails/  --       --        --        | Type: image/png|
| > MinIO Local         | [OBJ] logo.png     450 KB   STANDARD  10m ago   |               |
| > Cloudflare R2       | [OBJ] banner.webp  1.2 MB   STANDARD  2h ago    | [Presign URL] |
+-----------------------+-------------------------------------------------+---------------+
| TRANSFERS (2 Active, 12.4 MB/s): [=======>                ] 45%         [^ Expand]      | <- Transfer Drawer
+-----------------------------------------------------------------------------------------+
```

### 1. Header Bar
- **Account Selector**: Dropdown to switch between configured S3 providers (AWS, MinIO, Cloudflare R2, Wasabi, etc.).
- **Selected Bucket & Path**: Visual badge and hierarchy indicator showing the current active bucket and prefix.
- **Instant Search**: Real-time filtering for files in the current view.
- **Theme Selector**: Toggle between native dark mode and light mode themes.

### 2. Left Navigation Sidebar
- **Storage Profiles**: Expand or collapse configured cloud accounts.
- **Bucket List**: Displays all buckets associated with the active account, with storage size and region indicators.
- **Bucket Context Menu & Actions**: Right-click any bucket (or click the **Actions** button in the sidebar) to open a context action menu:
  - **Inspect / Properties**: Detailed modal displaying bucket name, region, creation timestamp, object count, total size, versioning status, server-side encryption algorithm, and lifecycle rule counts.
  - **Edit / Settings**: View and adjust bucket configuration parameters.
  - **Empty Bucket**: Fast batch purge modal to delete all contained objects and prefixes while preserving the bucket container.
  - **Delete Bucket**: Confirmation prompt to permanently remove empty buckets.
- **Transfers Badge**: Badge counter showing active, queued, and completed jobs.
### 3. High-Density Object Explorer
- **Robust Table Rendering & Ellipsis Fix**: Table cells use anchored container border layouts (`container.NewBorder`), preventing zero-width collapses or premature `...` truncation. Object keys, sizes, storage classes, and modification dates render across their full allocated column widths across both light and dark theme configurations.
- **Multi-Select**: Hold `Shift` or `Ctrl` / `Cmd` to select multiple objects for batch operations.
- **Context Menu**: Right-click any object to access operations: Download, Copy S3 URI, Generate Presigned URL, Edit Metadata, Delete.
- **Clean Notifications**: Unobtrusive toast alerts for critical operations without spamming notifications on routine actions like opening or browsing buckets.
### 4. Media Preview & External Player
- **Image Previews**: Selecting an image (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.svg`) displays a contained image thumbnail directly in the Details panel. Clicking the thumbnail or "Full Preview" opens a high-resolution preview modal with zoom/aspect-fit display.
- **Video & Audio Badges**: Video and audio assets are flagged with format and media badges.
- **External Player Launch**: Click **Open External** (or context menu) to open any selected file or media item with the system's default viewer or player (`xdg-open`, `open`, or `start`).

### 5. Folder Operations & Nested Relative Uploads
- **Recursive Folder Deletion**: Selecting any virtual directory/folder item (e.g. `images/`) and clicking **Delete** (or pressing `Delete`) prompts for confirmation and recursively batch-deletes all contained sub-keys and trailing directory markers.
- **Cursor-Relative Nested Uploads**: When uploading folders or files, uploads respect your active folder position. For example, uploading a folder named `b` while browsing inside folder `a` automatically places the contents under `a/b/`. Drag-and-drop and folder picker dialogs automatically preserve this nesting.
### 6. Details Drawer (Collapsible Right Panel)
- Inspect object metadata headers (`Content-Type`, `Cache-Control`, `x-amz-meta-*`).
- View exact byte sizes, MD5/ETag checksums, and storage classes.
- Embedded media thumbnail previews and external application launcher.
- One-click Presigned URL generation with configurable time-to-live (1 min to 7 days).
### 6. Real-Time Transfer Drawer (Bottom Drawer)
- Live transfer speed gauges in **MiB/s**.
- Per-part visual progress chips for large multipart transfers.
- Transfer controls: **Pause**, **Resume**, and **Cancel** buttons.
- Full transfer history loaded directly from the embedded SQLite WAL ledger.

---

## Account Management Modal

Click the **Accounts** menu or press `Cmd/Ctrl + ,` to open the visual account manager:
1. **Add Account**: Select a preset (AWS, MinIO, Cloudflare R2, Wasabi, Backblaze B2, or Generic S3).
2. **Endpoint Configuration**: Auto-fills standard endpoints with options to toggle Path-Style addressing.
3. **Connection Tester**: Click **Test Connection** to verify credentials and endpoint reachability before saving.
4. **Credential Security**: Credentials entered in the modal are dispatched directly to the Go backend and persisted into the OS Keyring.

---

## Native Desktop Integrations

- **Pure Go Native Architecture**: Rendered via hardware-accelerated OpenGL / Metal / Wayland / X11 pipelines with zero webview overhead.
- **File Dialogs**: Native OS file and directory picker dialogues powered by Fyne dialog services.
- **Clipboard**: Native OS clipboard integration for S3 URIs, object keys, and generated presigned URLs.
- **Tray Mode**: Desktop system tray support during background operations.
