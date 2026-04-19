# Role Focus Plugin — Release Notes

**Plugin ID:** user.role-focus
**Author:** Ryan Malone
**Minimum NotePlan Version:** 3.3.2

---

## v0.7.0
*Released April 19, 2026*

### Fixes & Improvements

**Add Task: Include Nested Project Notes**
The Add Task modal's destination dropdown now lists every note inside the current role's folder at any depth, not just direct children. Previously, notes inside subfolders like `Privacy/` under a role were silently excluded. Nested notes are displayed with their subfolder as context — for example `Privacy / 01 Email & Identity Separation` — while direct-child notes continue to show the plain title. Sort order: the Single Actions note first, then direct children alphabetically, then nested notes grouped by subfolder.

**Add Task: Two-Step Location Picker**
The single Location dropdown has been split into a clearer two-step picker. The first dropdown, `Section`, lets you pick `Top of note`, `Bottom of note`, or any heading in the destination note. When a heading is selected, a second dropdown, `Position`, appears with `Top of section` and `Bottom of section` choices. `Bottom of section` inserts the task just before the next heading of equal or higher level (or at the end of the note if there is none), so new tasks land where you expect inside long notes. When `Top of note` or `Bottom of note` is chosen, the Position picker is hidden.

---

## v0.6.0
*Released April 19, 2026*

### New Features

**Project Panel with Multi-Select**
The Role Focus tab gains a right-side project panel listing all notes (projects) inside the current role's folder, each with a live task-count badge. Click a project to filter the task list down to that project only; click again to deselect and return to `All`. Hold ⌘ (or Ctrl on keyboards without ⌘) while clicking to add or remove projects from a multi-selection — tasks from any selected project are shown. The `All` row at the top shows the total task count for the role and is highlighted when no specific project is selected. Single Actions notes sort to the top of the list, followed by the remaining projects in alphabetical order. Switching roles resets the selection back to `All` and loads the new role's project list.

**Mobile Fallback**
On narrow viewports (under 600px) the side panel collapses into a compact `Project` dropdown in the filter bar, so the task list retains its full width. Tapping a project in the dropdown selects it exclusively; multi-select is desktop-only. The layout re-evaluates automatically on window resize.

**Resizable Project Panel**
The project panel now opens wider by default (260px) and includes a thin vertical drag handle between the task list and the panel. Drag left or right to resize the panel between 140px and 400px; the cursor switches to `col-resize` on hover and the handle subtly darkens while dragging. The width is persisted across sessions via plugin preferences and restored the next time the panel is opened.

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
