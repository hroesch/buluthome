# ADR-0007: Backups with restic, nightly, to a local second drive

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

The backup must run automatically, keep older versions (to undo deletions), be encrypted, and tell us when it fails. We do not want a paid cloud backup subscription.

## Options considered

### Option A: rsync copy
- ✅ Simple, built in
- ❌ No history: a deleted file is deleted in the copy at the next run

### Option B: BorgBackup
- ✅ Mature, deduplicating, encrypted
- ❌ Fewer storage targets if we add off-site later

### Option C: restic
- ✅ Deduplicating, encrypted, snapshots with retention rules
- ✅ One tool for local disks today and cloud/remote targets later
- ✅ Single binary, good documentation
- ❌ Restores of very large repositories can be slow

### Option D: Duplicati
- ✅ Web UI
- ❌ Known for database corruption issues in the past

## Decision

We chose **restic**, run nightly (around 03:00) by a systemd timer: first dump the databases, then back up `/srv/apps` and `/srv/data` to the backup drive. ntfy reports success or failure.

## Consequences

- **Easier:** point-in-time restores; encrypted repository on an encrypted drive.
- **Harder:** both copies are in the same house. Fire, flood or theft of the whole box would lose everything except what is still on phones. **We accept this risk for now** because there is no budget for a third drive and we want no cloud subscription.
- **Follow-up:** a third drive kept off-site (e.g. with a relative) would complete the 3-2-1 rule. A backup is only proven after a restore test (Milestone M5).
