# ADR-0009: Music in FLAC, served by Navidrome and bonob for Sonos

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

Replacing Spotify means owning a music library. Music must play on phones and on the home Sonos speakers. The file format we choose now is hard to change later without re-buying or re-ripping.

## Options considered

### Format
- **MP3 / AAC:** small files, but lossy: can never be converted to higher quality later.
- **FLAC:** lossless and open; about 3× bigger, but can be converted to any other format at any time.

### Server
- **Plex / Jellyfin:** full media servers, heavier, music is a side feature.
- **Navidrome:** lightweight, music-only, Subsonic API with many phone apps.

### Sonos
- **bonob:** bridges a Subsonic server (Navidrome) to Sonos as a music service.

## Decision

We store music in **FLAC** and serve it with **Navidrome**, with **bonob** to make it appear in the Sonos app.

## Consequences

- **Easier:** best quality kept forever; any phone Subsonic client works; Navidrome's play history feeds the SQL dashboards (Phase 7).
- **Harder:** roughly 0.5–1 TB for a large library; Sonos talks to bonob over the home network.
- **Follow-up:** the signature project (music + photos per period) uses Navidrome play counts.
