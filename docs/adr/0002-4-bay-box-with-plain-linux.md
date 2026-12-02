# ADR-0002: Hardware: 4-bay low-power box running plain Linux, not the vendor OS

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

The server runs 24/7 in a living space, so it must be quiet and use little power. It needs room for at least two hard drives plus fast SSD storage for apps and databases. We want to learn general Linux skills that transfer to jobs, not one vendor's interface.

## Options considered

### Option A: Classic NAS with its own OS (e.g. Synology DSM)
- ✅ Polished web UI, easy setup
- ❌ Skills are vendor-specific; app choice limited to the vendor's catalogue
- ❌ Weaker hardware for the price

### Option B: Mini PC with external USB drives
- ✅ Cheap and small
- ❌ USB drives are less reliable for 24/7 use; cable clutter

### Option C: 4-bay low-power box (Intel N100 class or similar) running plain Linux
- ✅ Internal bays for drives, M.2 slots for SSDs, low power
- ✅ Standard Linux: every skill transfers to servers and the cloud
- ❌ No vendor support for our setup; some boxes need BIOS tweaks to run another OS

### Option D: Self-built tower PC
- ✅ Most flexible and upgradeable
- ❌ Larger, louder, more power, more parts to choose

## Decision

We chose **Option C**: a 4-bay low-power box with SSD storage, running plain Ubuntu (see [ADR-0004](0004-ubuntu-server-and-docker-compose.md)) instead of the vendor's operating system. The specific model will be recorded in a separate ADR once bought, because prices changed a lot in 2026.

## Consequences

- **Easier:** standard Linux tooling; two free bays for future growth.
- **Harder:** we install and maintain the OS ourselves; vendor watchdog or BIOS settings may need changing (documented in [hardware.md](../hardware.md)).
- **Follow-up:** ADR for the exact model; Milestone M1 burn-in tests.
