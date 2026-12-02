# ADR-0001: Self-host instead of Google One and Spotify

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

The household pays monthly for Google One (2 TB) and Spotify. Today we store about 200 GB of photos, videos and files, and the amount keeps growing. We want our family data under our own control, no recurring subscriptions, and a hands-on way to learn cloud and data skills.

## Options considered

### Option A: Keep the current subscriptions
- ✅ Zero effort, high availability, professional backups
- ❌ Recurring costs that grow with storage
- ❌ Data lives with third parties; no learning value

### Option B: Move to a different cloud provider (e.g. a privacy-focused one)
- ✅ Better privacy, still little effort
- ❌ Still a subscription; still no learning value

### Option C: Self-host on a home server with open-source apps
- ✅ No subscriptions after the one-off hardware cost
- ✅ Full control over data and formats
- ✅ A real project to learn Linux, containers, networking, backups and SQL
- ❌ We are responsible for uptime, security and backups
- ❌ Up-front hardware cost and time investment

## Decision

We chose **Option C: self-host**. Learning and data ownership are goals in their own right, and open-source apps (Immich, Nextcloud, Navidrome and others) are now mature enough for family use.

## Consequences

- **Easier:** no monthly bills; data in open formats we can move anywhere.
- **Harder:** we must design backups, security and recovery ourselves (see [ADR-0005](0005-luks-encryption-with-manual-unlock.md), [ADR-0006](0006-tailscale-only-remote-access.md), [ADR-0007](0007-restic-nightly-local-backups.md)). Losing Spotify means losing its recommendations and catalogue; music must be bought or ripped.
- **Follow-up:** subscriptions are cancelled only after several weeks of verified backups (Milestone M8).
