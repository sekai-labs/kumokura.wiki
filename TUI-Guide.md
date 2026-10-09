# Kumokura TUI User Guide

The Kumokura Terminal User Interface (`kumokura-tui` or `kumokura tui`) provides an interactive, keyboard-driven dashboard inspired by `gh-dash` and `mc` (Midnight Commander). Built using **Bubble Tea v2** and **Lip Gloss**, it delivers sub-second navigation, fluid dual-pane management, and responsive layouts.

---

## Launching the TUI

```bash
# Launch directly using the standalone TUI binary
kumokura-tui

# Or invoke via the unified CLI command
kumokura tui
```

---

## Screen Layout Anatomy

The interface is structured into three clean functional zones:

```
+-----------------------------------------------------------------------------------------+
| [1 Buckets]  [2 Objects]  [3 Transfers]  [4 Sync]   |  Profile: prod-aws (us-east-1)   | <- Header & Tab Bar
+------------------------------------+----------------------------------------------------+
| ACTIVE PANE: BUCKETS (6)           | OBJECT EXPLORER: s3://assets-production/           |
| > assets-production      1.4 TB    | Key                         Size     Last Modified |
|   backups-daily          842 GB    | > images/                   [DIR]    -             |
|   client-uploads         12.8 GB   |   config.json               14 KB    2026-05-12    |
|   logs-archive           4.2 TB    |   release-v2.tar.gz         420 MB   2026-05-14    |
|   temp-scratch           120 MB    |                                                    |
+------------------------------------+----------------------------------------------------+
| [Tab] Switch Pane  [j/k] Navigate  [/] Filter  [u] Upload  [d] Download  [?] Help       | <- Status Footer
+-----------------------------------------------------------------------------------------+
```

### 1. Header & Tab Bar
- **Tab Indicators**: `[1 Buckets]`, `[2 Objects]`, `[3 Transfers]`, `[4 Sync]`.
- **Status Indicator**: Active account profile, active cloud region, and connection health.

### 2. Workspace Panes
- **Left Pane (Navigation Master)**: Buckets list with capacity metrics, creation dates, and versioning status.
- **Right Pane (Object Explorer)**: Virtual folder navigation tree, item sizes, storage classes, and modification dates.
- **Active Focus**: Indicated by a high-contrast Sky/Cyan border (`#38BDF8`); inactive pane displays a muted gray border (`#374151`).

### 3. Status Bar & Keymap Footer
- Discoverable hotkeys dynamically updating based on active panel context.
- Live notifications, transfer rates, and system messages.

---

## Complete Keymap & Shortcuts

### Global Navigation

| Key | Action |
| :--- | :--- |
| `Tab` / `Shift+Tab` | Cycle active focus between left and right panes |
| `1`, `2`, `3`, `4` | Directly jump to Tab (1: Buckets, 2: Objects, 3: Transfers, 4: Sync) |
| `q` / `Ctrl+C` | Gracefully quit the TUI |
| `?` | Toggle the in-app Help overlay modal |
| `Escape` | Dismiss modal, clear search filter, or unfocus input |
| `r` | Force refresh active pane from remote S3 API |

### List & Directory Navigation

| Key | Action |
| :--- | :--- |
| `j` / `Down` | Move cursor down one row |
| `k` / `Up` | Move cursor up one row |
| `g` | Jump to the very top of the list |
| `G` | Jump to the very bottom of the list |
| `Ctrl+d` | Scroll half-page down |
| `Ctrl+u` | Scroll half-page up |
| `Enter` | Open selected bucket or descend into directory prefix (`folder/`) |
| `Backspace` / `h` | Ascend to parent directory (`../`) or bucket root |
| `/` | Open live fuzzy search filter input |

### Object & Transfer Actions

| Key | Action |
| :--- | :--- |
| `u` | Launch the Yazi-style 3-column Miller Columns file & folder picker |
| `d` | Download selected object(s) or folder prefix to local filesystem |
| `x` / `Delete` | Prompt confirmation to delete selected object(s) or bucket |
| `p` | Generate presigned URL dialog (configurable expiration duration, OSC 52 copy) |
| `i` | Open Bucket Actions/Properties modal on Buckets pane, or Object Metadata & Tags Inspector on Objects pane |
| `m` | Trigger Server-Side Move / Copy dialog |
| `Space` | Toggle multi-item selection checkbox (`[x]`) on highlighted object or folder |
| `a` / `Ctrl+a` | Select all visible objects and folders in current directory |
| `c` | Clear all active multi-selections |
| `o` | Open selected media (image/video/audio) in default external system player/viewer |

### Bucket Actions & Inspector Modal (`i` or `Enter`)

When focused on the **Buckets** pane (Left Pane):
- Pressing `i` (or `Enter`) opens the **Bucket Actions Modal** with dedicated options:
  - **Inspect / Properties**: Queries remote S3 API to display the bucket's region, creation date, total object count, and cumulative byte size.
  - **Edit Bucket Settings**: View and modify bucket configuration settings.
  - **Empty Bucket**: Fast batch purge workflow confirming and wiping all objects and prefixes inside the bucket.
  - **Delete Bucket**: Confirmation prompt to delete an empty bucket.
