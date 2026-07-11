# Project Plan Viewer PDD

Status: Shipped, continuous iteration  
Document version: 20260711  
Product file: `project-plan-viewer.html`  
Primary data format: CSV  
Repository: https://github.com/henry-gu/pm-tool

## 1. Document Control

This PDD is the product source of truth for Project Plan Viewer.

Maintenance rule:

- Any product capability, workflow, CSV schema, data mapping, view behavior, or visible UI change must update this PDD in the same change set.
- Any change to `project-plan-viewer.html` must also update the footer version in `YYYYMMDD` format.
- The AI agent build prompt in `pm-tool-codex-prompt.md` should be kept aligned when product behavior changes.

## 2. Problem And Why Now

Project managers, cutover managers, and workstream leads often manage plans in CSV-like spreadsheet structures, but they need faster ways to inspect schedule health, task ownership, milestones, dependencies, completion, and daily cutover activity without setting up Microsoft Project, a backend service, or a shared SaaS workspace.

Project Plan Viewer solves this by providing a single-file browser application that opens and edits local CSV project plans, then presents the same data through multiple PM-oriented views: Gantt, Table, Board, Timeline, Calendar, and Dashboard.

## 3. Product Goals

1. Let a PM open a project or cutover CSV locally and immediately understand schedule structure, progress, milestones, ownership, and risk.
2. Support practical editing workflows without requiring a server, build system, database, or external JavaScript dependencies.
3. Preserve source CSV fidelity, including unknown columns, while adding structured support for product, site/tag, milestone, baseline, resources, status, and notes.
4. Provide a dense, calm, enterprise workspace that feels suitable for recurring PM review work.
5. Make it possible to start from scratch by generating project plan or cutover plan CSV templates with sample data.

## 4. Success Metrics

- A user can open `Project Plan Template.csv` or `CutoverPlan_Template.csv` and see valid Gantt, Table, Board, Timeline, Calendar, and Dashboard views.
- CSV import and export preserve known fields and unknown extra columns.
- Task edits, drag reorder, calendar date changes, baseline creation, and template generation mark the project dirty and can be saved back to CSV.
- Gantt rows, task bars, filters, settings, and responsive toolbar controls remain usable on desktop and narrower browser widths.
- Cancelled tasks, milestones, critical path, baseline, product, site/tag, resources, and comment/notes display consistently in the views where they apply.

## 5. Personas

Project Manager:

- Owns the overall plan.
- Reviews status, completion, milestones, resource assignments, dependencies, and baseline variance.
- Adds tasks, reorders tasks, edits dates, saves CSV output, and shares project plan files.

Cutover Manager:

- Coordinates execution by site, product, workstream, owner, and date.
- Needs compact daily visibility in Calendar and Gantt views.
- Uses notes/comments to track operational context and decisions.

Workstream Lead:

- Reviews assigned tasks, status, dependencies, and notes.
- Updates task status, completion, resources, and schedule details.

## 6. Scope

In scope:

- Single-file HTML/CSS/JavaScript application.
- CSV open, refresh, save, save as, and template generation.
- Gantt, Table, Board, Timeline, Calendar, and Dashboard views.
- Local browser operation without a required backend.
- CSV schema mapping for project plan and cutover plan files.
- Unknown CSV column preservation and display in Table view.
- Product and Site/Tag support across task details and filters.
- Baseline, critical path, milestone, cancelled task, resources, comment/notes, and task hierarchy support.

Out of scope:

- Excel/XLSX import or export.
- Multi-user collaboration.
- Cloud sync, authentication, authorization, or server storage.
- Automatic resource leveling.
- Full Microsoft Project file compatibility.
- Guaranteed write-back without user action in browsers that do not support direct file handles.

## 7. Data Model And CSV Schema

The application reads CSV files and maps columns into an internal task model. Header matching should be tolerant of known aliases while preserving the original CSV columns for export.

Core supported columns:

| CSV Field | Internal Meaning | Notes |
| --- | --- | --- |
| `Task#` | Task identifier and display order | Recalculated after drag reorder. |
| `Complete%` | Percent complete | Parsed as 0-100. |
| `Task Level` | Hierarchy level | `1` to `5` means group/subgroup. Blank means leaf task. |
| `Task Name` | Task title | Main visible label. |
| `Status` | Task status | Supports not started, in progress, completed, blocked, cancelled. |
| `Duration` | Duration in days | Used for bars and weighted group completion. |
| `Start` | Current start date | Parsed with the same date rules as other task dates. |
| `Finish` | Current finish date | Parsed with the same date rules as other task dates. |
| `Baseline Start` | Baseline start date | Optional. Can be imported or created by Set Baseline. |
| `Baseline Finish` | Baseline finish date | Optional. Can be imported or created by Set Baseline. |
| `Baseline Duration` | Baseline duration | Optional. Can be imported or created by Set Baseline. |
| `Predecessors` | Dependency IDs | Comma-separated list. |
| `Successors` | Successor IDs | Comma-separated list. |
| `Constrain Type` | Scheduling constraint | Preserved and editable. |
| `Resources` | Responsible people | Comma-separated list. Hidden for group rows in some views. |
| `Milestone` | Milestone flag | True values render milestone markers and support milestone filtering. |
| `Comment/Notes` | Task notes | Shown in task details and selected task notes panels. |
| `Site` / `Site/Tag` / `Tag` | Site or tag grouping | Displayed in task details and filterable. |
| `Product` | Product grouping | Displayed in task details and filterable. |

