# OptiPlex Media Server

Self-hosted media, automation, DNS, and observability stack running on a headless Dell OptiPlex (Ubuntu Server) managed with Docker Compose, Traefik, `mergerfs`, and Tailscale.

## Architecture Overview

* **Host:** Dell OptiPlex (`optiplex-mediaserver`), Ubuntu Server
* **Remote Access:** Tailscale (zero open router ports)
* **Reverse Proxy & DNS:** Traefik (`*.media.internal`) paired with Pi-hole local DNS
* **VPN Tunneling:** Gluetun (ProtonVPN WireGuard with automated port forwarding) isolating torrent, indexer, and IPTV traffic
* **Resource Isolation:** Jellyfin pinned to CPU cores `0,1` with Intel QuickSync (`/dev/dri`) hardware transcoding; Gluetun and qBittorrent pinned to cores `2,3` with memory limits

---

## Storage Layout

External drives are connected directly to rear motherboard USB 3.0 ports and combined into a single virtual pool using `mergerfs`.

| Mount Point | Hardware / Source | Filesystem | Purpose |
| :--- | :--- | :--- | :--- |
| `/` & `/mnt/ssd` | 128 GB M.2 SanDisk SSD | `ext4` | OS, Docker root (`/mnt/ssd/docker`), appdata (`/opt/mediaserver`), transcodes, incomplete downloads |
| `/mnt/disk1` | 5 TB WD My Passport (USB 3.0) | `ext4` (`largefile`) | Primary media pool branch (`media_pool`, 50 GB min free) |
| `/mnt/disk2` | 2 TB Seagate Portable (USB 3.0) | `ext4` | Secondary media pool branch (`media_pool`, 20 GB min free) |
| `/mnt/media` | `mergerfs` (`/mnt/disk1` + `/mnt/disk2`) | `fuse.mergerfs` | Unified ~6.4 TiB media & backup pool |

**Headless Boot Resilience:**
* All external USB drives and the `/mnt/media` `mergerfs` mount use `nofail` (and `x-systemd.device-timeout=15s` on physical disks) in `/etc/fstab` so a disconnected or slow drive never drops the server into an emergency shell.
* `/etc/default/grub` sets `GRUB_RECORDFAIL_TIMEOUT=5` to ensure automatic recovery after an unclean shutdown.

---

## Services

### Media & Requests

| Service | Local URL | Port | Notes |
| :--- | :--- | :--- | :--- |
| **Jellyfin** | `http://jellyfin.media.internal` | `8096` | Media streaming, Intel QuickSync (`/dev/dri`), CPUs `0,1` |
| **Seerr** | `http://requests.media.internal` | `5055` | Media discovery and request management |
| **Dispatcharr** | `http://tv.media.internal` | `9191` | Live TV/IPTV management (routed via Gluetun) |

### Automation & Downloads

| Service | Local URL | Port | Notes |
| :--- | :--- | :--- | :--- |
| **Sonarr** | `http://sonarr.media.internal` | `8989` | TV series automation |
| **Radarr** | `http://radarr.media.internal` | `7878` | Movie automation |
| **Bazarr** | `http://bazarr.media.internal` | `6767` | Automated subtitle downloads |
| **Recyclarr** | — | — | Daily scheduled TRaSH Guides quality profile sync |
| **Prowlarr** | `http://prowlarr.media.internal` | `9696` | Indexer manager (routed via Gluetun) |
| **qBittorrent** | `http://qbittorrent.media.internal` | `8080` | Torrent client (routed via Gluetun, CPUs `2,3`, 1.5 GB RAM limit) |
| **FlareSolverr** | — | `8191` | Cloudflare solver for Prowlarr (routed via Gluetun) |

### Networking & VPN

| Service | Local URL | Port | Notes |
| :--- | :--- | :--- | :--- |
| **Traefik** | `http://traefik.media.internal` | `80`, `8081` | Reverse proxy for all `*.media.internal` routes |
| **Pi-hole** | `http://pihole.media.internal/admin` | `53`, `8082` | Network ad-blocking and internal DNS |
| **Gluetun** | — | `8080`, `8191`, `9696` | ProtonVPN WireGuard tunnel + dynamic qBittorrent port forwarding |
| **Gluetun WebUI** | `http://vpn.media.internal` | — | Web dashboard for Gluetun VPN status |

### Dashboard, Monitoring & Backups

| Service | Local URL | Port | Notes |
| :--- | :--- | :--- | :--- |
| **Homepage** | `http://home.media.internal` | — | Unified server dashboard with live disk, Docker, and service API widgets |
| **Backrest** | `http://<host-ip>:9898` | `9898` | Restic web UI for scheduled, encrypted, deduplicated backups |
| **Grafana** | `http://grafana.media.internal` | `3000` | System and container metric dashboards |
| **Prometheus** | `http://prometheus.media.internal` | `9090` | Time-series metrics store (30-day / 5 GB retention) |
| **Node Exporter** | — | — | Host CPU, memory, disk, and filesystem metrics |
| **cAdvisor** | — | — | Per-container resource metrics |
| **Dozzle** | `http://logs.media.internal` | — | Real-time Docker container log viewer |
| **Deunhealth** | — | — | Automatically restarts VPN-routed containers that fail healthchecks |

---

## Backups, Config Tracking & Drive Health

* **Encrypted Snapshots (Backrest):** Daily `restic` snapshots run at `04:00` to `/mnt/media/backups/backrest` with a `7` daily / `4` weekly / `3` monthly retention policy, excluding caches, logs, and transcode directories.
* **System Config History (`etckeeper`):** Automatically tracks `/etc` (`fstab`, `smartd.conf`, `default/grub`, etc.) in a local Git repository whenever system files or packages change.
* **S.M.A.R.T. Monitoring (`smartmontools`):** `smartd` monitors the internal SSD, 5 TB WD My Passport, and 2 TB Seagate drive using persistent `/dev/disk/by-id/` paths, running scheduled short/long self-tests and triggering `/usr/local/bin/disk-alert.sh` on errors.

---

## Configuration & Secrets

Secrets and API keys are stored in an untracked `.env` file in the project root (ignored via `.gitignore`). Create `.env` before starting the stack:

```env
# General
TZ=Europe/London

# Pi-hole & Gluetun
PIHOLE_WEBPASSWORD=your_pihole_password
PROTON_PRIVATE_KEY=your_wireguard_private_key
GLUETUN_API_KEY=your_gluetun_api_key

# Homepage Widgets (injected via HOMEPAGE_VAR_*)
HOMEPAGE_VAR_JELLYFIN_KEY=your_jellyfin_api_key
HOMEPAGE_VAR_SEERR_KEY=your_seerr_api_key
HOMEPAGE_VAR_SONARR_KEY=your_sonarr_api_key
HOMEPAGE_VAR_RADARR_KEY=your_radarr_api_key
HOMEPAGE_VAR_BAZARR_KEY=your_bazarr_api_key
HOMEPAGE_VAR_PROWLARR_KEY=your_prowlarr_api_key
HOMEPAGE_VAR_QBT_USER=your_qbittorrent_username
HOMEPAGE_VAR_QBT_PASS=your_qbittorrent_password
HOMEPAGE_VAR_BACKREST_USER=your_backrest_username
HOMEPAGE_VAR_BACKREST_PASS=your_backrest_password
