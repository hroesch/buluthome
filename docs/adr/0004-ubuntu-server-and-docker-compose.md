# ADR-0004: Ubuntu Server LTS with Docker Compose

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

We need an operating system and a way to run about ten apps side by side, keep them updated and rebuild them if the server dies. It should be well documented for beginners and the skills should be in demand.

## Options considered

### Option A: TrueNAS SCALE
- ✅ Strong storage features (ZFS), web UI
- ❌ Appliance-style; less general Linux learning; app system has changed often

### Option B: Unraid
- ✅ Very beginner-friendly
- ❌ Paid licence; proprietary

### Option C: Proxmox with virtual machines
- ✅ Great for experimenting with many systems
- ❌ Extra layer of complexity we don't need yet

### Option D: Ubuntu Server LTS with Docker Compose
- ✅ Most common server Linux; 5 years of security updates per LTS release
- ✅ Huge amount of tutorials; every app we want ships official Docker images
- ✅ Each app is a text file (`compose.yaml`) kept in Git: reproducible
- ❌ No web UI out of the box; more command line

### Option E: Kubernetes (k3s)
- ✅ Strong CV keyword
- ❌ Far too complex for one server; can be a later learning step

## Decision

We chose **Option D: Ubuntu Server LTS with Docker Compose**, one folder and one `compose.yaml` per app.

## Consequences

- **Easier:** server rebuild = install Ubuntu + clone this repo + restore data. Skills transfer directly to cloud VMs.
- **Harder:** we learn and use the command line; updates are our job (unattended-upgrades for the OS, planned updates for containers).
- **Follow-up:** Ansible could automate the OS setup later (Phase 8).