Unknown columns:

- Must be preserved on import/export.
- Must appear in Table view so users can inspect source-specific data.

Task hierarchy rules:

- A non-empty `Task Level` value from `1` to `5` creates a group row.
- A blank `Task Level` creates a leaf task under the latest applicable group.
- Collapse All in Gantt hides leaf tasks and shows only group and subgroup rows.
- Expand All in Gantt shows all rows.

Group completion rule:

`group completion = sum(leaf task duration * leaf task completion) / sum(leaf task duration)`

Subgroup durations must not be double counted. Only leaf task durations are included.

Cancelled task rule:

- Gantt, Table, and Board show cancelled task text in grey with strikethrough.
- Gantt bars for cancelled tasks are grey.
- Timeline and Calendar hide cancelled tasks.

## 8. Core Workflows

Open CSV:

1. User clicks Open CSV.
2. Browser file picker opens a CSV file.
3. Application parses data, maps known columns, preserves unknown columns, builds hierarchy, and renders Gantt by default.

Startup URL loading:

1. If the page URL includes `?csv=<path-or-url>`, the application attempts to load that CSV during startup.
2. If the page URL also includes `?view=<view-name>`, the application switches to that view after loading when the view name is valid.
3. If startup URL loading fails, the application should fall back to the normal empty state or CSV discovery behavior without breaking the page.

Refresh CSV:

1. User clicks Refresh after a CSV has been loaded.
2. Application rereads the same file or source when browser permissions allow it.
3. Current view refreshes from the latest CSV content.

Save CSV:

1. User edits data.
2. Project is marked dirty.
3. User clicks Save or Save As.
4. Application serializes current tasks and preserved columns back to CSV.

Create New Template:

1. User clicks New Template from the top bar or empty state.
2. Modal presents Project Plan and Cutover Plan template options.
3. User chooses Create and Open or Download Only.
4. Create and Open loads the generated CSV into the app, clears any source file handle, marks the project dirty, and prompts the user to save.

Task selection and details:

1. Hovering over a task row/card highlights it.
2. Clicking a task field selects the task.
3. Clicking task name selects the task and opens a detail popup including comment/notes, product, and site/tag when present.
4. Double-clicking a Gantt task or editable table cell opens editing behavior appropriate to that view.

## 9. View Requirements

### 9.1 Gantt View

Purpose: primary PM schedule view.

Required behavior:

- Left task list and right schedule grid must remain row-aligned.
- Task rows use `Task Level` for indentation.
- Group rows summarize child leaf tasks and can be collapsed/expanded.
- Task bars show completed and remaining portions proportionally.
- Incomplete portion uses a lighter version of the status color; completed portion remains darker.
- Day and week date labels use `MM/DD`; month labels use `YYYY/MM`.
- Scale supports 2% to 100%.
- Today button scrolls the timeline to the current date.
- Fit button chooses an appropriate Gantt zoom and scale so the visible timeline fits the current viewport when possible.
- Critical Path and Baseline controls live in Gantt Settings.
- Critical path is off/on by user setting and must not mark group rows.
- Critical path tasks use the selected orange visual treatment without affecting non-critical tasks.
- Show Baseline is off by default.
- Baseline renders as a thin slate-grey ghost bar below or behind the current task bar.
- Set Baseline copies current Start, Finish, and Duration to baseline fields for all tasks.
- Selected rows use a light yellow background.
- Clicking task name opens the task detail popup; clicking elsewhere selects only.
- Double-click opens task editor.
- Drag reorder supports moving tasks and groups, then recalculates `Task#`.

### 9.2 Table View

Purpose: spreadsheet-dense full data inspection and editing.

Required behavior:

- Shows core columns plus optional Product, Site/Tag, baseline fields, and unknown CSV columns.
- Sticky headers and row striping support large plans.
- Double-click editable cells to edit inline.
- Enter or blur saves; Escape cancels.
- Status uses colored pill badges.
- Priority uses colored dot plus text when present.
- Milestone shows a diamond marker.
- Drag reorder supports moving tasks and groups, then recalculates `Task#`.
- Clicking task name opens the task detail popup; clicking elsewhere selects only.
- Cancelled tasks use grey strikethrough text.

### 9.3 Board View

Purpose: operational status review.

Required behavior:

- Shows compact status columns including blocked and cancelled.
- Cards are dense operational cards, not decorative marketing cards.
- Dragging cards between status columns updates task status and marks the project dirty.
- Clicking task name opens the task detail popup; clicking elsewhere selects only.
- Cancelled tasks use grey strikethrough text.

### 9.4 Timeline View

Purpose: sequential schedule overview.

Required behavior:

