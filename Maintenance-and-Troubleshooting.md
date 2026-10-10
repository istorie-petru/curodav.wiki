# Maintenance & troubleshooting

In the commands below, the paths are the curodav-ctl defaults. On Docker, the same files live inside the `app_data` volume under `/data`.

## Updating

| Install | Command | If it goes wrong |
|---|---|---|
| curodav-ctl | `sudo curodav-ctl update` | It rolls back automatically when the health check fails. If the app starts but misbehaves, run `sudo curodav-ctl revert` |
| Docker | `git pull && docker compose up -d --build` (in `deploy/docker`) | Check out the previous commit and rebuild (see [Deploying with Docker](Deploying-with-Docker#everyday-commands)) |

Read [`CHANGELOG.md`](https://github.com/istorie-petru/curodav/blob/main/CHANGELOG.md) before updating across several versions.

## Backups

All your data is in one SQLite file (`CC_DB_PATH`). Radicale's storage holds only copies of your Published Lists, which the app regenerates, so it doesn't need a backup.

**From the browser:** in **Settings → Data & Maintenance** you can create, verify and restore backups, and run integrity checks. Backups are written to `CC_BACKUP_DIR`. The same page also exports ICS/CSV/VCF files and a downloadable full JSON backup. Before any restore, the app takes a safety snapshot of your current data, and it aborts the restore if that snapshot fails verification.

**From the command line (curodav-ctl installs):** this CLI runs the same code as the Settings page, so you can put it in a cron job or systemd timer.

```bash
sudo -u curodav /srv/curodav/current/.venv/bin/python \
  /srv/curodav/current/webapp/scripts/data_health.py \
  --db-path /srv/curodav/shared/data/cache.sqlite \
  --backup-dir /srv/curodav/shared/data/backups \
  backup          # other commands: status, list, verify [file], restore <file>, integrity-check, repair
```

**Get backups off the machine.** A backup stored on the same disk as the data doesn't protect you if that disk fails. Copy `/srv/curodav/shared/data/backups/` somewhere else on a schedule, for example with `rsync` or a Proxmox backup of the whole VM/LXC.

**On Docker**, the backup CLI isn't included in the image. Use the Settings page, or archive the whole volume. The volume name gets a prefix from the compose project name, so run `docker volume ls` to see the real name:

```bash
docker compose stop app
docker run --rm -v docker_app_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/curodav-data-$(date +%F).tgz -C /data .
docker compose start app
```

## Forgot the login password

There's no self-service password reset. You need shell access to the server:

- **If the account came from `CC_AUTH_USERNAME`/`CC_AUTH_PASSWORD`**, edit or remove them in `.env` and restart.
- **If it came from /setup or Settings**, delete the stored account, then restart. The /setup page appears again on the next visit. Your data isn't touched, only the login.

  ```bash
  sudo apt install sqlite3        # if it isn't installed yet
  sudo sqlite3 /srv/curodav/shared/data/cache.sqlite \
    "DELETE FROM app_meta WHERE key IN ('auth_username','auth_password_hash');"
  sudo systemctl restart curodav
  ```

  On Docker, the image has no `sqlite3` binary, so use Python instead:

  ```bash
  docker compose exec app python -c "import sqlite3; c=sqlite3.connect('/data/cache.sqlite'); c.execute(\"DELETE FROM app_meta WHERE key IN ('auth_username','auth_password_hash')\"); c.commit()"
  docker compose restart app
  ```

## Troubleshooting

| Symptom | What to check |
|---|---|
| The page doesn't load at all | `sudo systemctl status curodav`, then the logs with `sudo journalctl -u curodav -n 100`. On Docker: `docker compose ps` and `docker compose logs app` |
| It loads on the server (`curl localhost:8000/health`) but not from your laptop | A firewall. After `install --dav`, port 8000 is blocked on purpose, so use `https://<your-domain>`. Otherwise check `sudo ufw status` and your Tailscale/LAN address |
| `update` exited with an error | It has already rolled back. `sudo journalctl -u curodav -n 100` shows why the new release failed its health check |
| Published List feeds are empty or stale on the phone | `curodav-ctl status` checks Radicale, nginx and the public URL. In Settings → Data & Maintenance, **Test connection** checks the app→Radicale link. Feeds refresh every `CC_SYNC_INTERVAL` seconds |
| The Published Lists page shows a `127.0.0.1` address | `CC_RADICALE_PUBLIC_URL` isn't set (see [Configuration](Configuration#variables)) |
| Radicale returns HTTP 500 for a whole collection | One unparseable item breaks the whole collection. Find it with `webapp/scripts/find_corrupt_items.py <radicale storage folder>`, which is read-only and only reports what it finds |
| Logged out unexpectedly | `CC_AUTH_SECRET` changed, or the 30-day session expired |

If none of these helps, [open an issue](https://github.com/istorie-petru/curodav/issues) and include the relevant log lines, with any secrets removed.

## Forgot the password

The recovery token is never shown in the browser. On the server, run `sudo curodav-ctl token` to see it (`sudo curodav-ctl token --new` replaces it, and the old one stops working). Keep a copy somewhere safe. If you are locked out, run `sudo curodav-ctl password-reset` (or `python webapp/scripts/password_reset.py` in a manual install, with `--show-token` and `--new-token` for the token), enter the token, then a new username and a password of at least 8 characters. Every session is logged out, the old token stops working, and you get a new one. On a local dev build, `python scripts/password_reset.py --dev-clear` deletes the stored login instead. A login set through `CC_AUTH_USERNAME` and `CC_AUTH_PASSWORD` in the environment overrides the stored one, so change those instead.
