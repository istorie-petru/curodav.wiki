# Deploying with curodav-ctl

[`scripts/curodav-ctl`](https://github.com/istorie-petru/curodav/blob/main/scripts/curodav-ctl) installs Curodav as a systemd service on **Debian 13** and looks after each part of the server on its own: the app (install, update, rollback, removal), the network side, the web apps' host names, Radicale and the extras. This is the recommended path.

## What you need

- A Debian 13 machine (bare metal, VM or LXC) where you have `sudo`, and SSH access to it.
- A plan for reaching it afterward: your LAN, [Tailscale](https://tailscale.com/) (recommended), or a public domain. See [Configuration → Exposing it safely](Configuration#exposing-it-safely).
- To reach it from outside: a domain whose DNS is managed by Cloudflare, or your own reverse proxy. See [Reaching it from outside](#reaching-it-from-outside-network-setup) below.

## Install

```bash
git clone https://github.com/istorie-petru/curodav.git /tmp/bootstrap
sudo /tmp/bootstrap/scripts/curodav-ctl install
rm -rf /tmp/bootstrap
```

You run the script from a clone because it records that clone's remote URL as the repository future updates pull from. To deploy from a fork, override it: `sudo CURODAV_REPO_URL=<url> -E /tmp/bootstrap/scripts/curodav-ctl install`.

`install` does the following, in order:

1. Copies itself to `/usr/local/bin/curodav-ctl` (its parts to `/usr/local/lib/curodav/ctl`), so later commands work from anywhere.
2. Creates a `curodav` system user and the `/srv/curodav` layout (shown below).
3. Installs `uv` if it's missing.
4. Writes `/srv/curodav/shared/.env`, the one config file. It sets the database, and backup paths, a random `CC_AUTH_SECRET` and `CC_DEPLOY_MODE=production`, and includes the optional settings as commented-out examples. If the file already exists, it's left untouched.
5. Writes and enables `curodav.service`.
6. Builds and starts the first release, the same way `update` does.
7. **Asks for an admin username.** You can leave it blank to create the account in the browser instead (recommended, because the password is then stored hashed in the database rather than in plain text in `.env`).
8. Installs the parts named with `--with=`, for example `--with=network,library,voice`.

`install --guided` asks three questions first (who you are, reach it from outside, which extras) and nothing after them.

When it finishes, the app listens on port **8000** on all interfaces. Open `http://<server>:8000`. If you skipped step 7, you'll get a one-time **/setup** page where you choose your username and password.

### The layout on disk

```
/srv/curodav/
  releases/release_<timestamp>/   one full checkout + .venv per deploy (the last 5 are kept)
  current  -> releases/…          the release systemd runs
  previous -> releases/…          what `revert` switches back to
  shared/
    .env                          config (curodav, 0660)
    deploy.env                    the public side: domain, tunnel, web app hosts, Radicale user
    data/cache.sqlite             ALL your data
    data/backups/                 backups created from Settings or the CLI
```

Releases and the installer's own files (`repo_url`, `deploy.env`) belong to root; the app owns its data and `.env`. A rollback or `revert` puts the data back as it was before that update.

## Commands

Every command is `curodav-ctl PART ACTION`. `curodav-ctl help` prints them all and `curodav-ctl list` names the parts: core, network, firewall, apps, radicale, library, ocr, voice and texign. Everything but `status`, `list` and `help` needs `sudo`.

### Everything at once

| Command | What it does |
|---|---|
| `status [PART...]` | One line per part: installed, running, problems. Read-only, works without sudo (sudo shows a little more) |
| `install all` | Every extra: library, ocr, voice and texign |
| `install PART...` | Those parts, for example `install ocr voice` |
| `restart all` or `restart PART...` | Restarts the services of core, voice, radicale and network |
| `remove PART...` | Takes those parts away |
| `remove all` | Every part, then Curodav itself with **all its data**. Asks you to type `yes` first |

### Core: the app itself

| Command | What it does |
|---|---|
| `install [--guided] [--with=PART,PART]` | First install, from a clone (see above) |
| `update [--force]` | Adds missing tools, builds a new release, tries its migrations on a copy of the data, snapshots the data, switches `current`, restarts and health-checks. If the check fails, code and data go back and it exits non-zero. When the latest release is already running, nothing is redeployed unless `--force` |
| `update --dry-run` | Says what an update would do and tries the migrations on a copy; deploys nothing |
| `revert [--yes] [--keep-data]` | Switches `current` back to `previous` and restores the data from before that update, so it asks first. There is no redo |
| `self-update` | Refreshes only `curodav-ctl` and `curodav-update`; the app is not touched |
| `logs PART [-f]` | The last 200 lines of a part's service log (core, voice, radicale, network); `-f` follows it |
| `login reset` | Asks for the recovery token, a new username and a new password, then restarts the app. See Maintenance & Troubleshooting |
| `login token [--new]` | Prints the recovery token, or replaces it with `--new`. The browser never shows it |
| `adopt` | Reads how the server is set up, also by hand, into `deploy.env`; `update` runs it once by itself (see below) |
| `remove core` | Deletes the service, the user and **all of `/srv/curodav`, including your data**. The book library, Radicale and the network side stay |

`sudo curodav-update` is the short form of `update`: `--dry-run`, `--force`, `--self` and `--revert` work the same.

### The other parts

| Command | What it does |
|---|---|
| `network setup [--domain=HOST] [--proxy=cloudflare\|manual] [--reconfigure]` | Reaching Curodav from outside (see below). A re-run reuses the earlier answers unless `--reconfigure` |
| `network status`, `network remove` | Checks nginx, the tunnel and the public address; or takes the network side away (this network keeps working) |
| `firewall setup`, `firewall status` | ufw with only SSH open. `network setup` runs it too |
| `apps`, `apps add APP HOST`, `apps remove APP` | Sound, Pineart and Captures on host names of their own (see below) |
| `radicale install [--user=NAME]`, `password`, `status`, `remove` | CalDAV/CardDAV for DAVx5 (see below). `remove` keeps the calendars on disk |
| `library install [--path=DIR]`, `status`, `remove` | The book library folder (see below). `remove` keeps the books |
| `ocr install [--langs=eng+ron]`, `status`, `remove` | OCR languages for scanned PDFs (`CC_OCR_LANGS`). `remove` goes back to English only |
| `voice install [--voices=NAME,NAME]`, `status`, `remove` | Piper as a `curodav-piper` service on 127.0.0.1 with the named voices (default `en_US-lessac-medium`), and `CC_PIPER_URL` |
| `texign install [--dry-run] [--source=URL\|BUNDLE] [--ref=REF]`, `status`, `remove` | PDF export through [Texign](https://github.com/istorie-petru/texign): TeX Live, the fonts and Texign itself (several GB); `update` keeps it current. `remove` leaves TeX Live installed and prints the command that removes it |

To change configuration by hand, edit `/srv/curodav/shared/.env` with `sudo nano` and then run `sudo curodav-ctl restart core`. [Configuration](Configuration) lists every variable.

### Older commands

The flag forms of earlier versions are gone. What replaces each:

| Before | Now |
|---|---|
| `install --dav` | `network setup`, then `radicale install` if you use DAVx5 |
| `install --dav --reconfigure` | `network setup --reconfigure`; `radicale password` for a new Radicale password |
| `install --library`, `--ocr`, `--voice`, `--texign` | `library install`, `ocr install`, `voice install`, `texign install` |
| `password-reset`, `token [--new]` | `login reset`, `login token [--new]` |
| `remove` | `remove all` (or `remove core`) |

### Coming from 5.4.0 or older

A server still on an older `curodav-ctl` needs nothing special. `sudo curodav-update` hands over to the new one, which fetches its parts once (if GitHub is out of reach it says so, changes nothing, and `sudo curodav-ctl self-update` finishes the job later). After that first update it runs `adopt` by itself, once:

- it reads how the server is set up, also what was done by hand: the domain and the tunnel that really runs, every host the tunnel routes to Curodav, the web apps' addresses from Settings, Web apps, and the Radicale user;
- it writes that down in `deploy.env`, which is the only thing it changes;
- it prints what it found, what changed in the commands, and `status`.

`sudo curodav-ctl adopt` runs it again at any time. A tunnel route to another service (an SSH host, say) is listed and kept. When `network setup`, `apps add` or `radicale install` rewrite a configuration, the old file is kept first: `/etc/cloudflared/config.yml.bak-*`, `/etc/nginx/curodav-site.bak-*` and `/srv/radicale/config.bak-*`.

## Reaching it from outside (`network setup`)

This makes the app reachable at `https://<your-domain>` through a Cloudflare Tunnel. The server connects out to Cloudflare, so you don't forward any ports or manage certificates. You need a domain whose DNS is managed by Cloudflare.

```bash
sudo curodav-ctl network setup --domain=curodav.example.com
```

It asks for a tunnel name the first time, then:

- **turns on a ufw firewall that leaves only SSH open.** Port 8000 stops being reachable directly, and from then on you open the app at `https://<your-domain>`;
- installs a local nginx on `127.0.0.1:8080` that routes `/radicale/*` to Radicale (once it is installed) and everything else to the app;
- installs `cloudflared` and pauses once to print a Cloudflare login link, which you open in any browser.

If you already run your own reverse proxy or tunnel, use `--proxy=manual`. Everything except Cloudflare is still set up, and you point your proxy at `127.0.0.1:8080` and handle TLS yourself. `curodav-ctl network status` checks each step, up to the public address.

## Web apps on their own names (`apps`)

Sound, Pineart and Captures open at `/sound`, `/pineart` and `/captures` on the main address. Each can have a host name of its own instead:

```bash
sudo curodav-ctl apps add sound sound.example.com
```

This adds the name to the tunnel (with its DNS record), gives the app that address in Curodav so the profile menu links there, and restarts the app. Keep the name one level below your domain; Cloudflare's free certificate covers no deeper. `apps` lists the apps with their addresses and whether each answers; `apps remove sound` takes the name away again (delete the DNS record in Cloudflare yourself). Signing in happens once per host name.

## Calendar apps (`radicale install`)

Curodav Mini syncs contacts and the calendar without Radicale. For DAVx5 or another CalDAV/CardDAV app:

```bash
sudo curodav-ctl radicale install
```

It asks for a Radicale password, installs Radicale on `127.0.0.1:5232`, writes the `CC_RADICALE_*` variables into `.env` and restarts the app. With `network setup` done, phones reach it at `https://<your-domain>/radicale/<user>/`. `radicale password` sets a new password; `radicale remove` stops it and keeps its data in `/srv/radicale`.

Full details, including the exact DAVx5 account fields and rate limiting, are in [`deploy/README.md`](https://github.com/istorie-petru/curodav/blob/main/deploy/README.md).

## The book library (`library install`)

`sudo curodav-ctl library install` makes `/srv/curodav-library` (or the folder given with `--path=`), owned by the app user, and points the app at it with `CC_LIBRARY_PATH`. An empty folder becomes a Calibre library the first time the Library opens; a folder that already holds a Calibre library (a `metadata.db`) is used as it is, so Calibre-Web can share it. The folder sits outside `/srv/curodav`, so `remove` and `revert` never touch the books, and it cannot be under `/home`, which the service is not allowed to read. A folder chosen later in Settings, Library takes the place of this one.

## Automatic deploys from GitHub (optional)

The repository ships two workflows:

- [`deploy.yml`](https://github.com/istorie-petru/curodav/blob/main/.github/workflows/deploy.yml) runs `sudo /usr/local/bin/curodav-ctl update` over SSH on every push to `main`.
- [`rollback.yml`](https://github.com/istorie-petru/curodav/blob/main/.github/workflows/rollback.yml) is a manual button that switches `current` back to `previous`. **It doesn't health-check first**, so use it only to undo a deploy you already know is broken.

To use them on your fork, add three repository secrets: `LXC_IP` (the server address), `LXC_USER` (an SSH user) and `SSH_KEY` (that user's private key). The user needs passwordless `sudo` for `curodav-ctl`. Use a dedicated key with nothing else authorized, and keep the server reachable from GitHub's runners only if you accept that exposure. Without `LXC_IP` both workflows skip with a notice instead of failing, so a fork that does not deploy needs nothing.

## Book tools, OCR and read-aloud voices

`install`, `update` and `library install` also install, on Debian and Ubuntu, the tools the book reader shells out to when they are missing: `calibre` (converting Word, OpenDocument, RTF, text, CBR and CB7 books), `libreoffice-writer` (old `.doc`), `poppler-utils` (PDF search), `ocrmypdf` with English tesseract data, and `espeak-ng` (the basic read-aloud voice). A failed install only prints a warning, so an update never stops on it. `ocr install` adds more OCR languages and `voice install` adds the natural Piper voices; both are safe to re-run. What each one is for, and how to set them up on your own computer, is in [Setting up the Library](Library-Setup).
