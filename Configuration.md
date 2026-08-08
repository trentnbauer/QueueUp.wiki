# Configuration

All configuration lives in `.env` (copy from `.env.example`, which is gitignored so your real values never get committed).

## Core

| Variable | Default | Notes |
|---|---|---|
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `squadqueue` / `changeme` / `squadqueue` | Only used by the local Postgres container - change the password before deploying anywhere real |
| `DATABASE_URL` | — | Full Postgres connection string the server actually connects with |
| `REDIS_URL` | — | Used for price-check caching and sessions |
| `PORT` | `3000` | Port the API listens on |
| `APP_BASE_URL` | `http://localhost:5173` | The web app's public URL - used for CORS and OAuth redirect construction |
| `BASE_PATH` | — (root hosting) | Serves the whole app under a path prefix instead of domain root - e.g. `mydomain.com/queueup`. Optional, defaults to root hosting; accepts `queueup`, `/queueup`, or `/queueup/` (all normalize the same way). Works against the published image with no rebuild - see [Deployment](Deployment#hosting-on-a-sub-path) |
| `SESSION_SECRET` | — | Long random string signing session cookies. Generate one, don't leave the placeholder |
| `TRUST_PROXY` | `true` | Whether to trust `X-Forwarded-For`/`X-Forwarded-Proto` from a reverse proxy in front of the container. See [Deployment](Deployment) for why this matters. Accepts `true`/`false`, a trusted hop count, or an IP/CIDR (comma-separated) to lock it to a known proxy |
| `ALLOW_DESTRUCTIVE_SCHEMA_PUSH` | unset | Container start runs `prisma db push` to sync the schema; a change `prisma db push` can't apply non-destructively (e.g. it can't tell a column rename from a drop+add) makes the container refuse to start rather than risk silent data loss. Set to `true` for exactly the one boot where you've reviewed the change and want it applied, then unset it again |

## Sign-in methods

Configure one or more — the login screen shows a button for each one that's fully filled in. All are optional, but you need at least one unless `DEV_FAKE_AUTH=true`.

| Variable | Notes |
|---|---|
| `OIDC_ISSUER_URL` / `OIDC_CLIENT_ID` / `OIDC_CLIENT_SECRET` / `OIDC_REDIRECT_URI` / `OIDC_SCOPES` | Any standards-compliant OIDC provider - Authelia, Keycloak, Authentik, etc. |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` / `GOOGLE_REDIRECT_URI` | OAuth client from [console.cloud.google.com](https://console.cloud.google.com/) → APIs & Services → Credentials |
| `DISCORD_CLIENT_ID` / `DISCORD_CLIENT_SECRET` / `DISCORD_REDIRECT_URI` | Application from [discord.com/developers/applications](https://discord.com/developers/applications) → OAuth2 |
| `STEAM_API_KEY` / `STEAM_REDIRECT_URI` | Key from [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) - Steam uses OpenID 2.0, not OAuth2, so there's no client id/secret. Steam accounts have no email; users signing in with Steam get a placeholder one |
| `DEV_FAKE_AUTH` | `false` in any real deployment. When `true`, every request is signed in as a hardcoded dev user and **everyone is treated as admin** - never enable this outside local development |

Each method's `*_REDIRECT_URI` must exactly match what's registered with that provider (swap `localhost:3000` for your real domain in production).

## Administration

| Variable | Notes |
|---|---|
| `ADMIN_EMAILS` | Comma-separated list of emails granted admin access. Re-checked on every login, so adding/removing an admin just means editing this and having them sign in again. Ignored (everyone is admin) when `DEV_FAKE_AUTH=true` |

## Integrations

| Variable | Notes |
|---|---|
| `GGDEALS_API_KEY` | Free key from your [gg.deals](https://gg.deals/api/) account settings. Used for live Steam (PC-only) pricing - see [Features](Features#pricing) for why a non-PC room never shows a gg.deals price regardless of this key |
| `GGDEALS_DEFAULT_REGION` | `us` by default - the region used for pricing when a user hasn't set their own currency/region preference |
| `IGDB_CLIENT_ID` / `IGDB_CLIENT_SECRET` | Free Twitch developer app at [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps) (Category: "Application Integration"). Used for game search, cover art, platform data, and Steam App ID lookups |
| `SCANDEX_API_KEY` | Free (during launch) access token from [scandex.gamery.app](https://scandex.gamery.app) - a third-party barcode-to-IGDB lookup used by Add Game's camera-scan option (scan a physical game's box to add it - Personal Shelf only). Fully optional: unlike the other integrations here, the rest of the app works fine without it - an unset key just disables the scan button, normal search is unaffected |

`GGDEALS_API_KEY`, the IGDB credentials, and `SCANDEX_API_KEY` are all optional as env vars — if left blank, an admin can instead set them as a database-stored fallback from the app's Settings panel (Integrations section). An env var, if set, always takes precedence over the DB-stored value.

## Steam playtime tracking

| Variable | Default | Notes |
|---|---|---|
| `PLAYTIME_TRACKING_ENABLED` | `false` | Requires `STEAM_API_KEY` above. When `true`, QueueUp polls each Steam-linked member's playtime every few hours and nudges them to mark a game Playing or Beaten based on it, on the Personal Shelf. Only works for a Steam account whose games list is public in their Steam privacy settings — a private profile just returns nothing, silently |

## Backups

`docker-compose.prod.yml` runs a dedicated `backup` service alongside Postgres/Redis: a plain shell loop (`docker/backup-entrypoint.sh`, reusing the `postgres:18-alpine` image so `pg_dump` always matches the server's major version) that dumps the database on an interval, gzips it, and prunes old dumps.

| Variable | Default | Notes |
|---|---|---|
| `BACKUP_INTERVAL_HOURS` | `24` | How often a dump runs |
| `BACKUP_RETENTION_COUNT` | `14` | How many of the newest dumps to keep per database name; older ones are deleted each rotation |

Dumps land in `${DATA_DIR:-./data}/backups` on the host (same named-volume-per-directory pattern as Postgres/Redis's own data) as `<db-name>-<UTC timestamp>.sql.gz`. A dump is written to a temp file and only gzipped/renamed on success, so a run that dies partway (disk full, container killed mid-dump) can't be mistaken for a valid backup or picked up by rotation. Redis isn't backed up — it's only a cache/session store here, not worth it on its own.

## Production image

| Variable | Default | Notes |
|---|---|---|
| `IMAGE_TAG` | `latest` | Which published image tag `docker-compose.prod.yml` pulls - see [Deployment](Deployment#pre-built-images) for the available tags and how to pin one |

## Reference

`.env.example` in the repo root is the source of truth and includes inline comments for every one of these — this page is a reference, not a replacement for reading it.
