# Architecture Decision Records

An **Architecture Decision Record (ADR)** is a short page that captures one important decision: the problem, the options, what we chose and what it costs us. Real engineering teams use ADRs so that anyone joining later can understand *why* the system looks the way it does, not only *what* it looks like.

Format: [0000-template.md](0000-template.md) (a lightweight version of [MADR](https://adr.github.io/madr/)).

| # | Decision | Status |
|---|---|---|
| [0001](0001-self-host-instead-of-cloud.md) | Self-host instead of Google One and Spotify | Accepted |
| [0002](0002-4-bay-box-with-plain-linux.md) | Hardware: 4-bay low-power box running plain Linux, not the vendor OS | Accepted |
| [0003](0003-main-plus-backup-drive-instead-of-raid.md) | Storage: one main drive plus one backup drive instead of RAID | Accepted |
| [0004](0004-ubuntu-server-and-docker-compose.md) | Ubuntu Server LTS with Docker Compose | Accepted |
| [0005](0005-luks-encryption-with-manual-unlock.md) | LUKS encryption on all data, manual unlock via ntfy and Tailscale | Accepted |
| [0006](0006-tailscale-only-remote-access.md) | Remote access through Tailscale only, nothing exposed to the internet | Accepted |
| [0007](0007-restic-nightly-local-backups.md) | Backups with restic, nightly, to a local second drive | Accepted |
| [0008](0008-immich-for-photos.md) | Photos in Immich with a year/month storage template | Accepted |
| [0009](0009-flac-music-with-navidrome-and-bonob.md) | Music in FLAC, served by Navidrome and bonob for Sonos | Accepted |
| [0010](0010-family-and-guest-access.md) | Family and guest access model | Accepted |

New decisions take the next free number.