- Use `j`/`k` to navigate options and `Enter` to execute. Press `Escape` to close modals.
### Multi-Select & Bulk Operations

Within the Object Explorer:
- Press `Space` to toggle selection on individual objects or directory prefixes. Selected items are flagged with `[x]`.
- Press `a` or `Ctrl+a` to select all visible objects and directories in the current folder.
- Press `c` to deselect all items.
- When items are selected, bulk actions are automatically engaged:
  - **Download (`d`)**: Prompts for a destination folder and downloads all selected objects concurrently.
  - **Delete (`x` / `Delete`)**: Shows a confirmation modal listing the count of selected items before performing batch deletion.
  - **Presign (`p`)**: Batch generates presigned URLs for all selected objects and copies the links to clipboard.

### Media Preview & External Player Launch

- **Inspector Detection (`i`)**: Highlighting an image (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.svg`) or video/audio (`.mp4`, `.mkv`, `.mov`, `.webm`, `.mp3`, etc.) displays media badges and decoded dimensions/format in the inspector panel.
- **External Launch (`o`)**: Pressing `o` on an object downloads the asset to a temporary cache file and invokes the default desktop viewer (`xdg-open` on Linux/Wayland, `open` on macOS, `start` on Windows).
---

## Yazi-Style 3-Column Miller Columns File & Folder Picker (`u`)

When pressing `u` within the Object Explorer, Kumokura activates an interactive 3-column Miller Columns picker:

| Keybinding | Function |
| :--- | :--- |
| `h` / `Left` / `Backspace` | Ascend to parent directory (`../`) |
| `l` / `Right` | Descend into highlighted directory |
| `j` / `Down` | Move cursor down |
| `k` / `Up` | Move cursor up |
| `Space` | Toggle multi-item selection checkbox (`[x]`) |
| `a` | Select / deselect all items in active directory |
| `Tab` | Toggle directory upload mode (uploads folder entity itself) |
| `Enter` / `u` / `y` | Confirm staged selection and dispatch high-speed concurrent upload |
| `Esc` / `q` | Dismiss and cancel file picker |

### Relative Upload Path Nesting

When uploading via the Yazi file picker or file staging:
- **Cursor/Folder Location Aware**: If your cursor is positioned on a directory prefix or you are currently navigating inside directory `a/`, uploading folder `b` automatically nests the contents under `a/b/`.
- **Target Prefix Indicator**: The file picker header and upload notifications display the exact destination path (`s3://bucket/a/...`), ensuring predictable directory hierarchy preservation.
---

## Real-Time Transfer Telemetry & Concurrency

- **500ms Active Polling**: Transfer progress updates (throughput, bytes transferred, job state) refresh every 500ms via asynchronous Bubble Tea commands.
- **Multi-Worker Upload Pipeline**: Uploads execute over worker-pool pipelines, streaming data chunks concurrently with memory-bounded buffers.
- **Terminal Cleanliness**: Standard library `log` output is redirected to `io.Discard` (unless `KUMOKURA_LOG_FILE` is defined), preventing any escape-sequence corruption or debug log leakage on the alt-screen terminal.

---

## Responsive Object Table & Visual Alignment

- **Dynamic Viewport Pagination**: Automatically indicates current scrolling offsets with `[start-end/total]` indicators.
- **ANSI Cell Width & Multi-Byte Safety**: Terminal cell width calculations use rune-aware metrics (`lipgloss.Width`), ensuring multi-byte Unicode strings and emoji folder indicators (`📁`, `📄`) do not break table alignment.
- **Clean Truncation**: Overflow text is safely truncated at character boundaries with trailing ellipsis (`…`), avoiding broken ANSI sequences.

## Responsive Degradation

Kumokura automatically adjusts its visual layout based on terminal window dimensions received via `tea.WindowSizeMsg`:

- **$\ge 160 \times 45$ (Ultra-Wide)**: 3-column layout (Buckets 20%, Objects 50%, Metadata Inspector 30%).
- **$120 \times 35$ to $159 \times 44$ (Standard)**: 2-column master-detail split (Buckets 35%, Objects 65%). Inspector drawer available via toggle (`i`).
- **$80 \times 24$ to $119 \times 34$ (Compact)**: Single full-screen column with quick tab switching (`1`, `2`, `3`, `4`).
- **$< 80 \times 24$**: Graceful warning card: *"Terminal window too small: Kumokura requires minimum 80x24"*. Zero panics or UI corruption.

---

## Clipboard Integration (OSC 52)

When generating presigned URLs or copying object S3 URIs (`s3://bucket/key`), Kumokura uses **OSC 52 escape sequences**. This allows clipboard copy operations to work seamlessly even over remote SSH sessions and inside `tmux`.
