# Selfhosted Server Stack
My selfhosted docker stack which I use on my laptop for random services.

## Services
| Service | Description |
|---|---|
| ArchiSteamFarm | Farms Steam cards and provides a CLI for Steam functions |
| beets-flask | Web UI for beets music library management & tagging |
| DroppedNeedle | Music request and discovery app that downloads via slskd and manages your library |
| jellyfin | Media streaming server for movies, TV, and music |
| Immich | Self-hosted photo and video backup & management |
| Navidrome | Self-hosted music streaming server |
| Profilarr | Custom format and profile management for Radarr/Sonarr |
| Prowlarr | Indexer management and search aggregator for the *arr stack |
| qBittorrent | Torrent client with web UI |
| Radarr | Movie collection automation and management |
| Seerr | Media request management for Jellyfin |
| slskd | Soulseek music file sharing client |
| Sonarr | TV series collection automation and management |
| Soulbeet | Music downloader, library organizer, and player built on Navidrome and beets |
| tsbridge | Tailscale mesh VPN integration for Docker containers |


## Installation
### Prerequisites
- [Docker](https://docs.docker.com/engine/install/) and the [Docker Compose plugin](https://docs.docker.com/compose/install/)

### Setup
1. Copy `.env.example` to `.env` and populate the required variables:
2. Clone this repository and enter the directory:
   ```bash
   git clone https://github.com/ksharizard/selfhosted-server && cd selfhosted-server
   ```

3. Start all services:
   ```bash
   sudo docker compose up -d
   ```
