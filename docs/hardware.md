# Hardware

> Status: **not bought yet.** The exact model will be recorded here and in a new ADR once chosen.

## Requirements (from [ADR-0002](adr/0002-4-bay-box-with-plain-linux.md))

- 4 drive bays, low power, quiet enough for a living space
- At least one M.2 slot for an app/database SSD, plus a small OS SSD
- Runs plain Ubuntu Server
- Wired Ethernet to the home router

## Parts

| Part | Model | Date bought | Price paid | Notes |
|---|---|---|---|---|
| Server box | _tbd_ | | | |
| OS SSD | _tbd_ | | | unencrypted |
| App SSD | _tbd_ | | | LUKS |
| Main HDD | _tbd_ (NAS-rated, CMR) | | | serial last 4: `xxxx` |
| Backup HDD | _same model as main_ | | | serial last 4: `xxxx` |
| LAN cable | Cat 6 | | | |

> Only record the **last four digits** of drive serial numbers, enough to tell drives apart.

## BIOS / firmware settings

_To be filled in during Phase 1 (e.g. watchdog, boot order, power-on after power loss)._

## Burn-in test results

_To be filled in during Phase 1 (SMART long test, full read/write pass)._
