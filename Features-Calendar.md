# Calendar

Four views over the same universal events pool, plus tasks shown as chips in day cells. There's no per-calendar partitioning — organization is entirely by label, and an event's display color comes from its first (alphabetical) label.

## Views

- **Month** — a flat, per-day list: all-day events, then timed events, then tasks, with a cap before it collapses to "+N more" (click through to Day view for the full list). Non-recurring events can be dragged to a different day.
- **4-Week** — a continuous 28-day window with the current week pinned to a configurable row.
- **Week** — a single-pane, hour-by-hour grid that scrolls internally, with overlapping events split into side-by-side lanes. This is also the app's cross-project **planning surface**: an "Unscheduled work" sidebar lists tasks with sessions that haven't been placed on the calendar yet, and dragging one onto the grid schedules it. A scheduled work session renders as a distinct outlined block (never a solid fill, so it reads differently from an ordinary event) and can be dragged, resized, or dragged back onto the sidebar to unschedule it — which clears its time slot without deleting the session itself.
- **Day** — the same grid, for one day at a time.

A shared label filter (a dropdown above the grid) applies across all four views without losing your place when you switch between them.

### Sleep & leisure time

Weekly recurring guidance hours (configured in Settings) render as a soft diagonal hatch behind the Week/Day grid — purely advisory. Dropping an event on an overlapping slot still saves normally; you just get a heads-up toast that it overlaps your configured sleep or leisure time.

## Recurrence

Recurring events use a small set of fixed presets — Daily, Weekly, Monthly, Yearly, or "Does not repeat" — each with an "Ends" choice (never, on a specific date, or after N occurrences). There's no free-text custom recurrence rule in the UI; a rule written some other way (directly via the API, for instance) still displays and expands correctly, it just shows as read-only rather than matching one of the editable presets.

A recurring event can also be given a **holiday calendar** to skip (a named, reusable list of dates — see [Settings](Settings)) and/or exclude Saturdays and/or Sundays independently. These are applied live on every view, not baked into the stored rule, so adding a holiday later takes effect immediately everywhere without needing to regenerate anything.

**Manual exceptions:** a single occurrence of a recurring event can be cancelled, or moved and edited, without touching the series' own rule. This uses the standard iCalendar mechanism for per-occurrence overrides, so it round-trips cleanly with any other CalDAV client too.

Curodav also has a friendly-terminology option (Settings > General) that relabels these controls — "Holiday calendar" becomes "Respects Labor Laws," "Exclude Saturday/Sunday" becomes "Marx Weekend" — purely a label swap, nothing about the underlying data changes.

## Creating and editing events

An event has a title, description, start/end, an all-day flag, location or meeting URL (pick a format and only the relevant field shows), labels, recurrence, and reminders. Drag-to-move and drag-to-resize on Week/Day snap to 15-minute increments and save immediately with no page reload; drag-to-create on Month/4-Week creates an all-day event spanning the days you dragged across.

A contact with a birthday set shows up on the calendar automatically as a real, yearly-recurring all-day event tagged "Birthday" — not a separate widget — kept in sync whenever the contact is saved or deleted.

## Relating events to tasks

An event can link to an existing task, or create a new one that inherits the event's labels, as long as they share at least one label.
