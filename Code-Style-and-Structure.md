# Code style

How files are organised in `webapp/`, what to name things, how much to comment and how to make a safe change. The rules behind this page are in [Architecture](Architecture).

## The shape every feature follows

| File | What it does |
|---|---|
| `src/db/` or the module's own tables | Talks to SQLite. Plain functions: give one a connection and data, it reads or writes rows |
| `src/<feature>.py` | The rules of the feature. Pure where it can be, so a test reaches it without a request |
| `src/routers/<feature>.py` | The web layer: takes the request, calls the feature, renders or answers |
| `src/templates/<feature>.html` | The HTML, in Jinja. A name starting with `_` is a partial |
| `src/static/<feature>.js` | Behaviour on top of the page, in plain JavaScript |

A page load renders a template with a dict of what it may show. A change answers with the affected region's HTML or a small JSON status, and a plain form post redirects to a fresh page, never re-rendering itself.

## Things that hold everywhere

- Functions in `db/` take the connection first, commit themselves, and pass plain dicts in and out, never an ORM object.
- Every record has a string `uid`.
- A router never runs SQL and never reads the clock. "Today" comes from `clock.py`.
- Logging goes through `log.py`; nothing calls `print`. A secret is never logged.
- A failed check answers with `{field, message}`, and the page shows it as a toast.

## Naming

| Kind | Rule | Example |
|---|---|---|
| Python module | `snake_case`, a noun for what it holds | `notes_files.py` |
| Router module | Named after the address it owns | `routers/feeds_page.py` for `/feeds` |
| Template | `snake_case.html`; a partial starts with `_` | `_explorer_info.html` |
| Function | Starts with a verb | `list_contacts`, `save_note` |
| Private helper | A leading underscore | `_entries` |
| Yes-or-no value | Reads as a question | `is_managed`, `has_file` |

A file name answers "what lives here" without opening the file. A string or number used more than twice becomes a named constant near the top of its module.

## Comments

Comments state the current reason, in the present tense, never the history.

1. Every file starts with a docstring that says what it owns and names its feature document, such as `Feature document: curodav-notes/documentation/features/notes-as-files.md`.
2. A function gets a docstring when its name is not enough: a side effect, an edge case a caller must respect, a reason for the approach.
3. An inline comment appears only where a careful reader would otherwise misunderstand the line.

No dates, no "same as X", no "unlike the old version". The reasoning and the history belong in the feature document. When you touch a function with a long historical comment, move the reasoning into the feature document and cut the comment down.

## File size

A module is split when it reaches 1,500 to 2,200 lines, by the change already working in it. Above 2,200 lines a core test fails.

## Tests

- A test protects one behaviour and says what and why in its name. Files are named by feature.
- Tests call the function or the router directly with seeded data and check the stored result or the rendered output. They never assert on the text of a CSS, template or script file.
- Rules about the code itself live in `tests/core/`, which run first: no SQL in routers, no clock outside `clock.py`, every route behind the login, the modal and input rules, accent readability.
- A bug fix comes with a test that fails before the fix.
- Deleting a feature deletes its tests in the same change.

## Making a small, safe change

1. Find the files in the [Feature map](Feature-Map), or open the router that matches the address in the browser.
2. Read the router function, then what it calls.
3. Make the smallest change that fixes the problem. Do not restructure while fixing a bug.
4. Add or change a test in the matching `tests/test_<feature>_*.py`.
5. Run the checks from `webapp/`:
   ```bash
   ./check.sh           # the core tests and the tests tied to what you changed
   ./check.sh --full    # everything, before a release
   ```
6. If you changed a script that is bundled, run `python scripts/build_static_bundle.py`; a core test fails when a bundle is stale.
7. Look at the change in `./run.sh preview`, which never touches your own data.
8. Commit with a message that says what changed, in plain words.
