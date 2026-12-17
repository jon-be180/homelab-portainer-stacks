# homelab-portainer-stacks

A collection of `docker-compose.yml` files for my Portainer stacks.

## Stacks

| Stack | Compose file | Description | Key env vars |
|-------|--------------|-------------|--------------|
| AdGuard Home | `adguard/docker-compose.yml` | Network-wide DNS & ad blocking | `TZ`, `DOCKER_DATA_PATH`, `DOCKER_DATA_BACKUP_DIR` |
| Glance | `glance/docker-compose.yml` | Dashboard / start page | `TZ`, `GLANCE_STORAGE_PATH` |
| Glance (Tailscale) | `glance-tailscale/docker-compose.yml` | Glance exposed via Tailscale | `TZ`, `GLANCE_STORAGE_PATH` |
| Home Assistant | `homeassistant/docker-compose.yml` | Home automation hub | `TZ`, `DOCKER_DATA_PATH` |
| Immich | `immich/docker-compose.yml` | Photos & videos backup | `IMMICH_VERSION`, `UPLOAD_LOCATION`, `DB_PASSWORD`, `DB_USERNAME`, `DB_DATABASE_NAME`, `DB_DATA_LOCATION`, `EXTERNAL_PHOTOS` |
| Jellyfin | `jellyfin/docker-compose.yml` | Media server | `DOCKER_DATA_PATH`, `SHOWS_PATH`, `MOVIES_PATH`, `GAMES_PATH`, `SERVER_IP` |
| LiteLLM Proxy | `litellm/docker-compose.yml` | Central model routing (local Qwen via oMLX + NVIDIA NIM) | `LITELLM_MASTER_KEY`, `NVIDIA_API_KEY`, `OMLX_BASE_URL`, `OMLX_API_KEY` |
| Navidrome | `navidrome/docker-compose.yml` | Music server | `ND_BASEURL`, `DOCKER_DATA_PATH`, `DOCKER_MUUSIC_PATH` |
| Nginx Proxy Manager | `nginx-proxy-manager/docker-compose.yml` | Reverse proxy + step-CA + Cloudflare tunnel | `TZ`, `SSD_PATH`, `LOCAL_IP`, `TUNNEL_TOKEN` |
| Opencode | `opencode/docker-compose.yml` | AI coding agent server | `DOCKER_DATA_PATH` |
| OpenSpeedTest | `openspeedtest/docker-compose.yml` | Internet speed test | `TZ`, `SET_SERVER_NAME`, `CLOUDFLARE_TUNNEL_TOKEN` |
| qBittorrent + Radarr + Sonarr + Tdarr | `qbittorrent/docker-compose.yml` | Media download & processing | `WEB_PORT`, `TIMEZONE`, `CONF_PATH`, `DATA_PATH`, `MOVIES_PATH`, `SHOWS_PATH`, `RADARR_CONF_PATH`, `SONARR_CONF_PATH`, `DOCKER_DATA_PATH` |
| Syncthing | `syncthing/docker-compose.yml` | File sync (SSD + HDD instances) | `DOCKER_DATA_PATH`, `BACKUP_SSD_DATA_PATH`, `BACKUP_HDD_DATA_PATH` |
| Vaultwarden | `vaultwarden/docker-compose.yml` | Bitwarden-compatible password manager | `SIGNUPS_ALLOWED`, `ADMIN_TOKEN`, `SSD_PATH`, `HDD_PATH` |

## Usage

1. Copy `.env.example` to `.env` and fill in your values (paths, tokens, timezones).
2. Deploy any stack in Portainer using its `docker-compose.yml`, or via CLI:

   ```bash
   docker compose -f adguard/docker-compose.yml up -d
   ```

3. Each stack defines healthchecks and `restart: unless-stopped` unless noted otherwise.

## Validation

Every `docker-compose.yml` is validated on push/PR via `.github/workflows/validate.yml` (runs `docker compose config`).

## Dependabot

Docker image updates are managed by Dependabot (`.github/dependabot.yml`), weekly, prefixed with `build(deps):`.
