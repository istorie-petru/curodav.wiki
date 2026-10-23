# Architecture

This is the rulebook: how the data model works, how a feature gets built, and the design-system contract every screen follows. Read it before touching code in `webapp/`, the app's sole client. To find the files for a specific feature, see the [Feature Map](Feature-Map). If something here conflicts with what you remember from an older version of the app, this document wins — this app has been rebuilt more than once, and this describes what exists today.

The guiding rule, stated once so it can be referenced everywhere else: **tasks, events, and contacts are the primary objects. A shelf is a name they point at, not an entity with its own lifecycle.** Everything else, including Groups, Projects and Published Lists, is a *behavior* over that pool, never a new kind of object. And: prefer deleting code over extending it; never grow a compatibility layer alongside a new one.

## 1. The data model

### 1.1 The universal pool

`tasks`, `events`, and `contacts` are plain SQL rows — one pool per type, never partitioned by "which calendar/list this lives in." Creating a task never requires picking a list. These rows aren't tied to Radicale directly (no `href`/`etag`/`calendar_path`); the app is a single central server and the web UI is the only way in, so there's no multi-device-via-Radicale problem to solve for the base pool. Every row still carries enough shape to serialize into a valid iCalendar/vCard object on demand, for export and for Published Lists (below), but ordinary reads and writes never touch Radicale at all.

### 1.2 Shelves — the one organizing mechanism

Everything that used to be "which calendar, which list, which tag, which project, which space" is now one mechanism:

- **`object_labels`** — the only join table (object type, object id, shelf name). A shelf's name is the key, not a surrogate id something holds a hard reference to. A shelf isn't created or deleted as its own workflow; "deleting" one just means nothing points at it anymore.
- **`label_config`** — optional, sparse settings keyed by name (color, icon, description, parent, whether it generates a page). A shelf with none of this still works fine — default color, no generated page, just a name.
- Shelves can nest for organization, and a shelf can generate its own page. A generated page aggregates only what's *directly* tagged with that shelf, never transitively through a parent.

**Rule of thumb:** don't reintroduce per-calendar/per-list partitioning, and never give a shelf a delete endpoint or a lifecycle of its own — it empties naturally once nothing points at it.

### 1.3 Radicale's one job: Published Lists

Radicale (CalDAV/CardDAV) is not the source of truth for the base pool — see 1.1. It's used for exactly one feature: **Published Lists**, a saved shelf filter that materializes into a real Radicale collection with a syncable URL, so a phone calendar app can subscribe to just the events matching that filter. Materialization is diff-based and runs on a periodic background tick, not on every write.

### 1.4 Local-only modules

Anything that isn't a synced object or a shelf is a plain local table, tied into the pool only through `object_labels` (task checklist items, per-task completion records, and similar). The rule: if new data can be derived from the pool, or is a preference/annotation, keep it local-only. If it genuinely needs to sync, it has to round-trip through a real iCalendar/vCard property — extend the existing pool, don't invent a parallel synced store.

### 1.5 What's deliberately not here

A few capabilities that an earlier, now-deleted desktop client had were consciously not carried forward: file attachments, and a general links/backlinks graph beyond curated task↔event relations. The in-app search (`Ctrl/Cmd-K`, `routers/search.py` + `static/command_palette.js`) searches the pool; it isn't a general command system. These are documented decisions, not gaps waiting to be filled by accident.

## 2. How a feature gets built

A feature is a vertical slice, built in this order:

1. **`db/`** — schema plus accessor functions only, split by feature (`db/tasks.py`, `db/notebook.py` and so on, all re-exported by `db`). No HTTP, no templates. Functions take a connection as their first argument, commit internally, and read/write plain dicts (never a custom row class or an ORM object).
2. **`src/<feature>.py`** *(optional)* — pure logic with no I/O, unit-testable in isolation. Anything that's genuinely "just math" (streak calculation, recurrence expansion, layout packing) lives here, never inline in a route handler where a test can't reach it without a full request.
3. **`routers/<feature>.py`** — the HTTP surface. Reads use a database dependency; writes redirect back to the page the user came from (a plain HTML form never re-renders itself directly).
4. **`templates/<feature>.html`** — server-rendered Jinja, extending the shared page shell, built from the same shared UI primitives (cards, buttons, tables) every other page uses. A create/edit template is built to work both as a full page and as an in-place modal dialog.
5. **`static/<feature>.js`** *(optional)* — progressive enhancement only. The page has to be fully usable with JavaScript off; JS adds drag/resize/live-update behavior on top.

