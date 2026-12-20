# Installing with curodav-ctl

[`scripts/curodav-ctl`](https://github.com/istorie-petru/curodav/blob/main/scripts/curodav-ctl) installs Curodav as a systemd service on Debian 13 and looks after each part of the server: the app itself, the network side, the web apps' host names and the extras. This is the recommended path. Every command is listed in [curodav-ctl commands](curodav-ctl-Reference).

## What you need

- A Debian 13 machine (bare metal, VM or LXC) where you have `sudo`. Debian 12 is no longer supported.
- A way to reach it afterwards: your LAN, [Tailscale](https://tailscale.com/), or a public domain. See [Exposing it safely](Configuration#exposing-it-safely).
- For a public domain: DNS managed by Cloudflare, or your own reverse proxy.

## Install

```bash
git clone https://github.com/istorie-petru/curodav.git /tmp/bootstrap
sudo /tmp/bootstrap/scripts/curodav-ctl install --guided
rm -rf /tmp/bootstrap
```

`--guided` asks three plain questions first (who you are, whether to reach it from outside, which extras) and nothing after them. Without it, `install` asks only for an admin user name, and `--with=network,ocr,voice` names the parts to add.

You run the script from a clone because it records that clone's address as the place future updates come from. To deploy from a fork, set it: `sudo CURODAV_REPO_URL=<url> -E /tmp/bootstrap/scripts/curodav-ctl install`.

`install` does this, in order:

1. Copies itself to `/usr/local/bin/curodav-ctl`, and its parts to `/usr/local/lib/curodav/ctl`.
2. Creates a `curodav` system user and the `/srv/curodav` layout shown below.
3. Installs `uv`, Syncthing, ffmpeg and the reader's tools when they are missing.
4. Writes `/srv/curodav/shared/.env`, the one config file, with a random login secret and `CC_DEPLOY_MODE=production`. An existing file is left alone.
5. Writes and enables `curodav.service`, builds the first release and starts it.
6. Asks for an admin user name. Leave it blank to make the account in the browser instead, which stores the password hashed.

When it finishes, the app listens on port 8000. Open `http://<server>:8000`; without an account yet, a one-time setup page asks for your user name and password.

## The layout on disk

```
/srv/curodav/
  releases/release_<timestamp>/   one checkout and .venv per deploy, the last 5 kept
  current  -> releases/…          the release systemd runs
  previous -> releases/…          what `revert` switches back to
  shared/
    .env                          config (owned by curodav, 0660)
    deploy.env                    the public side: domain, tunnel, web app hosts (root, 0600)
    data/cache.sqlite             the database
    data/files/                   your files: Collections (α and the apps' folders), Volumes, System/Bin
    data/backups/                 backups made from Settings or the command line
```

Releases and the installer's own files belong to root; the app owns its data and `.env`. A rollback or `revert` puts the database back as it was before that update.

## Reaching it from outside

```bash
sudo curodav-ctl network setup --domain=curodav.example.com
```

This makes the app reachable at `https://curodav.example.com` through a Cloudflare Tunnel. The server connects out to Cloudflare, so you forward no ports and manage no certificates. It asks for a tunnel name the first time, then:

- turns on a ufw firewall that leaves only SSH open, so port 8000 is no longer reachable directly;
- installs nginx on `127.0.0.1:8080` in front of the app;
- installs `cloudflared` and pauses once to print a Cloudflare login link, which you open in any browser.

If you run your own reverse proxy or tunnel, use `--proxy=manual`. Everything but Cloudflare is still set up; point your proxy at `127.0.0.1:8080` and handle TLS yourself. `curodav-ctl network status` checks each step, up to the public address.

## Web apps on their own names

Sound, Pineart, Plack and Captures open at `/sound`, `/pineart`, `/plack` and `/captures` on the main address. Each can have a host name of its own:

```bash
sudo curodav-ctl apps add sound sound.example.com
sudo curodav-ctl apps add captures photos.example.com
```

This adds the name to the tunnel with its DNS record, gives the app that address in Curodav so the profile menu links there, and restarts the app. Keep the name one level below your domain, because Cloudflare's free certificate covers no deeper. `apps` lists the addresses and whether each answers; `apps remove sound` takes a name away (delete the DNS record in Cloudflare yourself). You sign in once on each host name.

Without curodav-ctl, set the address in Settings, Web apps. A host name starting with `sound.`, `pineart.`, `plack.` or `captures.` opens that app even without one.

## The extras

| Command | What it adds |
|---|---|
| `sudo curodav-ctl ocr install --langs=eng+ron` | More OCR languages for scanned PDFs |
| `sudo curodav-ctl voice install --voices=en_US-lessac-medium,ro_RO-mihai-medium` | Natural read-aloud voices: Piper as a `curodav-piper` service on 127.0.0.1 |
| `sudo curodav-ctl texign install` | PDF export: TeX Live and the fonts (several gigabytes) for the Texign that comes with Curodav |
| `sudo curodav-ctl atlas remove` | Takes away what an earlier Atlas left (Atlas moved to [Cphy](https://github.com/istorie-petru/cphy)) |
| `sudo curodav-ctl install all` | All of the extras |

`install` and `update` already add, when they are missing, the tools the reader uses: `calibre` for converting Word, OpenDocument, RTF, text and CBR books, `libreoffice-writer` for old `.doc` files, `poppler-utils` for PDF search, `ocrmypdf` with English tesseract data, and `espeak-ng` as the basic voice. A failed tool install only prints a warning, so an update never stops on it. See [Setting up the Library](Library-Setup).

## Updating

```bash
sudo curodav-ctl update
```

An update adds missing tools, builds a new release, tries its migrations on a copy of the database, takes a snapshot, switches `current`, restarts and health-checks. If the check fails, the code and the database go back and it exits with an error. `--dry-run` only says what it would do. `sudo curodav-update` is the short form.

GitHub cannot reach a server at home, so updates are run by hand. A server GitHub can reach may use the repository's `deploy.yml` workflow, which runs `curodav-ctl update` over SSH on every push to `main` (it needs the `LXC_IP`, `LXC_USER` and `SSH_KEY` secrets). Without `LXC_IP`, both workflows skip.

If you use those workflows, give GitHub a key that can only update or revert:

- Make a user for it (for example `deploy`) and put the public key in its `~/.ssh/authorized_keys` with `restrict` in front: `restrict ssh-ed25519 AAAA... github-deploy`. That turns off forwarding and the terminal.
- Let sudo run only the two commands. With `sudo visudo -f /etc/sudoers.d/curodav-deploy`, write: `deploy ALL=(root) NOPASSWD: /usr/local/bin/curodav-ctl update, /usr/local/bin/curodav-ctl revert --yes --keep-data`.
- Set `LXC_USER` to that user.

To change configuration by hand, edit `/srv/curodav/shared/.env` with `sudo nano` and run `sudo curodav-ctl restart core`. [Configuration](Configuration) lists every variable.
