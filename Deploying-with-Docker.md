# Deploying with Docker

[`deploy/docker/`](https://github.com/istorie-petru/curodav/tree/main/deploy/docker) runs Curodav as two containers: the **app** and **Radicale**, which is only needed for [phone sync](Getting-Started#how-the-pieces-fit-together). It works on any host with Docker and Docker Compose v2.

## Install

You need Docker with Compose v2 (Docker Desktop on Windows and macOS, Docker Engine on Linux) and Git. There are three steps: get the files, fill in a small `.env` file, start it.

### Linux and macOS

```bash
git clone https://github.com/istorie-petru/curodav.git
cd curodav/deploy/docker
cp .env.example .env
```

Generate the login secret and put it in `.env` as `CC_AUTH_SECRET`:

```bash
openssl rand -hex 32
```

Edit `.env` (`nano .env`), then start it:

```bash
docker compose up -d --build
```

### Windows (PowerShell)

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) with the WSL 2 backend and [Git for Windows](https://git-scm.com/download/win), start Docker Desktop, then open PowerShell:

```powershell
git clone https://github.com/istorie-petru/curodav.git
cd curodav\deploy\docker
Copy-Item .env.example .env
```

Generate the login secret and put it in `.env` as `CC_AUTH_SECRET`:

```powershell
$b = New-Object byte[] 32; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b); ($b | ForEach-Object { $_.ToString('x2') }) -join ''
```

Edit `.env` (`notepad .env`), then start it:

```powershell
docker compose up -d --build
```

The first build downloads the base image and takes a few minutes. Windows Firewall may ask once whether Docker may listen on the network; allow it for private networks if you want to reach Curodav from your phone.

### What goes in `.env`

| Variable | What to put |
|---|---|
| `RADICALE_PASSWORD` | A strong password for the internal Radicale account. Changing it later and running `docker compose up -d` is all it takes |
| `CC_AUTH_SECRET` | The generated secret above. It signs login cookies |
| `APP_PORT` | The host port for the app (default `8000`) |
| `RADICALE_USER` | Optional, default `curodav` |

Open `http://localhost:8000` (or `http://<host>:<APP_PORT>`). The first visit shows the one-time **/setup** page where you create your login, because the container runs with `CC_DEPLOY_MODE=production`.

## What runs where

| | app | radicale |
|---|---|---|
| Port on the host | `APP_PORT` → 8000, **on all interfaces** | none (internal network only) |
| Data volume | `app_data` → `/data` (database, backups, photo cache) | `radicale_data` → `/data` |
| Config | `environment:` in `docker-compose.yml` plus `.env` | `radicale.config` (mounted read-only) |

To add any other [configuration variable](Configuration), put it under `services.app.environment` in `docker-compose.yml` and run `docker compose up -d` again.

## Things this path doesn't do for you

- **No HTTPS.** The app port is plain HTTP and is published on every interface. Keep it on your LAN or Tailscale, or put a TLS reverse proxy (Caddy, nginx, Traefik) in front of it. See [Configuration → Exposing it safely](Configuration#exposing-it-safely).
- **Radicale isn't reachable from your phone.** It has no published port, so only the app can talk to it. To subscribe to a Published List from a phone, you have two options:
  - make the List **public**. The app then serves it on a link under its own address, with no Radicale involved;
  - or expose Radicale's `/radicale/` path through your own TLS reverse proxy. [`deploy/README.md`](https://github.com/istorie-petru/curodav/blob/main/deploy/README.md) explains the routing it expects, and you'll also need to set `CC_RADICALE_PUBLIC_URL` on the app.
- **No automatic rollback.** Updates rebuild in place (see below).
- **No backup CLI inside the image.** Backups work from Settings → Data & Maintenance, or by backing up the volume (see [Maintenance & Troubleshooting](Maintenance-and-Troubleshooting#backups)).

## Everyday commands

Run these from `curodav/deploy/docker` (the same commands work in PowerShell):

```bash
git pull && docker compose up -d --build   # update to the latest main
docker compose logs -f app                 # follow the app's logs
docker compose ps                          # are both containers up?
docker compose down                        # stop (your data volumes are kept)
```

To roll back a bad update, check out the previous commit and rebuild: `git log --oneline -5`, then `git checkout <commit>` and `docker compose up -d --build`. Run `git checkout main` when you want to follow updates again.

`docker compose down -v` **deletes the volumes, and with them all your data.** Only use it if that's what you want.
