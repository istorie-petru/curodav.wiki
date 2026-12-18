# Feature map

This page lists where each feature lives. Read [Architecture](Architecture) first. Paths are relative to `webapp/src/`; tests are in `webapp/tests/test_<feature>_*.py` and the rule tests in `webapp/tests/core/`. When this page and the code disagree, the code is right; please fix the page.

Every Python file starts with a docstring that says what it owns and names its feature document, so the fastest way to learn a file is to read its first lines.

## Repository layout

```
webapp/            the app (FastAPI)
  src/             code, templates, static files
  tests/           pytest suite; core/ holds the rule tests
  scripts/         maintenance commands
  run.sh           local start, skipauth and preview
  check.sh         the tests a change needs, in parallel
tools/editor-bundle/   the source of the vendored Tiptap bundle
deploy/            nginx, Cloudflare Tunnel, firewall, Docker
scripts/           curodav-ctl and its parts in ctl/
assets/            default pictures seeded on first run
```

## Shared foundation

| What | Where |
|---|---|
| Startup, router registration, background loops | `main.py`, `module_apps.py` |
| Settings from the environment | `config.py` |
| Tables and accessors | `db/` (one module per area), plus each module's own tables |
| Migrations | `migrations.py` and `migrations_<area>.py` |
| The request's connection, themes, shared page helpers | `deps.py` |
| Module registration and workers | `modules.py`, `module_kit.py`, `module_workers.py` |
| The clock (never `date.today()`) | `clock.py` |
| Logging | `log.py` |
| Page shell and sidebar | `templates/base.html`, `sidebar_apps.py` |
| CSS tokens and styles | `static/style.css`, `static/app_pages.css` |
| Script bundles | `scripts/build_static_bundle.py` writes `static/bundle_a.js`, `bundle_b.js`, `bundle_c.js` |
| Shared web app pieces | `static/ui/` (menus and `CCUI.place`, modal, toasts, theme, player, video, slider, drop, `fields.js`, `inspector.js`, `pineart_pick.js`); the crop editor is `static/avatar_cropper.js` |
| Login, security headers, OAuth | `auth.py`, `security_headers.py`, `routers/auth.py`, `routers/oauth.py` |

## Files and the explorer

| Feature | Files | Rules |
|---|---|---|
| The file tree | `files_tree.py`, `volumes.py` | The tree is the folders on disk. Only `file_tree` rows mark what the app wrote, and only those are ever removed |
| The explorer | `routers/explorer.py`, `explorer_files.py`, `explorer_new.py`, `explorer_frame.py`, `routers/explorer_open.py`, `static/explorer.js`, `static/explorer_tree.js`, `static/explorer_viewers.js` | `explorer_new.py` alone decides what New offers in a folder. α (`volumes.ROOT`, `Collections/Notes`) takes any file; the apps' folders under `Collections` are not shown and take only the kinds in `volumes.KINDS` |
| Add to an app | `volumes.send_targets`, `explorer_files.send_to_app`, `drops.py`, `uploads.py` | A file in α moves into Plack, Sound or Photos only when asked |
| The Bin | `explorer_files.py` (`System/Bin`) | Each item keeps where it came from |

## Notes

| Feature | Files | Rules |
|---|---|---|
| Notes as files | `notes_files.py` | Any `.md` in α is a note; the folder says nothing about it. Path, inode, content, name, in that order. Later change wins; the other becomes a version |
| The note page and editor | `routers/notebook.py`, `notebook_page.py`, `notebook_panel.py`, `notebook_props.py`, `static/notebook/` | Tiptap, with its undo kept: every custom node or command is undoable |
| Curodav Markdown | `notebook_markdown*.py` | One dialect; see the notes Markdown feature document |
| Citations, entries, mentions | `citation_formats.py`, `citation_handles.py`, `biblatex.py`, `notebook_mentions.py`, `notebook_fields.py` | Register the citation routers before the notebook one |
| Templates and versions | `note_templates.py`, `note_versions.py` | Templates are files in `Templates/Notes` |
| Export and Documents | `notebook_export.py`, `notebook_latex.py`, `texign/` (`designer.py`, `doc_tools.py`, `mcp.py`) | Builds run in the Texign worker, never in a request. No MCP tool deletes a document |
| Atlas | `atlas/` (engine and its `config/` of borders, towns, leagues and regions, repo root), `webapp/src/atlas/` (maps, live map, jobs, worker, page) | A map's own edits live in its `map.yaml`, never in the database |

## Library and media

