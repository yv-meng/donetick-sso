# Donetick Chore Hub (donetick-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Donetick.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/status` probes the configured upstream Donetick
  `/api/health` endpoint (default `http://127.0.0.1:8080`).
- **Webhook bridge**: `POST /v2/proxy/donetick-sso/api/webhook` normalizes Donetick event payloads
  (`type`/`action` or `event` strings; `chore`/`task`/`list`/`user`/`data` blocks):
  - chores: `chore-created`/`chore-updated`/`chore-completed`/`chore-assigned` (low),
    `chore-deleted`/`chore-reopened`/`chore-event` (medium), `chore-overdue`/`chore-error` (high)
  - lists: `list-created`/`list-updated` (low), `list-event` (medium), `list-deleted` (high)
  - users / auth: `user-created`/`user-updated` (medium), `user-deleted`/`login-failed` (high),
    `login-success` (low)
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=donetick-sso --name="Donetick Chore Hub" \
  --adapter=donetick --upstream=http://127.0.0.1:8080 \
  --repo=https://github.com/yv-meng/donetick-sso --version=1.0.0
python3 test_deb_local.py donetick-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/donetick-sso.sock` | TOS platform proxy |
| `/usr/local/donetick-sso/data`, `logs` | config + audit logs |
| system user/group `donetick-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
