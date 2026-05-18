# Role Focus Plugin — Changelog

**Plugin ID:** marginalreader.RoleFocus  
**Author:** marginalreader  
**Minimum NotePlan Version:** 3.3.2

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

---

## [1.0.0] - 2026-05-18

### First public release

Role Focus 1.0 is the first stable, publicly-distributed release. It bundles every feature developed across the pre-release 0.x line under a single supported version.

### Added (vs. unpublished 0.x)
- Stable `plugin.id` (`marginalreader.RoleFocus`) and author identity (`marginalreader`).
- `plugin.url` pointing to the public repository.
- Single source of truth for `plugin.id` and `plugin.version` in `script.js`; the panel webview reads the id from an injected `window.PLUGIN_ID` instead of a hardcoded literal.
- `onUpdateOrInstall` lifecycle shim with version tracking, giving future releases a place to run settings migrations without disrupting existing installs.

### Changed
- Plugin folder name now follows NotePlan convention and matches `plugin.id` (`marginalreader.RoleFocus`).
- Documentation rewritten to industry standard: `README.md` is now a full feature overview with install, settings, and usage; `CHANGELOG.md` follows Keep a Changelog; v1.0.0 release notes replace the outdated v0.1 file.

### Feature set (carried forward from 0.x)
See the sections below for the full development history. As of 1.0.0, the plugin provides:
- Role Focus tab: auto-detected roles, role pills with counts, two-source task unification (folder + `@mention`), live filter, date sort, flags-on-top sort, filters dropdown (hide tags / hide future), resizable project panel with multi-select, overdue highlighting, sub-content with clickable links.
- Flagged tab: cross-role hit-list of `! `-prefixed tasks, future-scheduled tasks excluded, role/project labels per row, lazy-loaded with cache invalidation.
- Missing Roles tab: unassigned-task inbox over calendar notes with 30 Days / All Time lookback and inline role assignment.
- Per-task actions: mark complete (with optional `@done(...)` stamp), open at line, inline edit, add tag, assign role, flag toggle, clear `@`/`#`/`>` tokens (each configurable).
- Add Task modal: nested-subfolder note discovery, Single Actions pinned first, two-step section/position picker, smart pre-selection from active project filter.

---

## v0.9.0
*Released May 12, 2026*

### New Features

**Flagged Tab — Cross-Role Hit-List**
A new third tab, `Flagged`, gathers every flagged task across all roles into a single next-actions list. Tasks scheduled for a future date are excluded; undated and past-due flagged tasks are included so anything actionable today shows up. Each row displays the role and project the task belongs to, and the flag button doubles as an unflag — clicking it removes the item from the list. The list refreshes the next time you open the tab whenever a flag is toggled elsewhere, so it stays accurate.

### Improvements

**Flags-on-Top Sort Toggle**
A new ⚑ button sits next to the date-sort button in the Role Focus toolbar. When active, flagged tasks float to the top of the list. The setting persists across panel sessions. The active date sort still applies within the flagged and unflagged groups, so you can combine flag-first ordering with chronological sorting.

---

## v0.8.0
*Released April 21, 2026*

### Improvements

**Implicit Date from Daily Notes**
Tasks in daily/calendar notes now inherit the note's date as their implicit scheduled date, without requiring explicit `>YYYY-MM-DD` markup. This affects three areas:

- **Hide Future filter** — daily note tasks are now correctly hidden when their note date falls beyond the configured threshold
- **Overdue highlighting** — tasks in past daily notes without explicit date markup are now highlighted as overdue
- **Date sorting** — daily note tasks are now sorted by their note date alongside explicitly dated tasks

If a task in a daily note also has an explicit `>date` markup, the explicit date takes priority. Project note tasks with no date markup are unaffected — they continue to be treated as undated.

---

## v0.7.0
*Released April 19, 2026*

### Improvements

**Add Task — All Projects Now Visible**
The Add Task modal now shows all notes within a role's folder, including notes nested inside subfolders. Previously only direct children were listed. Notes from subfolders are displayed with their parent folder for context (e.g. `Privacy / 01 Email & Identity Separation`).

