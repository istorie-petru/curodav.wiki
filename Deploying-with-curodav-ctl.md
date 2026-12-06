# Deploying with curodav-ctl

[`scripts/curodav-ctl`](https://github.com/istorie-petru/curodav/blob/main/scripts/curodav-ctl) installs Curodav as a systemd service on **Debian 13** and handles its whole lifecycle: install, update, rollback and removal. This is the recommended path.

## What you need

- A Debian 13 machine (bare metal, VM or LXC) where you have `sudo`, and SSH access to it.
- A plan for reaching it afterward: your LAN, [Tailscale](https://tailscale.com/) (recommended), or a public domain. See [Configuration → Exposing it safely](Configuration#exposing-it-safely).
- For public phone sync only: a domain whose DNS is managed by Cloudflare. See [Adding phone sync](#adding-phone-sync-install---dav) below.

## Install

```bash
git clone https://github.com/istorie-petru/curodav.git /tmp/bootstrap
sudo /tmp/bootstrap/scripts/curodav-ctl install
rm -rf /tmp/bootstrap
```

You run the script from a clone because it records that clone's remote URL as the repository future updates pull from. To deploy from a fork, override it: `sudo CURODAV_REPO_URL=<url> -E /tmp/bootstrap/scripts/curodav-ctl install`.

`install` does the following, in order:

1. Copies itself to `/usr/local/bin/curodav-ctl`, so later commands work from anywhere.
2. Creates a `curodav` system user and the `/srv/curodav` layout (shown below).
3. Installs `uv` if it's missing.
4. Writes `/srv/curodav/shared/.env`, the one config file. It sets the database, and backup paths, a random `CC_AUTH_SECRET` and `CC_DEPLOY_MODE=production`, and includes the optional settings as commented-out examples. If the file already exists, it's left untouched.
5. Writes and enables `curodav.service`.
6. Builds and starts the first release, the same way `update` does.
7. **Asks for an admin username.** You can leave it blank to create the account in the browser instead (recommended, because the password is then stored hashed in the database rather than in plain text in `.env`).
8. **Asks whether to set up public CalDAV/CardDAV now.** Answering "no" is fine, and you can add it later with `install --dav`.

When it finishes, the app listens on port **8000** on all interfaces. Open `http://<server>:8000`. If you skipped step 7, you'll get a one-time **/setup** page where you choose your username and password.

### The layout on disk

```
/srv/curodav/
  releases/release_<timestamp>/   one full checkout + .venv per deploy (the last 5 are kept)
  current  -> releases/…          the release systemd runs
  previous -> releases/…          what `revert` switches back to
  shared/
    .env                          config (curodav, 0660)
    deploy.env                    answers from `install --dav`
    data/cache.sqlite             ALL your data
    data/backups/                 backups created from Settings or the CLI
```

Releases and the installer's own files (`repo_url`, `deploy.env`) belong to root; the app owns its data and `.env`. A rollback or `revert` puts the data back as it was before that update.

## Commands

| Command | What it does | Needs sudo |
|---|---|---|
| `install` | First install (see above) | yes |
| `install --dav [--proxy=cloudflare\|manual] [--reconfigure]` | Adds Radicale and public HTTPS (see below). A re-run reuses your earlier answers unless you pass `--reconfigure` | yes |
| `install --library [--path=DIR]` | Makes the book library folder (default `/srv/curodav-library`) and points the app at it (see below) | yes |
| `install --ocr [--langs=eng+ron]` | Installs ocrmypdf, tesseract and the language packs, and sets `CC_OCR_LANGS`, so scanned PDFs can be made searchable | yes |
| `install --voice [--voices=NAME,NAME]` | Installs Piper as a `curodav-piper` service on 127.0.0.1 with the named read-aloud voices (default `en_US-lessac-medium`) and sets `CC_PIPER_URL` | yes |
| `install --texign [--dry-run]` | PDF export through [Texign](https://github.com/istorie-petru/texign): TeX Live, the fonts and Texign itself (several GB). Where the packages lack the IBM Plex Math font it is downloaded from IBM; `update` then keeps it current | yes |
| `update [--force]` | Adds missing tools, builds a new release, tries its migrations on a copy of the data, snapshots the data, switches `current`, restarts and health-checks. If the check fails, code and data go back and it exits non-zero. When the latest release is already running, nothing is redeployed unless `--force` | yes |
| `update --dry-run` | Says what an update would do and tries the migrations on a copy; deploys nothing | yes |
| `revert [--yes] [--keep-data]` | Switches `current` back to `previous` and restores the data from before that update, so it asks first. There is no redo | yes |
| `status` | Read-only: the release, the services, missing tools, and the CalDAV checks | no |
| `password-reset` | Asks for the recovery token, a new username and a new password, then restarts the app. See Maintenance & Troubleshooting | yes |
| `token [--new]` | Prints the recovery token, or replaces it with `--new`. The browser never shows it | yes |
| `remove` | Deletes the service, the user and **all of `/srv/curodav`, including your data**. Asks you to type `yes` first | yes |

To change configuration, edit `/srv/curodav/shared/.env` with `sudo nano` and then run `sudo systemctl restart curodav`. [Configuration](Configuration) lists every variable.

## Adding phone sync (`install --dav`)

This makes Radicale, and the app itself, reachable at `https://<your-domain>` through a Cloudflare Tunnel. The server connects out to Cloudflare, so you don't forward any ports or manage certificates.

```bash
sudo curodav-ctl install --dav
```

It asks for your domain, a tunnel name, a Radicale username and password, then:

- installs Radicale on `127.0.0.1:5232`, a local nginx on `127.0.0.1:8080` that routes `/radicale/*` to Radicale and everything else to the app, and `cloudflared`;
- pauses once to print a Cloudflare login link, which you open in any browser;
- writes the `CC_RADICALE_*` variables into `.env` and restarts the app;
- **turns on a ufw firewall that leaves only SSH open.** Port 8000 stops being reachable directly, and from then on you open the app at `https://<your-domain>`.

If you already run your own reverse proxy or tunnel, use `--proxy=manual`. Everything except Cloudflare is still set up, and you point your proxy at `127.0.0.1:8080` and handle TLS yourself.

Full details, including the exact DAVx5 account fields, rotating the Radicale password and rate limiting, are in [`deploy/README.md`](https://github.com/istorie-petru/curodav/blob/main/deploy/README.md).

## Adding the book library (`install --library`)

`sudo curodav-ctl install --library` makes `/srv/curodav-library` (or the folder given with `--path=`), owned by the app user, and points the app at it with `CC_LIBRARY_PATH`. An empty folder becomes a Calibre library the first time the Library opens; a folder that already holds a Calibre library (a `metadata.db`) is used as it is, so Calibre-Web can share it. The folder sits outside `/srv/curodav`, so `remove` and `revert` never touch the books, and it cannot be under `/home`, which the service is not allowed to read. A folder chosen later in Settings, Library takes the place of this one.

## Automatic deploys from GitHub (optional)

The repository ships two workflows:

- [`deploy.yml`](https://github.com/istorie-petru/curodav/blob/main/.github/workflows/deploy.yml) runs `sudo /usr/local/bin/curodav-ctl update` over SSH on every push to `main`.
- [`rollback.yml`](https://github.com/istorie-petru/curodav/blob/main/.github/workflows/rollback.yml) is a manual button that switches `current` back to `previous`. **It doesn't health-check first**, so use it only to undo a deploy you already know is broken.

To use them on your fork, add three repository secrets: `LXC_IP` (the server address), `LXC_USER` (an SSH user) and `SSH_KEY` (that user's private key). The user needs passwordless `sudo` for `curodav-ctl`. Use a dedicated key with nothing else authorized, and keep the server reachable from GitHub's runners only if you accept that exposure. Without `LXC_IP` both workflows skip with a notice instead of failing, so a fork that does not deploy needs nothing.

## Book tools, OCR and read-aloud voices

`install`, `update` and `install --library` also install, on Debian and Ubuntu, the tools the book reader shells out to when they are missing: `calibre` (converting Word, OpenDocument, RTF, text, CBR and CB7 books), `libreoffice-writer` (old `.doc`), `poppler-utils` (PDF search), `ocrmypdf` with English tesseract data, and `espeak-ng` (the basic read-aloud voice). A failed install only prints a warning, so an update never stops on it. `install --ocr` adds more OCR languages and `install --voice` adds the natural Piper voices; both are safe to re-run. What each one is for, and how to set them up on your own computer, is in [Setting up the Library](Library-Setup).
