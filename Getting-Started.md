# Getting started

This page covers running Curodav on your own computer, to try it or to work on it, and choosing how to install it on a server.

## How the pieces fit together

```
Browser, web apps, phone apps
        │  HTTPS
        ▼
Curodav (FastAPI) ──► SQLite database: records and the index of your files
        │          └► files/: the volumes, the real files
        ├──► module workers (Texign builds, background jobs)
        └──► its own Syncthing ◄──► your computers and phones
```

- Your files are the truth. Notes, books, music, films, pictures and photos are real files in the `files` folder next to the database. The database indexes them and holds the records that are not files: tasks, events, contacts, transactions and tracked titles.
- Back up the database and the `files` folder and you have everything. Settings, Data does both.
- There is no CalDAV server any more. Phones get the calendar and contacts through Curodav Mini.

## Running it on your own computer

You need Python 3.12 or newer and [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/istorie-petru/curodav.git
cd curodav/webapp
./run.sh                 # http://127.0.0.1:8000
```

`run.sh` installs the dependencies with `uv sync` and starts the app. Until you make an account in Settings, a local run has no login, so keep it on your own machine. Your data goes to `~/.curodav/curodav.sqlite`, with the files beside it, unless you set `CURODAV_DB_PATH`.

| Command | What it does |
|---|---|
| `./run.sh` | The app with your own data |
| `./run.sh skipauth` | The same, without a login for this run, on your own machine only. Your account is left as it is |
| `./run.sh preview` | A throwaway copy with its own seeded database in `/tmp`, every module on and no login, on the first free port from 8100. It never touches your data or a running app |

Never expose a `run.sh` instance to a network.

### Sample data

`./run.sh preview` fills its database with realistic sample data the first time. Delete `/tmp/curodav-preview-<port>` to start fresh. To fill a database by hand:

```bash
cd webapp
PYTHONPATH=src uv run python scripts/seed_preview.py /tmp/try/curodav.sqlite
```

### Modules

Modules are switched on in Settings, Modules. To force some on, for a test or a preview, list them in `CURODAV_MODULES`, for example `notebook,library,finance,academic,teaching,captures,accounts,texign`.

### Running the tests

```bash
cd webapp
./check.sh            # the core tests and the tests tied to what you changed, in parallel
./check.sh --full     # the whole suite, about four minutes
```

CI runs the whole suite on every push and pull request.

## Putting it on a server

There are two supported install paths, and both run the same app:

| | [curodav-ctl](Deploying-with-curodav-ctl) | [Docker Compose](Deploying-with-Docker) |
|---|---|---|
| Host | Debian 13 (bare metal, VM or LXC) | Anything with Docker |
| Updates | `sudo curodav-ctl update`: tried on a copy, health-checked, rolled back on failure | `docker compose pull`, then up, with no rollback |
| Reaching it from outside | Cloudflare Tunnel or your own proxy, set up by `network setup` | Up to you |
| Extras (OCR, voices, Texign) | One command each | Built into the image, or added by hand |

If you have no strong preference, use curodav-ctl. Whichever you pick, read [Exposing it safely](Configuration#exposing-it-safely) before the app can be reached from anywhere but your own machine.