**Add Task — Two-Step Location Picker**
The location picker in the Add Task modal is now a two-step flow. Step 1 lets you choose `Top of note`, `Bottom of note`, or any heading section in the destination note. If you choose a heading, Step 2 appears asking whether to insert at the `Top of section` or `Bottom of section`. Step 2 is hidden when Top/Bottom of note is selected.

**Add Task — Smart Project Pre-Selection**
When exactly one project is selected in the project panel, opening the Add Task modal automatically pre-selects that project as the destination. If `All` or multiple projects are selected, the modal defaults to the Single Actions note as before.

---

## v0.6.0
*Released April 19, 2026*

### New Features

**Project Panel**
A resizable project panel on the right side of the Role Focus tab shows all notes within the current role's folder. Click a project to filter the task list to that project only. Click again to return to all tasks. Hold ⌘ and click to select multiple projects simultaneously. An `All` row at the top shows the total task count and resets the filter. Each project row shows a live task count badge.

On narrow/mobile screens the panel collapses to a `Project ▼` dropdown in the filter bar.

The panel width is draggable — drag the divider between the task list and project panel to resize. Your preferred width is saved and restored automatically.

---

## v0.5.0
*Released March 28, 2026*

### New Features

**Clickable Links in Sub-Content**
Links in expanded sub-content are now fully clickable. Markdown-style links `[text](url)` render as clickable text with the URL hidden. Raw URLs are automatically detected and made clickable. Web links open in the default browser, NotePlan links (`noteplan://...`) open in NotePlan, and other app links (OmniFocus, Things, etc.) open in their respective apps.

