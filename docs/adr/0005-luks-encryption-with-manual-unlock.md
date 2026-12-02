# ADR-0005: LUKS encryption on all data, manual unlock via ntfy and Tailscale

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

The server will hold family photos, scanned documents and financial data. If the box or a drive is stolen, or a broken drive is sent back under warranty, nobody should be able to read it. At the same time the server must restart after a power cut without someone attaching a keyboard and screen.

## Options considered

### Option A: No encryption
- ✅ Simplest; starts automatically
- ❌ Anyone with the hardware can read everything

### Option B: Full-disk encryption with automatic unlock via TPM
- ✅ Protects removed drives; boots unattended
- ❌ A thief who takes the whole box also gets the key inside it

### Option C: Full-disk encryption with SSH unlock in early boot (dropbear)
- ✅ Everything encrypted, remote unlock possible
- ❌ Fiddly setup; the VPN isn't running yet at that stage, so remote unlock is hard

### Option D: Encrypt app and data disks with LUKS; keep a small OS disk unencrypted; unlock by hand through a push notification and a private unlock page
- ✅ All family data encrypted at rest
- ✅ OS, Tailscale and ntfy start on their own, so unlocking works from a phone anywhere
- ❌ After every reboot the apps stay down until an admin unlocks
- ❌ Custom unlock service to build and secure

## Decision

We chose **Option D**. The OS disk holds only the system, Tailscale and the unlock service. The app SSD and both hard drives use LUKS2. On boot, ntfy sends a push ("BulutHome needs unlocking"); an admin opens the unlock page over Tailscale, enters the passphrase, and the apps start.

## Consequences

- **Easier:** stolen or returned drives are unreadable.
- **Harder:** downtime after power cuts until someone unlocks. A lost passphrase means lost data, so each admin has their own LUKS key slot, including a backup admin outside the household, and a printed recovery key is sealed and stored safely.
- **Follow-up:** runbook [unlock-after-reboot](../runbooks/README.md); a UPS could reduce reboots later.
