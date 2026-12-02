# systemd/

systemd unit files installed on the server, for example:

- `backup.service` + `backup.timer`: nightly backup at ~03:00 (Phase 5)
- `unlock.service`: sends the "needs unlocking" push and serves the unlock page after boot (Phase 2)