A feature is one folder slice: a `db/` accessor, an optional pure module, a router, a template, optional JS, and its own test file. Don't spread one feature across unrelated files, and don't bolt new behavior onto an unrelated screen's template.

## 3. Look and feel — the design-system contract

The whole app is styled from one token file (`webapp/src/static/style.css`), following Google's Material You (M3) design language.

- **Colors come from design tokens**, never a hard-coded hex value in a template — with one deliberate exception: the fixed calendar and label-tag color palettes, since those are user-chosen identity colors that need to look the same in light and dark mode. Everything that reads them reads the token variable, never the literal hex.
- **Shape:** buttons and the segmented control are fully rounded (pill-shaped); cards use a large, soft corner radius; dialogs are slightly less rounded than cards.
- **Theming** is a single attribute the whole page reads, toggled by the theme switcher — every component provides both a light and a dark value.
- **Density wins.** This is a data-dense personal tool: compact tables, tight body text, a small consistent spacing scale. Don't add generous whitespace "to look nicer" — keep the rhythm.
- **One canonical pattern per UI piece, app-wide.** Cards, buttons, forms, tables, modals, tags, toolbars, and empty states each have exactly one accepted shape. See the [UI Design Guide](UI-Design-Guide) for the actual catalog — a new variant is a rare, deliberate exception, not a shortcut.

Shared input patterns (a tile picker, a segmented control, a color-swatch popover, a chip multiselect, a numeric stepper) live in the shared modal/form components, reused everywhere rather than rebuilt per form.

### Modal windows

Every modal in the app follows one shape: a plain title, a body that's either a form (`.card` > `.field-grid`) or a stack of read-only detail cards, and a shared footer component (back link, optional delete, optional primary action — confirm always on the right). A destructive action reached from a modal footer is never a bare button; it's either reversible with an undo path, or shows an explicit confirmation before it runs. A modal only gets a custom body shape (a two-pane builder, a bespoke uploader) when neither of the two standard shapes actually fits — and it still gets the standard footer.

## 4. Navigation and the app shell

Home, Calendar, Planner (the Week view), Tasks, Habits, Contacts, Search, and Settings are the app's top-level destinations (`templates/base.html`). Settings is a hub that links out to management pages (Shelves, Published Lists, and so on) rather than duplicating their forms. A generated shelf page is reached from wherever it's linked, not from the tab bar itself.

**Rule:** a new screen hangs off an existing tab, or off Settings' hub — it doesn't get a new top-level destination.

## 5. Server-confirmed, lightweight page updates

Most actions in the app (creating a task, checking off a habit, dragging a calendar block) update just the affected part of the page instead of a full reload, using plain `fetch()` calls against the same server-rendered templates the full page already uses — never a client-side framework re-implementing what the server already renders. The pattern everywhere: submit a write, wait for the server to confirm it actually happened, then re-fetch just the affected region's HTML and swap it in. Nothing about where a row belongs (sorted position, which section, pagination) is ever guessed on the client — that's always computed server-side and re-fetched, because guessing it client-side is exactly how two surfaces drift out of sync with each other. Every write endpoint still has a plain form-submit fallback for when JavaScript is off, so nothing depends on this layer being present.

## 6. Feature lifecycle and testing

Every feature gets a test file. Tests seed data, call the router function directly (no real browser involved), and assert on the observable result and what actually landed in the database — testing the outcome, not the internal plumbing. The whole suite has to be green before a change counts as done:

```bash
cd webapp && PYTHONPATH=src uv run python -m pytest -q
```

Deleting a feature deletes or rewrites the tests that exercised it in the same change — there's no such thing as an orphaned test file left behind on purpose.

## 7. Don't / never

- **No compatibility layer.** Migrate and delete the superseded path; don't keep two versions of the same thing alive side by side.
- **Don't reintroduce per-calendar/per-list partitioning** on tasks, events, or contacts — organization is 100% by shelf.
- **Don't give a shelf a delete endpoint or a lifecycle** — see 1.2.
- **Don't grow the navigation** — new screens attach to an existing tab or Settings' hub.
- **Don't store a value that can be computed on read** (a progress percentage, a streak count) — compute it fresh every time.
- **Don't hard-code a color** where a design token already exists.
- **Never commit secrets** — credentials come from the environment or a local `.env` file, never from source.
