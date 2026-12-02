# BulutHome

**A self-hosted family cloud: photos, music, documents and finances on one quiet home server, reachable only through a private VPN and backed up every night.**

*Bulut* is Turkish for *cloud*. BulutHome replaces paid cloud subscriptions (Google One, Spotify) with open-source apps running on a small 4-bay server at home. It is also a learning project: it is built and documented the way an infrastructure team would do it, with architecture diagrams, decision records, runbooks and a project board.

> **Status:** Phase 0, planning and documentation. No hardware yet. Follow progress on the [project board](../../projects) and in the [milestones](../../milestones).

---

## Architecture

```mermaid
flowchart LR
    subgraph clients["Family devices"]
        phones["📱 Phones<br/>(iOS, Android)"]
        laptops["💻 Laptops<br/>(Windows, macOS)"]
    end

    subgraph home["Home network"]
        sonos["🔊 Sonos speakers"]
        guests["📷 Guests on home Wi-Fi"]
    end

    tailnet{{"Tailscale<br/>private VPN (WireGuard)"}}

    subgraph server["BulutHome server · Ubuntu Server LTS"]
        caddy["Caddy<br/>HTTPS reverse proxy"]
        subgraph apps["Docker Compose apps"]
            immich["Immich<br/>photos"]
            nextcloud["Nextcloud<br/>files"]
            navidrome["Navidrome + bonob<br/>music"]
            paperless["Paperless-ngx<br/>documents"]
            firefly["Firefly III<br/>budget"]
            ghostfolio["Ghostfolio<br/>investments"]
            grafana["Grafana<br/>SQL dashboards"]
            ntfy["ntfy<br/>push alerts"]
        end
        pg[("PostgreSQL")]
        restic["restic<br/>nightly backup"]
    end

    subgraph disks["Storage"]
        os["OS SSD<br/>unencrypted"]
        appssd[("App SSD<br/>🔒 LUKS")]
        main[("Main HDD<br/>🔒 LUKS")]
        backup[("Backup HDD<br/>🔒 LUKS")]
    end

    phones --> tailnet
    laptops --> tailnet
    tailnet --> caddy
    sonos --> navidrome
    guests -->|share links| immich
    caddy --> apps
    apps --> pg
    pg --- appssd
    apps --- main
    restic -->|every night| backup
    server --- os
```

**How to read it:** family devices reach the server only through Tailscale, so no port on the home router is open to the internet. Caddy gives every app its own HTTPS address. Only the small OS disk is unencrypted; app data, databases and both data drives are encrypted with LUKS and unlocked by hand after a reboot. Every night restic copies everything to the second drive.

More detail: [docs/architecture.md](docs/architecture.md).

## Services

| Service | What it does | Replaces | Phase | Status |
|---|---|---|---|---|
| [Immich](https://immich.app) | Photo and video backup from phones, albums, face search | Google Photos, iCloud Photos | 4, 6 | 🟡 Planned |
| [Nextcloud](https://nextcloud.com) | File sync for laptop folders | Google Drive | 6 | 🟡 Planned |
| [Navidrome](https://www.navidrome.org) + [bonob](https://github.com/simojenki/bonob) | FLAC music streaming, playable on Sonos | Spotify | 6 | 🟡 Planned |
| [Paperless-ngx](https://docs.paperless-ngx.com) | Scanned documents with full-text search | Paper folders | 6 | 🟡 Planned |
| [Firefly III](https://www.firefly-iii.org) | Household budget | Spreadsheets | 6 | 🟡 Planned |
| [Ghostfolio](https://ghostfol.io) | Stocks and ETF portfolio tracking | Broker apps | 6 | 🟡 Planned |
| [PostgreSQL](https://www.postgresql.org) + [Grafana](https://grafana.com) | SQL analytics and dashboards on our own data | — | 7 | 🟡 Planned |
| [ntfy](https://ntfy.sh) | Push notifications (unlock needed, backup result) | — | 2, 4 | 🟡 Planned |
| [Tailscale](https://tailscale.com) | Private VPN, access rules as code | Open ports | 3 | 🟡 Planned |
| [Caddy](https://caddyserver.com) | HTTPS reverse proxy | — | 3 | 🟡 Planned |
| [restic](https://restic.net) | Encrypted nightly backups | — | 5 | 🟡 Planned |

Status key: 🟡 Planned · 🔵 In progress · 🟢 Running · ⚪ Retired

## Roadmap

| Milestone | Outcome |
|---|---|
| **M0** Plan and document | Repo, decision records, architecture diagram, project board |
| **M1** Hardware and base OS | Server boots, SSH with keys only, drives pass burn-in tests |
| **M2** Storage and encryption | After a reboot, the server can be unlocked from a phone |
| **M3** Remote access | Server reachable from anywhere over Tailscale, zero open ports |
| **M4** Docker platform and Immich | Phones back up photos automatically |
| **M5** Backups, proven | A written and tested restore runbook |
| **M6** Migrate and add apps | All apps running and backed up, family using them |
| **M7** Data and SQL dashboards | Household dashboard built with SQL |
| **M8** Retire old services and grow | Subscriptions cancelled, signature project published |

## Skills practised

- **Linux administration:** Ubuntu Server, SSH hardening, users and permissions, firewall (ufw), automatic updates, systemd
- **Storage and security:** LUKS2 disk encryption, zero-trust networking with Tailscale, access control as code, TLS
- **Containers:** Docker, Docker Compose, secrets handling, volumes and networks
- **Reliability:** restic backups, restore testing, runbooks, RPO/RTO
- **Data:** PostgreSQL, SQL (joins, CTEs, window functions), least-privilege database roles, Grafana dashboards
- **Ways of working:** Git and GitHub, Markdown, Mermaid diagrams, Architecture Decision Records, Kanban with GitHub Projects

## Repository map

| Path | Contents |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Components, data flows, network and encryption layers |
| [`docs/hardware.md`](docs/hardware.md) | Parts list and BIOS settings |
| [`docs/adr/`](docs/adr/) | Architecture Decision Records: *why* things are the way they are |
| [`docs/runbooks/`](docs/runbooks/) | Step-by-step guides for rare or stressful tasks (unlock, restore, replace a drive) |
| [`docs/journal/`](docs/journal/) | Short learning notes per phase |
| [`compose/`](compose/) | One folder per app with its `compose.yaml` and `.env.example` |
| [`scripts/`](scripts/) | Backup, unlock and health-check scripts |
| [`systemd/`](systemd/) | Service and timer units |
| [`tailscale/`](tailscale/) | Tailnet access policy |
| [`sql/`](sql/) | Queries and views for dashboards |

## Secrets and privacy

This repository is public. It contains configuration and documentation only: **no passwords, keys, `.env` files, personal data or family photos.** Hostnames are placeholders such as `server.tailnet.example`. See [CONTRIBUTING.md](CONTRIBUTING.md) for the rules.

## License

[MIT](LICENSE)
