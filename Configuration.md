# Configuration

All configuration comes from environment variables, which [`webapp/src/config.py`](https://github.com/istorie-petru/curodav/blob/main/webapp/src/config.py) reads at startup. Where you set them depends on the install path:

- **curodav-ctl:** `/srv/curodav/shared/.env`. Edit it, then run `sudo systemctl restart curodav`.
- **Docker:** `services.app.environment` in `docker-compose.yml`, or `deploy/docker/.env` for the values the compose file already reads from there. Then run `docker compose up -d`.
- **Local run:** export the variables in your shell before `./run.sh`.

A change takes effect only after a restart.

## Variables

| Variable | Default | What it does |
|---|---|---|
| `CC_DB_PATH` | `~/.command_center_web/cache.sqlite` | The SQLite database, which holds **all** your data |
| `CC_BACKUP_DIR` | `backups/` next to the database | Where Settings → Data & Maintenance and the backup CLI write backups |
| `CC_FLAIRS_DIR` | `flairs/` next to the database | Your own [flair photos](Flairs) |
| `CC_PHOTO_CACHE_DIR` | `photo_cache/` next to the database | A cache of resized contact photos. It's safe to delete |
| `CC_DEPLOY_MODE` | `local` | Set to `production` to force the one-time /setup page until an account exists (see [Login](#login)). Both install paths set it for you |
| `CC_AUTH_USERNAME` / `CC_AUTH_PASSWORD` | unset | Optional: a login account defined in config instead of through /setup. Stored in plain text |
| `CC_AUTH_SECRET` | generated once, stored in the database | The key that signs session cookies. Changing it logs everyone out |
| `CC_RADICALE_URL` | `http://127.0.0.1:5232/devuser/` | Where the app reaches Radicale. **Keep it a loopback/internal address**, even on a public deploy |
| `CC_RADICALE_USER` / `CC_RADICALE_PASSWORD` | `devuser` / `devpass` | Radicale credentials. The defaults are for local development only |
| `CC_RADICALE_PUBLIC_URL` | unset | The public Radicale address shown on the Published Lists page, e.g. `https://app.example.com/radicale/curodav/`. It's only displayed, never used for the app's own sync |
| `CC_CALENDAR_COLLECTION` / `CC_TASKS_COLLECTION` / `CC_CONTACTS_COLLECTION` | `calendar` / `tasks` / `contacts` | Radicale collection names |
| `CC_SYNC_INTERVAL` | `60` | Seconds between rebuilds of Published List feeds in Radicale |
| `CC_PUSH_CONTACT` | built-in default | A `mailto:` or `https://` contact sent to browser push services. A value set in Settings takes precedence |
| `CC_LIBRARY_PATH` | unset | The book library folder, used when none is chosen in Settings, Library. `curodav-ctl install --library` sets it. See [Setting up the Library](Library-Setup) |
| `CC_OCR_LANGS` | `eng` | Tesseract language codes, joined with `+`, used to make scanned PDFs searchable. `curodav-ctl install --ocr --langs=eng+ron` sets it |
| `CC_PIPER_URL` | unset | Where the Piper read-aloud service listens (`http://127.0.0.1:5150`). Unset means espeak-ng. `curodav-ctl install --voice` sets it |
| `CC_ENV_FILE` | unset | Set by the curodav-ctl systemd unit so Settings can write account changes back to `.env`. Don't set it yourself |

If you don't set the Radicale variables, you can also enter a Radicale connection on the /setup page or in Settings. It's saved in the database and takes effect after a restart. Environment variables always take precedence over values saved there.

## Login

Curodav has exactly one user account, and there are no roles or sharing.

| Situation | Behavior |
|---|---|
| `CC_DEPLOY_MODE=production` (both install paths) with no account yet | Every page redirects to **/setup**, where you create the account. The password is stored hashed (PBKDF2) in the database |
| An account exists (from /setup, Settings, or `CC_AUTH_USERNAME`+`CC_AUTH_PASSWORD`) | Every page and API route requires login |
| `CC_DEPLOY_MODE=local` (local runs) with no account | The app is **open to anyone who can reach it**, and a warning is logged at startup |

Some details worth knowing:

- If both the env-var pair and a database account exist, either one logs you in.
- You can change the password in **Settings → General → Account**.
- Sessions last 30 days. After **5 failed logins from one IP within 15 minutes**, that IP is blocked from logging in until the window passes. There's no CAPTCHA and no permanent lockout.
- These paths are always reachable without logging in: `/login`, `/health`, `/static/…`, and a Published List's public link under `/public/…`, which is public on purpose.
- The app sends standard security headers and checks the Origin/Referer of state-changing requests (CSRF protection).

## Exposing it safely

The app has **no TLS of its own**, so anything between your browser and the server can read the traffic, including the login cookie. Choose one of these:

1. **Keep it private, using your LAN or [Tailscale](https://tailscale.com/) (recommended).** Tailscale gives the server a private address that only your own devices can reach. You don't need a domain or a certificate, and nothing is exposed to the internet.
2. **Use a public domain with HTTPS.** On curodav-ctl, `sudo curodav-ctl install --dav` sets up Cloudflare Tunnel (or your own proxy with `--proxy=manual`) and a firewall. On Docker, put a TLS reverse proxy in front of `APP_PORT`.

Don't forward port 8000 straight to the internet. For how to report vulnerabilities, see [`SECURITY.md`](https://github.com/istorie-petru/curodav/blob/main/SECURITY.md).
