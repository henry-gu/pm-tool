# Agent Instructions

## Current Product

This repository contains a local, single-file CSV project management tool:

- Product file: `project-plan-viewer.html`
- Product documentation: `PROJECT_PLAN_VIEWER_PDD.md`
- AI build prompt: `pm-tool-codex-prompt.md`
- Sample data:
  - `Project Plan Template.csv`
  - `CutoverPlan_Template.csv`

The app is a browser-based Project Plan Viewer for project managers and cutover managers. It supports CSV import/export, Gantt, Table, Board, Timeline, Calendar, Dashboard, template generation, baseline, critical path, filters, task details, and local file save workflows.

## Source Of Truth

Read `PROJECT_PLAN_VIEWER_PDD.md` before changing product behavior.

The PDD is the product source of truth. Any product capability, workflow, CSV schema, data mapping, view behavior, or visible UI change must update `PROJECT_PLAN_VIEWER_PDD.md` in the same change set.

If a change affects the instructions another AI agent would need to rebuild the same tool, update `pm-tool-codex-prompt.md` as well.

## Implementation Constraints

- Keep the application as a single self-contained HTML file.
- Use embedded HTML, CSS, and vanilla JavaScript.
- Do not add external JavaScript dependencies.
- Do not reintroduce Excel/XLSX support; the app supports CSV only.
- Preserve unknown CSV columns on import/export.
- Do not add a backend, build system, database, authentication, telemetry, or cloud sync unless explicitly requested.
- Keep the Enterprise Control Room visual direction: dense, calm, PM-oriented, and spreadsheet-precise.

## Version Rule

Every time `project-plan-viewer.html` is changed, update the footer version in `YYYYMMDD` format.

Documentation-only changes do not require changing the HTML footer version.

## Verification

Before finishing code changes:

- Run a JavaScript syntax check by extracting the module script from `project-plan-viewer.html`.
- Run `git diff --check`.
- Smoke test the affected views in a browser when behavior or layout changes.
- Confirm CSV import/export still preserves known and unknown columns when data behavior changes.
