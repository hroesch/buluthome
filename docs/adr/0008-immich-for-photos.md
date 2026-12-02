# ADR-0008: Photos in Immich with a year/month storage template

- **Status:** Accepted
- **Date:** 2026-12-02
- **Deciders:** household admins

## Context

Photos are the most important data. We need automatic upload from iPhone and Android, shared albums, search, and a way to import existing libraries from Google Photos and iCloud while keeping albums and dates.

## Options considered

### Option A: Nextcloud Photos / Memories
- ✅ One app for files and photos
- ❌ Phone backup and browsing feel slower; fewer photo features

### Option B: PhotoPrism
- ✅ Good search and metadata
- ❌ Weaker mobile apps; no automatic phone backup built in

### Option C: Immich
- ✅ Closest to Google Photos: background upload, faces, maps, shared albums, share links
- ✅ Very active development, large community
- ❌ Fast-moving project: updates need release notes read first

## Decision

We chose **Immich**, managing its own library with a storage template of `{{y}}/{{MM}}/…`, so files on disk are readable without Immich. Import Google Photos via Google Takeout and **immich-go** (keeps albums and dates). Import iCloud photos via an Apple export.

## Consequences

- **Easier:** familiar experience for the family; plain year/month folders as a fallback.
- **Harder:** Immich must be updated with care; machine learning (faces) uses RAM, so it may be scheduled at night.
- **Follow-up:** count-based validation after migration (Milestone M6) before anything is deleted from Google or iCloud.
