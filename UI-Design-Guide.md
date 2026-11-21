# UI design guide

The app has one design system, and every screen is meant to look like it came from the same hand. This page is the catalog: one canonical pattern per recurring UI piece, and the rule for when a new variant is actually justified.

**The short version:** before adding a new CSS class that's a near-copy of something that already exists — a new button style, a new card look, a new way to lay out a form — check the table for that piece below first. If nothing fits, state the case in plain language ("this needs X because Y, none of the existing patterns support it") before writing it, and add it to the relevant table in the same change once it's agreed on. This applies doubly to a quick one-off tweak "just for this screen" — that's exactly how an app ends up with five almost-identical components nobody remembers approving.

## Shared pieces

Reuse these before building anything new:

- **Inputs.** Every form control goes through a named component in `_inputs.html` (text, number, select, checkbox, radio, textarea, file). Checkboxes are square, radios are round, and there is no placeholder text; search boxes carry a magnifier icon instead.
- **Dropdown search.** A dropdown with more than seven items gets a search box automatically; one that can also add items merges search and add-new into a single box.
- **Rows.** The title, date, recurrence, reminder, shelves, contacts and status/type rows each exist once (`_form_rows.html`, `_labels_row.html`, `_contacts_row.html`, `_status_type_row.html`). Pages and modals compose them.
- **Section row.** Grouped lists (Habits To do and On track, Contacts by shelf) use one heading from `_section_row.html`.
- **Empty state, upload zone, pills.** One empty-state component, one drag-and-drop upload modal for every image, one set of pill tokens.
- **Bulk select.** Bulk buttons (Clear, Edit, Merge, Delete) are icon-only with tooltips. Edit opens a modal where only the fields you fill in change.

## Cards

A card is a title, a body and, when it has actions, a footer: `.card-title`, `.card-body`, `.card-footer`.


The default is a bare `.card` — used for any plain content surface, including every Settings page. A handful of genuinely different variants exist for genuinely different reasons: a detail page's card carries a colored accent border tied to the object's own color (real information, not styling); a dashboard widget's card is really just `.card` with drag/resize positioning added; a kanban card is a small draggable list item, not a page section; the login page has its own card since it's the one screen with no app chrome around it.

## Buttons

