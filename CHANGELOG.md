# Role Focus Plugin — v0.1 Release Notes

**Release Date:** March 24, 2026
**Plugin ID:** user.role-focus
**Minimum NotePlan Version:** 3.3.2

---

## Overview

Role Focus is a NotePlan plugin that helps you manage tasks through the lens of your life roles. Built for productivity systems rooted in GTD but organized around personal roles rather than areas of focus, it provides an interactive panel docked inside NotePlan for browsing, acting on, and triaging your tasks by role.

---

## Features

### Role Focus Tab
- **Auto-detected roles** — roles are automatically discovered from subfolders inside your `Roles/` folder. Add a new folder and it appears instantly — no configuration needed.
- **Role pills** — switch between roles with a single click. Task list updates live.
- **Task list** — shows all open tasks for the selected role, pulled from both the role folder and any note containing `@rolename` mentions (e.g. calendar notes).
- **Sub-content** — indented notes and blockquotes under a task are captured and shown with an expandable disclosure arrow.
- **Filter bar** — live text filter to search within the current role's tasks.
- **Source note** — each task shows the name of the note it came from in subtle grey text.

### Missing Roles Tab
- **Unassigned task scanner** — scans daily/calendar notes for tasks that have no `@role` mention assigned.
- **30 Days / All Time toggle** — switch between a 30-day lookback (default) and all-time scan.
- **Assign role** — assign a role to any unassigned task directly from the panel. Appends `@rolename` to the task in the source note.

### Task Actions
- **Mark complete** — check the circle to mark a task done. Updates the source note instantly.
- **Add tag** — click `+ tag` to append a `#hashtag` to any task without leaving the panel.
- **Edit task** — double-click any task text to edit it inline. Saves back to the source note on Enter or blur.
- **Open note** — single-click any task text to open the source note at that line in the NotePlan editor.

### Design
- Docked inside NotePlan's main window — no floating windows
- Dark mode support
- Mobile-friendly touch targets (iPhone compatible)
- Clean, minimal UI consistent with NotePlan's aesthetic

---

## Role System

| Source | How it works |
|---|---|
| Role folders | Any note inside `Roles/Husband/` automatically belongs to the Husband role |
| `@mentions` | Tasks anywhere (including daily notes) tagged `@husband` are pulled into the Husband role |

**Current roles:** Husband · Father · Sasha's Caregiver · Athlete

To add a new role: create a subfolder inside `Roles/` — it appears automatically.

---

## Plugin Settings

| Setting | Default | Description |
|---|---|---|
| `rolesFolder` | `Roles` | Root folder containing your role subfolders |
| `defaultLookbackDays` | `30` | How many days back to scan for unassigned tasks |
| `showSubContentByDefault` | `false` | Expand sub-content by default |

---

## Known Limitations

- Tasks are read at panel open time — adding new tasks to NotePlan while the panel is open requires reopening the panel to see them
- No ability to create new tasks from within the panel (planned for a future version)

---

## Commands

| Command | Alias | Description |
|---|---|---|
| `/role focus` | `rf`, `focus` | Open the Role Focus panel |
| `/missing roles` | `triage`, `unassigned` | Open the panel on the Missing Roles tab |

---

*Built with Claude — March 2026*
