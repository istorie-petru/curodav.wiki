# Installing with Docker

[`deploy/docker/`](https://github.com/istorie-petru/curodav/tree/main/deploy/docker) runs Curodav as one container from the published image, `ghcr.io/istorie-petru/curodav`. It works on any host with Docker and Docker Compose v2, including Windows and macOS.

## Install

You need Docker with Compose v2 (Docker Desktop on Windows and macOS, Docker Engine on Linux) and Git.

### Linux and macOS

```bash
git clone https://github.com/istorie-petru/curodav.git
cd curodav/deploy/docker
docker compose up -d
```

### Windows (PowerShell)

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) with the WSL 2 backend and [Git for Windows](https://git-scm.com/download/win), start Docker Desktop, then:

```powershell
git clone https://github.com/istorie-petru/curodav.git
cd curodav\deploy\docker
docker compose up -d
```

Windows Firewall may ask once whether Docker may listen on the network; allow it for private networks if you want to reach Curodav from your phone.

Open `http://localhost:8000`. The first visit shows a one-time setup page where you make your login. The secret that signs login cookies is made on first start and kept in the data volume, so nothing needs configuring.

## Settings

An `.env` file beside `docker-compose.yml` is optional. Copy `.env.example` to make one.

| Variable | What it does |
|---|---|
| `APP_PORT` | The port on the host, `8000` by default |
| `CURODAV_TAG` | A release to pin, such as `5.4.1`, instead of the latest |

Any other [configuration variable](Configuration) goes under `services.app.environment` in `docker-compose.yml`. Run `docker compose up -d` again after a change.

## What runs where

| | |
|---|---|
| Port on the host | `APP_PORT`, on all interfaces |
| Data volume | `app_data`, mounted at `/data`: the database, the `files` folder with your volumes, backups and caches |
| Extras in the image | Syncthing, ffmpeg, poppler, ocrmypdf with English tesseract data, espeak-ng |

Calibre's converter and LibreOffice are not in the image, because they add over a gigabyte. Without them, Word, OpenDocument, RTF, text and CBR books cannot be opened in the reader. Neither TeX Live for Texign nor Atlas's engine is in the image.

## Things this path does not do for you

- No HTTPS. The app port is plain HTTP on every interface. Keep it on your LAN or Tailscale, or put a TLS reverse proxy (Caddy, nginx, Traefik) in front of it. The phone apps connect to its plain HTTP address only at home or over Tailscale: open Curodav in the browser at that address (http://192.168.1.20:8000, http://100.x.y.z:8000) before Settings > Connections > Connect all, so the QR code carries it. From anywhere else they need HTTPS. See [Exposing it safely](Configuration#exposing-it-safely).
- No automatic rollback. Pin `CURODAV_TAG` to go back to a release you trust.
- No backup command inside the image. Use Settings, Data, or back up the volume (see [Updating, backups and problems](Maintenance-and-Troubleshooting#backups)).

## Everyday commands

Run these from `curodav/deploy/docker`; they work the same in PowerShell.

```bash
docker compose pull && docker compose up -d   # update to the latest release
docker compose logs -f app                    # follow the app's log
docker compose ps                             # is it up?
docker compose down                           # stop; the data volume is kept
docker compose up -d --build                  # build from this checkout instead of the image
```

`docker compose down -v` deletes the volume, and with it all your data. Only use it if that is what you want.
