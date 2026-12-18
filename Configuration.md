# Configuration

Curodav reads its configuration from environment variables at startup ([`webapp/src/config.py`](https://github.com/istorie-petru/curodav/blob/main/webapp/src/config.py)). Most settings, though, are made in the app, under Settings, and kept in the database. Where to set the variables depends on the install path:

- curodav-ctl: `/srv/curodav/shared/.env`. Edit it, then run `sudo curodav-ctl restart core`.
- Docker: `services.app.environment` in `docker-compose.yml`, then `docker compose up -d`.
- A local run: export them in your shell before `./run.sh`.

A change takes effect only after a restart.

## Names

Every variable has two names. `CURODAV_DB_PATH` and `CC_DB_PATH` mean the same, and the `CURODAV_` name wins when both are set. The tables below use the short `CC_` names, which older installs already have in their files.

## Where things are kept

| Variable | Default | What it does |
|---|---|---|
| `CC_DB_PATH` | `~/.curodav/curodav.sqlite` | The database: records and the index of your files |
| `CC_FILES_DIR` | `files/` next to the database | The file tree with your volumes |
| `CC_BACKUP_DIR` | `backups/` next to the database | Where backups are written |
| `CC_PHOTO_CACHE_DIR` | `photo_cache/` next to the database | Resized contact photos. Safe to delete |
| `CC_ACCOUNTS_FILE` | `accounts.kdbx` next to the database | The password vault |
| `CC_SERVICES_FILE` | `services.toml` next to the database | Where module workers find outside services |
| `CC_MUSIC_DIR` | unset | On a local build only, links the Music folder to a folder you already have |

On a curodav-ctl server the database is `/srv/curodav/shared/data/cache.sqlite`, and the rest sits beside it.

## Login and deployment

| Variable | Default | What it does |
|---|---|---|
| `CC_DEPLOY_MODE` | `local` | `production` forces the one-time setup page until an account exists. Both install paths set it |
| `CC_HOST` | see below | The address the app listens on. A local run without a login listens on 127.0.0.1 only; otherwise all addresses |
| `CC_AUTH_USERNAME`, `CC_AUTH_PASSWORD` | unset | A login set in the configuration instead of the setup page. Stored in plain text, so the setup page is better |
| `CC_AUTH_SECRET` | made once and stored | The key that signs session cookies. Changing it logs everyone out |
| `CC_SKIP_AUTH` | unset | `1` skips the login for one local run, on the loopback address only. `./run.sh skipauth` sets it |
| `CC_ENV_FILE` | unset | Set by the curodav-ctl service so Settings can write account changes back to `.env`. Do not set it yourself |

## Features

| Variable | Default | What it does |
|---|---|---|
| `CC_MODULES` | unset | Modules forced on, for example `notebook,library,finance,academic,teaching,captures,accounts,texign`. Otherwise Settings, Modules decides |
| `CC_MAX_UPLOAD_MB` | a quarter of the free disk, between 512 and 4,096 | The largest single upload |
| `CC_OCR_LANGS` | `eng` | Tesseract language codes for scanned PDFs, joined with `+`. `curodav-ctl ocr install` sets it |
| `CC_PIPER_URL` | unset | Where the Piper voice service listens, such as `http://127.0.0.1:5150`. Unset means espeak-ng. `curodav-ctl voice install` sets it |
| `CC_TEXIGN_DIR` | unset | Where Texign is installed, when it is not where `curodav-ctl texign install` puts it |
| `CC_ATLAS_PYTHON`, `CC_ATLAS_DATA` | unset | Atlas's own Python and its map data folder. `curodav-ctl atlas install` sets them |
| `CC_PUSH_CONTACT` | built in | A `mailto:` or `https://` contact sent to browser push services. A value set in Settings wins |
| `CC_SYNCTHING_BIN` | `syncthing` on the path | The Syncthing program Curodav runs |
| `CC_SYNCTHING_PORT`, `CC_SYNCTHING_GUI_PORT` | `22000`, `8385` | Syncthing's sync port and its control port, which answers on the loopback address only |

Variables of 5.4.0 that are no longer read: `CC_RADICALE_URL`, `CC_RADICALE_USER`, `CC_RADICALE_PASSWORD`, `CC_RADICALE_PUBLIC_URL`, `CC_SYNC_INTERVAL` and the three `CC_*_COLLECTION` names. They can stay in an old `.env`; they are ignored.

## Login

Curodav has one user account, with no roles and no sharing.

| Situation | What happens |
|---|---|
| `CC_DEPLOY_MODE=production` and no account yet | Every page leads to the setup page, where you make the account. The password is stored hashed |
| An account exists | Every page and API route needs a login |
| A local run with no account | The app is open, and listens on 127.0.0.1 only |

- Each web app (Sound, Pineart, Captures) on its own host name signs in on its own, with the same user name and password.
- Sessions last 30 days. After 5 failed logins from one address within 15 minutes, that address must wait for the window to pass.
- Always reachable without a login: `/login`, `/health`, `/static/…` and a published list's public link under `/public/…`.
- The app sends standard security headers and checks the origin of every request that changes something.

## Exposing it safely

The app has no TLS of its own, so anything between your browser and the server could read the traffic, including the login cookie. The phone apps accept plain HTTP only at a home network or Tailscale address. Choose one:

1. Keep it private on your LAN or [Tailscale](https://tailscale.com/). Tailscale gives the server a private address that only your own devices reach, with HTTPS from Tailscale itself.
2. Use a public domain with HTTPS. On curodav-ctl, `sudo curodav-ctl network setup` sets up a Cloudflare Tunnel (or your own proxy with `--proxy=manual`) and a firewall. On Docker, put a TLS reverse proxy in front of the app's port.

Do not forward port 8000 straight to the internet. To report a vulnerability, see [`SECURITY.md`](https://github.com/istorie-petru/curodav/blob/main/SECURITY.md).
