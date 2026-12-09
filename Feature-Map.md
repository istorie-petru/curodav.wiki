# Feature map

This page shows where each feature lives in `webapp/src/`, plus the few rules that aren't obvious from the code. Read [Architecture](Architecture) first, because this page assumes you know its vertical-slice shape (`db/` → optional pure module → router → template → optional JS → test).

Paths are relative to `webapp/src/`, and tests live in `webapp/tests/test_<feature>_*.py`. When this page and the code disagree, the code is right, so please fix this page.

## Repository layout

```
webapp/        the app (FastAPI), the only client
  src/         routers, db layer, pure logic modules, templates, static assets
  tests/       pytest suite
  scripts/     maintenance CLIs (see below)
  run.sh       one-command local start
deploy/        Radicale, nginx, Cloudflare Tunnel, firewall (used by `curodav-ctl network setup` and `radicale install`)
  docker/      Docker Compose deploy
scripts/       curodav-ctl (the systemd installer/updater) and its parts in ctl/
assets/        default banner/avatar photos, seeded on first run
.github/       CI (tests), deploy and rollback workflows
pyproject.toml, uv.lock   the uv workspace; `webapp` is its only member
```

## Shared foundation

| What | Where |
|---|---|
| App startup, router registration, the background Published-List loop | `main.py` |
| Settings from environment variables | `config.py` (see [Configuration](Configuration)) |
| Every table and every accessor | `db/` (one module per feature) |
| Schema changes after the first release | `migrations.py` (numbered, idempotent, run once at startup) |
| The per-request DB connection and the Radicale bridge | `deps.py` |
| Page shell and navigation | `templates/base.html` |
| Design tokens and all CSS | `static/style.css` |
| Icons (one sprite, never inline SVG) | `templates/_icons_sprite.html` |
| Modal skeleton and footer | `static/modal.js`, `templates/_modal_footer.html` |
| Partial page updates after a write | `static/async_crud.js`, `static/async_calendar.js` |

## Features