- Shows non-cancelled tasks over time.
- Completed tasks use a distinct completed color such as green.
- Supports grouping by resources or task level where available.

### 9.5 Calendar View

Purpose: PM day/week/month planning and cutover execution review.

Required behavior:

- Defaults to a 4-month range.
- Defaults to End Date Only mode.
- Months and weekends use different background colors.
- Task start and finish dates use different markers.
- Cancelled tasks are hidden.
- Completed tasks use a distinct completed color.
- Dragging task start or finish markers updates the matching date after validation.
- Start date cannot be moved after finish date; finish date cannot be moved before start date.
- Date changes mark the project dirty and can be saved to CSV.

### 9.6 Dashboard View

Purpose: quick health summary.

Required behavior:

- Shows KPI cards and scan-friendly charts/lists.
- Summarizes total tasks, completed, in progress, not started, overdue, status mix, and priority mix where data exists.
- Must remain work-focused and compact.

## 10. Filtering And Search

Filters must support:

- Text search.
- Status.
- Resources.
- Priority when present.
- Milestone Only.
- Date range.
- Product.
- Site/Tag.

Milestone Only definition:

- Filters tasks whose `Milestone` value parses to true.
- It is independent of task duration unless the CSV also uses zero or one-day duration conventions.

View switching rule:

- Any open filter panel must close when the user switches views.

## 11. Baseline Requirements

Baseline is optional and off by default.

CSV fields:

- `Baseline Start`
- `Baseline Finish`
- `Baseline Duration`

Behavior:

- Baseline fields are parsed using the same date rules as Start and Finish.
- CSV files with existing baseline columns should display baseline visuals when Show Baseline is on.
- CSV files without baseline columns can use Set Baseline to create baseline values from current Start, Finish, and Duration.
- Set Baseline applies to all tasks, marks the project dirty, and ensures baseline columns are included in export.
- Editing current task dates must not automatically change baseline fields.
- For group rows, use baseline fields when present; otherwise compute baseline range from child leaf tasks.

## 12. Visual Design Requirements

Design direction: Enterprise Control Room.

Principles:

- Dense, calm, Microsoft Project-adjacent workspace.
- Deep navy top rail.
- White data surfaces.
- Graphite text.
- Cobalt primary actions.
- Restrained borders and shadows.
- Consistent 4-6px radii.
- Spreadsheet-like precision in Table and Gantt.
- Compact operational cards in Board and Dashboard.

Responsive requirements:

- Gantt, Timeline, and Calendar toolbars must remain usable when the browser width shrinks.
- Controls may wrap or horizontally scroll, but they must not clip important labels or become inaccessible.
- Fixed-format UI elements must keep stable dimensions and avoid text overlap.

## 13. Technical Requirements

- The app must remain a single HTML file with embedded CSS and JavaScript.
- Do not add external JavaScript dependencies.
- CSV is the only supported import/export data format.
- Use browser APIs for local file open/save where available, with fallback download behavior.
- Preserve unknown CSV columns.
- Keep all data manipulation client-side.
- No backend, database, authentication, or telemetry.
- Run JavaScript syntax checks before completing implementation changes.
- Run `git diff --check` before completing repository changes.

## 14. Template Generator Requirements

New Template must support:

- Project Plan.
- Cutover Plan.

Project Plan default fields:

`Task#`, `Complete%`, `Task Level`, `Task Name`, `Status`, `Duration`, `Start`, `Finish`, `Predecessors`, `Successors`, `Constrain Type`, `Resources`, `Milestone`, `Comment/Notes`

Cutover Plan default fields:

Project Plan fields plus `Site` and `Product`.

Sample data must include:

- Group task.
- Subgroup task.
- Leaf tasks.
- Milestone.
- Completed task.
- In-progress task.
- Blocked task.
- Not-started task.
- Resources.
- Notes/comments.
- Site and product values for Cutover Plan.

## 15. Acceptance Criteria

- Opening `Project Plan Template.csv` renders valid data in all six views.
- Opening `CutoverPlan_Template.csv` renders Site/Product in Table, details, and filters.
- Saving and reopening a CSV preserves known and unknown columns.
- Gantt Collapse All shows only group and subgroup rows; Expand All restores all rows.
- Gantt Today scrolls the timeline to today's date.
- Gantt baseline is hidden by default and appears only when Show Baseline is enabled.
- Set Baseline creates baseline columns when missing and keeps current dates separate from baseline dates.
- Critical Path does not mark group rows.
- Calendar hides cancelled tasks and supports validated drag updates for start/finish markers.
- Table, Gantt, and Board show notes/comments in task details when task name is clicked.
- Product and Site/Tag filters support multiple selected values.
- Any future product change updates this PDD.

## 16. Open Questions

- Should role modes be added for Project Manager versus Task Owner editing permissions?
- Should dependency validation show a dedicated issues panel?
- Should Calendar support coloring by resource, site, or product?
- Should baseline variance be summarized in Dashboard?
- Should drag reorder provide undo for large task moves?
- Should CSV template generation support blank templates in addition to guided sample templates?
