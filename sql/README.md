# sql/

SQL queries and views for the dashboards (Phase 7) and the signature project (Phase 8), for example:

- spending per month (Firefly III)
- photos per month (Immich)
- most-played albums (Navidrome)

All queries run as a **read-only** PostgreSQL role, so dashboards can never change app data.
