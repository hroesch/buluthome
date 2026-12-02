# ADR-0010: Family and guest access model

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

Different people need different access: the two household admins need everything; a backup admin outside the household must be able to recover the system; guests at a party want to upload photos; relatives in other cities want to see albums. Every extra access path is a security risk ([ADR-0006](0006-tailscale-only-remote-access.md) keeps the server off the internet).

## Options considered

### Remote family
- **A: Tailscale node sharing plus their own Immich login.** Secure, no open ports; relatives install Tailscale once.
- **B: Public link via Cloudflare Tunnel and an Immich public proxy.** No app needed; but opens a public entry point.

### Guests
- **Immich share links on the home Wi-Fi:** guests can upload to one album while they are at home, without an account.

## Decision

- **Admins:** two household admins with full access; one backup admin outside the household with their own Tailscale admin role, their own LUKS key slot and a sealed copy of the recovery key.
- **Remote family:** Option A, Tailscale node sharing plus their own Immich account.
- **Guests:** Immich share links, only on the home network.

## Consequences

- **Easier:** no public exposure; each person has their own login that can be revoked alone.
- **Harder:** relatives need help installing Tailscale once; guests cannot upload after they leave.
- **Follow-up:** runbook "add a family member"; revisit option B in a new ADR if relatives struggle with Tailscale.
