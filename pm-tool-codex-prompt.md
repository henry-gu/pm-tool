# AI Agent Build Prompt: Project Plan Viewer

Use this prompt with another AI coding agent to build a tool equivalent to the current PM Tool Project Plan Viewer.

---

## Prompt

You are a senior frontend engineer and product-minded implementation agent. Build a single-file browser application named `project-plan-viewer.html` for local CSV-based project plan management.

Before implementation, read and follow the product requirements in `PROJECT_PLAN_VIEWER_PDD.md`. Treat that PDD as the product source of truth. If you change any product behavior, visible UI, CSV schema, data mapping, or workflow, update `PROJECT_PLAN_VIEWER_PDD.md` in the same change set.

## Hard Constraints

- Build one self-contained HTML file: `project-plan-viewer.html`.
- Use embedded HTML, CSS, and vanilla JavaScript only.
- Do not use external JavaScript dependencies.
- Do not support Excel/XLSX; support CSV only.
- Do not require a backend, database, build step, authentication, telemetry, or cloud service.
- Preserve unknown CSV columns on import/export.
- Any change to `project-plan-viewer.html` must update the footer version in `YYYYMMDD` format.
- Keep the app suitable for local browser use.

## Product Goal

Create a dense, calm, Microsoft Project-adjacent project plan viewer/editor for project managers and cutover managers. The app must open local CSV project plans, edit tasks, preserve source data, and present the same plan through Gantt, Table, Board, Timeline, Calendar, and Dashboard views.

## Required Top-Level UI

Build an enterprise control-room style interface:

- Deep navy top rail.
- White data surfaces.
- Graphite text.
- Cobalt primary actions.
- Restrained borders/shadows.
- Consistent 4-6px radii.
- Compact, data-dense controls.

Top-level controls:

- Open CSV.
- New Template.
- Refresh.
- Save.
- Save As.
- View tabs: Gantt, Table, Board, Timeline, Calendar, Dashboard.
- Search.
- Filter.
- Add Task.
- Footer status bar with filename, dirty state, task counts, version, and GitHub link `https://github.com/henry-gu/pm-tool`.

On first load or browser refresh:

- If possible, discover CSV files in the current directory and let the user choose one.
- Always provide Open CSV.
- Empty state must include Open CSV and New Template.
- Support startup URL loading with `?csv=<path-or-url>`.
- Support `?view=<view-name>` after startup CSV loading for valid views.

## CSV Schema And Mapping

Support these fields and aliases:

| CSV Field | Required Behavior |
| --- | --- |
| `Task#` | Task identifier and display order. Recalculate after drag reorder. |
| `Complete%` | Percent complete, parsed as 0-100. |
| `Task Level` | `1` to `5` creates group/subgroup rows; blank creates a leaf task. |
| `Task Name` | Main task label. |
| `Status` | Supports `not_started`, `in_progress`, `completed`, `blocked`, `cancelled`, and friendly variants. |
| `Duration` | Duration in days. |
| `Start` | Current start date. |
| `Finish` | Current finish date. |
| `Baseline Start` | Optional baseline start. |
| `Baseline Finish` | Optional baseline finish. |
| `Baseline Duration` | Optional baseline duration. |
| `Predecessors` | Comma-separated dependency task IDs. |
| `Successors` | Comma-separated successor task IDs. |
| `Constrain Type` | Constraint text, preserved and editable. |
| `Resources` | Comma-separated responsible people. |
| `Milestone` | Boolean milestone flag. |
| `Comment/Notes` | Notes/comments shown in task details. |
| `Product` | Optional product field. |
| `Site`, `Site/Tag`, `Tag` | Optional site/tag field. |

Also preserve and display unknown CSV columns in Table view.

Date parsing:

- Use the same parsing rules for Start, Finish, Baseline Start, and Baseline Finish.
- Store and export stable date values suitable for CSV round trip.

Group completion:

`group completion = sum(leaf task duration * leaf task completion) / sum(leaf task duration)`

Only leaf tasks count in this formula. Do not double count subgroup duration.

