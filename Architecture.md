# Architecture

## Stack

- **Server**: Fastify (Node/TypeScript), Prisma ORM over PostgreSQL, ioredis for caching + sessions, `openid-client` for OAuth/OIDC sign-in, Zod for env validation, `@fastify/rate-limit` for abuse protection
- **Web**: React 18 + Vite, TanStack Query for server state, React Router, plain CSS Modules (no UI framework)
- **Infra**: Docker (single server image serving both the API and the built frontend), Postgres, Redis

## Monorepo layout

```
packages/shared/   # Types and constants shared by server and web (Game, Room, VOTE_SCALE, ...)
server/            # Fastify API
  src/routes/       # One file per resource: rooms, games, gameSuggestions, tags, notifications, admin, auth, health, version
  src/services/     # Business logic - roomAccess, gameIntake, gameOwnership, notifications, pricing, barcodeService, IGDB client, ...
  src/jobs/         # Scheduled work - priceAlertJob (periodic price/ATL check against target prices)
  src/config/       # Zod-validated env parsing (env.ts) + the env-var-or-DB-setting resolver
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

**Identity**: `User` is the root identity (one row per sign-in, `oidcSub` unique). A user can link additional OAuth providers via `LinkedIdentity` (Steam is the exception — linking Steam writes `User.steamId64` instead, so the pre-existing Steam-import path didn't need to change). `GameOwnership` and `AchievementCompletion` are both keyed by `(userId, igdbId)` rather than a specific `Game` row — ownership and "100%'d before" are facts about the user and the *title*, not about any one shelf/room listing of it, so they apply everywhere that igdbId shows up. `GameOwnership.platforms` (a `RoomPlatform[]`) scopes which platform(s) an ownership claim covers, so owning a title on Switch doesn't mark it owned in a PC room; an empty array means "platform unknown" (every pre-existing row, from before this field existed) and is treated as owned everywhere, for backward compatibility.

**Rooms**: `User` → `RoomMember` (join row carrying a `RoomRole` — `room_master` / `moderator` / `member` — plus a `notificationsReadAt` cursor for that member's unread count) → `Room`. A `Room` is scoped to one `RoomPlatform` (pc, xbox_360/one/series, ps3/4/5, switch/switch2), can be invite-only or public (`isPublic`, joinable without a code), can require suggestion-approval for plain Members (`requireGameApproval`, see `GameSuggestion` below), has an optional Discord webhook for one-way notification egress, a dollar threshold for Spin the Wheel/Ranked Queue's "or it's cheap enough" candidate pool (`spinOwnershipMaxPrice`), and a `spinWheelTheme` (slot/crate/card_flip/roulette/random).

**Games**: A `Game` belongs to either a `Room` (`roomId` set) or a user's Personal Shelf (`roomId: null`, scoped by `addedBy`) — never both, and the same `igdbId` can't appear twice in the same scope. `status` is one of seven `GameStatus` values: `backlog`, `playing`, `done`, `dropped` (bounced off, kept separate from `done` so it doesn't pollute completion stats), `wishlist` (not yet owned, tracked so price/ATL alerts are useful pre-purchase), `replay` (beaten before, queued again), and `play_next` (a deliberate "up next" pick, shown in the same strip as `playing`). A game can point at a `prerequisiteGameId` (organizational "play this first," not enforced at write time) and/or a `baseGameId` (structural DLC-to-base-game link, auto-created at intake). `PlayLog` gives status transitions their own history — a dated `startedAt`/`finishedAt` entry per playthrough attempt, since `status` alone has no memory and a Replay used to silently overwrite it. `GameSuggestion` is a lightweight pending-approval row (its own table, not a `GameStatus` value) for rooms with `requireGameApproval` on; approving one creates the real `Game` via the normal intake path. `Tag`/`GameTag` is a per-user many-to-many label layered on top of status — personal filing, not visible to other room members even on a shared room game.

**Voting & activity**: `Vote` is a per-(game, user) row, 1-5, enforced by both the API and a DB-level CHECK constraint applied at boot (Prisma's schema DSL has no CHECK support). `Notification` rows are either room-scoped (shared feed, read state via `RoomMember.notificationsReadAt`) or addressed directly to one `recipientId` (used only when the room itself no longer exists, i.e. deletion), for one of several `NotificationType`s (game/member/room-change events, `price_drop`, `game_suggested`).

**Admin**: `AdminAuditLog` is an append-only trail of destructive admin actions (actor/target snapshotted as labels so an entry survives account deletion). `AppSetting` is a plain key-value fallback store for admin-configurable integration credentials (gg.deals/IGDB/ScanDex keys) left unset as env vars.

## A few deliberate design decisions

- **Schema sync via `prisma db push`, not migrations.** There's no migration history yet — the schema is applied directly on container start. This is a Milestone-1 tradeoff, not a permanent choice; a real migration history is expected before this app has data worth protecting from a schema mistake.
- **Redis failures fail fast, not slow.** Since Redis backs both session storage and price caching, a hung Redis connection would otherwise stall every request (session lookup runs on every request). The client sets a `commandTimeout` so an outage surfaces immediately instead of hanging, and the rate-limiter is configured to skip its check on a store error rather than block all traffic behind a dependency that's down.
- **IGDB for identity, gg.deals for price.** Game search, cover art, platform data, and Steam App ID resolution all come from IGDB; gg.deals' official Prices API is only ever queried once a Steam App ID is already known. Nothing scrapes gg.deals' website.
- **No real-time push.** The UI refetches after actions (React Query) rather than maintaining websocket connections — deliberately simple for an app used by a handful of people in the same room, not a live multiplayer surface.
- **Voting only, no comments/chat.** Deliberately out of scope — QueueUp tracks a backlog and a preference signal, not a discussion.
- **Attribution is visible by design.** Who added a game and who voted what shows up directly (avatar badges, a votes heatmap) rather than being anonymized — this is a small-group tool, not a public one.
