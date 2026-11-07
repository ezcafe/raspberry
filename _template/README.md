# Stack template

Copy this folder to add a new Compose stack.

## Steps

1. Copy `_template` to a new folder name (for example `myapp`).
2. Copy `.env.example` to `.env` and set values.
3. Edit `docker-compose.yml` (image, ports, volumes, optional `db`).
4. Start: `docker compose up -d` from that folder.

## Conventions

| Topic | Rule |
|-------|------|
| Secrets | Only in `.env`. Commit `.env.example` with placeholders or safe demo defaults. |
| Time / port | Always `TZ` and `PORT`. |
| Postgres | Prefer `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. Do not put defaults in Compose. |
| OIDC | Prefer `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` (+ app-specific redirect URL). |
| Backup | Use repo `scripts/backup-databases.sh` + cron. Do not copy per-stack `db-backup` services unless you need in-container schedules. |
| Network | Leave services on the default Compose network. Use external `proxy` only when a tunnel/proxy must reach several stacks. |
| Publish | Prefer `127.0.0.1:${PORT}:…` when only Tailscale/tunnel should reach the UI. |

## Related

- Repo overview and active stacks: [../README.md](../README.md)
- Backup / restore: [../scripts/README.md](../scripts/README.md)
