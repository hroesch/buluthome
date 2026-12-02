# ADR-0003: Storage: one main drive plus one backup drive instead of RAID

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

We start with two identical hard drives. A common reflex is to mirror them (RAID 1). But RAID protects against only one thing, a drive dying, and it copies every mistake instantly: an accidental delete, ransomware or a corrupted file is mirrored to both drives within seconds. For a family the bigger risks are human error and bugs, not hardware.

## Options considered

### Option A: RAID 1 mirror of both drives
- ✅ Server keeps running if one drive dies
- ❌ No protection against deletion, corruption or ransomware
- ❌ Would still need a separate backup drive (a third disk)

### Option B: RAID 5 / RAIDZ with three or more drives
- ✅ More capacity efficiency and redundancy
- ❌ More drives to buy now; same "not a backup" problem
- ❌ More complex to manage and to recover

### Option C: One main data drive plus one backup drive
- ✅ Every night's backup is a separate, versioned copy we can roll back to
- ✅ Simple to understand and recover
- ❌ If the main drive dies, services are down until we restore (hours)
- ❌ Up to one day of changes can be lost (phones still hold the originals of new photos)

## Decision

We chose **Option C**. A real backup with history beats redundancy for a family server. Downtime of a few hours after a drive failure is acceptable.

## Consequences

- **Easier:** clear separation: `/srv/data` on the main drive, `/srv/backup` on the backup drive.
- **Harder:** a drive failure means a manual restore, so the restore runbook must be tested (Milestone M5).
- **Targets:** RPO (maximum data loss) about 24 hours; RTO (time to recover) to be measured in the restore test.
- **Follow-up:** RAID can be added later with extra drives if uptime becomes important.