**Flag Task Toggle**
A flag button on each task row lets you toggle priority status. Clicking it prepends `! ` to the task content (NotePlan's standard priority format) and highlights the task in orange with a left border. Clicking again removes the flag and clears the highlight. The button turns orange when the task is flagged so you can see its state at a glance. Works in both the Role Focus and Missing Roles tabs.

**Combined Filters Panel**
The `Hide #` button has been replaced with a `Filters ▼` dropdown that consolidates all filtering options in one place. The panel contains two independent toggles:
- **Hide Tags** — hides tasks containing any configured tag (same behavior as before)
- **Hide Future** — hides tasks scheduled more than a set number of days ahead. The days threshold is editable directly in the panel UI. Tasks with no date are always shown.

The `Filters ▼` button turns blue when any filter is active.

### Settings Added
| Setting | Default | Description |
|---|---|---|
| `hideFutureDays` | `7` | Days threshold for the Hide Future filter |

---

## v0.4.0
*Released March 27, 2026*

### New Features

**Add Task from Panel**
A `+ Task` button in the filter bar opens a modal for adding new tasks directly from the Role Focus panel without leaving the plugin. The modal lets you type the task text, choose the destination note within the current role's folder (with Single Actions notes automatically listed first), and select where in the note to insert it — top, bottom, or after any heading. The new task appears in the panel immediately after creation.

**Refresh Preserves Role Selection**
The refresh button now stays on the currently selected role instead of jumping back to the first role. The last selected role is persisted using NotePlan's preference storage, so it survives even full panel reloads.

---

## v0.3.2
*Released March 25, 2026*

### New Features

**Hide Tags Toggle**
A `Hide #` toggle button in the filter bar lets you instantly hide tasks containing specific tags. When active, any task with a configured hide tag is completely removed from the list — keeping your focus on actionable items. Configure which tags to hide in plugin settings (e.g. `waiting, someday, maybe`). Toggle resets on panel reopen.

**Overdue Highlighting Now Includes Today**
Tasks due today are now highlighted in the overdue color alongside past-due tasks. Previously only tasks strictly before today were highlighted.

**Append Completion Date**
When marking a task complete, the plugin now appends a `@done(YYYY-MM-DD HH:MM AM/PM)` timestamp matching NotePlan's native format. Enable or disable this behavior in plugin settings via the `Append Completion Date` toggle (defaults to enabled).

### Settings Added
| Setting | Default | Description |
|---|---|---|
| `hideTags` | `waiting` | Comma-separated tags to hide when Hide # toggle is active |
| `appendCompletionDate` | `true` | Append @done(date time) when marking a task complete |

---

## v0.2.10
*Released March 25, 2026*

### New Features

**Smart Role Name Derivation**
Role folders can now be prefixed with numbers for alphanumeric ordering in NotePlan (e.g. `01 Husband`, `02 Father`) without affecting display names or mentions. The plugin automatically strips leading numbers — `01 Husband` displays as `Husband` and matches as `@husband`.

**Collapsible Role Pills with Task Counts**
The role pill row now shows a live task count badge on each pill (e.g. `Husband ×4`). A `Roles ▼` toggle collapses the pill row to save space, showing only the currently selected role. Expand it again with `Roles ▲`.

**Assign Role from Task View**
A `+ role` button is now available on every task row in the Role Focus tab — the same role assignment feature previously only available in the Missing Roles tab. Useful for reassigning or adding a role mention to a task without switching tabs.

**Clear Data Button**
A `clear` button on each task row strips selected metadata from the task, writing the cleaned version back to the source note. Configure what gets cleared in plugin settings — roles (`@mentions`), tags (`#tags`), and/or dates (`>dates`) can each be toggled independently.

**Sort Tasks by Scheduled Date**
A `Date ↕` toggle button in the filter bar sorts tasks by their `>YYYY-MM-DD` scheduled date. Cycles through: no sort → ascending (soonest first) → descending (latest first). Tasks with no date sort to the bottom.

**Overdue Task Highlighting**
Tasks with a scheduled `>date` in the past are highlighted with a colored left border and text color. Default color is NotePlan's native red (`#FF3B30`). Customize the color with any hex value in plugin settings.

### Improvements
- Dramatically faster load times — the plugin now only scans notes inside the Roles folder and calendar notes within the lookback window, rather than the entire vault
- Missing Roles tab loads on demand (first click) rather than on startup, further improving initial load speed
- Role counts are pre-calculated at startup so pill badges appear immediately
- Date tokens (`>2026-03-25`) are now visible in task text rather than being stripped from the display

### Settings Added
| Setting | Default | Description |
|---|---|---|
| `clearRoles` | `true` | Clear button removes `@role` mentions |
| `clearTags` | `false` | Clear button removes `#tags` |
| `clearDates` | `false` | Clear button removes `>date` tokens |
| `overdueColor` | `#FF3B30` | Hex color for overdue task highlighting |

---

## v0.1.0
*Released March 24, 2026*

### Initial Release

**Role Focus Tab**
- Auto-detects roles from subfolders inside the configured Roles folder — no hardcoded role list
- Role pill buttons switch the task list instantly
- Tasks pulled from both the role folder and any note with an `@rolename` mention (including daily/calendar notes)
- Sub-content support — indented notes and blockquotes under a task are shown with an expandable disclosure arrow
- Live filter bar to search within the current role's tasks
- Source note name shown beneath each task in subtle grey

**Missing Roles Tab**
- Scans daily/calendar notes for tasks with no `@role` mention assigned
- 30 Days / All Time lookback toggle
- Assign a role to any unassigned task directly from the panel

**Task Actions**
- Mark complete — checks off the task in the source note instantly
- Add tag — appends a `#hashtag` to the task without leaving the panel
- Edit task — double-click to edit inline, saves to the source note on Enter
- Open note — single-click to open the source note at that exact line

**Design**
- Docked inside NotePlan's main window
- Dark mode support
- Mobile-friendly touch targets (iPhone compatible)

### Settings
| Setting | Default | Description |
|---|---|---|
| `rolesFolder` | `Roles` | Root folder containing role subfolders |
| `defaultLookbackDays` | `30` | Days back to scan for unassigned tasks |
| `showSubContentByDefault` | `false` | Expand sub-content by default |

### Commands
| Command | Alias | Description |
|---|---|---|
| `/role focus` | `rf`, `focus` | Open the Role Focus panel |
| `/missing roles` | `triage`, `unassigned` | Open on the Missing Roles tab |

---

*Built with Claude — March 2026*
