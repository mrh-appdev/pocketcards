# Changelog

All notable changes to **PocketCards — Hubs & Flows** are documented in this file.

---

## [6.4.33] — 2026-12-17

### Fixed
- **Restore & Cross-Note Editor Isolation**:
  - Updated `applyImportedData()` to cancel pending autosave timers (`S._noteSaveTm`), destroy `S._tipTapNote` without flushing pre-restore content onto newly restored records, clear `S.noteHist`, and reset `S.activeId` when wiped/missing before re-rendering.
  - Hardened `dbAtomicRestore()` to skip records without valid IDs and preserve `updatedAt`.
  - Hardened `backfillReminderFields()` to merge only reminder fields (`nextRemindAt`, `focus`, `remindState`, `followUpAt`) onto fresh DB records by `id`, never overwriting `title`, `richHtml`, or `fields.notes`.
  - Added monotonic `S._detRenderSeq` guard across `await dbBy(...)`, `_isLoadingEditor` suppression around `setJSON`/`setHTML`, and `S.activeId === taskId` / `S._tipTapNoteTaskId === taskId` guards in `sched()` and `saveTask()` to prevent stale autosaves or rapid note-switching races.

---

## [6.4.32] — 2026-12-17

### Fixed
- **Print-Safe Diagram Page Height**: Replaced `height: 94vh` on `.fl-print-diagram-page` with `height: auto` and `max-height: 88vh` on the Flow `<svg>` so Page 1 fits full-width without triggering an extra blank page before the Outline (`break-before: page`) in system print dialogs.

---

## [6.4.31] — 2026-12-17

### Fixed
- **Flows Print / Save PDF Page Separation**: Forced `body.printing-flow #fl-print-host .fl-print-sheet { display: block !important }` in `@media print` so the Flow diagram page (`.fl-print-diagram-page`) and Outline page (`.fl-print-outline-page` with `break-before: page`) stack vertically across pages instead of rendering side-by-side at 50% width.
- **Include Outline Page Toggle**: Added `Include outline page` checkbox (`#fl-ps-outline`, checked by default) in the Print / Save PDF modal so users can print either the Flow + Outline or the Flow diagram alone.

---

## [6.4.30] — 2026-12-17

### Fixed
- **Unlocked System Print Dialog Paper & Orientation**: Removed forced `@page { size: ... }` injection by default so OS print dialogs (Windows / macOS) keep their Paper Size and Orientation controls editable (`@page { margin: 10mm; }` only). Added an opt-in `Force selected paper size in print dialog (@page size)` checkbox (`#fl-ps-force`, unchecked by default) and explanatory hint (`#fl-ps-hint`), while `@media print` sizes the Flow SVG adaptively (`100%` / `94vh`, `preserveAspectRatio="xMidYMid meet"`) to fit whichever paper the user selects in the system dialog.

---

## [6.4.29] — 2026-12-17

### Added & Fixed
- **Flows Export to `.drawio`**: Restored `Export to .drawio` in `openPrintDock()` (`#fl-exp-drawio`), generating offline `mxfile` XML with swimlanes/cross-bands sorted first, node styles/colors, edges with waypoints, XML attribute newline escaping (`&#xa;`), dynamic `pageWidth`/`pageHeight`, and sanitized `pocketcards-<project>-<flow>.drawio` filenames.
- **Flows Print / Save PDF Preview & `@page`**: Rebuilt `printFlowLandscapeA3()` with `Paper size` (`A4`, `A3`, `A5`, `Letter`) and `Orientation` (`Landscape`, `Portrait`) controls, true mm-aspect paper frame preview with 10mm printable margin, automatic `Fit to page` recalculation (`min(printableW/flowW, printableH/flowH)`), expanded `buildCleanFlowSvgString()` bounding box (including edge waypoints/labels/markers + 32px padding), and dynamic `@page { size: <paper> <orientation>; margin: 10mm; }` injection.

---

## [6.4.28] — 2026-12-17

### Changed
- **Reminder Hub 3-Tab Layout & Unified Started Items**: Simplified Reminder Hub to 3 tabs in fixed order (`Focus`, `All`, `Suggestions`), removing the `Started` tab and its DOM/state branches. `02. In progress` / `started` items are now routed back into `All` (`Overdue` / `Today` / `Today's Focus` / `Waiting` / `Upcoming`) and `RemHub.scan()` normally, with `pc_remhub_tab_v1 === 'started'` safely falling back to `'all'`.

---

## [6.4.27] — 2026-12-17

### Fixed
- **Reminder Hub All Tab Count Semantics**: Excluded `Started` overdue items from the `All` tab header pill (`N due · M total`) so `due` only reflects non-started `All` items (preventing misleading combinations like `1 due · 0 total`), while `RemHub.unread` / Bell badge and the `Started` tab continue to count and display started overdue items.

---

## [6.4.26] — 2026-12-17

### Changed
- **Reminder Hub Started Overdue Highlight & Bell Count**: `isStartedTaskOverdue()` evaluates overdue `isTaskStarted(t)` items (`dueDate`/`dueTime`, `nextRemindAt`, `snoozeUntil`, `followUpAt`) in both `collectHubGroups()` and `RemHub.scan()`. Overdue started items are included in `RemHub.unread` and desktop/mobile Bell badge + `aria-label`/`title`, while remaining excluded from `All` / `Focus` / `Suggestions` lists. In the `Started` tab, overdue rows show a left red accent + `! Overdue` label (non-color-only), and the `Started` tab/header displays the overdue count.
- **Mobile Hub Tabs Single-Line Scroll**: On `<=640px`, `.rem-hub-tabs` uses `flex-wrap: nowrap; overflow-x: auto; scrollbar-width: none; -webkit-overflow-scrolling: touch; overscroll-behavior-x: contain; gap: 6px` with `flex: 0 0 auto; white-space: nowrap` on `.rem-hub-tab` and full `aria-label` attributes. `ArrowLeft`/`ArrowRight` switching calls `scrollIntoView({inline:'nearest', block:'nearest'})` to keep the active tab visible and focused.

---

## [6.4.25] — 2026-12-17

### Changed
- **Flows Share / Export**: Removed Export PNG and Export SVG from `openPrintDock()`; retained Export HTML (Visible/All Layers) and Print / Save as PDF.
- **Flows Print / PDF & Outline**: Added Print / PDF preview modal (`printFlowLandscapeA3`) with Scale (`50%–150%` slider + `−`/`+`) and `Fit to page` toggle driving `--print-scale` (`transform: scale(...)`) in both preview and `@media print`; removed `.fl-outline` height/overflow clipping in `@media print` and added `table { break-inside: auto }`, `thead { display: table-header-group }`, `tr { break-inside: avoid }` so long 20+ node outlines print completely with repeated headers.
- **Standalone HTML Flow Zoom**: Wrapped exported SVG in `.svg-scroll` (`overflow: auto; max-height: 80vh`) with native-JS zoom toolbar (`−`, `%`, `+`, `Fit`, `Reset`, `50%–300%`, `>=44px` hit targets, no inline `onclick`), hidden in `@media print` with full-width SVG restore.
- **Reminder Hub Tabs & Mobile Parity**: Added `role="tablist"` / `role="tab"` (`All`, `Focus`, `Started`, `Suggestions`) with `ArrowLeft`/`ArrowRight` navigation, `Escape` focus restore, and remembered active tab (`pc_remhub_tab_v1`). Unified mobile button styling (`.pc-btn`, `>=14px`, `font-weight: 600`, AA contrast). Isolated `Started` (`02. In progress` / `started: true`) exclusively to the `Started` tab (excluded from `All`, `Focus`, `Suggestions`, `N due · M total`, and Bell badge) and moved `Suggestions` to its own tab (`"No suggestions"` empty state).

---

## [6.4.24] — 2026-12-17

