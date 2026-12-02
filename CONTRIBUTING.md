# Working in this repository

This repo is **public**. Anyone on the internet can read every file and every past commit. These rules keep the family and the server safe.

## 1. Never commit secrets

Never commit: passwords, `.env` files, API tokens, Tailscale auth keys, SSH private keys, LUKS passphrases or key files, recovery keys, database dumps.

Instead:

- Put real values in a `.env` file next to the app's `compose.yaml`. `.gitignore` already blocks it.
- Commit a `.env.example` with the same variable names and **placeholder** values, e.g. `DB_PASSWORD=change-me`.
- Store real passwords in a password manager.

**If a secret is committed by accident:** treat it as leaked even if you delete it right away, because Git history keeps it. Change the password or revoke the key first, then clean up the file.

## 2. Keep personal data out

- No family photos, documents, real names, addresses, email addresses or phone numbers.
- Use placeholder hostnames like `server.tailnet.example` and `photos.server.tailnet.example`.
- Screenshots for the docs: use test data, or blur personal content.
- Drive serial numbers: last four digits only.

## 3. Safety nets on GitHub

In **Settings → Code security**, switch on **Secret scanning** and **Push protection** (free for public repos). GitHub then blocks pushes that contain known secret formats.

## 4. How work flows

1. Every task is an **issue** on the project board, in a milestone (M0–M8) with a phase label.
2. Work happens on a **branch**, e.g. `phase-1/ssh-hardening`.
3. Open a **pull request** and reread the diff, especially for secrets.
4. Reference the issue in the PR or commit: `Closes #12`. Merging closes the issue automatically.

## 5. Decisions

Important or hard-to-reverse decisions get an ADR in [`docs/adr/`](docs/adr/) using the [template](docs/adr/0000-template.md). Never edit an accepted ADR; write a new one that supersedes it.

## 6. Commit messages

Short, present tense, saying what the change does: `Add restic backup timer`, `Document BIOS watchdog setting`.
