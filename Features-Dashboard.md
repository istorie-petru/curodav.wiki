# Dashboard

Your home page, built from a registry of widget types. Adding a new widget type to the codebase is one registry entry plus a render function — the add/edit/reorder/delete machinery around it is generic and doesn't need to change.

## Widget types

| Type | Shows |
|---|---|
| Agenda | A configurable range (today / next 7 days / next 30 days / all upcoming) and which sections to include (overdue, tasks, events, habits). A short range renders as a flat list; a longer one renders day by day. |
| At a glance | A three-number strip — overdue, due today, due this week — each linking to the matching filtered Tasks view. |
| Mini calendar | A month grid with busy-day dots and prev/next navigation. |
| Spaces & Projects | Either a list of project/label rows with progress bars, or a grid of colored cards — one per group, plus one per open project. Can stay scoped to the current page's own children, or show everything. |
| Habit check-in | One row per active habit — a one-tap check or +1, its schedule, streak, and a 7-day strip — still-to-do habits listed first. |
| Contact list | Contacts filtered by label. |
| Scheduled work today | Today's planned work sessions, plus a completed-hours total. |
| Weekly schedule | A compact, static weekly-pattern grid for a label's long-running recurring events — a lightweight "timetable" view without a dedicated Schedule feature. |

Widgets can also be **stacked**: drag one widget onto another to combine them into one shared-width card. A stack can't nest inside another stack, and deleting a stack dissolves it back into its individual members rather than destroying them.

## Adding and arranging widgets

The **Widget Builder** shows a live preview as you pick a source, a view, and a range. The **Customize** view is a flat, friendly list per dashboard for adding, moving, filtering, and stacking widgets. Filters use the same label vocabulary as everywhere else in the app — a task's project is always inherited from its list, there's no separate per-task project field.

The grid lays widgets out with a masonry algorithm across virtual columns, so a short widget's leftover space can be backfilled by a later, narrower one instead of leaving a gap. Each widget type has a sensible default width, and you can override a specific widget's width (auto / 25% / 50% / 75% / 100%) from its own Filters panel.

## Page chrome

A time-of-day greeting ("Good morning/evening, {your name}"), a per-page cover banner (see [Flairs](Flairs) for how a page can get a sensible default banner before you upload your own), and a merged Quick Add button that opens one modal with a Task/Event tab switch.
