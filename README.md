# Nielix: templates for NAS systems and home servers

[Nielix](https://nielix.net) is a media server for your own films, series, music, photos and live TV, on your own hardware. Nielix is only the player: no content is included. Apps for Android, Android TV and the web.

This repository holds the templates for installing Nielix on NAS systems and home servers. The server itself is free to use; some extra features are part of Nielix Premium (see [nielix.net](https://nielix.net)).

The license in this repository (MIT) covers the templates, metadata and docs here. The container image `ghcr.io/themsn/nielix` has its own license.

| Folder | System |
|---|---|
| `templates/` | Unraid (Community Applications) |
| `truenas/` | TrueNAS SCALE 24.10 and later (Custom App, install via YAML) |
| `synology/` | Synology Container Manager (compose) |
| `qnap/` | QNAP Container Station (compose) |
| `portainer/` | Portainer stack |
| `proxmox/` | Docker in a Proxmox LXC or VM (compose) |

Ports: 8420/tcp (web and API), 7421/udp (discovery), 7359/udp (Jellyfin-compatible discovery), 8200/tcp (DLNA). Host networking is recommended so phones and TV apps find the server by themselves.

After start, open `http://<your-server>:8420/admin/` to set it up.

Guides: [nielix.net/en/docs](https://nielix.net/en/docs). Problems with a template: open an issue here.
