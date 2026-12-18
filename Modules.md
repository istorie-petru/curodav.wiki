# Modules

A module is a part of Curodav that can be switched off without touching the rest. Read [Architecture](Architecture) first. The code is `webapp/src/modules.py`, `module_kit.py` and `module_workers.py`.

## The modules today

| Key | Title | What it holds |
|---|---|---|
| `notebook` | Notebook | Notes, the journal, entries and citations |
| `library` | Library | Books, articles, films and series, with Plack, Sound and Pineart |
| `finance` | Finance | Accounts and transactions |
| `accounts` | Accounts | The password vault |
| `academic` | University | Semesters, disciplines, classes and exams |
| `teaching` | Teaching | Courses, students, worksheets and the question bank |
| `captures` | Curodav Captures | Photos and phone videos |
| `texign` | Texign | PDFs from notes and designed documents, built in a worker, with the Notebook's Documents tab |
| `atlas` | Atlas | Maps and the map maker, the Notebook's Atlas tab, built in a worker with its own Python environment |

A module is off until it is switched on in Settings, Modules, which stores the choice in the database. `CC_MODULES`, a comma-separated list of keys, forces modules on; `./run.sh preview` uses it. The older key `university` still means `academic`.

## What a module declares

A module registers itself once, at import, and its manifest says everything it brings:

| Call | What it adds |
|---|---|
| `modules.register(Module(...))` | The key, title, Settings page, icon and description |
| `modules.route(key, loader)` | A router, imported only when the app is built and mounted behind the module's guard |
| `modules.register_file_type(FileType(...))` | A kind of file the explorer lists, with its icon and the viewer that opens it |
| `modules.register_worker(Worker(...))` | A separate process Curodav starts while the module is on and stops with the app |
| `modules.register_page_type(PageType(...))` | A page type that a space or tag page can use |

`module_apps.py` imports every module, so `main.py` names none of them. Core code never checks for a particular module; it asks `modules.is_enabled(key)`, and a route uses `modules.required(key)` to answer 404 while its module is off.

A module that manages a tag marks it as managed, and the shared tag functions then refuse changes from anywhere else.

## The module kit

`module_kit.py` makes a module cheap to build. A module declares its kinds of record once, as a `Kind` with typed `Field`s and optional `Stage`s, and gets without writing SQL:

- create, update and list with search and tag or keyword filters;
- ordering of records under a parent;
- an activity log per record;
- a zip export, offered by an Export button in Settings, Modules.

Field types are text, long text, number, date, choice, yes or no, list, JSON, link and links. A refused value raises `KitError` with the field's key, so the page can show a toast. The tables belong to the kit and are shared by every module, told apart by module and kind.

Teaching is the first module built on the kit. A module that must not lose records simply does not expose the kit's delete.

## Workers

A worker is a command, such as `python -m src.texign.worker`, that runs beside the app while its module is on. It takes jobs from the module's own table, one at a time, and the page shows their progress. Outside services a worker needs, such as Piper's address, come from `services.toml` next to the database (`CC_SERVICES_FILE`).

## Adding a module

1. Write the domain file, `<module>.py`, with its tables or kit kinds and its rules. Name its feature document in the docstring.
2. Register the module, its routers and file types in that file or in `module_apps.py`.
3. Give it a Settings page under Modules, built from the settings rows.
4. Add API routes under `/api/v1/<module>` with their own scopes in `access_tokens.py`, and MCP tools if an assistant should use it.
5. Add a sidebar entry in `sidebar_apps.py` if it has a page of its own.
6. Add tests, including one that the module's pages answer 404 while it is off.