| Feature | Files | Rules |
|---|---|---|
| Library entries | `media.py`, `library_*.py`, `routers/media.py` | One entry is one edition with one file |
| Plack on the web | `templates/plack.html`, `static/plack/`, `plack_web.py`, `plack_collections.py`, `plack_genres.py`, `plack_care.py` | Its own sidebar and pages; the shared parts come from `static/ui/` |
| Book store | `book_store.py`, `media_books.py` | Books in `Collections/Books/Author/Title`, indexed by uuid |
| The reader | `book_reader.py`, `book_*.py`, `static/library_book_reader.js`, `static/foliate/` | One reader for every book, in the explorer and on its own |
| Details lookups | `book_find.py`, `book_details.py`, `media_metadata.py` | Results are shown for review before anything changes |
| OPDS | `routers/opds.py` | HTTPS only |
| Music and Sound | `music*.py`, `routers/sound.py`, `routers/sound_care.py`, `static/sound/`, `static/ui/player.js` | One player for Sound and the main app |
| Films and series | `video.py`, `video_library.py`, `routers/api_video.py`, `static/ui/video.js` | No live transcoding; a file is repackaged once |
| Pineart | `art*.py`, `routers/pineart.py`, `routers/api_art.py`, `static/pineart/` | Sensitive pictures stay hidden unless asked |
| Captures | `captures*.py`, `routers/captures.py`, `routers/captures_web.py`, `static/captures/` | Files in `Photos/YYYY/MM`; smaller copies outside the synced folder |
| Pictures everywhere | `images.py`, `picture_backups.py`, `routers/picker.py` | One images module makes thumbnails and covers |

## Records

| Feature | Files | Rules |
|---|---|---|
| Calendar and planner | `routers/calendar.py`, `event_series.py`, `recurrence_expand.py`, `grid_layout.py`, `work_sessions.py` | Each occurrence is its own row with a `series_uid` |
| Tasks and habits | `routers/tasks.py`, `derived_state.py`, `routers/habits.py`, `habit_*.py` | A habit is a task with the habit tag. Streaks are never stored |
| Home | `secretariat.py`, `routers/secretariat_page.py` | `secretariat.py` is pure |
| Spaces and tags | `tags.py`, `routers/taxonomy.py`, `routers/labels.py` | Tags from one space per item |
| Contacts | `routers/contacts.py`, `vcard_rows.py`, `api_contacts.py` | A birthday keeps a yearly event in step. An organisation is a contact of kind org |
| Finance | `finance.py`, `finance_stats.py`, `routers/finance.py` | Amounts in minor units; balances worked out; transfers never count as income or spending |
| Accounts vault | `vault_*.py`, `routers/accounts.py` | KeePass 4 file; the key never reaches disk or a log |
| Feeds | `feeds.py`, `feed_parse.py`, `feeds_page.py`, `routers/feeds_page.py`, `routers/api_feeds.py` | Every fetched address must be public |
| Published lists | `published_lists.py`, `routers/public_lists.py` | The public link is read-only and needs no login |

## Study and teaching

| Feature | Files | Rules |
|---|---|---|
| University | `university*.py`, `study_*.py`, `api_university.py` | Many-row changes are planned (`plan_*`), shown, then applied in one go |
| Teaching | `teaching*.py`, `routers/teaching.py`, `api_teaching.py` | Built on `module_kit`. Read-only over the API and MCP |

## Search, API and sync

| Feature | Files | Rules |
|---|---|---|
| Search and quick add | `routers/search.py`, `search_index.py`, `search_more.py`, `quick_capture.py`, `static/command_palette.js` | The quick add parser is pure |
| REST API | `routers/api_*.py`, `api_*.py`, `access_tokens.py` | Scopes in `access_tokens.SCOPES` |
| MCP | `mcp_server.py`, `mcp_more.py`, `routers/mcp.py` | No tool deletes |
| Syncthing | `syncthing_service.py` | Loopback only; folder kinds in `TARGETS` |
| Backups and data health | `auto_backups.py`, `data_health.py`, `scripts/data_health.py` | The Settings page and the command share one implementation |
| Push and reminders | `push.py`, `reminders.py` | A phone that reminds silences the browsers |
| Web apps | `web_apps.py`, `web_themes.py` | Each app's own address and theme |

## Scripts

In `webapp/scripts/`:

| Script | Purpose |
|---|---|
| `data_health.py` | Backup, verify, restore and integrity from the command line |
| `password_reset.py` | Resets the login with the recovery token; `curodav-ctl login reset` calls it |
| `web_app_address.py` | Reads or sets a web app's address; `curodav-ctl apps add` calls it |
| `seed_preview.py` | Fills a throwaway database with sample data |
| `build_static_bundle.py` | Rebuilds the script bundles |
| `build_captures_places.py` | Rebuilds the list of towns used for place names |
