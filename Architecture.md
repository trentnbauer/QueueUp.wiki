# Architecture

## Stack

- **Server**: Fastify (Node/TypeScript), Prisma ORM over PostgreSQL, ioredis for caching + sessions, `openid-client` for OAuth/OIDC sign-in, Zod for env validation, `@fastify/rate-limit` for abuse protection
- **Web**: React 18 + Vite, TanStack Query for server state, React Router, plain CSS Modules (no UI framework)
- **Infra**: Docker (single server image serving both the API and the built frontend), Postgres, Redis

## Monorepo layout

```
packages/shared/   # Types and constants shared by server and web (Game, Room, VOTE_SCALE, ...)
server/            # Fastify API
  src/routes/       # One file per resource: rooms, games, notifications, admin, auth, health
  src/services/     # Business logic - roomAccess, gameIntake, notifications, pricing, IGDB client, ...
  src/db/           # Prisma schema + client
  src/plugins/      # Fastify plugins - auth, session
web/                # React app
  src/components/   # UI components (mostly one .tsx + one .module.css per component)
  src/views/        # Route-level pages - ShelfView, RoomView, SettingsView, JoinRoomView
  src/hooks/        # Data-fetching hooks (React Query wrappers)
  src/context/      # App-wide state - auth, active view, filters, theme, currency/region
  src/api/          # Thin fetch wrappers per resource, matching server/src/routes/*
docker/             # Dockerfile + entrypoint (the compose files live at the repo root)
```

`packages/shared` is what keeps the API and frontend from drifting apart on shapes like `Game` or `NotificationType` — both `server` and `web` import from it rather than each defining their own copy.

## Data model (high level)

`User` → `RoomMember` (join table with a `role`) → `Room`. A `Game` belongs to either a `Room` (via `roomId`) or a user's Personal Shelf (`roomId: null`, scoped by `addedBy` instead) — never both, and the same `igdbId` can't appear twice in the same scope. `Vote` is a per-(game, user) row on a 1-5 scale. `Notification` rows are either room-scoped (shared by every current member, read-state tracked via a `notificationsReadAt` cursor on `RoomMember`) or addressed directly to one recipient (used only when the room itself no longer exists, i.e. room deletion). `AdminAuditLog` is an append-only trail of destructive admin actions, kept even if the acting admin's account is later deleted.

## A few deliberate design decisions

- **Schema sync via `prisma db push`, not migrations.** There's no migration history yet — the schema is applied directly on container start. This is a Milestone-1 tradeoff, not a permanent choice; a real migration history is expected before this app has data worth protecting from a schema mistake.
- **Redis failures fail fast, not slow.** Since Redis backs both session storage and price caching, a hung Redis connection would otherwise stall every request (session lookup runs on every request). The client sets a `commandTimeout` so an outage surfaces immediately instead of hanging, and the rate-limiter is configured to skip its check on a store error rather than block all traffic behind a dependency that's down.
- **IGDB for identity, gg.deals for price.** Game search, cover art, platform data, and Steam App ID resolution all come from IGDB; gg.deals' official Prices API is only ever queried once a Steam App ID is already known. Nothing scrapes gg.deals' website.
- **No real-time push.** The UI refetches after actions (React Query) rather than maintaining websocket connections — deliberately simple for an app used by a handful of people in the same room, not a live multiplayer surface.
- **Voting only, no comments/chat.** Deliberately out of scope — SquadQueue tracks a backlog and a preference signal, not a discussion.
- **Attribution is visible by design.** Who added a game and who voted what shows up directly (avatar badges, a votes heatmap) rather than being anonymized — this is a small-group tool, not a public one.
