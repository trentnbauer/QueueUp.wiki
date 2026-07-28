# Deployment

## Production stack

```sh
docker compose --env-file .env -f docker-compose.prod.yml up -d
```

This pulls the pre-built `app` image (serving both the API and the built frontend) from `ghcr.io/trentnbauer/queueup` and runs it alongside Postgres and Redis, all wired from the same `.env` — see [Configuration](Configuration) for every variable it needs. Postgres/Redis data live in named Docker volumes (not a host-mounted directory), so a fresh `docker compose up` after cloning doesn't need a `data/` folder set up first. On first boot the container runs `prisma db push` automatically to sync the database schema. Nothing is built locally - see [Pre-built images](#pre-built-images) below for where the image comes from and how to pin a specific one.

The image itself has a built-in health check (`HEALTHCHECK` in `docker/Dockerfile.server`, hitting `/healthz`, which verifies both Postgres and Redis connectivity — not just that the process is alive) — `docker ps` will show `healthy`/`unhealthy` once the container's had time to start, and `docker-compose.prod.yml` also gates `app` behind Postgres/Redis's own health checks so it doesn't start against a database that isn't ready yet.

## Running behind a reverse proxy

Most self-hosted setups put something in front of this container — a Cloudflare Tunnel, NGINX Proxy Manager, Traefik, etc. — so it isn't exposed to the internet directly. `TRUST_PROXY` (in `.env`) defaults to `true`, which tells Fastify to derive the client's real IP/protocol from the `X-Forwarded-For`/`X-Forwarded-Proto` headers your proxy sets, rather than the raw connection it sees (which is typically plain HTTP inside Docker even when the outside world reaches you over HTTPS). This affects two things:

- **Session cookies** are marked `Secure` only once TLS is confirmed via `X-Forwarded-Proto` — so sign-in still works whether the proxy talks HTTP or HTTPS to the container, as long as your proxy forwards that header (Cloudflare Tunnel and NGINX Proxy Manager both do this by default).
- **Rate limiting** buckets requests by client IP — without `TRUST_PROXY`, every request looks like it comes from the proxy's own IP, so all your users would share one rate-limit bucket.

Only set `TRUST_PROXY=false` if this container is exposed directly with nothing in front of it (those headers are otherwise attacker-controllable). Whichever proxy you use, make sure `APP_BASE_URL` and each configured sign-in method's `*_REDIRECT_URI` point at your real public HTTPS domain, not `localhost`.

## Backups

Postgres and Redis data live in named Docker volumes (`postgres`, `redis`), not a host-mounted directory — there's no built-in automated backup job. See [Configuration](Configuration#backups) for how to back up the named volumes yourself (a scheduled `pg_dump` inside the `postgres` container is the simplest option).

## Pre-built images

A GitHub Actions workflow (`.github/workflows/build-docker-image.yml`) builds and pushes multi-arch (`linux/amd64`, `linux/arm64`) images to `ghcr.io/trentnbauer/queueup`, capped at once per 24h via `schedule` (only actually builds/pushes if there are new commits since the last build) plus `workflow_dispatch` for an on-demand rebuild. Each build gets three tags:

- `latest` — always the most recent build
- `sha-<short-commit>` — the exact source commit
- `build-<N>` — the workflow run's number; monotonically increasing but not gap-free (a scheduled run with nothing new to publish is skipped rather than reusing the previous number)

To pin a specific build instead of always tracking `latest`, set `IMAGE_TAG` in `.env` to any of the tags above (e.g. `IMAGE_TAG=build-42`).

The running app reports exactly which build it is - `GET /api/version` (no auth required) returns `{"version": "build-<N>", "sha": "<full commit sha>"}`, and the same is shown in the web UI's footer, linked to that commit on GitHub.

## Health check details

`/healthz` (see `server/src/routes/health.ts`) checks Postgres (`SELECT 1`) and Redis (`PING`) directly rather than trusting connection-pool state, with a 3-second timeout per check so a fully unreachable dependency can't hang the endpoint. It returns `200` with `{"status":"ok","checks":{"database":"ok","redis":"ok"}}` when both are reachable, or `503` with `"error"` for whichever isn't.
