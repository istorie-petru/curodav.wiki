# Getting started

Two very different questions hide behind "getting started": trying the app on your own machine, and putting it on a server so your phone can reach it. This page covers both, simply. For the full deploy walkthrough (every flag, every troubleshooting step), see [`deploy/README.md`](deploy/README.md) in the repository — this page is the map, that file is the terrain.

## Running it on your own computer

You need [uv](https://docs.astral.sh/uv/) installed (it manages the Python environment for you). Then:

```bash
cd webapp
./run.sh
```

That one script installs dependencies, starts a throwaway local Radicale (CalDAV/CardDAV) server for sync testing, and starts the app at `http://127.0.0.1:8000`. Press Ctrl+C to stop everything.

If you'd rather run the two pieces separately (useful if you're iterating on one without restarting the other):

```bash
# terminal 1: Radicale
uv run python -m radicale --config .dev/radicale/config \
  --storage-filesystem_folder=.dev/radicale/collections \
  --auth-htpasswd_filename=.dev/radicale/users

# terminal 2: the app
export CC_RADICALE_URL="http://127.0.0.1:5232/devuser/"
export CC_RADICALE_USER="devuser"
export CC_RADICALE_PASSWORD="devpass"
uv run python -m src.main
```

### How it fits together

Radicale is the source of truth for anything that syncs to your phone; the app's SQLite database is a disposable, rebuildable cache in front of it. Reads hit the cache; writes go to Radicale first, then update the cache. A background thread periodically re-pulls from Radicale to pick up changes made by other CalDAV/CardDAV clients.

```
Browser -- HTML forms --> FastAPI --> SQLite cache (reads)
                              |
                              +--> Radicale (writes, + periodic background pull)
```

The app works even if Radicale is unreachable — it just runs standalone until Radicale comes back.

### Configuration

The defaults above are for local development. For a real install, these environment variables control everything:

| Variable | Default | What it does |
|---|---|---|
| `CC_RADICALE_URL` | `http://127.0.0.1:5232/devuser/` | Where Radicale lives |
| `CC_RADICALE_USER` / `CC_RADICALE_PASSWORD` | `devuser` / `devpass` | Radicale credentials |
| `CC_DB_PATH` | `~/.command_center_web/cache.sqlite` | Where the local database lives |
| `CC_BACKUP_DIR` | next to the database | Where Settings > Data & Maintenance puts backups |
| `CC_FLAIRS_DIR` | next to the database | Where your own [flair photos](Flairs) go |
| `CC_SYNC_INTERVAL` | `60` seconds | How often the background pull from Radicale runs |
| `CC_AUTH_USERNAME` / `CC_AUTH_PASSWORD` | *(unset)* | Set both to turn on [login](Features-Authentication) |
| `CC_AUTH_SECRET` | auto-generated | Session cookie signing key |

### Known limits, for honesty

- **No login by default** on a plain local run — see [Authentication](Features-Authentication) for when it's required and when it's optional.
- **Full-refresh sync, not delta sync.** Every background pull re-lists everything from Radicale. Fine at personal-scale data; CalDAV's real delta-sync mechanism would be the upgrade if this ever gets slow.

## Putting it on a server

The supported path is a native systemd service, installed and managed by [`scripts/curodav-ctl`](scripts/curodav-ctl). There's no Docker path — one well-tested installer beats two half-tested ones.

The short version:

```bash
sudo scripts/curodav-ctl install
```

This bootstraps a fresh host: installs dependencies, sets up the systemd service, and gets the app running. `curodav-ctl update` deploys the latest `main` with an atomic swap and automatic rollback if the new version fails its health check; `curodav-ctl revert` rolls back manually; `curodav-ctl remove` tears everything down.

Read this before exposing anything to the internet: **the app has no authentication of its own unless you turn it on** (see [Authentication](Features-Authentication)). Run it on a trusted network (like Tailscale) or put it behind something that authenticates, before it's reachable from anywhere else.

### Letting your phone sync to it

If you want your phone's calendar/contacts/tasks apps to sync against this over the open internet (not just on your home network), that's a separate, optional step: a Cloudflare Tunnel in front of Radicale, with real password auth, so a DAVx5 (or similar) client on your phone can reach it securely. `curodav-ctl install --dav` automates essentially all of it — installing `cloudflared`, creating the tunnel, routing DNS, setting real credentials.

That whole flow — prerequisites, what to expect, troubleshooting, bringing your own reverse proxy instead of Cloudflare — is documented in full in [`deploy/README.md`](deploy/README.md). Come back to this page any time you need the short version; go there for the actual steps.

### Updating and rolling back

```bash
sudo curodav-ctl update    # deploy latest main, atomic swap, auto-rollback on failure
sudo curodav-ctl revert    # manually swap back to the previous release
sudo curodav-ctl status    # check what's actually running and whether it's healthy
```
