# Raspberry

Homelab Compose stacks for a Raspberry Pi. One folder ≈ one stack.

## Active stacks

| Folder | Role |
|--------|------|
| `cloudflare-tunnel` | Cloudflare Tunnel |
| `dockge` | Compose UI (Docker socket) |
| `homeassistant` | Home Assistant + Mosquitto |
| `jotty` | Notes / checklists (OIDC) |
| `mazanoke` | Image tools |
| `miniflux` | RSS reader (OIDC) |
| `n8n` | Automation |
| `pihole` | DNS |
| `pocket-id` | OIDC / passkeys |
| `sure` | Finance app |
| `syncthing` | File sync |
| `tailscale` | Tailscale |
| `wud` | Image update watcher (Docker socket) |

Status folders (not day-to-day): `notUsing`, `notWorking`, `notArm64`.

## Add a stack (reuse)

1. Copy [`_template`](_template/) to a new folder name.
2. Follow [`_template/README.md`](_template/README.md).
3. Use shared env names below so backup scripts and OIDC stay consistent.

### Shared env keys (per-stack `.env`)

Do **not** use one mega-env for all stacks. Repeat only what that stack needs.

| Key | Purpose |
|-----|---------|
| `TZ` | Timezone |
| `PORT` | Host port for the main UI |
| `APP_URL` | Public base URL when set |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | Preferred Postgres names for **new** stacks |
| `DB_USER` / `DB_PASS` / `DB_NAME` / `DB_HOST` | Legacy names (still supported by backup scripts, e.g. miniflux) |
| `OIDC_ISSUER` / `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` | OIDC client (often against `pocket-id`) |

Generate secrets locally:

```bash
openssl rand -hex 32
```

### Secrets policy

- Commit `.env.example` only. Keep real values in `.env` (gitignored).
- Do not put passwords or `SECRET_KEY_BASE` defaults in Compose.
- Rotate any secret that was ever committed to git history.

### Postgres + backup reuse

- Prefer the commented `db` service in `_template` over inventing a new shape.
- Prefer [`scripts/backup-databases.sh`](scripts/README.md) + cron over copying `tiredofit/docker-db-backup` into every stack.

### Optional `proxy` network

Create once if several stacks should sit behind the same tunnel/proxy:

```bash
docker network create proxy
```

Uncomment `networks.proxy` in the stack Compose file and attach app services that the tunnel must reach.

## Backups

- **Manual backup/restore:** [scripts/README.md](scripts/README.md) (`backup-databases.sh`, `restore-databases.sh`).
- **Daily backup (cron):** same doc (example: 02:00).

## External Compose examples

- https://github.com/Haxxnet/Compose-Examples/tree/main/examples
- https://github.com/carteakey/server-compose
- https://github.com/docker/awesome-compose