### Added
- **Note Table Export (XLSX & ODS only)** — [src/table-export.js](file:///home/antigravity/pocketcards-pwa/src/table-export.js):
  - Extracts `<table>` elements from `task.richHtml` / Tiptap editor (supports `thead`/`tbody`/`tr`/`th`/`td`, `colspan`/`rowspan`, plain text, HTML entities, cell newlines, leading zeros, and active cursor table detection).
  - Pure-JS zero-dependency ZIP store writer with UTF-8 flags & CRC32; generates minimal OOXML `.xlsx` (`t="inlineStr"`, `<mergeCells>`, no `<f>` formula tags) and ODF `.ods` (first STORED `mimetype`, `office:value-type="string"`, `table:number-columns-spanned`/`table:number-rows-spanned` + `<table:covered-table-cell/>`).
  - Added `Export ▾` menu (`Excel (.xlsx)` / `OpenDocument (.ods)`) to `#dt-table-bar` (with `Escape` focus restore) and `Export table(s)…` to Share menu (`#dt-more-menu`) with multi-table / multi-sheet selector dialog and `"No table found"` toast.
- **Regression tests**: Added `tests/stage_table_export.py` verifying ZIP magic, ODS STORED mimetype, XML validity, Unicode/quotes/newlines/leading-zeros/formula-injection safety, `colspan`/`rowspan`, multi-sheet export, keyboard `Escape` focus restore, and zero console/page errors.

### Notes
- XLSX/ODS export uses STORED (uncompressed) ZIP entries for zero-dependency reliability, and all cells are written as plain text (`t="inlineStr"` / `office:value-type="string"`) to preserve leading zeros and prevent formula execution.

---

## [6.4.23] — 2026-12-17

### Changed
- **Reminder Hub English localization**: Unified group labels (`"Other Today"`, `"Upcoming 7 Days"`), snooze text (`"Snoozed to …"`), empty state (`"No pending reminders"` / `"Back to Today"`), and Focus filter empty state (`"No starred / focused items"`).
- **Header count & Flow metadata**: Updated `#rh-count-pill` format to `"N due · M total"`, added Flow node indicator/kind metadata (`diagram · ref · kind`) to Flow focus rows, kept `⋯` menu on suggestion rows, and ensured `jumpToFlowNode` resolves `diagram.projectId` when `node.projectId` is absent.

---

## [6.4.22] — 2026-12-17

### Fixed
- **Focus toggle (`#dt-focus-btn`)**: Moved outside `.fn-group` so it is visible and interactive on both mobile and desktop; clicking toggles `task.focus` + `task.fields.focus`, updates `aria-pressed` & amber star state, and immediately re-renders.
- **Reminder Hub header count**: Aligned `#rh-count-pill` with the Bell badge (`N due / M total`) so due count and total Hub items are unambiguous.
- **Hub row hit-area spacing**: Increased `.rem-hub-row` gap to `8px` so `done`, `open`, `focus`, and `more` `48px` touch targets never overlap at `375×667`.

### Added
- **Flows step `focus` support**: Added `#dn-focus` toggle in Flows Inspector (`openNodeDrawer`), `jumpToFlowNode`, and `collectHubGroups` inclusion of focused Flows steps.
- **Reminder Hub enhancements**: Renamed `"今日焦點"` to `"Today's Focus"`, added Google Tasks-style `★ Starred / Focus` filter + `Sort: Due` toggle, and added Microsoft To Do-style `Suggestions` section (overdue, due today, previously planned incomplete) with one-click `+ Today's Focus`.

### Verified
- Jumping from a Hub row to detail restores `document.body.style.overflow` to `''` and cleans up `window.__remHubFocusRestore`.

---

## [6.4.21] — 2026-12-17

### Changed
- **Detail Editor**: Removed duplicate `#dt-due-time` row-3 input; `#dt-due-btn` + `openDatePopover` is now the single date/time/recurrence/clear entry point (with clear-time support). Unified row 2/3 meta control height (`32px`), radius (`10px`), typography (`14px / 600 / 1`), and `8px` gap. Merged duplicate Star/Focus into a single `#dt-focus-btn` (`aria-pressed`, `aria-label="Focus"`) backed by `fields.focus`.
- **Topbar & Install App**: `#btn-install` uses `.pc-btn.pc-btn--primary` matching adjacent topbar button height (`40px` desktop, `36px` mobile) and `10px` radius; added `.float-nav` medium-width (`861px–1024px`) overlap guard.
- **Hubs Task Cards**: Streamlined `.sl-row` to essential cues (checkbox, status icon+text, title, overdue/today/due, short project code, Focus badge, max 1 owner/tag + `+N`); Project Cards unchanged.
- **Shortcuts Removed**: Removed `SHORTCUTS` from workspace & Flows sidebars and search pin buttons while safely ignoring legacy `S.settings.shortcuts` data.
- **Reminder Hub Redesign**: Split immediate section into `Overdue` (3px red accent + `!`) and `Today` (3px amber accent + clock), collapsed `Waiting / Delegated` & `未來 7 日` by default with remembered fold state, redesigned rows with complete circle button (+ Undo toast), single-line title + time/status subtext, Focus star, and `⋯` menu (Open detail / Snooze / Reschedule / Copy), plus `PCUI.emptyState` (`沒有待處理提醒` + `回到 Today`).
- **Head & Onboarding**: Removed duplicate `apple-touch-icon` `180x180` tag and added `Tab` focus trap + `Escape` + `__pcOverflowStack` to Onboarding dialog.

---

## [6.4.20] — 2026-12-17

### Fixed
- **Search dialog Tab focus trap**: `#cmd-back` now traps `Tab` / `Shift+Tab` inside visible focusable controls while open and cleans up its keydown listener on close.

### Verified
- `#btn-cmd` remains hidden on `<=640px` (only `#mob-btn-cmd` is visible; no duplicate search icon).
- No runtime references to `icon-source` or `icon-1024` in manifest, HTML, JS, or CSS.
- Nested Reminder Hub + Search open/close restores `document.body.style.overflow` via `__pcOverflowStack`.

---

## [6.4.19] — 2026-12-17

### Added
- **Mobile topbar persistent Search & Reminder Hub (Bell)** (`<=640px`):
  - `#mob-btn-cmd` (`.pc-icon-btn`, SVG magnifying glass, `aria-label="Search"`) opens the global Search / Quick Jump dialog with auto-focused `#cmd-in`, `Escape` / close button restoring focus and body scroll stack, and backdrop `touchmove` lock.
  - `#mob-nav-reminders` (`.pc-icon-btn`, SVG bell, `aria-label="Reminders"`) remains visible even at 0 due items, syncs `.rem-badge` (`>99` → `99+`) and `aria-label` count via `RemHub.updateBadge()`, and opens `openReminderHub()`.
  - Consistent 36px visual height with `>=48px` `::after` hit area and `focus-visible` ring; hidden above 640px so `768×1024` and `1440×900` layouts remain unchanged.

### Changed
- **Version alignment**: `APP_VER`, `sw.js` `CACHE_NAME`, `preflight.sh` version locks, and `CHANGELOG.md` updated to **v6.4.19**.
- **Tests**: `tests/stage_core.py` and `tests/stage_hub.py` verify mobile topbar Search & Bell visibility, `>=48px` hit targets, `aria-label`, Search dialog focus/Escape restoration, Bell 0-item & seeded badge count, and non-overlap across all four viewports.

---

## [6.4.18] — 2026-12-17

### Changed
- **Version alignment**: APP_VER, `sw.js` CACHE_NAME, preflight version locks, CHANGELOG, and Settings version label all report **v6.4.18**.
- **Service Worker APP_SHELL slimmed**: removed `icons/icon-source.png` (~3.6 MB design source) and `icons/icon-1024.png` (~849 KB) from runtime precache. Retained favicon, 32/120/152/167/180/192/512, apple-touch-icon, styles, vendor TipTap, and index shell.
- **manifest.webmanifest**: dropped 1024×1024 icon entry; 512×512 remains for install and maskable purpose.
- Brand mark continues to use inlined `BRAND_ICON_DATA_URL` (no dependency on icon-source at runtime).

### Notes
- `icons/icon-source.png` may remain in the repo as design source but is **not** in APP_SHELL and is excluded from the release zip.

---

## [6.4.17] — 2026-12-17

### Fixed
- **Legacy task backfill**: `ensureRemindFields` + boot-time `backfillReminderFields` safely fill missing `nextRemindAt` / `focus` / `remindState` so old records still appear in Today/Hub and support Complete/Snooze.
- **Multi-tab recurrence**: next-occurrence creation uses Web Locks API (with fallback) and a single IndexedDB transaction that re-checks `recurrenceParentId` + dueDate before insert.
- **Hub a11y**: Tab focus trap; body overflow restored via stack (does not clobber other modals); iOS backdrop `touchmove` blocked so background does not scroll while Hub is open.
- **Package**: release zip excludes tests screenshots / caches; APP_SHELL unchanged (icons only).

### Changed
- Staged tests cover legacy tasks, monthly 31→Feb clamp, `taskDueISO` local midnight, Status sort weights, and rem-bar non-overlap with `.bnav` / `.sl-det-foot` / `.fl-dock`.

---

## [6.4.16] — 2026-12-17

### Fixed
- **Unified Status helper**: Single `Status` model for label, sort weight, chip colour, done/waiting detection, filters and export. `waiting` / `delegated` no longer sort by dictionary order among `01. Todo`…`05. Done`.
- **Recurrence date math**: Local noon construction; monthly month-end clamp; weekdays skip Sat/Sun; documented DST strategy.
- **Complete + recurrence**: In-flight lock against double-click/multi-tab; clears `nextRemindAt` / `remindState=done` on complete; de-dupes next occurrence by `recurrenceParentId` + dueDate (memory + DB).
- **Snooze**: Never mutates `dueDate`; UI shows 「已延後至」; persists `snoozeUntil` / `remindState`.
- **Reminder Hub a11y**: `role=dialog`, `aria-modal`, Escape closes and restores focus, body scroll lock while open.
- **IndexedDB**: `dbBy` falls back to full scan for missing indexes or nested paths; `createIndex` already guarded by `indexNames.contains`.

### Changed
- **Regression suite**: Staged runners (`core` / `hub` / `flows` / `export`); `tests/stage_hub.py` seeds real overdue/focus/waiting/upcoming data; `preflight.sh` runs stages sequentially without skips.

---

## [6.4.15] — 2026-12-17

### Added
- **Unified Reminder Hub**: Single scheduler (one setTimeout + nearest-due sort + 60s throttle + visibility/boot rescan). Top-bar bell badge with aria-label; desktop right drawer / mobile sheet via existing global-side-sheet. Fixed groups: 立即處理, 今日焦點 (max 5), 其他今日 (foldable), Waiting/Delegated, 未來 7 日 (foldable). Quick actions: Complete, Snooze (1h / tomorrow 09:00 / next Mon 09:00), open detail. Copy-as-text for the current grouping.
- **Reminder data model (optional, backward compatible)**: `dueTime`, `recurrence` (+ weekdays), `recurrenceParentId`, `completedAt`, `nextRemindAt`, `snoozeUntil`, `remindState`, `followUpAt`, `focus`, status values `waiting`/`delegated`. IndexedDB upgraded to v6 with safe indexes only (no data deletion).
- **Daily todo refinements**: Due time input, Focus toggle (★), Follow-up date when Waiting/Delegated, recurrence chip shows next time, list chips show ↻ + time + focus/waiting.

### Changed
- **#rem-bar** simplified to a one-item summary row (most urgent + Done/Snooze/Hub) that yields to detail/Flows/bnav per existing layout rules.
- Completing a recurring task keeps the completed record and creates the next occurrence once (deduped by recurrenceParentId + dueDate).

### Fixed
- Multi-tab notification dedupe via BroadcastChannel; missed reminders merged on resume instead of notification storms.
- Batch complete/snooze use a single IndexedDB transaction with in-memory snapshot for undo window.

---

## [6.4.14] — 2026-12-16

### Changed
- **Official Brand Icon Replacement**: Replaced all app icons (`icons/icon-source.png`, `icons/icon-512.png`, `icons/icon-192.png`, `icons/icon-180.png`, `icons/icon-32.png`, `favicon.ico`, and supporting sizes) with the new PocketCards brand icon; updated `manifest.webmanifest`, `index.html` `<link>` tags, `sw.js` `APP_SHELL`, and inlined the crisp 64px PNG data URL in `appLogoSvg()` for zero broken images offline.

### Fixed
- **Mobile Detail Flex Layout & Spacing (`<= 640px`)**: Switched `.sl-shell:has(#sl-detail:not(.empty))` to `flex-direction: column; gap: 0` with `.sl-detail:not(.empty)` as `position: static; flex: 1 1 auto; min-height: 0; height: 100%`, removing extra top/bottom whitespace and hiding `#rem-bar` when detail is open.
- **Inline Footer Capsule & Editor Bottom Padding**: Kept `.sl-det-foot-right` (`[doc|<>]` + `[✓ 0]`) `position: static` inside `.sl-det-foot`, hid secondary `.sl-det-foot-author` on `<= 430px`, and added `padding-bottom: 72px` to `.note-editor` so the last row of tables scrolls cleanly above the footer.
- **Single-Row Toolbars (`<= 640px`)**: Made `.note-toolbar` and `.note-tiptap-table-bar` single-row horizontal scroll strips (`flex-wrap: nowrap; overflow-x: auto; padding-right: 24px`) with `flex-shrink: 0` children so `H3` and `Delete table` remain reachable within `<= 110px` total toolbar height.

---

## [6.4.13] — 2026-12-16

### Fixed
- **Mobile Detail Header & Secondary Actions (`<= 640px`)**: Hid `.sl-list-pane` / `.sl-list-head` ("All Actions" + 4 switcher icons) when an Action/Note detail is open, keeping only the compact `← All Actions` bar and a single `⋯` (`#dt-mob-actions`) overflow menu containing Pin, Duplicate, Cover, History, Share/Export, and Move to Recycle Bin.
- **Mobile Formatting Toolbar**: Standardized `.note-toolbar` on `<= 640px` as a single horizontal scroll strip (`overflow-x: auto`, `overscroll-behavior-x: contain`, hidden scrollbar, `20px` right padding) with `flex-shrink: 0` on `.tb-btn` so trailing buttons are never clipped.
- **Floating Mode/Sub-task Capsule & Footer**: Moved `.sl-det-foot-right` (`[doc|<>]` + `[✓ 0]`) above the footer and `.bnav` safe area on `<= 640px`, allowing `.sl-det-foot-left` (`Saved` / `By ...`) to wrap cleanly without overlapping.
- **Editor Height & Official Brand SVG**: Increased mobile editor `min-height` to `240px` and updated `appLogoSvg()` to render the full PocketCards pocket-and-cards brand SVG inline.

---

## [6.4.12] — 2026-12-16

### Fixed
- **Mobile Demo Mode Banner**: Compacted `#demo-banner` to a single row (`<= 52px`) on `<= 760px` viewports with concise copy (`Sample data · Limited settings`) and `sm` exit button.
- **Top-Left App Logo**: Replaced `<img src="./icons/icon-32.png">` in `appLogoSvg()` with inline `<svg>` so the brand mark never renders a broken `[?]` placeholder.
- **Hubs Mobile 2-Level Navigation & Toolbars**: Ensured `← All Actions` back button in detail view, horizontal scroll with `flex-shrink: 0` on `.sl-det-top` and `.note-toolbar` so `H3` and trailing buttons are never clipped, and short date formatting (`MM-DD HH:mm`) in the detail footer.
- **Safe Area & Bottom Nav**: Added `calc(var(--bnav-h) + env(safe-area-inset-bottom, 0px) + 16px)` bottom padding to mobile list, detail, dashboard, and settings containers, and removed the duplicate `.bnav button.on::after` green dot.
- **Mobile Topbar `+ Create`**: Compacted split button to `32px` (`sm`) on `<= 520px` and icon-only `+` + caret on `<= 430px` while keeping `aria-label="Create new item"`, dropdown, and keyboard behavior intact.

---

## [6.4.11] — 2026-12-16

### Changed
- **2 MB Image Threshold & 10 MB Total Budget**: Lowered `FLOW_EXPORT_IMG_MAX_BYTES` to `2 * 1024 * 1024` (2 MB) and `FLOW_EXPORT_IMG_TOTAL_BUDGET` to `10 * 1024 * 1024` (10 MB) for standalone HTML export, keeping `embedded` / `placeholder: too large` / `placeholder: budget exceeded` indicators in SVG placeholders and outline table.

---

## [6.4.10] — 2026-12-16

### Improved
- **4 MB Image Threshold & 24 MB Total Budget**: Raised `FLOW_EXPORT_IMG_MAX_BYTES` to `4 * 1024 * 1024` (4 MB, A3 print-oriented) and added `FLOW_EXPORT_IMG_TOTAL_BUDGET = 24 * 1024 * 1024` (24 MB) in standalone HTML export, with explicit `embedded` / `placeholder: too large` / `placeholder: budget exceeded` indicators in both SVG placeholders and the outline table.

---

## [6.4.9] — 2026-12-16

### Improved
- **Flows HTML Export Image Handling**: Added asynchronous image resolution (`resolveFlowNodeImage()`) embedding `<= 512 KB` `kind === 'image'` nodes as `data:` URLs and rendering oversized/unreadable images as SVG placeholders with file name, formatted size, and SHA-256 digest.
- **Explicit Layer Scope & Print Accessibility**: Clarified export items in Share / Export dock as **Export HTML — Visible Layers (.html)** and **Export HTML — All Layers (.html)**; added `<caption>` and `th[scope="col"]` accessibility to outline tables.

---

## [6.4.8] — 2026-12-16

### Added
- **Flows HTML Outline View**: Added an in-app **Canvas / Outline** tab toggle in `.fl-tr` rendering a read-only, keyboard-accessible HTML table of swimlanes, nodes, controls/risks/deficiencies, linked notes, and sub-tasks.
- **Flows Standalone HTML Export**: Added **Export HTML (.html)** in the Share / Export dock generating a self-contained HTML5 file with inline CSS (`@media print` + responsive scroll), clean inline SVG (`viewBox` + wrapped `<tspan>` without UI overlays), and the outline table with zero external links.

---

## [6.4.7] — 2026-12-16

### Fixed
- **Flows `#rem-bar` Overlap**: Repositioned `#rem-bar` below `.topbar` when `#pane-flows.on` is active (`body:has(#pane-flows.on) .rem-bar`) so `.fl-dock` buttons remain unobstructed and directly clickable at `375×667`, `768×1024`, and `1440×900`.

---

## [6.4.6] — 2026-12-16

### Fixed
- **`.tb-dot` Accessibility**: Added `aria-pressed` state synchronization to note toolbar and color-popover `.tb-dot` swatches, alongside `aria-label`, `>=44px` hit area, and `focus-visible` ring; added regression verification in `tests/regression.py`.

---

## [6.4.5] — 2026-12-16

### Changed
- **Unified Design System & Button Standardization**: Adopted `styles/tokens.css`, `styles/components.css`, and `PCUI` (`src/ui-components.js`) across topbar (`+ Create` split button), Flows dock, modals, onboarding, and Settings (`v6.4.5`, build `20261216.0922`; SW cache `pocketcards-pwa-v6.4.5`).
- **Removed Meeting Mode**: Removed all Meeting Mode UI entries, listeners, state toggles, and CSS rules while preserving IndexedDB (`audithub_v3`) backward compatibility.

---

## [6.3.11] — 2026-12-15

### Fixed
- **All notes showed the same body after switching**: flush-before-destroy wrote the *previous* editor content into the *newly opened* task. Editor content is now bound to `S._tipTapNoteTaskId` and only flushed/saved for that owner note.

---


## [6.3.10] — 2026-12-15

### Fixed (data loss)
- **Note body wiped after sub-task delete / re-render**: pending autosave could run after Tiptap was destroyed and write empty `richHtml`/`richJson`. Now content is flushed before destroy, empty overwrites are blocked, and sub-task delete prunes only the related chip.
- **History restore / save**: snapshots store HTML + JSON; restore reloads into Tiptap and persists both fields so recovery works with the new editor.

---


## [6.3.9] — 2026-12-15

### Added
- **Inline sub-task chip** after “Add sub-task” from the selection bubble: replaces the selected text with a `☑ Title` atom (same pattern as website / flow / note / attachment chips). Click opens the sub-task.

---


## [6.3.8] — 2026-12-15

### Fixed
- **Duplicate selection popups** merged into a single `#ed-sel-bubble` toolbar for Tiptap notes.

### Selection bubble tools
- Highlight swatches (5 colors)
- Bold
- Link
- Add sub-task (from selected text)
- Add comment (from selected text)
- Clear marks

---


## [6.3.7] — 2026-12-15

### Fixed
- **Highlighter / font-color popups**: Selection is saved before the popover opens and restored when applying color (highlight no longer applies to an empty caret after focus loss).
- Toolbar HL/A dots and mobile **HL** / **A** menus use the same path (`setHighlight` / `setColor` / clear).

### Added
- **Selection bubble** when text is selected: quick highlights, **Bold**, **Link**, and **Clear marks**.

---


## [6.3.6] — 2026-12-15

### Added (Tiptap MIT extensions)
- **Typography**, **TextAlign**, **Subscript**, **Superscript**, **CharacterCount**, **Focus**, **Image**, **Youtube**
- **Table editing UI**: when the caret is in a table — +/− row, +/− column, header row, delete table (Tiptap Table commands)
- Slash: `/image`, `/youtube`
- Toolbar: strike, sub/sup, text align; footer shows words · chars from CharacterCount

All packages MIT-only; no Tiptap Cloud/Pro features.

---


## [6.3.5] — 2026-12-15

### Fixed
- **Note toolbar responsive layout**: On phones the toolbar is a single horizontal scroll row (no vertical color-dot stack). Font color / highlight collapse to **A** / **HL** buttons that open a palette.
- Tablet/desktop keep full swatch rows with normal wrap.
- Editor body avoids horizontal overflow; ProseMirror padding tuned for mobile.

---


## [6.3.4] — 2026-12-15

### Removed
- **Inline sub-task chips** in the note body (`/task` atom / `taskRef`). Sub-tasks remain available via the detail pane parent/sub-task UI.
- **Database** button from the note toolbar (`data-act="tbl"`).

### Stability / audit
- Notes rich mode remains **Tiptap-only** (MIT). Slash chips use schema atoms (website, flow, note, attachment).
- Custom note undo snapshots are **not** stacked while Tiptap is active (avoids fighting ProseMirror history). Tiptap undo/redo is authoritative.
- Toolbar, placeholders, and help copy updated to match the reduced command set.

---


## [6.3.3] — 2026-12-15

### Fixed
- **`/website` and other chips no longer insert raw HTML text.** Website, flow step, note link, attachment, and sub-task chips are real Tiptap **atom nodes** in the schema (MIT), so they render as chips and survive JSON/HTML round-trips.

### Changed
- Slash menu trimmed to Tiptap structure commands + kept PocketCards features: **inline sub-task**, **flow step link**, **note link**, website, attachment.
- Removed non-schema inserts (database/timeline/raw HTML spans) from the Tiptap slash path.
- Chip clicks open web links, jump to notes/sub-tasks, download attachments.

### Persistence
- Canonical: **`richJson`** (Tiptap JSON). Mirror: **`richHtml`** for search/templates/print/compat.

---


## [6.3.2] — 2026-12-15

### Changed
- **Notes are Tiptap-only (MIT)**: Rich note mode no longer falls back to contenteditable. Classic DOM formatters / slash / toolbar paths are not wired for notes.
- **Canonical storage**: Notes persist **`richJson`** (ProseMirror/Tiptap document JSON) plus derived **`richHtml`** for search, export, and older records.
- Load order: `richJson` → `richHtml` → plain `fields.notes`.

### Why JSON
- Lossless round-trip for marks, tables, lists, custom nodes; Markdown is lossy; HTML is fine for export but weaker as the source of truth.

---


## [6.3.1] — 2026-12-15

### Fixed
- **Slash menu keyboard**: Arrow Up/Down cycle and highlight the active command; Enter/Tab apply; Escape closes; selected item scrolls into view.
- **Missing slash commands restored**: `/database`, `/website`, `/att`/`/attachment`, `/step`, `/note`, `/task`, `/timeline`, `/line-dashed` (host-handled, same behavior as before).
- **Editor stability**: When Tiptap is active, the classic contenteditable toolbar listeners are not attached (avoids double handlers and selection fights). Updates are debounced (~120ms). `edInsertHtml` routes through Tiptap when present.

### Added
- **Font color**: Toolbar **A** row with preset colors + custom picker (Tiptap TextStyle + Color, MIT).
- **Underline** toolbar button.
- Custom highlight color picker (`+` on HL row).

---


## [6.3.0] — 2026-12-15

### Changed
- **Notes editor — Tiptap (MIT)**: Rich notes use a schema-based Tiptap / ProseMirror editor (`vendor/tiptap-note-editor.js`) for structure and marks instead of fragile contenteditable DOM surgery.
- Toolbar **T / H1–H3**, **Bold**, **Italic**, **Clear format**, lists, **callout**, **table**, and **highlights** map to Tiptap commands when the bundle loads.
- Slash menu (`/`) uses Tiptap Suggestion (MIT) for headings, lists, tasks, quote, code, callout, table, divider.
- Existing `richHtml` still loads/saves as HTML (history, templates, Markdown mode).
- Fallback to the previous contenteditable path if the Tiptap bundle fails to load.
- **Legal**: LICENSE and NOTICE attribute Tiptap and ProseMirror (MIT); no commercial Tiptap products.
- Service worker caches `vendor/tiptap-note-editor.js` for offline use.

### Maintainer notes
- Bridge source: `src/tiptap-note-editor.js` (rebuild with Vite — `package.json` / `vite.notes.config.js`).
- Only MIT-licensed `@tiptap/*` packages.

---


## [6.2.22] — 2026-12-15

### Fixed
- **Notes T / H1 / H2 / H3**: Block formatting no longer nests tags (e.g. `<h1><p>…</p></h1>`) when the selection is the whole editor or spans multiple blocks (Ctrl/Cmd+A). Each top-level block is converted in place.
- **Clear block / selection formatting**: Clears every intersecting block, unwraps bold/italic/highlights, converts headings back to paragraphs, and avoids nested `<p>` wrappers on multi-block selections.
- **Slash `/H1`–`/H3` / `/T`**: Safer caret restore after deleting the slash token when the text node is removed by the browser.

---

## [6.2.21] — 2026-12-15

### Changed
- **Notes editor model (block-first)**: Structure via T/H1–H3 blocks; inline limited to **bold** and **italic**.
- **Removed** font colour tools and format painter.
- **Highlighters kept**: eight preset colours + custom picker; applied as `mark.note-hl`.
- Clear formatting resets block type and unwraps bold/italic/highlights.

---

## [6.2.20] — 2026-12-15

### Fixed
- **Notes slash `/H1` `/H2` `/H3` `/T`**: Apply command restores caret after removing the slash token, then formats the current block reliably.
- **Notes format toolbar (T/H1–H3, clear, bold…)**: Toolbar uses `mousedown` + selection restore so clicking tools no longer steals the caret.
- **Clear formatting**: Unwraps bold/italic/underline/spans and converts H1–H3/blockquote back to normal paragraphs (works collapsed or with a selection).

---

## [6.2.19] — 2026-12-15

### Changed
- **Notes footer**: Mode switcher + Sub-tasks controls moved to the **right**; word count / save / author stay on the left.
- **Sub-tasks**: **Set parent** for the current note (search + clear + open parent). Flows sub-tasks: set parent note on selected element for new todos.
- **Note editor**: Autosave no longer runs full workspace refresh or `htmlToMarkdown` on every change; longer idle debounce for smoother formatting.

---

## [6.2.18] — 2026-12-15

### Removed
- **Home**: Recently touched section (side rail list, Recent nav item, and main-area block).

---

## [6.2.17] — 2026-12-15

### Fixed
- **Critical**: Restored missing closing `}` on `renderDashboard` after error-boundary catch — this syntax error prevented the entire app script from parsing (app appeared dead).

---

## [6.2.16] — 2026-12-15

### Changed
- **UI polish**: Empty flow canvas, toasts above bottom nav, side-nav / handoff taps, restore-toolbar and dock zoom surfaces refined.
- **Flows empty state**: Clearer title/actions; Import label covers Markdown and draw.io.

### Fixed
- **Import file input** always mounted (not only when top chrome is visible) so empty-state Import works with hidden toolbars.
- **Zoom / wheel**: Null-safe updates when zoom controls or SVG are missing.

---

## [6.2.15] — 2026-12-15

### Fixed
- **Mini-week CSS**: Unified `.dash-week-day` / `.dash-week-strip` into a single canonical rule set (removed duplicate/legacy overrides).
- **renderDashboard / renderFlows**: Added try/catch error boundaries with recovery UI ("Try again").
- **Home**: Main-area **Recently touched** only on desktop; phone/tablet rely on the left-rail list (no duplicate).

---

## [6.2.14] — 2026-12-15

### Fixed
- **Mini-calendar**: Removed the stray middle-dot after weekday labels (e.g. "Tu ·"). Today is marked with a brand ring / weight on the cell instead.
- **Flows**: Mode and undo/redo/delete toolbar handlers use optional chaining to avoid null crashes when chrome is partially missing.
- **Dashboard nav**: Side nav active state updates when jumping between Handoff / Projects / Week / Recent.

### Chore
- Service worker cache bumped to `pocketcards-pwa-v6.2.14` so clients pick up the shell.

---

## [6.2.13] — 2026-12-15

### Changed
- **Home side menu**: **+ New** moved to the top; **Recent** nav item under This week; **Recently touched** list lives in the left rail (and a main-area section for scroll targets). Removed collapsible "More details".
- **Flows Import** tooltip clarifies Markdown and draw.io (.drawio/.xml) support (import already implemented).

---

## [6.2.12] — 2026-12-15

### Fixed
- **Dashboard mini-week**: Monday-start week; equal 7-column grid so **Tu** is not squeezed; weekday label aligned with real date (local noon).
- **Flows Show/Hide**: Toolbar handlers use optional chaining so mobile default-hidden chrome no longer throws before the toggle is bound; hide/show works again.
- **Nav icons**: Home uses a **house** glyph; Hubs keeps the 2×2 grid — easier to tell apart.

---

## [6.2.11] — 2026-12-15

### Changed
- **Flows**: Show/Hide toolbars control moved into the **top-right toolbar** (eye icon). Hiding chrome leaves a compact top-right **Show** pill; bottom dock no longer carries hide.
- Light polish on Flows host isolation and top toolbar separators.

### Fixed
- Avoid duplicate chrome-toggle IDs by rendering either the full top toolbar or the restore pill, not both.

---

## [6.2.10] — 2026-12-15

### Fixed
- **Home**: Needs attention and This week secondary cards share equal grid columns (`1fr 1fr`), matching padding, radius, and stretch height on mobile / tablet / desktop.
- **Flows**: Sub-task floating control stays visible when toolbars are hidden; only chrome toolbars (top/bottom/dock/fab) are concealed.

### Changed
- Global UI consistency: shared card radii, list hover, chip press feedback, sub-task FAB affordance, soft blur on note/workspace chrome.

---

## [6.2.9] — 2026-12-15

### Changed
- **Flows**: Zoom controls (**− / % / + / Fit**) merged into the bottom editor dock as a compact group; standalone zoom stack removed.
- **UI polish**: Soft blur surfaces on topbar, bottom nav, and Flows chrome; refined Dashboard Next/Handoff chips and list spacing; clearer button press feedback.

---

## [6.2.8] — 2026-12-14

### Changed
- **Dashboard redesign (handoff desk)**: single **Next** recommendation, signal chips, merged **Today's handoff** list, needs-attention projects (max 3), compact week strip. Device-aware density (phone capture CTA, tablet meeting shortcut, desktop optional details). Modern responsive layout (`dash-v2`).

---

## [6.2.7] — 2026-12-14

### Removed
- **Flows minimap** — UI element and rendering removed; `paintMinimap()` is a no-op so existing call sites stay safe.

---

## [6.2.6] — 2026-12-14

### Changed
- **Flows minimap** moved to the **top-left** (below the top tool strip). Still hidden on phone widths where canvas space is limited.
- **App icons** regenerated from SVG with full-bleed brand teal background; pure white fills removed from card art (soft mint). Corners are brand colour — no white letterboxing for home-screen / maskable use.
- **Legal**: LICENSE and in-app About & Legal now state zero commercial runtime libraries; document Playwright (MIT) as development-only.

### Audit
- Confirmed no external `<script src>` / CDN runtime dependencies in the app shell.
- Runtime is plain HTML/CSS/JS + browser platform APIs only.

---

## [6.2.5] — 2026-12-14

### Changed
- **Notification hub restored**: top-bar Reminders bell, launch-time reminder panel, Settings → Browser Notifications, status chip, keyboard **5**, and shortcuts help are visible and active again.
- Reminder panel on narrow screens sits above the bottom nav (`--bnav-h`) to avoid overlap.

---

## [6.2.4] — 2026-12-14

### Changed
- **In-app reminder notifications hidden** from the UI: top-bar bell, auto panel on launch, Settings toggle, status chip, and keyboard shortcut **5** no longer expose the feature. Logic remains inert via early return in `showReminderPanel`.
- **Flows zoom control is vertical**: stacked **+ / % / − / Fit**, column layout on all breakpoints.

### Fixed
- Zoom control order aligned for vertical use (zoom in at top).
- Reminder entry points no longer reappear after chrome icon refresh.

---

## [6.2.3] — 2026-12-14

Release theme: **Follow-up view, meeting mode, Flows mobile chrome fix.**

### Fixed
- **Flows mobile toolbars no longer overlay bottom nav.** Dock and zoom sit above `--bnav-h` + safe area on phone and narrow tablet; horizontal scroll on the tool dock when tools overflow.

### Added
- **Follow-up view** in Hubs: one-click filter for phone captures + In progress items (`wsView: followup`).
- **Meeting mode** (tablet-oriented): large list text, status/due/tags focus, editor chrome hidden; toggle in Hubs list tools; persists in UI state.
- **Backup handoff nudge**: ≥3 unfollowed field captures triggers backup recommendation (profile dot, user menu reason, Home Continue CTA).

### Continuity
- Home **Follow-up** button opens Hubs Follow-up view when captures/in-progress exist.
- Meeting mode prefers Follow-up list when enabled.

---

## [6.2.2] — 2026-12-14

Release theme: **Phone → tablet → desktop continuity loop.**

### Continuity (work handoff)
- **Continue the loop** on Home: Resume last item, In progress, phone captures, and recent touch — with device-band hint (phone / tablet / desktop).
- Persist **lastActiveId** in UI state so the next device session can resume the same item.
- Opening a Hub row records it as the active handoff target.

### Phone — quick capture rhythm
- Mobile **+** FAB opens a **Quick capture** sheet (title + key points + tag), not the full editor.
- **Save & continue** stays in the field rhythm; **Save & open** expands when needed.
- Captures are tagged `capture` / `source: phone-capture` and surface under Continue the loop the same day.

### Tablet — follow-up without friction
- Hub list rows gain an **Advance status** control (Todo → In progress → Review → … → Done) without opening the editor.
- Device band helpers: `isTablet()` (761–1100), `isDesktop()`, `deviceBand()`.

### Design principles
- User primary: capture and continue are one-tap from Home.
- Content focus: Continue block is elevated next to Needs you today.
- Device-appropriate: phone captures briefly; tablet advances status; desktop keeps full editor depth.

---

## [6.2.1] — 2026-12-14

Release theme: **User-primary interface principles.**

### Design principles applied
1. **User is primary, interface is secondary** — primary create actions and focus content carry more visual weight; chrome recedes.
2. **Highlight current content focus** — active module (float-nav / bottom-nav) uses Brand colour; “Needs you today” is elevated as the dashboard’s primary content block.
3. **Device-appropriate presentation** — mobile greeting density tightened; touch feedback on metrics, focus rows, FABs, and bottom-nav reinforced.

### Changed (UI)
- Float-nav active tab: Brand colour + heavier weight so the current module is unmistakable.
- Bottom-nav active: small Brand indicator dot + press feedback.
- Dashboard metric cards: pointer + press scale + visible focus ring (full-card interactivity).
- “Needs you today”: left Brand accent on hover, elevated card border, **Open Hubs** quick action.
- Hub FAB and mobile Quick-note FAB: solid primary Brand fill (create is the dominant action).
- Primary buttons: subtle Brand elevation for one clear primary action per context.

---

## [6.2.0] — 2026-12-14

Release theme: **Paper / Ink / Brand design system.**

### Changed (UI & UX redesign)
- Replaced Material 3 teal palette with the **Paper / Ink / Brand** system from the design language drafts.
  - Light: Paper `#FAFAF7`, Surface `#FFFFFF`, Ink `#161A18`, Brand `#0F5B54`, Clay / Amber / Sage / Iris for state.
  - Night mode preserves the same contrast ratios (nothing dimmed below AA).
- Typography: **serif** for titles and large numbers, system sans for UI, **mono** for metadata and labels. No webfonts.
- Spacing / radius / elevation: 4px base unit, hairline borders first, shadow only for floating surfaces.
- **App chrome:** top bar, brand mark, float nav, bottom nav — surface + hairline, Brand active states.
- **Dashboard (Today):** greeting header, metric cards with state bottom accent (no decorative gradients), “Needs you today”.
- **Hubs:** sidebar nav, list headers, group labels (Past due / Today / Within 7 days), list rows (background + 2px brand bar), detail title (serif), chips, toolbar, empty state.
- **Flows:** canvas paper background; dock / toolbar / minimap / side drawer use surface + hairline (no glass blur).
- **Settings:** map nav and inset groups restyled to paper system.
- Buttons, toasts, sheets, pills aligned to design-system rules (colour = state, meta is mono).

### Design principles now enforced in CSS
- One primary action per screen (visual weight).
- Colour is state, not decoration.
- Meta text is mono, never grey-on-grey below 4.5:1.
- Focus ring always visible (2px brand, 2px offset).
- Motion ≤ 200ms, single easing curve; respects `prefers-reduced-motion`.

---

## [6.1.34] — 2026-12-14

Release theme: **code review baseline + the defects it uncovered.**

### Fixed (Notes → Database blocks were completely non-interactive)
- **Root cause:** `enhanceNoteDatabaseBlocks()` installed `stopPropagation()` listeners on the `.note-db-block` element in the **capture phase** (`addEventListener(ev, fn, true)`). Capture runs top-down, so stopping there meant `click` / `input` / `keydown` never reached the block's own `<input>`, `<select>`, `<button>` children. Every cell edit, `+ Row`, `+ Col`, view tab, sort, delete and export handler was dead, while the DOM still *looked* editable (text appeared, nothing was saved).
- **Fix:** event isolation now uses the **bubble phase**, so the block's own handlers fire first and the event is then prevented from reaching the note editor (autosave, slash menu, undo). Added `beforeinput`, `dblclick`, `cut` to the isolated set.
- **Audit:** this was the only capture-phase isolation site in the codebase; the other rich-text widgets (task checkboxes, timelines, normal tables, slash menu) were verified working and are now covered by tests.

### Fixed (data loss: restore wiped before validating)
- `applyImportedData()` called `dbClearAll()` **before** inspecting the payload, then wrote record-by-record. A truncated or malformed backup emptied the workspace and left a partial import — and restore is the only recovery path in a local-first app.
- Now: `buildImportPlan()` validates and normalises the payload **without touching the database**; `dbAtomicRestore()` writes everything inside a **single IndexedDB transaction**, so any failure aborts the whole restore and the existing workspace is left intact.
- Invalid backups are rejected with a specific reason (`Backup is invalid — "projects" is not an array`) instead of a generic failure.
- A full wipe no longer drops the user's profile/settings when the payload carries none.

### Fixed (silent failures and dead controls)
- **Save indicator lied on failure:** `saveTask()` set `✓ Saved` even when `dbPut` rejected. It now shows `⚠ Not saved` in red and keeps the dirty state visible.
- **Enter in the backup password field did nothing:** the handler targeted `#m-save`, but modals render `#ms`. Fixed; covered by a test that submits with Enter.
- **Null-guarded block controls:** `+ Row`, `+ Col`, `CSV`, `ODS` wiring no longer throws if a selector misses.

### Changed (performance)
- **Undo history snapshots on idle, not per keystroke.** `pushNoteHist()` deep-clones the entire editor; it was running on every keypress. Snapshots are now debounced to 700 ms, and flushed before an undo so a burst is still a single undo step.

### Security (hardening)
- `esc()` now escapes the **single quote** as well. It escaped `& < > "` but not `'`, so any future single-quoted attribute built with `esc()` would have been an injection point. Existing markup uses double quotes, so there was no live hole — this closes the trap.

### Added (engineering process)
- `docs/CODE_REVIEW_STANDARDS.md` — severity taxonomy, six-pass review order, 12 project-specific rules.
- `docs/CODE_REVIEW_PROCESS.md` — roles, sizing caps, SLAs, merge gates, hotfix path, 22-row smoke matrix.
- `docs/DEFECT_REPORT_NOTES_DATABASE.md` — RCA for the block defect.
- `.github/pull_request_template.md` — forces a data-impact statement and self-review gate.
- `tests/` — 22 Playwright regression tests (`npm test`) covering the database block, restore atomicity, and encrypted backup round-trip.
- `scripts/preflight.sh` — mechanical checks for version lock-step, banned patterns, CDN usage and debug noise.

### Why earlier fixes missed the block defect
- v6.1.32/6.1.33 diagnosed the symptom as IndexedDB/SW staleness. The IndexedDB layer was healthy; the block never reached it. A capture-phase propagation bug is invisible to data-layer tests because no write is ever attempted — which is why those releases shipped passing tests and a still-broken feature.

### Changed
- `APP_VER` → `v6.1.34` (build `20261214.106`); SW cache → `pocketcards-pwa-v6.1.34`.

---

## [6.1.33] — 2026-12-14

### Fixed (root cause of “DB never works after updates”)
- **Service Worker was cache-first on `index.html` and never called `skipWaiting`**, so a broken shell (e.g. the v6.1.27 parse error) could keep running forever even after new zips were deployed.
- SW install now **`skipWaiting()`**; activate claims clients; **HTML/navigation is network-first** (cache only as offline fallback).
- App registration activates any **waiting** worker immediately and calls `reg.update()`.

### Note
- IndexedDB helpers themselves passed live browser tests (create/save note, demo seed). The stuck SW was the primary reason fixes never appeared on device.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.33` / `pocketcards-pwa-v6.1.33`.


## [6.1.32] — 2026-12-14

### Fixed (audit)
- **Structural bug**: `showUpdateBanner`, `applyUpdateNow`, and `checkForAppUpdate` were nested inside `showReminderPanel`, so they were not reliably callable from boot/settings. They are now top-level inside the app IIFE.
- **IndexedDB `onblocked`**: no longer retries forever (which froze every read/write). Fails after 2s with a clear error if another tab blocks the upgrade.
- **DB helpers**: clean `openDB` / `dbPut` / `dbGet` / `dbAll` / `dbBy` / `dbDel` path; `dbBy(null)` returns `[]`; requires `id` on put.
- **Regression cleanup**: removed rethrow wrappers on refresh helpers that could abort boot/save flows.

### Tests
- Node + fake-indexeddb: create note, update note, list, settings kv, project index query — all passed.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.32` / `pocketcards-pwa-v6.1.32`.


## [6.1.31] — 2026-12-14

### Fixed
- **Database**: restored the original, battle-tested IndexedDB helpers (open / put / get / all / by / del) with only minimal safety fixes.
- Kept DB schema version **5** so clients that already upgraded continue to open; upgrade only adds missing stores/indexes.
- **`dbBy` with null key** returns `[]` (avoids broken index queries for unassigned notes).
- **`syncTaskToWalkTodos`** still skips notes with no project.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.31` / `pocketcards-pwa-v6.1.31`.


## [6.1.30] — 2026-12-14

### Fixed
- **Notes freeze after create/save**: simplified the IndexedDB layer (removed aggressive `structuredClone` / unbounded reconnect loops that could hang the UI).
- **`dbBy(..., null)`**: querying an index with `null` projectId could scan incorrectly; null keys are filtered safely.
- **`syncTaskToWalkTodos`**: skips when the note has no project (standalone notes no longer touch every flow node).
- **Note editor saves**: in-flight guard + try/finally so overlapping autosaves cannot wedge the editor; failures toast instead of locking the UI.
- Open blocked by another tab fails after 2.5s with a clear message instead of waiting forever.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.30` / `pocketcards-pwa-v6.1.30`.


## [6.1.29] — 2026-12-14

### Fixed / Improved
- **IndexedDB layer polished**: single-flight `openDB()` (no concurrent open races), auto-reconnect when the connection is closed, DB version **5** with index repair on upgrade (including `parentTaskId` on tasks).
- **Writes**: `dbPut` requires `id`, structured-clone/JSON-safe payload, request + transaction error handling.
- **Reads**: `dbBy` falls back to a full scan if an index is missing on older databases.
- **Boot**: `main` / `bootApp` surface clear toasts when storage fails instead of failing silently.
- **Home → Add Note** uses the same `quickCreateNote` path as Hubs.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.29` / `pocketcards-pwa-v6.1.29`.


## [6.1.28] — 2026-12-14

### Fixed
- **Critical**: restored a required closing brace after `checkForAppUpdate` that was removed during the v6.1.27 update fix. Without it the main IIFE failed to parse and the app would not start at all.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.28` / `pocketcards-pwa-v6.1.28`.


## [6.1.27] — 2026-12-14

### Changed
- **Add menus aligned** across Home, Hubs, and Flows: same order and labels — **Add Flow**, **Add Note**, **Add Project**. Home (Dashboard) gains a **+** control in the side panel.
- **Flows Sub-tasks** control uses the compact icon + count button style (matching Notes).
- **Project % completion** circular indicators removed from Project Manager cards and the starred carousel.

### Fixed
- **Updates**: `checkForAppUpdate` was a non-`async` function using `await` (and had a stray brace), so update detection could fail silently. It is now a proper async function.
- **Settings status bar** chips (Notifications, PIN, Backup, Update policy) are clickable and jump to the matching settings section. Update chip shows **· Update** when an update is available.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.27` / `pocketcards-pwa-v6.1.27`.


## [6.1.26] — 2026-12-14

### Changed
- **Notes footer**: Sub-tasks icon button now matches the Rich/Markdown switcher control size (same min-height, padding, icon size, and font weight on desktop and mobile).

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.26` / `pocketcards-pwa-v6.1.26`.


## [6.1.25] — 2026-12-14

### Changed
- **Notes footer**: Markdown (Rich/MD) switcher and **Sub-tasks** control now sit on the **same footer row**. Sub-tasks is a compact icon button (checkbox icon + count) aligned with the mode switcher, word count, and save status — no longer a separate floating FAB above the footer.
- Sub-tasks popover remains anchored above the footer; open state is reflected on the icon button (`.on` + `aria-expanded`).
- Removed mobile footer right-padding that previously reserved space for the floating Sub-tasks FAB.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.25` / `pocketcards-pwa-v6.1.25`.


## Versioning Scheme

PocketCards uses a three-part semantic version: **`v[Significant].[Major].[Minor]`** (exposed as `APP_VER` / `APP_VERSION` and reflected in the Service Worker cache name `pocketcards-pwa-vX.Y.Z`).

| Component     | Meaning                                                                 | When to bump |
|---------------|-------------------------------------------------------------------------|--------------|
| **Significant** | Large architectural shifts, major product pivots, or breaking redesigns of core concepts (Hubs, Flows, storage model, security model). | Rare; e.g. 5 → 6 for the rename + icon/branding consolidation. |
| **Major**       | Substantial new capabilities or large feature sets that expand the product surface (new modules, major editor overhauls, significant UX platforms). | When shipping a coherent set of related enhancements that users will notice as “a new version”. |
| **Minor**       | Bug fixes, polish, documentation, small UX refinements, asset updates, and non-breaking incremental improvements. | Everyday maintenance and packaging releases. |

Build metadata (date/time stamp) is tracked separately in `APP_VER.build` and shown in About / Settings as “Build YYYYMMDD.HH”.

This scheme is the single source of truth; it is referenced from Settings, About & Legal, Demo Mode, the Service Worker cache name, and release packaging. No further explanation is required in future release notes unless the scheme itself changes.

---

## [6.1.24] — 2026-12-14

### Changed
- **Notes**: Rich Text / Markdown switcher moved to the **bottom-left footer** of the note detail pane (next to word count / save status), and is smaller on mobile.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.24` / `pocketcards-pwa-v6.1.24`.

## [6.1.23] — 2026-12-14

### Fixed
- **Update now / Apply & Reload**: clears all Cache Storage entries, signals waiting/installing service workers (`SKIP_WAITING` + `CLEAR_CACHES`), then hard-reloads with a cache-busting query so the new shell is fetched instead of a stale PWA cache.
- **Mobile meta control**: replaced the status-label “Details” chip with a compact **⋯** icon button.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.23` / `pocketcards-pwa-v6.1.23`.

## [6.1.22] — 2026-12-14

### Fixed
- **Mobile note meta**: removed duplicated summary pills. Always shows **project** + **due date / recurrence** controls; **status, owners, tags, and Rich/Markdown switcher** live in an expand panel opened via the compact “Details” control.
- **Flow Step / Parent** buttons on mobile render as icon-only to free top-bar space.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.22` / `pocketcards-pwa-v6.1.22`.

## [6.1.21] — 2026-12-14

### Changed
- **Mobile note detail**: project, due date, recurrence, status, owners, tags, and Rich/Markdown switcher are collapsed by default behind a compact summary row (status · project · due · owner/tags). Tap the row to expand full controls.
- **Sub-tasks FAB**: raised above the footer so it no longer covers the save/author line.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.21` / `pocketcards-pwa-v6.1.21`.

## [6.1.20] — 2026-12-14

### Fixed
- **Mobile note detail**: reduced chrome padding, single-line back control, and denser meta chips so the editor has more room.
- **Table toolbar on phones**: primary tools only (+ filter/sort/row/col); secondary actions (sticky, colors, export, delete) moved into a **More** menu to stop the sprawling wrap seen in Firefox mobile.
- **Sub-tasks FAB**: anchored to the detail pane bottom with content padding so it no longer floats over table cells mid-screen.
- **Selection popover**: tighter sizing on narrow viewports.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.20` / `pocketcards-pwa-v6.1.20`.

## [6.1.19] — 2026-12-14

### Changed
- **Cross-platform polish**: safer viewport/safe-area layout tokens, reduced-motion support, thin themed scrollbars, selection colors, and `color-scheme` awareness.
- **Mobile / tablet**: drawer and detail panes align to top bar + bottom nav including notches; dashboard stacks cleanly; coarser touch targets on pointer:coarse devices.
- **Dark mode**: flow chrome and dashboard metric cards no longer hard-code white glass; theme-color / iOS status bar track the active theme.
- **Icons & a11y**: icons marked `aria-hidden`; focus-visible outline refined; iOS input zoom mitigated (16px form controls on small screens).
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.19` / `pocketcards-pwa-v6.1.19`.

## [6.1.18] — 2026-12-14

### Fixed
- **Notes Database**: demo seed no longer breaks the block (JSON in `data-db-json` is HTML-escaped). Database tables are no longer wrapped by the generic note-table toolbar.
- **Notes Database**: cell edits no longer fight the contenteditable parent; pointer/keyboard events stay inside the block.
- **Notes Database**: filter typing is debounced (no focus loss every keystroke); select-option lists are editable; board/cards titles are editable; empty states and row counts added.
- **Notes Database**: serialize path rebuilds a clean shell so chrome UI is never written into `richHtml`.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.18` / `pocketcards-pwa-v6.1.18`.

## [6.1.17] — 2026-12-14

### Fixed
- **Hubs sidebar**: removed duplicated **Notes** entry under Projects (standalone notes remain visible under **All Actions** and the top-level **Notes** view).
- **All Actions**: always shows every item, including unassigned / standalone notes (clicking All Actions resets the project filter).
- **New notes**: default to unassigned (no project) unless created while a specific project is selected. Removed the separate **Standalone Note** menu item.

### Changed
- **My Projects** is now a split button: main side filters to project-assigned items only; trailing control opens the Project Manager.
- **Demo data**: Kickoff Notes includes an interactive **Database** block (Control Testing Tracker) so the Notes database feature is visible out of the box.
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.17` / `pocketcards-pwa-v6.1.17`.

## [6.1.16] — 2026-12-14

### Changed
- **Demo data**: added standalone notes (no project) so the Notes folder has content, and made the sub-task a proper note so the Parent Note link is demonstrated.
- **Tutorial**: expanded to cover Project Health ordering, standalone notes / Notes folder, Parent Note links, slash commands, mobile Flows toolbars, and Settings (notifications, update policy, status bar).
- **README**: updated Key Features to describe the Home dashboard, standalone notes, and parent note links.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.16` / `pocketcards-pwa-v6.1.16`.

## [6.1.15] — 2026-12-14

### Fixed
- **Notes project dropdown**: unassigned notes now show **N/A** at the top of the project list instead of leaving the selection blank or defaulting to a project. Choosing N/A clears the project assignment.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.15` / `pocketcards-pwa-v6.1.15`.

## [6.1.14] — 2026-12-14

### Changed
- **Home → Project Health**: started projects are shown first, then sorted by most recently modified.
- **Hubs**: standalone notes (no project) are supported. A **Notes** folder in the sidebar groups them. New notes created from the Notes folder, or via “Standalone Note” in the + menu, are saved without a project.
- **Notes**: sub-tasks / linked notes show a **Parent Note ↗** link (in the detail header and list row). Clicking it jumps to the parent note, similar to the linked Flow Step button.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.14` / `pocketcards-pwa-v6.1.14`.

## [6.1.13] — 2026-12-14

### Added
- **Settings → Version & Updates**: when an update is detected, an **Update now** button appears so the user can refresh/restart immediately.
- **Apply on next restart** checkbox: when checked, the pending update is applied the next time the app is closed and reopened.
- Both the banner "Apply & Reload" and the Settings "Update now" button use the same `applyUpdateNow()` path (posts `SKIP_WAITING` then reloads).

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.13` / `pocketcards-pwa-v6.1.13`.

## [6.1.12] — 2026-12-14

### Fixed
- **Flows mobile Add menu**: now includes the new elements (Decision, Start, End, Subprocess, Preparation, Manual Loop, Off-page, Cross-functional, Cloud, Display) so they are available on small screens.
- **Project Manager cards**: meta and action rows wrap more gracefully on narrow widths.
- **Settings status bar**: slightly larger touch targets for status chips.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.12` / `pocketcards-pwa-v6.1.12`.

## [6.1.11] — 2026-12-14

### Added
- **Flows — new elements** (categorised in the palette):
  - **Flow Control**: Decision, Start, End, Off-page Connector, Cross-functional Band, Swimlane
  - **Process**: Subprocess, Preparation, Manual Loop (plus existing steps)
  - **Data & External**: Cloud, Display / Output
- New **Control** toolbar group for flow-control elements.

### Changed
- **Notes slash command popup**: hover / selected highlight is now a rounded rectangle instead of a full pill.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.11` / `pocketcards-pwa-v6.1.11`.

## [6.1.10] — 2026-12-14

### Added
- **Home → Project Health**: “Manage” button opens the Project Manager.
- **Notes slash commands**:
  - `/attachment` — pick a file and insert an inline attachment chip showing the file name (click to open).
  - `/quote` and `/code` added.
  - Commands are now grouped by category (Structure, Insert, Blocks, Links).
  - Arrow keys scroll the selected item into view.

### Changed
- **Edit Project** popup: removed the extra Cancel button next to Save & Lock. Save & Lock now sits in the modal footer next to the bottom Cancel button.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.10` / `pocketcards-pwa-v6.1.10`.

## [6.1.9] — 2026-12-14

### Added
- **Notifications switch**: New setting in Profile to turn browser notifications on or off (with permission request when enabling).
- **Settings status bar**: Under the Settings header, a compact status strip shows Notifications, PIN, Backup reminder interval, and Update policy at a glance.

### Fixed
- **Update policy**:
  - **Prompt me** — Auto-checks after settings load and when coming online; shows the update banner when a new build is waiting.
  - **Manual only** — Never auto-checks or shows the banner. Only the “Check for Updates” button looks for updates.
  - **Stay** — Unchanged (hard freeze).

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.9` / `pocketcards-pwa-v6.1.9`.

## [6.1.8] — 2026-12-14

### Changed
- **Hard Stay**: Selecting “Stay on current build” now truly freezes the installed version.
  - Service worker no longer calls `skipWaiting()` automatically; a new version stays waiting until the user explicitly applies an update.
  - App shell is served cache-first, so reloads keep the current build.
  - Update banner is never shown while Stay is active (even from the manual check button).
  - “Check for Updates” is disabled while Stay is on and explains that the policy must be changed first.
  - Leaving Stay mode re-enables update checks.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.8` / `pocketcards-pwa-v6.1.8`.

## [6.1.7] — 2026-12-14

### Changed
- **Project Manager**: Unlocking a project for editing now opens a dedicated edit popup (code, title, target date, status) instead of the cramped inline form. Save & Lock or Cancel returns to the Project Manager list.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.7` / `pocketcards-pwa-v6.1.7`.

## [6.1.6] — 2026-12-14

### Changed
- **Project Manager**: Action buttons are now icon-only (with tooltips). Project cards display in a two-column grid on wider screens for denser browsing; falls back to a single column on narrow viewports.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.6` / `pocketcards-pwa-v6.1.6`.

## [6.1.5] — 2026-12-14

### Fixed
- **Project Manager UI**: Redesigned project cards with a cleaner grid layout, better spacing, and responsive behaviour. Progress indicators, status, dates, and action buttons no longer overlap or wrap messily. Unlock-to-edit mode uses a compact form grid.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.5` / `pocketcards-pwa-v6.1.5`.

## [6.1.4] — 2026-12-14

### Added
- **Flows (mobile)**: All toolbars are hidden by default on mobile (≤760 px). A “Show Toolbars” button appears so users can unhide them; the preference is remembered for the session.

### Changed
- Internal `APP_VER` / Service Worker cache aligned to `v6.1.4` / `pocketcards-pwa-v6.1.4`.



---

## [6.1.3] — 2026-12-13

### Changed
- **Encrypted backup marker**: New exports use `pocketcardsEncrypted: true`. Import still accepts legacy `audithubEncrypted` backups. IndexedDB database name remains `audithub_v3` for existing data compatibility.
- **Content-Security-Policy**: Added restrictive CSP meta (self + required unsafe-inline for the single-file architecture; object-src/frame-ancestors locked down).
- **Service Worker**: APP_SHELL expanded to precache all icon sizes; cache name `pocketcards-pwa-v6.1.3`.
- **Theme color**: `meta theme-color` aligned to `#007A72` (matches manifest and final icon).
- **Documentation**: FEATURE_IDEAS_LOG cleaned (shipped items removed from stubs); audit follow-up entry recorded.

### Notes
- No breaking change for existing local data or previously exported `audithubEncrypted` backups.

---

## [6.1.2] — 2026-12-13

### Added
- **Dashboard (Home) module**: Left navigation rail, Focus Today metrics and list, calendar (month on desktop / week strip on mobile), day view, Project Health cards with milestone steppers, status chips, recent activity, and reminders. Fully local-first.

### Changed
- **Mobile Home calendar**: week strip now has previous/next week controls; tapping the week range opens a mini month calendar to jump to other days.
- **Documentation polish**: Restored Mobile UX discussion entry in FEATURE_IDEAS_LOG; replaced solid-colour placeholder `icons/icon.svg` with a clean vector approximation of the final pocket + cards icon.

### Fixed
- Timezone-safe local date helpers for Dashboard calendar and week strip (avoids UTC day-shift).
- Mobile week view density markers.
- Dashboard left-nav items now scroll to the corresponding section.
- Version / Service Worker cache aligned to `v6.1.2` / `pocketcards-pwa-v6.1.2`.

### Changed
- About & Legal disclaimer clarified (personal local-first utility, device-only storage, no warranty/support).
- In-app release notes updated for Dashboard and update policy.

---

## [6.1.1] — 2026-12-13

### Added
- **Dashboard (Home) module**: New first-class module with left navigation rail, Focus Today metrics (Overdue / Due today / High priority), Focus list, Calendar (full month on desktop, week strip on mobile), Day view for selected date, Project Health cards with milestone steppers, Status chips, Recent activity, and Reminders. Fully local, derived from IndexedDB.
- **User-Controlled Update Policy**: Settings → Version & Updates now offers three policies — *Prompt me* (default), *Manual only*, and *Stay on current build*. When an update is detected under the Prompt policy, a non-blocking banner appears with Apply & Reload / Later / Stay on this build. The app remains fully offline-capable on the currently installed build at all times.

### Changed
- **App Icon Finalisation**: Adopted the user-supplied final PocketCards icon (soft mint/light-teal pocket with dashed stitching, checklist card + process-flow card with pencil). All PNG sizes and `icons/icon.svg` updated. Changelog and FEATURE_IDEAS_LOG notes brought in line.
- **Packaging**: Release package named `pocketscope-pwa-v6.1.1` (legacy filename retained for continuity; internal branding is PocketCards).
- **Service Worker**: Added `SKIP_WAITING` message handler; update checks and activation now respect the user’s chosen policy instead of forcing a reload.

### Notes
- Internal `APP_VER` constants and Service Worker cache remain at `6.1.0` / `pocketcards-pwa-v6.1.0` until the next code bump; the package label `v6.1.1` records the icon, documentation polish, and controlled-update feature.
- Existing installed PWAs may still need a hard refresh or re-install to pick up the new icon, SW, and any cached assets.

---

## [6.1.0] — 2026-12-13

### Changed
- **Application Rename**: Rebranded from **PocketScope** to **PocketCards** across all user-facing strings, titles, meta tags, brand mark, notifications, onboarding, About panel, backup filenames, tutorial, and documentation.
- **Service Worker Cache**: Updated cache name to `pocketcards-pwa-v6.1.0`.
- **Documentation**: README, CHANGELOG, and flow-example updated; added `FEATURE_IDEAS_LOG.md` for collecting feature ideas and discussion summaries.
- **Internal storage keys** (`audithub_v3` IndexedDB database name and `audithubEncrypted` backup marker) retained for compatibility with existing local data and previously exported encrypted backups.

### Notes
- Existing installed PWAs may need a hard refresh or re-install to pick up the new name and cache.
- App icon redesign was in progress at the time of this release (finalised in 6.1.1; see FEATURE_IDEAS_LOG.md).

---

## [5.3.1] — 2026-12-09

### Added
- **Version Control (`v[significant].[major].[minor]`)**: Standardized build versioning (`APP_VER` / `APP_VERSION` = `v5.3.1`) across Settings, About & Legal, Demo Data, and Service Worker cache (`pocketcards-pwa-v5.3.1`).
- **Flows Markdown Import & Export**: Added `Import MD` (`importMarkdownToFlow`) and `Export Markdown (.md)` (`exportFlowToMarkdown`), plus `flow-example.md` sample walkthrough.
- **Flow Element Markdown Descriptions**: Added `Markdown Description` editor and live preview (`#dn-desc` / `#dn-desc-prev`) in the node inspector drawer, with `· MD` card indicator.
- **Individual Flow Backup**: Added `Individual Project Flow Only` backup/restore scope (`scope: 'flow'`) with optional AES-256-GCM encryption.
- **Copyright & Legal Notice**: Added `About & Legal` section in Settings and User Menu with warranty disclaimer and limitation of liability.

---

## [5.3.0] — 2026-12-09

### Added
- **Unified `/` Slash Commands in Notes**: Standardized inline shortcuts around `/` (`/task`, `/tag`, `/step`, `/note`, `/table`, `/callout`) with real-time filtering and element creation/linking.
- **Cross-Project `@` / `/note` Linking**: Link any note or action across all projects directly inside a note, with one-click navigation to the target note.
- **Note Undo & Redo**: Per-note DOM snapshot history stack (up to 50 states) with toolbar buttons and `Ctrl/Cmd+Z` / `Ctrl/Cmd+Y` / `Ctrl/Cmd+Shift+Z` shortcuts (zero `document.execCommand`).
- **Note Version History (`History`)**: Save named snapshots (`task.versions`) for audit sign-off, restore previous versions, or delete snapshots.
- **Rich Note Tables**: Interactive table toolbar supporting column & text row filtering, **Sticky Header**, **Sticky First Column**, `+ Row` / `- Row`, `+ Col` / `- Col`, **Row Color** / **Col Color**, and **CSV Export**.
- **Global Full-Text Search (`⌘K` & Hub Search)**: Searches across note bodies (`fields.notes` & stripped `richHtml`), titles, owners, tags, project codes, and flow steps, showing contextual body snippets in Quick Jump.
- **Recurring Tasks & Reminder Alerts**: Added `Daily`, `Weekly`, and `Monthly` recurrence (`#dt-rec`) with automatic next-occurrence scheduling on completion and `↻` card badges, plus optional browser `Notification` alerts in the Reminders panel.
- **Material 3 Day & Night Mode**: Full light and dark (`html[data-theme="dark"]`) theme tokens with topbar and user-menu toggles.
- **Japanese Enso & Hanko App Icon**: Redesigned SVG and PNG (`192x192`, `512x512`) app icons and topbar brand mark.
- **Last Data Edit Timestamp**: Added `#sl-last-edit` at the bottom of the Hub left sidebar with bottom clearance above the floating `+` button.

### Changed
- **Apple-Style Settings Map**: Replaced the Settings bento grid with a grouped left navigation map and inset detail canvas; removed duplicate Profile & Appearance entries, removed Appearance from Settings (kept in topbar/user menu), and moved Project Management exclusively into Hub.
- **Redesigned Hub Project Windows**: Upgraded `Manage Projects` (`#sl-proj-mgr`) to a Material 3 modal with status filters (`All`, `Active`, `Not Started`, `Closed`), inline editing, Stages, Backup, Open in Hub, and Delete; added `Not Started` to `New Project`.
- **Hub Sidebar & Cards**: Made Shortcuts and Tags collapsible, replaced "Top N" wording with a **Tag Cloud**, and applied Material 3 card styling to action rows.
- **Consistent Theme Red Delete/Remove Buttons**: Standardized `.btn-d`, `.fn-btn.danger`, and all inline remove/delete buttons to use `var(--red)`.
- **Service Worker**: Bumped cache version to `pocketcards-pwa-v3`.

### Removed
- Removed redundant inline checkbox button (`[data-act="task"]`) from the note toolbar (replaced by `/task` slash command and the Sub-tasks box).
- Removed Projects and Appearance sections from Settings.

---

## [5.2.0] — 2026-12-09

### Added
- **Full PWA Architecture**: Split into `index.html`, `manifest.webmanifest`, `sw.js`, and `icons/` for offline-first installable compliance.
- **Project Timeline & Summary Card**: Visual project milestone stages (`Engagement`, `Planning`, `Fieldwork`, `Reporting`, customizable in Settings) and linked Flows/Actions summary.
- **Shortcuts Section**: Pin up to 10 card notes in the Hub left sidebar for quick access.
- **Reading Comments System**: Anchored inline comments and threaded replies in a collapsible right column.
- **Bottom-Left Dock-Stack FAB**: Quick-create `Project` or `Card Note` from Hub.
- **Onboarding Wizard & Demo Mode**: Guided profile/PIN setup or one-click Demo Mode with a top demo banner.
- **AES-256-GCM Encrypted Backups**: Export/import full workspace or individual project backups with optional PIN encryption.

---

## [5.1.0] — 2026-12-09

### Added
- **Unified Hubs Workspace**: Merged All Notes and All Actions into a single Superlist-style 3-pane workspace with resizable detail 