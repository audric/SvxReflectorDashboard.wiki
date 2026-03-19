# Getting Started

## Requirements

- [Docker Engine](https://docs.docker.com/engine/install/)
- [Docker Compose v2](https://docs.docker.com/compose/install/) (`docker compose` subcommand)

## 1. Clone the repository

```bash
git clone https://github.com/audric/SvxReflectorDashboard
cd rails
```

## 2. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` and set the required values. See [[Configuration]] for the full list. At minimum you need:

```
DOMAIN=dashboard.example.com
BRAND_NAME=MyReflector
REFLECTOR_STATUS_URL=http://your-reflector-ip:8080/status
SECRET_KEY_BASE=<run: openssl rand -hex 64>
REFLECTOR_HOST=your-reflector-ip
```

Set `DOMAIN` to your public hostname for automatic HTTPS, or leave as `localhost` for local development.

## 3. Pull and start services

Pre-built multi-arch images (amd64, arm64/Raspberry Pi) are available from GitHub Container Registry:

```bash
docker compose pull
docker compose up -d
```

This starts six services: `svxreflector`, `caddy`, `web`, `updater`, `audio_bridge`, and `redis`.

To build images locally instead (e.g. for development or custom changes):

```bash
docker compose build
docker compose up -d
```

## 4. Initialize the database

```bash
docker compose run --rm web ./bin/rails db:prepare
```

This creates the database, runs migrations, and seeds a default admin account:

| Callsign | Password   |
| -------- | ---------- |
| `ADM1N`  | `changeme` |

**Change this password immediately** after first login at `/login`.

## 5. Access the dashboard

Open <https://yourdomain.com> (or <http://localhost> for local dev) in your browser.

## Useful commands

```bash
# Tail logs for all services
docker compose logs -f

# Tail individual service logs
docker compose logs -f web
docker compose logs -f updater
docker compose logs -f audio_bridge

# Open a Rails console
docker compose exec web bin/rails console

# Rebuild the audio bridge after Go code changes
docker compose build audio_bridge && docker compose up -d audio_bridge

# Stop containers (keep volumes)
docker compose down

# Stop and delete volumes (removes the database)
docker compose down -v
```

## Deploying to production

The `Dockerfile` uses a multi-stage build producing a minimal, non-root production image. The audio bridge has its own `Dockerfile` in `audio_bridge/`.

Pre-built images for **amd64** and **arm64** (Raspberry Pi 3/4/5) are automatically built and pushed to GitHub Container Registry on every push to `main`:

| Image | Registry |
|---|---|
| Web + Updater | `ghcr.io/audric/svxreflectordashboard-web` |
| Audio Bridge | `ghcr.io/audric/svxreflectordashboard-audio-bridge` |
| XLX Bridge | `ghcr.io/audric/svxreflectordashboard-xlx-bridge` |
| DMR Bridge | `ghcr.io/audric/svxreflectordashboard-dmr-bridge` |
| YSF Bridge | `ghcr.io/audric/svxreflectordashboard-ysf-bridge` |
| AllStar Bridge | `ghcr.io/audric/svxreflectordashboard-allstar-bridge` |

Bridge images are only pulled when you start a bridge of that type. Set `BRIDGE_TYPES` in `.env` to limit which types are available (see [[Configuration]]).

### Production checklist

- Set `SECRET_KEY_BASE` to a securely generated value
- Point `BRAND_NAME` and `REFLECTOR_STATUS_URL` at your live reflector
- Set `REFLECTOR_HOST` for audio bridge connectivity
- Mount a persistent volume for `/rails/storage` (SQLite database)
- Set `DOMAIN` to your public hostname — Caddy handles TLS automatically via Let's Encrypt
- Ensure DNS points to your VPS before starting (Caddy needs to reach Let's Encrypt)
- **TLS is required** for browser PTT (microphone access needs a secure context)

## Upgrading

To upgrade a running production instance to the latest version:

```bash
cd /opt/SvxReflectorDashboard    # or wherever you cloned
git pull
docker compose pull               # pull latest pre-built images
docker compose up --build -d web   # rebuild and restart web + updater
docker compose exec web bin/rails db:migrate   # run any new migrations
```

If you use XLX bridges, also pull the XLX bridge image:

```bash
docker compose pull xlx_bridge
```

Then restart your XLX bridges from the admin UI (stop/start) to pick up the new image.

### Notes

- **Database migrations** are safe to run on a live instance — they only add columns, never remove them
- **Bridge containers** (SVXLink, EchoLink, XLX) are managed independently — they are not restarted by `docker compose up`. Use the admin UI to stop/start them after an upgrade
- **Config files** are automatically backed up before each save, so upgrades won't lose your bridge configurations
- The `web` and `updater` services share the same image — `docker compose up -d web` restarts both
