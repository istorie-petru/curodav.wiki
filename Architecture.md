# Architecture

This page is the map of how Curodav is built and the rules that hold it together. Read it before touching code in `webapp/`. The files behind each feature are in the [Feature map](Feature-Map), and module work is in [Modules](Modules). When this page and the code disagree, the code is right; please fix the page.

## The shape of the system

Curodav is one FastAPI app with one SQLite database and one file tree. Everything else talks to it: the main web app, the web apps Sound, Pineart, Plack and Captures, the Android apps through `/api/v1`, and AI assistants through `/mcp`.

```
webapp/src/
  main.py, config.py, deps.py   startup, settings, the request's database connection
  db/                           schema and accessors, one module per area
  migrations*.py                numbered, idempotent schema and data changes
  <feature>.py                  logic: pure where it can be, with I/O where it must
  routers/                      the HTTP surface: pages, windows, /api/v1, /mcp
  templates/                    Jinja pages and partials
  static/                       plain JavaScript and CSS, bundled without a build step
  texign/                       a module in a package of its own
```

The app runs as one worker process. Module workers, such as Texign's build worker, are separate processes that the app starts and stops.

## Two kinds of data

### Files are the truth

Books, articles, notes, music, films, pictures and photos are real files in the file tree (`files/` next to the database). The database indexes them and never keeps a second copy. Decided in December 2026 as "one data, one place":

- A change made on disk, by Syncthing or by another program, is followed: a rename or move keeps the item, a deletion bins it.
- A change made in the app is written to the file.
- `file_tree` records what the app wrote and where it is now, so the app only ever removes its own files.
- If most files of a folder vanish at once, the app takes it as a broken sync and writes them again instead of deleting items.

Notes are the clearest case. `notes_files.py` matches a file to its note by path, then inode, then content, then name, and keeps both sides in step. When both changed, the later wins and the other becomes a version; no conflict is ever shown.

### Records live in the database

Tasks, events, habits, contacts, transactions, tracked films and the module records are rows in the database only, with no copies in the tree. They are plain rows in one pool per type, never split by calendar or list.

## Spaces and tags

Everything is organised by spaces and tags. A tag belongs to at most one space, and an item takes its space from its tags; a form refuses tags from two spaces. Library entries have a space only, notes usually both, and contacts tags plus a space of their own. The join table is `object_labels`; tag settings (colour, icon) are optional and sparse. For notes, the space and tag are also the folders the file sits in.

## Modules

A module is a part of Curodav that can be switched off: Notebook, Library, Finance, Accounts, University, Teaching, Captures and Texign. A module registers itself once, with its routers, the file types it opens in the explorer, an optional page type and an optional worker process. Core code never names a module. A switched-off module has no pages and its API routes answer 404. See [Modules](Modules).

## How a feature is built

A feature is a vertical slice:

1. `db/` holds the schema and accessors. A function takes the connection first, commits itself, and reads and writes plain dicts.
2. A logic module holds the rules. Anything that is just calculation (recurrence, streaks, layout, citation formats) is pure and unit-tested.
3. A router is the HTTP surface. It runs no SQL and reads no clock: it calls accessors and `clock.py`.
4. A template renders the page or window, built from the shared partials.
5. Optional JavaScript adds behaviour on top.
6. A test file covers it.

## Pages and updates

Pages are rendered on the server. A change is sent with `fetch`, the server confirms it, and the page swaps in the affected region's fresh HTML. The server decides order, sections, paging and what counts as overdue; the client never guesses. A plain form post still works and redirects to a fresh page.

Views edit in place: a row of a view opens where it is and saves as it changes. Edit windows are retired, except the Accounts vault. A window over the page shows a note, an article or a record.

## The client side

There is no JavaScript framework and no build step at run time. `scripts/build_static_bundle.py` joins the scripts every page loads into three committed bundles, and a core test fails when a bundle is stale. The Tiptap editor is one vendored bundle built from `tools/editor-bundle/`. Shared pieces used by every web app (menus, windows, toasts, the theme, the music player, the video controls) live in `static/ui/`.

Icons are Lucide, at 16 pixels. One set of tokens, fonts, buttons and inputs is shared by every web app, while each app keeps its own layout. Themes (Fidelity, Nord, Gruvbox, Black, White) are stored per account and read by every app. See the [UI design guide](UI-Design-Guide).

## The API and MCP

`/api/v1` is for apps and scripts, with tokens that carry scopes. `/mcp` serves the same functions to AI assistants, signed in with OAuth or a token. Both call the same plain functions as the web pages, so a rule is enforced once. No API or MCP call deletes a note or an entry, and Teaching is read-only. See [API and AI connector](API).

## Background work

Long work never runs inside a request. Imports, scans, lookups and care runs are jobs with progress shown in a toast that stays across pages. Watchers follow the Music, Photos and Notes folders a few seconds after a change. Curodav runs its own Syncthing, on the loopback address, with an API key it makes.

## Migrations

Schema and data changes are numbered migrations, run once at startup, never edited after release, and safe to run twice. A migration that reshapes data backs the database up first. `python -m src.migrations check <db>` tries the pending ones on a copy, which is what `curodav-ctl update` does before every deploy. Migrations 172 (notes as files) and 173 (books out of Calibre) are the newest large ones.

## Hard rules

- No compatibility layers: migrate and delete the old path.
- Do not store what can be worked out on read, such as a balance, a streak or a progress percentage.
- Every route needs a login unless it is on the short public list. No per-route opt-outs.
- Secrets come from the environment or the secrets file, never from source or the database.
- Nothing typed by a user reaches LaTeX, SQL or HTML unescaped.
- No new dependency or vendored code without asking first.