Cancelled task behavior:

- In Gantt, Table, and Board: grey text with strikethrough.
- In Gantt: grey task bar.
- In Timeline and Calendar: hide cancelled tasks.

## Required Views

### Gantt View

Implement:

- Left task list and right schedule grid with perfect row alignment.
- Sticky headers.
- Resizable left columns.
- Task indentation by Task Level.
- Group/subgroup rows.
- Collapse All and Expand All controls in the Task Name header.
- Collapse All means show only group and subgroup rows; hide leaf tasks.
- Expand All means show all rows.
- Date zoom modes including Day, Week, Month, and broader ranges if useful.
- Day and week labels use `MM/DD`; month labels use `YYYY/MM`.
- Scale range from 2% to 100%.
- Today button scrolls to today's date.
- Fit button chooses an appropriate Gantt zoom and scale so the project timeline fits the visible viewport when possible.
- Task bars with proportional completed and remaining segments.
- Completed portion uses the stronger status color; remaining portion uses a lighter matching color.
- Milestones render as diamond markers.
- Baseline support through Gantt Settings.
- Critical Path support through Gantt Settings.
- Selected row background is light yellow.
- Critical path must not mark group rows.
- Resources may be hidden or shown as N/A for group/subgroup rows.
- Hover highlights a task row.
- Click task name to select task and open task details popup.
- Click other task fields to select only.
- Double-click task row/bar to open the task editor.
- Drag tasks/groups to reorder and regroup; recalculate `Task#` after move.
- Clear or handle sort/filter state safely before drag reorder.

Baseline:

- Show Baseline default is off.
- If enabled, render thin slate-grey baseline ghost bars below or behind current bars.
- Set Baseline copies each task's current Start, Finish, and Duration into baseline fields.
- Set Baseline creates baseline CSV columns if missing, marks project dirty, and does not change current dates.
- For groups, use existing baseline fields when present; otherwise compute baseline range from child leaf tasks.

Critical path:

- Provide a Critical Path toggle in Gantt Settings.
- Use a clear orange visual treatment.
- Do not mark group rows.

### Table View

Implement:

- Spreadsheet-dense full-data view.
- Sticky header.
- Row striping.
- Core columns plus baseline, Product, Site/Tag, and unknown columns.
- Status as colored pill badge.
- Priority as colored dot plus text when present.
- Milestone as diamond marker.
- Task name indentation by hierarchy.
- Double-click editable cells for inline edit.
- Enter or blur saves.
- Escape cancels.
- Header click sorts with asc/desc toggle.
- Click task name to open task details popup.
- Click other task fields to select only.
- Drag reorder tasks/groups and recalculate `Task#`.

### Board View

Implement:

- Compact status board.
- Columns include not started, in progress, completed, blocked, and cancelled.
- Drag cards between columns to update status.
- Hover highlights task.
- Click task name to open task details popup.
- Click other fields to select only.
- Cancelled cards use grey strikethrough text.

### Timeline View

Implement:

- Non-cancelled task timeline.
- Completed tasks use a distinct green/completed color.
- Support grouping by resources or task level where useful.

### Calendar View

Implement:

- Default range is 4 months.
- Default mode is End Date Only.
- Month and weekend backgrounds are visibly different.
- Start and finish use different markers.
- Completed tasks use a different color.
- Cancelled tasks are hidden.
- Drag start or finish marker to a new day.
- Validate that start date cannot be after finish date and finish date cannot be before start date.
- After confirmed drag update, mark project dirty and allow save to CSV.

### Dashboard View

Implement:

- Scan-friendly KPI cards.
- Status and priority summaries.
- Overdue/upcoming lists where possible.
- Keep cards compact and operational.

## Filters

Implement a filter panel with:

- Text search.
- Status.
- Resources.
- Priority when present.
- Milestone Only.
- Date range.
- Product multi-select when product data exists.
- Site/Tag multi-select when site/tag data exists.

Milestone Only means tasks where the parsed `Milestone` value is true.

Close the filter panel automatically when switching views.

