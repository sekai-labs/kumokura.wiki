# Specification: Terminal User Interface (TUI)

- **Spec ID**: SPEC-007
- **Status**: Verified & Implemented
- **Bounded Context**: Primary Driving Adapter (TUI)

---

## 1. Objective & Requirements

Provide an interactive, keyboard-driven Terminal User Interface (`kumokura tui`) adhering strictly to the visual design, spatial density, and focus hierarchy of `gh-dash` and the guidelines in the `golang-tui-design` skill.

### Core TUI Capabilities:
1. **Multi-Pane Workspace**:
   - Tab 1: **Buckets** (Bucket list with size, region, creation date, and versioning status).
   - Tab 2: **Objects** (Virtual directory browser with drill-down, file sizes, last-modified dates, and object types).
   - Tab 3: **Transfers** (Live transfer queue, progress bars, throughput gauges, and part breakdown).
   - Tab 4: **Sync** (Directory sync profiles, dry-run inspection, and sync triggers).
2. **gh-dash Visual Aesthetics**:
   - Slate dark palette (`#0F172A`, `#1E293B`, `#334155`).
   - Sky/cyan active panel borders (`#38BDF8`); muted gray inactive borders (`#374151`).
   - Rounded border geometry (`lipgloss.RoundedBorder()`).
   - Elevated modal dialogs with shadow/contrast overlays.
3. **Ergonomic Keyboard Navigation**:
   - Global tab cycling (`Tab`, `1`, `2`, `3`, `4`).
   - Vim-style list navigation (`j`, `k`, `g`, `G`, `Ctrl+d`, `Ctrl+u`).
   - Directory navigation (`Enter` drills into folder, `Backspace`/`h` ascends to parent directory).
   - Live fuzzy search filter (`/`).
   - Quick action shortcuts (`u` upload, `d` download, `x` delete, `p` presign, `i` inspect metadata, `r` refresh, `?` help).
4. **Responsive Degradation**:
   - Scales gracefully from $160 \times 45$ multi-column layouts down to $80 \times 24$ single-column stacked layouts without visual clipping or panics.
   - Guard against viewports smaller than $80 \times 24$ with a clean informational card.

---

## 2. Component Hierarchy & State Machine

```
+-----------------------------------------------------------------------------------------+
|                                    RootModel (TEA)                                      |
+-----------------------------------------------------------------------------------------+
| - width, height: int                                                                    |
| - activeTab: TabIndex (Buckets, Objects, Transfers, Sync)                               |
| - focusIndex: FocusArea (Header, ActivePane, DetailDrawer, Modal)                       |
| - activeModal: ModalOverlay (None, Help, ConfirmDelete, UploadPrompt, PresignPrompt)    |
| - filterInput: bubbles/textinput.Model                                                  |
| - isFiltering: bool                                                                     |
|                                                                                         |
| Sub-Models:                                                                             |
| - bucketsPane: BucketsViewModel                                                         |
| - objectsPane: ObjectsViewModel                                                         |
| - transfersPane: TransfersViewModel                                                     |
| - syncPane: SyncViewModel                                                               |
+-----------------------------------------------------------------------------------------+
```

---

## 3. Focus & Key Routing State Machine

Input events (`tea.KeyMsg`) route through a deterministic 4-stage hierarchy:
1. **Modal Overlay**: If an active modal exists (`activeModal != None`), route keys strictly to the modal model.
2. **Filter Input**: If `isFiltering == true`, forward keypresses to `filterInput.Update()`.
3. **Focused Pane**: Route panel-specific navigation keys (`j`, `k`, `Enter`, `Space`) to the currently focused child model.
4. **Global Keymap**: Catch global navigation (`Tab`, `1..4`, `?`, `q`, `Ctrl+C`).

---

## 4. Acceptance Criteria & Validation

1. **`View()` Purity**: The `View()` method performs zero disk reads, zero S3 API requests, and zero model mutations.
2. **ANSI Width Calculation**: Column widths and truncations use `lipgloss.Width()` and `ansi.Truncate()` rather than byte slicing.
3. **No Terminal Freezes**: Asynchronous operations execute via `tea.Cmd`, returning typed messages (`DataLoadedMsg`, `ProgressMsg`) without blocking UI responsiveness.
4. **Copy-to-Clipboard OSC 52**: Presigned URLs and object paths can be copied to system clipboard via OSC 52 escape sequences, functional over SSH sessions.
