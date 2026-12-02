# compose/

One folder per app, each with:

- `compose.yaml`: the Docker Compose definition (committed)
- `.env.example`: every setting the app needs, with **placeholder** values (committed)
- `.env`: the real values and passwords (**never committed**, ignored by `.gitignore`)

Planned folders: `ntfy/`, `caddy/`, `immich/`, `nextcloud/`, `navidrome/`, `paperless/`, `firefly/`, `ghostfolio/`, `grafana/`.
