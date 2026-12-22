# Updating, backups and problems

The paths below are the curodav-ctl defaults. On Docker the same files live in the `app_data` volume, under `/data`.

## Updating

| Install | Command | If it goes wrong |
|---|---|---|
| curodav-ctl | `sudo curodav-ctl update` | It rolls back by itself when the health check fails. If the app starts but misbehaves, `sudo curodav-ctl revert` |
| Docker | `docker compose pull && docker compose up -d` in `deploy/docker` | Pin the release before in `CURODAV_TAG` and run `docker compose up -d` |

### Trying the next release first

A curodav-ctl server can leave its release for a while and try the next release's candidate (the `preview` branch) on its real data, before that release is published:

```bash
sudo curodav-update --preview --dry-run   # what it would do; deploys nothing
sudo curodav-update --preview             # run it (again for a newer candidate)
sudo curodav-update --back                # back to the release
```

Going back always puts the data back as it was when the preview started, so anything saved during the preview is lost; a copy of it is kept in `backups/preview-data-*.sqlite`. `--back --restore-notes` also puts the notes back as they were. Photos, music and other files are never touched. The phone apps may misbehave during a preview. While one runs, `update` and `revert` refuse until you go back.

Read [`CHANGELOG.md`](https://github.com/istorie-petru/curodav/blob/main/CHANGELOG.md) before updating across several versions. Coming from 5.4.0 or older, read [Moving from 5.4.0](Moving-from-5.4.0) first.

## Backups

Your data is in two places: the database (`cache.sqlite`) and the file tree (`files/`) beside it. The database holds the records, the index of your files and the text and versions of your notes. The file tree holds the books, articles, music, films, pictures and photos themselves. Back up both; the differences-only backups below do.

### The database

Curodav copies the database by itself at 10:00 and 18:00 and at every start when something changed. It keeps all of the last two days, then one a day for two weeks, one a week for two months and one a month for a year. When the copies take more than a tenth of the disk, or less than 5 GB is free, the oldest go first and the bell says so. Settings, Storage shows what takes the room on the disk. The copies are kept in `backups/snapshots`. A copy missed while the server was off is made when it comes back.

Settings, Backups restores the whole database from a copy, or only one note or one discipline, with an Undo. Before a whole restore, Curodav keeps a copy of the data as it is. The same page makes a backup by hand. Settings, Data checks the database's integrity and exports a full JSON backup, ICS, CSV and VCF files to take elsewhere; Settings, Storage shows what takes room.

Each copy is checked before it is kept. Once a week Curodav also rehearses a restore: it restores the newest copy into a throw-away folder, checks it whole, starts it on this version and counts what it holds. The Restore check row on Settings, Backups shows the last result, with Rehearse now. When the newest copy is older than a day, a rehearsal fails, or the second disk has no recent copy, the bell says so once a day.

A copy on the same disk as the data is lost with that disk. On a curodav-ctl server, mount a second disk (in `/etc/fstab` with `nofail`), then:

```bash
sudo curodav-ctl backup disk /mnt/backupdisk   # copies every backup and the picture files there, kept longer (one a month for two years)
sudo curodav-ctl backup status                 # newest backup, last rehearsal, second disk, warnings
sudo curodav-ctl backup rehearse               # restore the newest backup into a throw-away copy now
```

Curodav writes to the disk only while its `curodav-backups` folder and marker are there, so an unmounted disk never fills the system disk.

Restoring the database, or `curodav-ctl revert`, keeps the API tokens and paired phones of today: one you revoked since stays revoked, a phone you paired since keeps working.

### Backups that keep only differences

Curodav also keeps snapshots of the whole data folder with [restic](https://restic.net). Each one is complete to restore, but only what changed since the one before is stored, encrypted. They start by themselves: installing or updating brings restic, and the first backup makes the password and the store.

One disk is enough. It protects against mistakes and damaged data, not against the disk failing; a second disk or a copy elsewhere does that.

| Setup | What the snapshots hold |
|---|---|
| One disk | Everything in `backups/restic`. Books, music, films, pictures and photos only while a tenth of the disk (at least 5 GB) stays free; otherwise they are left out and Settings, Backups says so |
| With a second disk | Everything in `curodav-backups/restic` on that disk; the data's own disk keeps the same without books, music, films, pictures and photos |

Write the password down and keep it off the server, because the snapshots open only with it. Settings, Backups, Backup password shows it after you type your account's password. The bell reminds you once a week until you press I wrote it down. On the server:

```bash
sudo curodav-ctl backup now                         # a copy and a snapshot now
sudo curodav-ctl backup password                    # shows the password
sudo curodav-ctl backup snapshots                   # the snapshots there are, with their ids
sudo curodav-ctl backup restore latest --to /mnt/big/curodav-back   # one snapshot into a new folder
```

A snapshot is made after each scheduled backup. Old ones go by the same rule as the database copies, and once a week Curodav restores the newest database into a throw-away copy and reads part of the stored data back. Problems reach the bell. The first snapshot copies everything and can take hours; Curodav works meanwhile. An empty `CC_RESTIC_BIN=` in the environment file turns them off.

Settings, Backups, Snapshots lists them. Each one compares with now like a database copy: bring back one note or one discipline, only the database, everything, or Put into a folder, which restores all of it into `backups/restored/<id>` and tells the bell where.

Restore everything puts the snapshot's files and databases back. Curodav first makes a snapshot of now, so it can be undone the same way; files made since stay, Syncthing waits until it is done, and sign-ins, API tokens and paired phones stay as they are. On the server: `sudo curodav-ctl backup restore <id> --live`. `backup restore` without `--live` never touches the live data. It writes a new folder laid out like `/srv/curodav/shared/data`, without `secrets.json`. Copy a lost file back from it, or for a whole restore stop Curodav and put the folder in place of the old one, owned by the `curodav` user. API tokens in it are those of the snapshot's day, so look at them in Settings, API access afterwards.

On a new server with the old second disk, set the disk up again and run `sudo curodav-ctl backup setup --existing`, which asks for the password you wrote down. The snapshots also open without Curodav: `restic -r /mnt/backupdisk/curodav-backups/restic snapshots`.

### By hand

On a curodav-ctl server, the same is open from the command line, for a cron job or a timer:

```bash
sudo -u curodav /srv/curodav/current/.venv/bin/python \
  /srv/curodav/current/webapp/scripts/data_health.py \
  --db-path /srv/curodav/shared/data/cache.sqlite \
  --backup-dir /srv/curodav/shared/data/backups \
  backup          # also: status, list, verify [file], restore <file>, integrity-check, repair
```

### The files

The database copies do not hold the file tree. The differences-only backups do. For a copy on another machine, use what suits you:

- Syncthing already keeps a second copy of every folder you share with a computer, and keeps what a sync deletes or replaces on the server for 30 days.
- A Proxmox backup of the whole VM or LXC covers the database and the files together.
- `rsync` of `/srv/curodav/shared/data/` to another disk, on a schedule.

A copy on the same disk does not protect you if that disk fails, so keep one elsewhere.

### Encrypting the disk

Curodav encrypts only the Accounts vault. Your notes, books, music and photos lie on the disk as plain files, so anyone who takes the disk or the machine can read them. Encrypting the disk stops that. It does not help against someone who gets into the running server.

- Debian: choose "Guided - use entire disk and set up encrypted LVM" when you install. Adding it later means a reinstall.
- Proxmox: encrypt inside the VM the same way, or use an encrypted ZFS dataset on the host.
- After every restart the server waits for the passphrase. Type it in the Proxmox console. To unlock it without typing, look at `dropbear-initramfs` (unlock over SSH) or Clevis with a Tang server on your home network.
- Keep the passphrase and a copy of the disk's header (`sudo cryptsetup luksHeaderBackup /dev/sdX3 --header-backup-file luks-header.img`) somewhere off the server. Without them, nothing can be recovered.
- A backup kept elsewhere should be encrypted too, as the differences-only backups are.
- Turn on encryption on the phones and computers that sync with Curodav as well; they hold the same files.

### On Docker

`curodav-ctl` is not in the image, but the backups run in it by themselves, the differences-only ones too. Use Settings, Data, or archive the whole volume. The volume's name gets the compose project's prefix, so check it with `docker volume ls`:

```bash
docker compose stop app
docker run --rm -v docker_app_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/curodav-data-$(date +%F).tgz -C /data .
docker compose start app
```

## Logs

The avatar menu's Logs page shows the app's log as it happens, filtered by level: everything, important, warnings or errors. On the server, `sudo curodav-ctl logs core -f` follows the same log, and `logs voice` or `logs network` show the other services.

## When something does not work

| Symptom | What to check |
|---|---|
| The page does not load at all | `curodav-ctl status`, then `sudo curodav-ctl logs core`. On Docker: `docker compose ps` and `docker compose logs app` |
| It loads on the server (`curl localhost:8000/health`) but not from your laptop | The firewall. After `network setup`, port 8000 is closed on purpose; use `https://<your-domain>` |
| `update` ended with an error | It has already rolled back. `sudo curodav-ctl logs core` shows why the new release failed its check |
| A phone app cannot connect | The phone needs HTTPS, or plain HTTP at a home network or Tailscale address, and an address it can reach. Pair again from Settings, Connections, opened at that address; it warns about an address a phone would refuse. The app's crash reports are in Settings, Logs |
| A note changed on disk does not show | Curodav looks every 15 seconds; a file in a hidden folder, or a name starting with a dot, is never a note |
| A folder refuses a file | The apps' folders take only their own kinds of file. Put other files in α or a volume of your own |
| Files vanished after a sync | If most files of a folder vanish at once, Curodav writes them again instead of binning their items. Check the Syncthing folder on the computer |
| A Syncthing folder stays out of sync | Settings, Connections shows each folder's state and error |
| Logged out unexpectedly | `CC_AUTH_SECRET` changed, or the 30-day session ended |

If none of this helps, [open an issue](https://github.com/istorie-petru/curodav/issues) with the log lines, secrets removed.

## Two-step sign-in

Settings, Your Profile, Sign-in, Two-step sign-in, Turn on shows a QR code for an authenticator app (Aegis, 2FAS, Google Authenticator, Bitwarden and others) and asks for one code from it. Then it shows ten backup codes, once; each signs in one time. From then on, the login page asks for a code after the password. Sessions still last 30 days, and turning it on or off never logs you out.

The ⋯ menu makes new backup codes or turns it off (it asks for a code). Lost the phone and the backup codes? `sudo curodav-ctl login reset` turns it off. Phone apps, the MCP connection and e-book readers (OPDS) are not asked for a code: the apps sign in with their own tokens, and readers keep using the password.

## Forgot the password

The recovery token is never shown in the browser. On the server, `sudo curodav-ctl login token` prints it, and `--new` replaces it. Keep a copy somewhere safe.

If you are locked out, run `sudo curodav-ctl login reset` (or `python webapp/scripts/password_reset.py` in a manual install), give the token, then a new user name and a password of at least 8 characters. Two-step sign-in is turned off, every session is logged out and you get a new token. A login set with `CC_AUTH_USERNAME` and `CC_AUTH_PASSWORD` overrides the stored one, so change those instead.
