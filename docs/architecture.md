# Architecture

> Status: **planned design** (Phase 0). This page is updated as each phase is built. Decisions behind it are in [adr/](adr/).

## Overview

BulutHome is a single home server running containerised apps. Family devices reach it only through a private Tailscale network. All family data is encrypted at rest and backed up every night to a second drive.

See the diagram in the [README](../README.md#architecture).

## Components

| Layer | Component | Notes |
|---|---|---|
| Hardware | 4-bay low-power box, OS SSD, app SSD, 2 × HDD | [hardware.md](hardware.md), [ADR-0002](adr/0002-4-bay-box-with-plain-linux.md) |
| Operating system | Ubuntu Server LTS | [ADR-0004](adr/0004-ubuntu-server-and-docker-compose.md) |
| Encryption | LUKS2 on app SSD and both HDDs | [ADR-0005](adr/0005-luks-encryption-with-manual-unlock.md) |
| Network access | Tailscale, Caddy reverse proxy | [ADR-0006](adr/0006-tailscale-only-remote-access.md) |
| Apps | Docker Compose, one folder per app in [`compose/`](../compose/) | |
| Databases | PostgreSQL (per-app databases, read-only analytics role) | Phase 7 |
| Backup | restic, nightly systemd timer | [ADR-0007](adr/0007-restic-nightly-local-backups.md) |
| Alerts | ntfy push notifications | |

## Storage layout

| Mount point | Disk | Encrypted | Contents |
|---|---|---|---|
| `/` | OS SSD | No | Ubuntu, Docker engine, Tailscale, unlock service |
| `/srv/apps` | App SSD | Yes (LUKS2) | Docker volumes, databases, Immich thumbnails |
| `/srv/data` | Main HDD | Yes (LUKS2) | Photos, music, documents, files |
| `/srv/backup` | Backup HDD | Yes (LUKS2) | restic repository |

The hard drives can spin down when idle because everything that is read often lives on the app SSD.

## Network

- No ports are forwarded on the home router.
- Devices join the tailnet; the server is reachable as `server.tailnet.example` (placeholder).
- Caddy serves each app on its own HTTPS name inside the tailnet, e.g. `photos.server.tailnet.example`.
- Sonos speakers and guests on the home Wi-Fi reach Navidrome/bonob and Immich share links over the local network.

## Boot and unlock flow

```mermaid
sequenceDiagram
    participant S as Server
    participant N as ntfy
    participant P as Admin phone
    S->>S: Boot OS (unencrypted SSD), start Tailscale
    S->>N: "BulutHome needs unlocking"
    N->>P: Push notification
    P->>S: Open unlock page over Tailscale, enter passphrase
    S->>S: Unlock LUKS disks, mount /srv/*
    S->>S: Start Docker apps
    S->>N: "BulutHome is up"
```

## Backup flow

1. ~03:00 a systemd timer starts the backup service.
2. Databases are dumped to `/srv/apps/dumps`.
3. restic backs up `/srv/apps` and `/srv/data` to `/srv/backup`.
4. Old snapshots are pruned according to the retention policy.
5. ntfy reports success or failure.
