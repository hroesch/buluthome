# scripts/

Shell scripts run on the server, for example:

- `backup.sh`: dump databases, run restic, report via ntfy (Phase 5)
- unlock page / unlock helper (Phase 2)
- health checks (Phase 8)

Scripts read secrets from files outside the repo or from `.env` files; they never contain passwords.
