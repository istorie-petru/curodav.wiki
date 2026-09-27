# Tasks

Four views over one universal task pool: active, in progress, waiting, done, or archived.

## Views

- **Table** — open and completed tasks split into two sections (completed tasks stay visible, dimmed, below a divider — they're never hidden outright). Sortable by title, due date, or status; a status pill and due date are editable inline with no page reload. Bulk-select a row of checkboxes to delete, change status, or add/remove a label across several tasks at once. The open section paginates once you have more than a page's worth (grouping by project switches to an unpaginated, project-headed view instead, so a project's tasks are never arbitrarily split across pages).
- **Board** — a kanban view, one column per status, drag-and-drop to move a card between columns.
- **Timeline** — a Gantt-style view, grouped into swimlanes by label, with drag-to-reschedule, drag-to-resize, and click-drag to create a new task spanning a date range.
- **Habits** — habit-labeled tasks get their own page; see [Habits](Habits).

## Work allocations (scheduled work sessions)

A task can have one or more **work sessions** scheduled on the calendar — not a separate entity, just an ordinary calendar event linked back to the task, inheriting its title automatically (editing a work session's title actually renames the task, since the task is the single source of truth for that text). A session can be added with no date yet — an "undated placeholder" — which keeps the task listed on the Calendar's "Unscheduled work" panel until you drag it onto a time slot. Each placement fills the oldest undated session for that task, so repeated "+" clicks each get scheduled by one drag.

Unscheduling a session (dragging it back off the calendar, or its remove button) clears its time slot without deleting it or changing the task's total session count — that distinction matters: the panel's own +/− controls are for adding or removing sessions outright, dragging is only ever about placement.

## Projects

A project is a label with a start and end date attached — not a separate kind of object. Promoting a label to a project, editing its dates, demoting it back to a plain label, and archiving it are all explicit actions.

**Lifecycle** (computed on read, never stored): Open while any task is incomplete or there are no tasks yet; Pending once every task is done and today is before the end date; Pending Archiving once every task is done and the end date has passed; Archived only once you explicitly archive it — neither the end date passing nor every task finishing archives a project automatically.

Two non-archived projects can't have overlapping date ranges without an explicit "save anyway" confirmation.

A project's own page shows an upcoming-events card and a kanban board of its tasks, with the same shared page-header banner every "dashboard-style" page in the app gets.

## Search and quick capture

`Ctrl-K`/`Cmd-K` from anywhere opens a single search overlay covering tasks, events, and contacts by title, description, or label. Picking a result opens it directly; typing with nothing matched yet offers to create a new task or event with that text prefilled. A task result that isn't done yet gets a one-click "Mark done" action right in the results list.

**Quick capture** layers a compact capture syntax onto the same input — type a task/event/contact/note marker (`!t`, `!e`, `!c`, `!n`) along with `#label`s, dates, and time ranges, and it parses live as you type, showing a preview before you commit. Label names are matched loosely (an exact match, a previously-learned alias, or a close fuzzy match), so small typos in a label name don't create a stray near-duplicate label.

## Auto-archive

Settings lets you auto-archive completed tasks after a chosen number of days (or never) — checked lazily whenever you visit the Table view, not on a background schedule.
