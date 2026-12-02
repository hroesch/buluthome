# ADR-0006: Remote access through Tailscale only, nothing exposed to the internet

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

Family members need the apps from anywhere: phones on mobile data, laptops while travelling. Any service reachable from the public internet is scanned and attacked within minutes, and keeping it safe is a constant job.

## Options considered

### Option A: Port forwarding on the home router plus a reverse proxy
- ✅ Works on any device without extra apps
- ❌ Every app's login page is exposed to the whole internet

### Option B: Cloudflare Tunnel
- ✅ No open ports; works without a VPN app
- ❌ Traffic, including photos, passes through a third party; upload size limits

### Option C: Self-managed WireGuard VPN
- ✅ Fully self-hosted
- ❌ Needs an open port and manual key management for every device

### Option D: Tailscale (WireGuard-based mesh VPN)
- ✅ No open ports at all; free personal plan covers our needs
- ✅ Sign-in with existing accounts, device approval, access rules as code
- ❌ Every device needs the Tailscale app
- ❌ Depends on Tailscale's coordination service (traffic itself is end-to-end encrypted)

## Decision

We chose **Option D: Tailscale only**. Settings: sign in with existing Google accounts, device approval switched on, ephemeral keys for borrowed laptops. The access policy lives in [`tailscale/`](../../tailscale/) as code. Inside the tailnet, Caddy gives each app an HTTPS address.

## Consequences

- **Easier:** zero open ports on the router, which removes the biggest risk for a home server.
- **Harder:** every family device must install Tailscale; remote relatives are invited by node sharing (see [ADR-0010](0010-family-and-guest-access.md)).
- **Follow-up:** if public photo sharing is needed later, an Immich public proxy behind Cloudflare Tunnel is an option (new ADR).
