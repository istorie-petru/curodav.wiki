# Code style & structure

A guide for reading and writing code in this repository — how files are organized, what to name things, and how much to comment. Start with the plain-language tour; the reference tables further down are for when you're actually mid-edit and want a quick answer.

## The shape every feature follows

Every feature in the app — Notes, Habits, Tasks, whatever comes next — is built from the same five pieces, always in the same order. Once you've read one feature end to end, you can read all of them, because they're deliberately not allowed to diverge.

| File | What it does | Think of it as |
|---|---|---|
| `src/db.py` | Talks to SQLite. Plain functions: hand it a connection and some data, it reads or writes rows. | The kitchen — where data is actually stored and fetched. |
| `src/<feature>.py` *(optional)* | Pure calculation, no database, no web. | A calculator on the counter — no fridge access, just math. |
| `src/routers/<feature>.py` | The web layer: takes a browser request, calls into `db.py`, decides what to send back. | The waiter — takes the order, brings back the plate. |
| `src/templates/<feature>.html` | The HTML actually shown, written in Jinja (Python-flavored HTML). | The plate itself. |
| `src/static/<feature>.js` *(optional)* | A small bit of browser JavaScript for drag/drop, live updates. The page still has to work with this off. | Garnish — nice, not required. |

A worked example, Notes (the smallest real feature): a browser requests `/notes`, the router calls a `db.py` function that runs a SQL query and returns a list of plain dicts, the router hands that to the template, and the template loops over the list and prints table rows. Every "list this stuff" page in the app is this same trip — once you can trace it for the shortest feature, you can trace it for anything bigger, it's just the same shape with more fields.

## Reading a Python file

Things that hold true everywhere, so you can rely on them without re-checking:

- Functions in `db.py` always take a database connection as their first argument. A row going in or out is a plain Python dict, never a custom class or an ORM object.
- A write function commits internally — you never need to commit manually after calling one.
- Every synced row (task, event, contact...) has a `uid`, always a string, never an auto-increment integer.
- In a router file: a page load renders a template with a dict of everything the template is allowed to see; a form submission always redirects to a fresh page load afterward, never re-renders itself directly. This is a hard rule, not a convention — it's what stops "hit refresh, it submits again."

If you're only fixing a bug, you'll spend nearly all your time in one function in one router file, maybe one function in `db.py`. You rarely need to understand a whole file.

## Reading a template

Jinja2: `{{ }}` prints a value, `{% %}` runs logic. A full-page template extends the shared page shell and fills in a content block; you'll rarely need to touch the shell itself. A filename starting with `_` is a partial — a reusable fragment included by other templates, not a page on its own. Colors and spacing come from CSS variables, never a literal hex code, so light and dark mode both stay correct automatically.

## Naming things

| Type | Rule | Example |
|---|---|---|
| Python module | `snake_case`, a noun naming what it *contains* | `db.py`, `derived_state.py` |
| Router module | `snake_case`, matches the URL prefix it owns | `routers/habits.py` → `/habits` |
| Template, full page | `snake_case.html` | `task_detail.html` |
| Template, partial | leading `_`, describes its content | `_task_row.html` |
| Python function | starts with a verb that says what happens | `get_note`, `list_notes`, `create_task`, `delete_note` |
| "Private, don't import elsewhere" | leading underscore | `_apply_status_filter` |
| Boolean variable | reads as a question | `is_project`, `has_conflict` — never a bare adjective |
| Python class | `PascalCase`, a noun for a real external thing (rarely used — this app prefers plain dicts) | `CalDavBridge` |

A filename should answer "what lives here" without opening the file. If you can't name a new file in five seconds, that usually means the code inside doesn't have a single clear purpose yet — settle the purpose first, then the name follows.

A string or number that's used more than twice becomes a named constant near the top of the module that owns it, rather than a repeated literal — a typo in a raw string fails silently (wrong filter, no error); a typo in a constant name fails loudly the moment you run it.

## Comments — write the current reason, not the history