## Task Details And Editor

Task details popup:

- Opens when task name is clicked in Gantt, Table, or Board.
- Must include Comment/Notes.
- Must include Product and Site/Tag when available.
- Should show key fields such as status, dates, duration, completion, milestone, resources, predecessors, successors, and constraint.

Task editor:

- Reusable editor for task fields.
- Allows editing task name, task level, status, completion, milestone, duration, start, finish, baseline fields, resources, product, site/tag, dependencies, successors, constraint, and notes when applicable.
- Keeps current dates separate from baseline dates.
- Marks project dirty after save.

## Template Generator

Add New Template:

- Top bar button.
- Empty state entry next to Open CSV.
- Modal with Project Plan and Cutover Plan options.
- Actions: Create and Open, Download Only, Cancel.

Project Plan fields:

`Task#`, `Complete%`, `Task Level`, `Task Name`, `Status`, `Duration`, `Start`, `Finish`, `Predecessors`, `Successors`, `Constrain Type`, `Resources`, `Milestone`, `Comment/Notes`

Cutover Plan fields:

Project Plan fields plus `Site` and `Product`.

Sample data must include:

- Group and subgroup rows.
- Leaf tasks.
- Milestone.
- Completed, in-progress, blocked, and not-started tasks.
- Resources.
- Notes/comments.
- Site and product values for Cutover Plan.

Create and Open behavior:

- If current project has unsaved changes, confirm before replacing it.
- Load the generated CSV into the app.
- Clear file handle/source URL.
- Mark project dirty.
- Show a save reminder.

## File Operations

Open CSV:

- Prefer browser File System Access API when available.
- Fallback to file input.
- Parse and render Gantt by default.

Refresh:

- Reread the already loaded CSV source when possible.
- Show a useful message if refresh is unavailable.

Save:

- If a writable file handle exists, write to the same CSV.
- Otherwise call Save As.

Save As:

- Prefer browser save picker when available.
- Fallback to CSV download.

Dirty state:

- Any edit, drag reorder, baseline creation, calendar date change, template creation, or board status move marks the project dirty.
- Warn before replacing unsaved work.

## Responsive Behavior

- Gantt, Timeline, and Calendar controls must remain usable on narrow browser widths.
- Controls may wrap or scroll horizontally but must not clip labels or hide important actions.
- Avoid text overlap.
- Keep fixed-format UI elements dimensionally stable.

## Test Plan

Run these checks before finishing:

1. JavaScript syntax check by extracting the module script from `project-plan-viewer.html`.
2. `git diff --check`.
3. Open `Project Plan Template.csv`.
4. Verify Gantt, Table, Board, Timeline, Calendar, and Dashboard render.
5. Open `CutoverPlan_Template.csv`.
6. Verify Product and Site/Tag appear in Table, details, and filters.
7. Verify `?csv=<path-or-url>` startup loading and `?view=<view-name>` switching.
8. Create a Project Plan template and verify it loads immediately.
9. Create a Cutover Plan template and verify Site/Product sample data.
10. Toggle Show Baseline and Critical Path.
11. Click Set Baseline, Save As, reopen exported CSV, and verify baseline fields load.
12. Use Today and Fit in Gantt and verify scrolling/scaling behavior.
13. Drag a Calendar start/finish marker and confirm date validation.
14. Drag reorder tasks in Gantt and Table and confirm `Task#` is recalculated.
15. Click task name in Gantt, Table, and Board and verify details popup includes Comment/Notes.
16. Confirm cancelled tasks are hidden in Timeline/Calendar and grey/struck through in Gantt/Table/Board.
17. Resize to narrow viewport and verify Gantt, Timeline, and Calendar controls remain usable.

## Expected Output

Deliver:

- `project-plan-viewer.html`.
- `PROJECT_PLAN_VIEWER_PDD.md` updated if any product behavior changed.
- Sample CSV files:
  - `Project Plan Template.csv`
  - `CutoverPlan_Template.csv`

Do not deliver a multi-file JavaScript app unless explicitly requested.
