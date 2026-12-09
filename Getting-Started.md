# Getting started

This page covers running Curodav on your own computer, for trying it out or developing, and choosing how to install it on a server.

## How the pieces fit together

```
Browser / installed PWA ──► FastAPI app ──► SQLite (all your data)
                                 │
                                 └──► Radicale (optional) ──► phone calendar / contacts apps
                                      one-way export of Published Lists only
```

- **SQLite is the source of truth.** Every task, event, contact and shelf lives in one database file. Back up that file and you have everything.
- **Radicale is optional.** It's a small CalDAV/CardDAV server, used only to serve **Published Lists**: label-filtered feeds your phone's calendar or contacts app can subscribe to. A background job rebuilds those feeds every `CC_SYNC_INTERVAL` seconds. Changes made on the phone don't come back into the app.
- If Radicale is missing or unreachable, the app still works normally. Only Published List feeds stop updating.

## Running it on your own computer

You need Python 3.12+ and [uv](https://docs.astral.sh/uv/getting-started/installation/).

```bash
git clone https://github.com/istorie-petru/curodav.git
cd curodav/webapp
./run.sh                 # -> http://127.0.0.1:8000
```

`run.sh` installs the dependencies (`uv sync`), starts a throwaway Radicale on `127.0.0.1:5232` with the dev credentials `devuser`/`devpass`, then starts the app. `Ctrl+C` stops both. There's no login in this mode (see [Configuration → Login](Configuration#login)). Your data goes to `~/.command_center_web/cache.sqlite` unless you set `CC_DB_PATH`.

> These dev defaults exist only for localhost. Never expose a `run.sh` instance to a network.

### Running the two pieces separately

This is useful when you're restarting the app a lot and don't want Radicale to restart every time. Run both from `webapp/`:

```bash
# terminal 1: Radicale (run ./run.sh once first so .dev/radicale/users exists)
uv run python -m radicale --config .dev/radicale/config \
  --storage-filesystem_folder=.dev/radicale/collections \
  --auth-htpasswd_filename=.dev/radicale/users

# terminal 2: the app
uv run python -m src.main
```

The app falls back to the same dev Radicale address and credentials when no `CC_RADICALE_*` variables are set.

### A database with sample data

This fills a separate throwaway database with realistic data, which is handy for screenshots or checking UI changes:

```bash
cd webapp
../.venv/bin/python scripts/seed_preview.py            # writes /tmp/curodav-preview/cache.sqlite
CC_DB_PATH=/tmp/curodav-preview/cache.sqlite PYTHONPATH=src ../.venv/bin/python -m src.main
```

### Running the tests

```bash
cd webapp
PYTHONPATH=src uv run python -m pytest -q
```

This is the same command CI runs on every push and pull request. A change isn't done until the whole suite passes.

## Putting it on a server

There are two supported install paths, and both run the same app:

| | [curodav-ctl (systemd)](Deploying-with-curodav-ctl) | [Docker Compose](Deploying-with-Docker) |
|---|---|---|
| Host | Debian 13 (bare metal, VM or LXC) | Anything with Docker |
| Updates | `curodav-ctl update`: a fresh release, health-checked, with an automatic rollback | `git pull` + rebuild in place, no rollback |
| Radicale | Optional, installed with `radicale install` | Included as a second container |
| Public HTTPS / phone sync from anywhere | Automated through Cloudflare Tunnel, or your own proxy | Up to you |
| Deploy on every push to `main` (GitHub Actions) | Yes | No |

If you have no strong preference, use **curodav-ctl**. Whichever you pick, read [Configuration → Exposing it safely](Configuration#exposing-it-safely) before the app is reachable from anywhere other than your own machine.