This is the single biggest thing to get right in this codebase, because it's the thing that goes wrong most easily. A comment should describe the **current invariant or reason**, in the present tense, as if explaining it for the first time — not a diary entry about how the code got this way over several past sessions. If you're tempted to write "same pattern as X" or "unlike the old version, which did Y," that belongs in the commit message, not stacked into the code forever.

```python
# Avoid -- narrates history instead of stating the current rule:
# Same defensive-coercion pattern as start_at below -- target_per_day
# is a new Form field too, so any pre-existing direct caller that
# doesn't pass it gets the literal Form(...) marker object, not a
# real string.
if not isinstance(target_per_day, str):
    target_per_day = "1"

# Prefer -- states the current rule, nothing more:
# A caller that skips this Form field gets FastAPI's raw default
# marker, not a string -- coerce it before using it.
if not isinstance(target_per_day, str):
    target_per_day = "1"
```

When you're editing a function that already has a long historical comment above it, prune it down to the current reasoning as part of your edit — don't add a third paragraph on top of the first two.

This doesn't mean writing fewer comments overall. A project edited across many separate sessions genuinely benefits from more "why" than a codebase one person holds entirely in their head — the failure mode above is narrating *history* inside that habit, not the habit of explaining reasoning itself. Four levels are worth commenting, roughly in order of how often they're needed:

1. **File level, always** — one docstring at the top: what does this file own, and why does it exist as its own file?
2. **Function level, when the name alone isn't enough** — skip it entirely when a function is genuinely self-explanatory. Write one when there's a non-obvious side effect, a subtle edge case a caller must respect, or a "why this approach" that isn't visible from reading the body.
3. **Inline, sparingly, for "why" only** — never to restate what the line already says in plain code.
4. **Class level** — a one-liner is usually enough: what does an instance represent, what does it own?

A rough test before adding any comment: if you deleted it, would a careful reader actually misunderstand the code, or just have to think for a second? Only the first case earns a comment. A function whose comment is longer than the code it explains is a sign either the code should be simplified, or the comment has drifted into narrating history instead of stating the current reason.

## Tests

- A test protects one behavior and says what and why in its name; files are named by feature, never by phase or date.
- Never assert on the text of CSS, template or script source. Check rendered output, stored data or a command's result. Rules about the code itself (no bare form controls, every modal uses the shared footer, the manifest's icons exist) are core tests in `tests/core/`, which run first.
- "Today" comes from `src/clock.py`, not `date.today()`; tests pin it with the `frozen_today` fixture.
- Deleting a feature deletes its tests in the same change.

## A few habits worth keeping

- **A function does one job.** If you can't summarize what it does in one sentence without using "and," it's probably two functions.
- **Guard clauses over nesting.** Return or raise early on the invalid case instead of wrapping the valid case in an `if`. Three levels of nested `if` is a practical ceiling.
- **Prefer boring code.** No ORM, no JS build step, no templating abstraction beyond what Jinja already gives you. The easiest code to read is the code with the fewest new concepts in it.
- **Treat a large file as a signal, not an emergency.** A file that's grown past a few thousand lines because every feature added its own functions to it is a real smell — but splitting it is real, cross-cutting work with its own risk. Do it as its own deliberate, tested change the next time you're already in there for unrelated work and it's genuinely getting in your way, not as a drive-by side effect of an unrelated fix.

## Making a small, safe edit

1. Find the feature's files. The [Feature Map](Feature-Map) lists them, or you can open the router file that matches the URL prefix you saw in the browser.
2. Read the router function the URL maps to. Trace what it calls in `db.py` and which template it renders.
3. Make the smallest change that fixes the thing. Don't restructure files while fixing a bug — separate concerns are easier to undo if something's wrong.
4. If you changed behavior, add or update a test in the matching `tests/test_<feature>.py` file. Copy the shape of an existing test in the same file.
5. Run the whole suite before you trust the change — a red test elsewhere in the suite often means a shared dependency broke, even if you didn't touch it directly:
   ```bash
   cd webapp && PYTHONPATH=src uv run python -m pytest -q
   ```
6. Commit with a message that says what changed and why, in the same spirit as the in-code comments above.
