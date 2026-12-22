# curodav-ctl commands

Every command is `curodav-ctl PART ACTION`. `curodav-ctl help` prints them all and `curodav-ctl list` names the parts: core, network, firewall, apps, library, ocr, voice, texign and atlas. Everything but `status`, `list` and `help` needs `sudo`. How to install is in [Installing with curodav-ctl](Deploying-with-curodav-ctl).

## Everything at once

| Command | What it does |
|---|---|
| `status [PART...]` | One line per part: installed, running, problems. Read-only and works without sudo; sudo shows a little more |
| `install all` | Every extra: library, ocr, voice and texign |
| `install PART...` | Those parts, for example `install ocr voice` |
| `restart all`, `restart PART...` | Restarts the services of core, voice and network |
| `remove PART...` | Takes those parts away |
| `remove all` | Every part, then Curodav itself with all its data. Asks you to type `yes` first |

## Core: the app itself

| Command | What it does |
|---|---|
| `install [--guided] [--with=PART,PART]` | First install, from a clone |
| `update [--force]` | Adds missing tools, builds a new release, tries its migrations on a copy of the data, snapshots the data, switches `current`, restarts and health-checks. If the check fails, code and data go back and it exits with an error. When the latest release already runs, nothing is redeployed unless `--force` |
| `update --dry-run` | Says what an update would do and tries the migrations on a copy; deploys nothing |
| `revert [--yes] [--keep-data]` | Switches back to `previous` and restores the data from before that update, so it asks first; API tokens and paired phones stay as they are now. There is no redo |
| `self-update` | Refreshes only `curodav-ctl` and `curodav-update`; the app is not touched |
| `logs PART [-f]` | The last 200 lines of a part's service log (core, voice, network); `-f` follows it |
| `login reset` | Asks for the recovery token, a new user name and a new password, then restarts the app |
| `login token [--new]` | Prints the recovery token, or replaces it with `--new`. The browser never shows it |
| `adopt` | Reads how the server is set up, also by hand, into `deploy.env`. `update` runs it once by itself |
| `backup status` | The newest backup, the last restore rehearsal, the second disk and any warning |
| `backup rehearse` | Restores the newest backup into a throw-away copy, checks it and counts it (also weekly by itself) |
| `backup disk MOUNT_POINT` | Copies every backup and its picture files to a second disk too, kept longer than on the data's disk (one a month for two years). `backup disk --off` stops it; `backup copy` copies now |
| `backup restore SNAPSHOT --live` | Puts a snapshot back over the live data: a snapshot of now first, files made since stay, sign-ins and tokens kept |
| `backup now` | Makes a database copy and a differences-only snapshot now and waits for both |
| `backup password` | Shows the password of the backups that keep only differences. They start by themselves |
| `backup setup [--existing]` | Makes or repairs them now, installing restic if it is missing. `--existing` takes over ones made before and asks for their password |
| `backup snapshots` | Lists them, on this disk and on the second one |
| `backup restore SNAPSHOT [--to DIR]` | Puts a snapshot, by id or `latest`, into a new folder; never over the live data |
| `remove core` | Deletes the service, the user and all of `/srv/curodav`, including your data |

`sudo curodav-update` is the short form of `update`, and takes `--dry-run`, `--force`, `--self` and `--revert` the same way.

## The other parts

| Command | What it does |
|---|---|
| `network setup [--domain=HOST] [--proxy=cloudflare\|manual] [--reconfigure]` | Reaching Curodav from outside. A re-run reuses the earlier answers unless `--reconfigure` |
| `network status`, `network remove` | Checks nginx, the tunnel, the public address and its TLS (days the certificate has left, TLS 1.0 and 1.1 refused); or takes the network side away |
| `firewall setup`, `firewall status` | ufw with only SSH open. `network setup` runs it too |
| `apps`, `apps add APP HOST`, `apps remove APP` | Sound, Pineart, Plack and Captures on host names of their own |
| `library install [--path=DIR]`, `status`, `remove` | The Calibre library folder of 5.4.0 and earlier. Since 5.4.1 books live in Plack's own folder in the file tree, so a new server needs nothing here |
| `ocr install [--langs=eng+ron]`, `status`, `remove` | OCR languages for scanned PDFs (`CC_OCR_LANGS`). `remove` goes back to English only |
| `voice install [--voices=NAME,NAME]`, `status`, `remove` | Piper as a `curodav-piper` service on 127.0.0.1 with the named voices (default `en_US-lessac-medium`), and `CC_PIPER_URL` |
| `texign install [--dry-run]`, `status`, `remove` | PDF export: TeX Live and the fonts (several gigabytes), then a test build of the Texign that comes with Curodav. `update` keeps it current. `remove` leaves TeX Live installed and prints the command that removes it |
| `atlas status`, `atlas remove [--yes]` | Atlas moved to [Cphy](https://github.com/istorie-petru/cphy). `remove` takes away what it left (its environment and `.env` lines) and asks before deleting its data in `/srv/curodav-atlas`; `--yes` skips the question. From 6.0.0 `update` removes the environment by itself, never the data. The maps in C: > Maps stay |

## What `deploy.env` holds

`/srv/curodav/shared/deploy.env` (root, 0600) records the public side, so a re-run of `network setup` or `apps add` knows the earlier answers:

| Key | What it is |
|---|---|
| `DOMAIN_APP` | The main address |
| `TUNNEL_NAME`, `PROXY_MODE` | The Cloudflare tunnel, or `manual` for your own proxy |
| `EXTRA_DOMAINS` | Other host names the tunnel routes to Curodav |
| `APP_SOUND`, `APP_PINEART`, `APP_CAPTURES` | The web apps' own host names |

When `network setup` or `apps add` rewrites a configuration, the old file is kept first: `/etc/cloudflared/config.yml.bak-*` and `/etc/nginx/curodav-site.bak-*`. A tunnel route to another service, such as an SSH host, is listed and kept.

## Older commands

The flag forms of 5.4.0 and earlier are gone, with no aliases:

| Before | Now |
|---|---|
| `install --dav` | `network setup` |
| `install --dav --reconfigure` | `network setup --reconfigure` |
| `install --library`, `--ocr`, `--voice`, `--texign` | `library install`, `ocr install`, `voice install`, `texign install` |
| `password-reset`, `token [--new]` | `login reset`, `login token [--new]` |
| `remove` | `remove all`, or `remove core` |
| `radicale install`, `password`, `status`, `remove` | Radicale is retired; these only say so. See [Moving from 5.4.0](Moving-from-5.4.0#radicale-is-retired) |