| Feature | Files | Rules to respect |
|---|---|---|
| **Dashboard & widgets** | `routers/dashboard/` (layout, views, widgets), `templates/dashboard*.html`, `templates/_widget_*.html`, `static/dashboard_widget_preview.js` | A widget type is one entry in `WIDGET_TYPES` plus its `_widget_<type>.html` partial. The add/move/stack/delete machinery is generic, so don't special-case it. The masonry packing runs client-side in `static/app.js` |
| **Calendar** | `routers/calendar.py`, `recurrence_expand.py`, `grid_layout.py`, `templates/calendar_*.html` + `_calendar_*`, `static/calendar*.js` | An event's color comes from its first shelf, alphabetically. Holiday calendars and weekend exclusion apply when recurrences are expanded, never baked into the stored RRULE. Single-occurrence edits use standard RECURRENCE-ID overrides |
| **Planner** (Week view, work sessions) | `routers/calendar.py`, `routers/tasks.py` (`/work-allocations`), `work_sessions.py`, `static/project_calendar.js`, `templates/_unscheduled_task_item.html` | A work session is an ordinary event linked to a task, with its own title, hours estimate and difficulty. Unscheduling clears the time slot without deleting the session |
| **Tasks** | `routers/tasks.py`, `derived_state.py`, `templates/_task_*.html`, `templates/_tasks_*.html`, `static/tasks_table.js` | The Tasks page is a table only. `/tasks/board` and `/tasks/timeline` are redirects, and the kanban board now appears only on shelf pages (`static/tasks_board.js`). Virtual states such as Today and This Week are computed on read |
| **Habits** | `routers/habits.py`, `habit_schedule.py`, `habit_view.py`, `habit_heatmap.py`, `templates/_habit*.html`, `static/habit_*.js` | A habit is **a task carrying the configured habit shelf** (default `Habit`, stored in `task_habit_settings`), never a separate object type. Streaks count *due windows*, not calendar days, and are never stored |
| **Shelves, groups, projects** | `routers/labels.py`, `routers/label_pages.py` (`/labels/{name}`), `templates/_label_*.html`, `templates/labels_manage.html` | A project is a shelf with a deadline, and a group is a shared `label_group` value. `routers/projects.py` and `routers/spaces.py` contain only redirects for old URLs. Shelves never get a delete endpoint (see Architecture §1.2) |
| **Contacts** | `routers/contacts.py`, `vcard_rows.py`, `image_convert.py`, `image_sniff.py`, `templates/contact*.html` | Photos are re-encoded to WebP and cached in `CC_PHOTO_CACHE_DIR`. A birthday generates a real yearly all-day event, kept in sync when the contact is saved or deleted |
| **Notebook** | `routers/notebook.py`, `notebook_fields.py`, `notebook_find.py`, `notebook_mentions.py`, `notebook_markdown.py`, `templates/notebook_*.html` + `_notebook_*`, `static/notebook_*.js`, `static/notebook/` | The editor is Tiptap (one vendored bundle built from `tools/editor-bundle/`), and its undo is kept, so every custom node or command must be undoable. Notes are moving from block JSON to Markdown in `notebook_documents`. The tools (tables, mentions, footnotes, wikilinks, color) are first-party files in `static/notebook/`. Register the citations and glossary routers before `notebook.router`, or its `/{uid}` route catches their paths. Frontmatter fields and their types come from Settings → Notebook. New notes are made from a template through the New note modal (`templates/notebook_new_modal.html`, `static/notebook_new_note.js`), and templates are managed on the Templates page |
| **Documents (Texign)** | `texign/`, `notebook_latex.py`, `notebook_export.py` | The build runs in the module's worker, never in a request. Nothing written in a note reaches LaTeX unescaped |
| **Secretariat & page types** | `secretariat.py`, `routers/secretariat_page.py`, `routers/label_pages.py`, `templates/secretariat.html`, `static/secretariat_refresh.js` | Home, a group and a shelf each choose a page type (Secretariat, sections or dashboard). `secretariat.py` is pure logic, so put new agenda rules there |
| **Search & Quick Capture** | `routers/search.py`, `quick_capture.py` (a pure parser), `routers/quick_capture.py`, `static/command_palette.js`, `static/quick_add.js` | The parser has no I/O, so put new syntax there and unit-test it there |
| **Published Lists** | `published_lists.py`, `routers/published_lists.py`, `routers/public_lists.py` (`/public/…`), `caldav_bridge.py`, `sync.py`, `ical_rows.py`, `vcard_rows.py` | This is **Radicale's only job.** Feeds are one-way and rebuilt periodically by `sync.run_periodic`. Public links are served from SQLite with no Radicale involved |
| **Offline / PWA** | `offline_sync.py`, `routers/sync_api.py`, `routers/pwa.py`, `static/sw.js`, `static/pwa.js` | Offline edits are field-level operations with hybrid-logical-clock timestamps, and the newest write to each field wins. Deletes are tombstones until `sync-gc`. Two conflict types (moving the same event, a task's project) are recorded for review in Settings |
| **Login & security** | `auth.py`, `routers/auth.py`, `security_headers.py` | Every route is protected by middleware, and `PUBLIC_PATHS` plus `/static/` and `/public/` are the only exceptions. Keep it that way, and don't add per-route opt-ins |
| **Settings & data health** | `routers/settings.py` (hub, status cards, settings modals), `routers/notebook.py` (Notebook and Frontmatter settings), `data_health.py`, `env_file.py`, `static/data_maintenance.js`, `scripts/data_health.py` | The Settings UI and the CLI call the same `data_health` functions, so never write a second implementation. Follow the Settings layout canon in the [UI Design Guide](UI-Design-Guide#settings-gets-its-own-stricter-canon) |
| **Finance** | `finance.py`, `finance_stats.py`, `routers/finance.py` (`/finance`, `/settings/finance-accounts`), `templates/finance_*.html` + `_finance_*`, `static/finance_*.js` | Accounts are set up in Settings and transactions are added from quick add or the Finance pages. Statistics are pure logic in `finance_stats.py`. A scheduled transaction is pending until it is posted, may recur, and may be linked to a task |
| **University module** | `university.py` (routes, module registration), `university_plan.py` (domain rules), `study_page.py`, `study_format.py`, `study_lists.py`, `modules.py`, `templates/university_*.html` + `study_page.html` | Off until it is turned on in Settings, General, or forced on by `CC_MODULES`. A semester is a managed shelf, a discipline a tag, a class a series occurrence, an exam a task plus an event on the exam link and a teacher a contact. The module stores only which items are its own and the syllabus. Changes to many rows are previewed first and applied as the same plan in one go |
| **Export / import** | `routers/export.py`, `data_exchange.py`, `ical_rows.py`, `vcard_rows.py` | The full JSON backup format is the same one used by Settings → Backup and the CLI. Notes (Markdown), finance, citations and glossary go through `data_exchange.py`, and the import and export dialogs list the supported data |
| **Banners** | `routers/banners.py`, `templates/banner_editor.html` | Uploaded banners; the defaults (mountain banner, penguin avatar, nickname Penguin) are seeded once from `assets/` |
| **Push notifications & reminders** | `push.py`, `reminders.py`, `routers/push.py`, `static/push_settings.js`, `static/reminders_picker.js` | A VAPID key pair is generated once per install and stored in `app_meta` |

## Dead code still on disk

`timeline_layout.py` and `static/timeline.js` belonged to the retired Timeline view. Nothing imports or loads them. Per Architecture's "prefer deleting code" rule, they're candidates for removal in a dedicated change.

## Other scripts

In `webapp/scripts/`:

| Script | Purpose |
|---|---|
| `data_health.py` | The backup, verify, restore and integrity CLI (see [Maintenance](Maintenance-and-Troubleshooting#backups)) |
| `password_reset.py` | Resets the login with the recovery token (`curodav-ctl login reset` calls it, and `--show-token` and `--new-token` print or replace the token) |
| `web_app_address.py` | Reads or sets a web app's own address (Sound, Pineart, Captures); `curodav-ctl apps add` calls it |
| `seed_preview.py` | Fills a throwaway database with realistic data for UI work (see [Getting Started](Getting-Started#a-database-with-sample-data)) |
| `find_corrupt_items.py` | Read-only scan of Radicale storage for unparseable items |
| `migrate_labels.py` | A one-time historical migration to the shelf model. You won't need it for new installs |