One shape, two modifiers: `.btn primary` for the single confirming action in a view (Save, Create — there should never be two primary buttons visible at once, since the user can't tell which one actually matters), and `.btn ghost` for everything else clickable. A `.btn danger` modifier exists specifically for destructive confirmations (delete) — not as a general way to say "important."

## Form fields

One wrapper, `.field`, holding a shelf and one input. A checkbox/switch row uses `.field-toggle` (shelf sits inline instead of above); two fields side by side use `.field-grid`. A helper line under an input is one short `.field-hint`, not a paragraph of inline instructions.

## Lists: table vs. checklist

Two legitimate patterns, chosen by what the data actually is, not by preference:

- A real `<table>` for anything data-dense with three or more meaningful columns per row — the tasks table, a settings management table.
- A plain `.checklist` for a simple single-column list with one inline action per row — a habit's day-by-day toggle, a search result.

Don't invent a third shape in between (a hand-styled grid pretending to be a table, or a table with one real column) — pick whichever of the two actually matches the data.

## Modals

Every modal follows the same skeleton: an overlay, a header, a body, and a footer built from the shared footer component (back link on the left, optional delete, primary action on the right). There's exactly one sanctioned size variant for a form that genuinely needs more horizontal room, and one opt-in modifier for a modal whose content changes shape after it opens without a full re-navigation (a view/edit toggle, a tab switch) so it doesn't visibly jump around. Every create/edit template has to work both as a full page and as this in-place dialog — never build a form that only works one of the two ways.

A change that creates, moves or removes many rows at once is previewed first. The form submits as a GET with `data-modal-get` to a form window that states what will happen in plain counts and names anything that would be lost, and its primary button posts the same values again. Back from the preview returns to the form with what was typed. The University module's timetable, semester and import windows are the first users.

A split modal's side pane can hold two views as tabs in its head, one open at a time, styled as the pane's title. A window for picking or finding things (the Library search, the book highlights) is split the other way round: the live results on the left, the search box and filters on the right, two inputs to a row.

## Tags, pills, and status badges

The one place real hex colors are allowed at all: a shared identity palette (16 colors) for shelves and calendars, since these are user-chosen identity colors, not UI chrome. A read-only status value renders as a static pill from that same palette; an interactive one (a status dropdown disguised as a pill) is the same look with a click handler. Don't invent a new colored-badge style for a new feature's "status" concept — if it's a small colored shelf, it's a pill.

## Toolbars & page headers

Every top-level page opens with the same header pattern: an icon and title on the left, optional page-specific actions on the right, and an optional background banner image. A secondary row below it (filters, search, a sub-navigation) is allowed, but it's never itself the page's header. The header's buttons are 34-pixel squares centred on the bar. A long list pages at its foot, never in the header, and swaps pages in place.

## Empty states

Two variants: a plain, centered "nothing here yet" line for a minor empty moment, and a richer version — icon, title, helper text, optional call-to-action button — for a page's primary empty state, the first thing a brand-new user sees. Don't write a bespoke "nothing to show" message with its own markup; one of these two always fits.

## Icons

One icon system, rendered from a single shared sprite — never an emoji, never a separate icon library, never a raw SVG pasted directly into a template. If an icon doesn't exist yet, add it to the shared sprite rather than reaching for something else; that's what keeps every icon in the app the same stroke weight and visual family.

## Typography, spacing, and color

Governed by the design-system contract in [Architecture](Architecture) — design tokens only, the 4pt spacing scale, density-first sizing. Every pattern above pulls its colors and spacing from those same tokens, never a new literal value.

---

## Settings gets its own, stricter canon

The Settings page itself shows the Database, Backup and Sync status cards (and a warning card when something needs attention) above the list of settings. General, Your Profile, Notifications, Appearance, Data & Maintenance and Notebook open as modals that stay open while a setting autosaves (wrap the content in `<div data-keep-open>`). Lists of records (Shelves, Holidays, Frontmatter) stay full pages.

Settings is where visual drift shows up worst, because several pages manage the same *kind* of data using different layouts, each built without checking what a sibling page already did. Two patterns cover everything Settings needs — pick by what the data actually is, not by which page happens to need it this week.

### A. One value, one control

A plain `.card` holding a stack of label-and-control rows, each posting its change immediately (a radio pick, a dropdown, a toggle). This is for single-value preferences — week start, time format, theme — where there's nothing to create, list, or delete, just one value in and one value stored.

### B. A short list of user-created records

For anything shaped like "a few named things the user creates, edits, and deletes" — a holiday, a recurring time block, a shelf: a grouped list of plain rows (name plus the one or two facts that matter at a glance), each with a single Edit action that opens a modal form, plus one "+ Add" entry point into the same modal, empty. Not inline per-cell editing, not a separate always-visible add-form card.

### A third, narrower shape: link rows

A row that just navigates elsewhere, or triggers an immediate download/action with no further input (an export link, the Settings hub's own category list), is legitimately a third, different thing — a link, not a setting or a record. Keep it narrow; don't let it drift into being used for anything else.

### What stays a table

A log or history with per-row actions — backups that happened, sync conflicts that were detected — isn't a user-authored record, so it correctly stays a table rather than moving to pattern B. The rule for these: anything urgent (an unresolved conflict, a failed check) gets a visually distinct, warning-toned section at the top, ordinary status information is visual (small colored indicators, not plain "OK"/"Problem" text), the actual actions a user comes here to take are real primary/secondary buttons, and anything destructive (a full data purge) sits in its own clearly separated section at the very bottom — never next to a routine action.

### Quick self-check before adding anything to Settings

- One value, one control? → pattern A.
- A short list of named things the user creates and deletes? → pattern B, not a new inline table.
- A link out, or an immediate action with no input? → a plain link row, nothing else.
- A log with per-row actions? → a table is correct — just make sure anything urgent in it is visually flagged.
- About to lay out a Settings page a different way than any of the above? → stop, state the case, ask first.
