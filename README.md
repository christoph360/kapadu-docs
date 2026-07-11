# kapadu — User Guide

**kapadu** is a focused, browser-based project-planning tool that pairs a **task list** with a
**Gantt chart** and adds first-class **resource management**. You plan work, wire up
dependencies, assign people (by hand or by skill), balance workloads, and share the result — all
without a backend or an account. Everything lives in your browser.

- 🌐 Website: <https://kapadu.de>
- 🚀 Open the app: <https://kapadu.de/app>

> This guide walks through every menu and feature with screenshots. The screenshots use the
> built-in **demo project**, which you can open at any time from the first-run tour.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Interface Overview](#interface-overview)
3. [The Task List](#the-task-list)
4. [The Gantt Chart](#the-gantt-chart)
   - [Dependencies](#dependencies)
   - [Critical Path](#critical-path)
   - [Baseline](#baseline)
   - [Resource Absences on the Gantt](#resource-absences-on-the-gantt)
   - [Auto-Leveling](#auto-leveling)
5. [The Task Inspector](#the-task-inspector)
6. [Resources](#resources)
   - [The Resource List](#the-resource-list)
   - [The Resource Inspector — Availability](#the-resource-inspector--availability)
   - [Skills & Auto-Assignment](#skills--auto-assignment)
   - [The Resource Inspector — Allocation](#the-resource-inspector--allocation)
7. [Labels](#labels)
8. [Insights](#insights)
9. [Importing & Exporting](#importing--exporting)
   - [The Project Menu](#the-project-menu)
   - [Importing Tasks](#importing-tasks)
   - [Visual Export (PDF / PNG / SVG)](#visual-export-pdf--png--svg)
   - [Share Links](#share-links)
10. [Preferences & Settings](#preferences--settings)
11. [Keyboard Shortcuts](#keyboard-shortcuts)
12. [Data & Privacy](#data--privacy)

---

## Getting Started

Open <https://kapadu.de/app>. On your first visit, a short guided tour introduces each part of the
interface. At the end of the tour you can click **Open demo project** to load a populated sample
plan — the same one used throughout this guide — so you have real tasks, resources, and labels to
explore.

There is nothing to install and no sign-up. Your project is stored locally in your browser (see
[Data & Privacy](#data--privacy)).

---

## Interface Overview

The workspace is split into two tightly-coupled views: the **task list** on the left and the
**Gantt chart** on the right.

![kapadu split view: task list on the left, Gantt chart on the right](screenshots/overview-split.png)

Key areas of the shell:

- **Top toolbar** — the project name and **⋮ project menu** (left), view-layout toggles and the
  **Planning / Insights** workspace tabs (right), plus the **share**, **help**, and
  **preferences** buttons.
- **Tool stripe** (far left) — switches the left pane between **Tasks** and **Resources**.
- **View layouts** — three buttons switch the Planning workspace between *Task list only*,
  *Split view*, and *Gantt chart only*.
- **Side panels** — the **Inspector** (`F1`) and the **Labels** panel slide in on demand.
- **Status bar** (bottom) — task counts, total person-days, and the project span.

kapadu is responsive and works on desktop, tablet, and phone; panels collapse and stack as the
screen narrows.

---

## The Task List

The task list is a hierarchical outline of your work with three tiers — **Project**,
**Milestone**, and **Task** — indicated by indentation and colour.

![The kapadu task list showing a project/milestone/task hierarchy](screenshots/task-list.png)

- **Projects** (top level) show an uppercase, blue-striped heading.
- **Milestones** group tasks beneath them and roll up their children's dates.
- **Tasks** are the leaf rows, each with an assignee, dependencies, start day, and person-days
  (PD, the effort in working days).

What you can do here:

- **Edit in place** — double-click any cell to edit; `Enter` commits, `Escape` cancels.
- **Reorder** — drag rows, or use `Alt + ↑ / ↓`. Parents keep their children together.
- **Indent / outdent** — `Tab` and `Shift + Tab` to nest or promote rows.
- **Multi-select** — `Ctrl/Cmd + click`, `Shift + click`, or `Ctrl/Cmd + A`, then copy/paste or
  bulk-edit.
- **Add / delete** — use the toolbar `+` and 🗑 buttons above the list.

---

## The Gantt Chart

The Gantt chart renders every task as a bar on a working-day calendar. Weekends and public
holidays are shaded, today is marked, and months scroll in sync with the day cells.

![The kapadu Gantt chart with task bars and dependency arrows](screenshots/gantt.png)

- **Move a bar** — drag its middle (you can also reorder rows vertically).
- **Resize a bar** — drag either edge to change the duration.
- **Zoom** — the `–` / `+` buttons in the Gantt toolbar change the pixels-per-day.
- **Jump to today** — the **Today** button re-centres the calendar.
- **Hover a bar** — a tooltip shows the dates, person-days, assignee, buffer, and labels.

### Dependencies

Tasks can depend on one another. Drag the connector dot on a bar's right edge onto another bar to
create a **finish-to-start** dependency. Dependencies can be **one-to-one** or **one-to-many**
(a single task feeding several successors, or several predecessors feeding one task). In the
screenshots, *Backend* fans out into both *App Frontend* and *Web Frontend*.

- Click a dependency arrow to select it, then press `Delete` to remove it.
- How successors react to a moved predecessor is configurable in
  [Preferences → Gantt](#preferences--settings).

### Critical Path

Toggle **Critical path** in the Gantt sub-toolbar to highlight the longest chain of dependent,
buffer-free tasks. Critical bars get a red glow; everything else dims — so you can see instantly
which tasks drive the project end date.

![The Gantt chart with the critical path highlighted in red](screenshots/critical-path.png)

### Baseline

Click **Set baseline** to capture the current dates and effort as a reference snapshot. As the plan
changes, the baseline lets you compare *planned* against *current* — useful for tracking slippage.

### Resource Absences on the Gantt

Toggle **Absences** to overlay each assigned resource's time off directly on the calendar. Because
scheduling is resource-aware, a bar automatically **stretches to cover an absence**, so durations
stay realistic. (Absences are defined per resource — see
[The Resource Inspector — Availability](#the-resource-inspector--availability).)

![The Gantt chart with the resource Absences overlay enabled](screenshots/absences.png)

### Auto-Leveling

When resources are over-booked, **Auto-level** reschedules tasks to respect each person's capacity.
Two strategies are offered:

- **Strict** — no over-capacity. Tasks are pushed until each resource works on at most one task at
  a time.
- **Allow over-capacity…** — packs tasks tighter by allowing overlap up to a chosen percentage,
  minimising the overall project duration.

![The Auto-level menu offering Strict and Allow over-capacity strategies](screenshots/auto-level.png)

The badge on the **Auto-level** button counts how many resources currently exceed their capacity.

---

## The Task Inspector

Select a task and press `F1` (or use the inspector toggle in the toolbar) to open the **Inspector**
— a side panel for fine-grained task configuration.

![The task inspector showing assignee, required skills, schedule, progress, buffer, labels, and dependencies](screenshots/task-inspector.png)

From here you can set:

- **Assignee** — the resource responsible for the task.
- **Requires** — one or more **skills** the assigned resource should have. This feeds
  [auto-assignment](#skills--auto-assignment).
- **Grouping** — the indent level (project / milestone / task).
- **Schedule** — start day and person-days (effort).
- **Progress** — a completion percentage.
- **Buffer** — slack added to the task, in *days* or *percent of effort*. Buffer renders as a
  striped tail on the Gantt bar and is excluded from the critical path.
- **Colour** — the bar colour.
- **Dependencies** — the task's predecessors.
- **Labels** — tags for later analysis (see [Labels](#labels) and [Insights](#insights)).
- **Notes** — free-form text.

---

## Resources

Switch the tool stripe to **Resources** to manage the people who do the work. Resource management is
where kapadu goes beyond a plain Gantt tool.

### The Resource List

The resource list shows every person, their colour swatch, and their default hours per day. A red
marker flags a resource that is currently over-allocated.

![The kapadu resource list showing people, colours, and hours per day](screenshots/resources-list.png)

### The Resource Inspector — Availability

Select a resource and press `F1` to open the **Resource Inspector**. Its **Availability** tab is a
detailed capacity editor:

![The resource inspector Availability tab: details, provided skills, weekly schedule, and absence calendar](screenshots/resource-inspector.png)

- **Details** — hours per day, an **availability %**, and the resource's colour.
- **Provides** — the **skills** this resource offers, each with a **weight** (e.g. `web 1`,
  `backend 1`). Weights let a stronger match win during auto-assignment.
- **Weekly schedule** — turn any weekday **On/Off** and set exact per-day hours, overriding the
  global working days for this person only.
- **Absences** — a multi-month calendar for booking full- or half-day time off. Absences shade the
  calendar and stretch that resource's Gantt bars.

### Skills & Auto-Assignment

Skills tie tasks and resources together:

1. A resource **provides** weighted skills in the Resource Inspector.
2. A task **requires** one or more skills in the Task Inspector.
3. kapadu can then **match resources to tasks by talent** — the weights determine which resource is
   the best fit when more than one qualifies.

This lets you plan by capability first and let kapadu propose the assignees, rather than assigning
everyone by hand.

### The Resource Inspector — Allocation

The **Allocation** tab is the assignment matrix for the selected resource. A per-day **workload**
chart shows how loaded they are (bars above 100% mean more than one task is active that day), and a
table lists every task they're on with its project/milestone, start, end, and days — each with a
one-click **Remove**.

![The resource inspector Allocation tab: workload chart and assignment matrix](screenshots/resource-allocation.png)

---

## Labels

Labels are coloured tags you can apply to any task. Open the **Labels** panel from the 🏷 button in
the toolbar to create, rename, recolour, or delete labels.

![The Labels side panel](screenshots/labels.png)

Labels appear in the Task Inspector and in the Gantt hover tooltip, and they power the label
analytics in [Insights](#insights). Deleting a label removes it from every task automatically.

---

## Insights

Switch to the **Insights** workspace (top-right tab) for analytics that turn your plan into
feedback. The **Resource Capacity** view compares each person's assigned work against their
effective capacity, flagging anyone **over-capacity** and charting their daily load.

![The Insights workspace showing per-resource capacity and utilisation](screenshots/insights.png)

For each resource you see **assigned** vs. **capacity** person-days, **utilisation %**, concurrent
days, and peak load. A second **Labels** tab breaks the same numbers down by label, so you can see
how effort is distributed across categories of work.

---

## Importing & Exporting

kapadu never phones home, so import/export is how you move plans in and out and back them up.

### The Project Menu

Open the **⋮ project menu** next to the project name for all project-level actions:

![The project menu: New, Open, Import, and Export](screenshots/project-menu.png)

- **New Empty Project** — start from a blank slate.
- **Open Existing Project** — restore a previously exported `.json` file.
- **Import** — bring in tasks (CSV or Jira epic) or settings.
- **Export** — save the project as JSON, save your settings, or produce a
  [visual export](#visual-export-pdf--png--svg).

### Importing Tasks

**Import → Import Tasks…** opens a dialog with two sources and a live preview before anything is
committed.

![The Import Tasks dialog with CSV File and Jira Epic tabs](screenshots/import-dialog.png)

- **CSV File** — upload a `.csv`, `.tsv`, or `.txt` file. The importer auto-detects the delimiter
  and maps columns to *ID, Task Name, Assignee, Dependencies, Start, Person-Days, Milestone,
  Project,* and *Notes*. You choose whether the first row is a header and whether the start column
  is a day number or a calendar date.
- **Jira Epic** — fetch the child issues of one or more Jira epics. Each issue becomes a task,
  keeping assignees and dependency links. *(Jira import runs only in local development builds.)*

### Visual Export (PDF / PNG / SVG)

**Export → Visual Export…** renders the current views as an image for slides, docs, or print.

![The Visual Export dialog with format and view options](screenshots/visual-export.png)

- **Format** — **PDF** (single page), **PNG** (raster), or **SVG** (vector, with the theme's CSS
  inlined so it matches what's on screen).
- **Include** — pick the **task list**, the **Gantt chart**, or both.
- **PDF pages** — when both views are selected, stack them onto **one page** or export **one page
  per view**.

Both panes are captured at their full content size, so nothing is clipped to the visible viewport.

### Share Links

The **share** button (left of the preferences gear) builds a self-contained URL that carries your
entire project in a single link — no server involved. The whole state is compressed and encoded
into the URL.

![The Share link dialog with a copyable URL](screenshots/share-dialog.png)

Opening the link on another device offers to load the shared project into that browser. The dialog
shows the link length and warns if it grows large enough that some chat clients might truncate it.

---

## Preferences & Settings

Open the **⚙ preferences** dropdown in the toolbar. It has three tabs — **General**, **Gantt**, and
**Jira integration**.

![The Preferences panel: language, appearance, working days, and public holidays](screenshots/preferences.png)

**General**

- **Language** — switch the interface between **English** and **German**.
- **Appearance** — toggle **Dark mode** (light and dark IntelliJ-inspired themes).
- **Working days** — choose which weekdays count as working days; the rest are shaded on the Gantt.
- **Public holidays** — pick a country/region (including per-German-state options). Holidays are
  treated as non-working days and highlighted on the calendar.

**Gantt**

- **Dependency scheduling** — how a successor is constrained relative to its predecessor
  (*no constraint*, *start at or after*, or *start exactly at end*).
- **Cascade movement** — whether moving a predecessor shifts all downstream successors with it.
- **Hover requires Alt** — only show the Gantt hover tooltip while `Alt`/`⌥` is held.

**Jira integration** — base URL, account email, and an API token for the Jira epic importer.
*(Available in local development builds only.)*

---

## Keyboard Shortcuts

**Global**

| Shortcut | Action |
| --- | --- |
| `F1` | Toggle the inspector (task or resource, depending on the active view) |
| `F3` | Toggle the resource-absence overlay on the Gantt |

**Task list**

| Shortcut | Action |
| --- | --- |
| `↑` / `↓` | Move between tasks |
| `Shift + ↑ / ↓` | Extend the selection |
| `← / →` | Collapse / expand a project or milestone |
| `Alt + ↑ / ↓` | Reorder the selected task |
| `Tab` / `Shift + Tab` | Indent / outdent |
| `F2` | Rename the selected task |
| `Delete` / `Backspace` | Delete the selected task(s) |
| `Ctrl/Cmd + A` | Select all visible tasks |
| `Ctrl/Cmd + C` / `V` | Copy / paste tasks (dependencies remapped) |
| Double-click a cell | Edit in place (`Enter` commits, `Escape` cancels) |

**Gantt chart**

| Shortcut | Action |
| --- | --- |
| Drag bar middle | Move the task (and reorder rows) |
| Drag bar edge | Resize the task |
| Drag right-edge dot | Create a dependency |
| Click an arrow, then `Delete` | Remove a dependency |
| `Escape` | Clear the selected arrow / close a menu |

---

## Data & Privacy

kapadu has **no backend and no account**. Your project — tasks, dependencies, resources, labels, and
preferences — is stored entirely in your browser's local storage and survives page reloads. To move
a plan between browsers or people you have three options:

- **Export / Open Project** — a portable `.json` backup you keep locally.
- **Visual Export** — a PDF, PNG, or SVG snapshot for sharing or printing.
- **Share link** — a single URL that carries the whole project to another device.

Because nothing leaves your machine unless you export or share it, there are no tracking cookies and
no servers involved.
