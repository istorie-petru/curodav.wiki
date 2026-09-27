# Labels & Spaces

Labels are the one organizing mechanism behind everything in Curodav — see [Architecture](Architecture) for the underlying data model. This page covers what that looks like in the actual UI.

A label is just a name; attaching config to it (a color, an icon, a description) is optional and a label works fine without any of it. There's no "delete label" button — a label empties itself naturally once nothing points at it anymore.

## What a label's page looks like

Every label gets its own page, shaped by its role:

- **A plain label** gets a page combining an agenda card, a kanban board of its tasks, and a contacts card — the same shape a project gets, but built independently so the two can diverge over time.
- **A project** (a label with a date range attached — see [Tasks](Tasks)) gets the same agenda-plus-kanban shape, plus its date-derived lifecycle state.
- **A group** is a shared `label_group` value some labels carry, with its own widget-grid dashboard (the same kind of customizable dashboard your Home page has) that aggregates everything tagged with any label in that group — never anything tagged with the group's own name directly.

## Managing labels

Settings > Labels is a single table covering every label: rename, merge, recolor (16 colors), pick an icon from the shared icon set, assign it to a group, mark it as a project, and set a short abbreviation. Bulk-select rows to merge or clear several at once.

## Design note

Because a label carries no lifecycle of its own, "organizing" in this app is always additive — tagging something never moves it out of anywhere else. A task can carry a project label and any number of ordinary labels at the same time (though only one project label at a time, since a task only has one true home project).
