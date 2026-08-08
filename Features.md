# Features

## Personal Shelf vs. Communal Rooms

Every user has a private **Personal Shelf** — a backlog only they can see and manage, not scoped to any single platform beyond whichever systems the user has opted into owning (Profile Settings).

A **Communal Room** is a shared backlog for a group of people, scoped to a single platform (PC, Xbox One/Series, PS4/PS5, Switch, etc. — set when the room is created, changeable later by the Room Master). Rooms are invite-only by default: joining requires an invite code, generated per-room and rotatable from Room Settings. A Room Master can instead make a room **public** — it's listed for anyone to browse and join without an invite (via "Browse public rooms" in the Add Room dialog), while still showing up like any other room to its existing members.

A game can be moved between the Personal Shelf and a room (or between two rooms you're in) — the mover becomes the new "added by" attribution, since a shelf item is only manageable by whoever added it. A Room Master or Moderator can instead require **approval** for a room: a member's "add game" becomes a suggestion sitting in a queue until an elevated member approves (re-checked against the room's current platform at approval time, so a stale suggestion for a since-changed platform is dropped rather than silently added) or declines it.

## Adding games

Games are found via IGDB search (scoped to the room's platform, or your owned platforms on the Personal Shelf), by pasting a gg.deals link directly, or — Personal Shelf only — by scanning a physical game box's barcode with your phone's camera (UPC-A/UPC-E/EAN-13/EAN-8, decoded client-side, then looked up against a game via the ScanDex barcode-to-IGDB service). A game that's DLC/an expansion can be linked to its base game (browsable straight from the base game's detail modal), auto-adds the base game if it isn't already on the list, and is placed directly after its base game in list view rather than wherever score/status ordering would otherwise put it.

Steam accounts get a dedicated **Sync with Steam** flow (Personal Shelf), reachable from one on-demand modal rather than permanent grid tiles: import your Steam library (most-played-first, in batches, so a large library imports over several runs and skips anything already on your shelf), import your Steam wishlist (added as Wishlist, skipping duplicates), and scan for achievement-completed games not yet marked Beaten (see below) — or run all three at once via "Sync everything." All of this is available to anyone, not just Steam sign-in users: signing in another way (Discord, Google, OIDC) shows a "Link Steam Account" prompt that starts Steam sign-in just to link the account.

The same Import Library modal also offers **Import from other clients (Playnite)** — a step-by-step wizard for [Playnite](https://playnite.link/), a free desktop library manager that consolidates Steam, Epic, GOG, and other stores/emulators *and* your Xbox, PlayStation, and Switch libraries into one place. After installing Playnite and its QueueUp extension, the wizard generates a one-time setup code to paste into Playnite; QueueUp detects the moment Playnite actually uses that code and automatically advances to a confirmation screen, rather than trusting a manual "Done" click. From there, re-running the extension's "Push library to QueueUp" command in Playnite (there's no automatic sync yet) sends the current library over each time you want QueueUp to pick up changes.

Duplicate protection is scoped per list: the same game can exist once on your shelf and once in a room without conflict, but not twice in the same list.

## Voting

Every game gets a 5-point emoji scale for "how much do you want to play this":

| Value | Emoji | Meaning |
|---|---|---|
| 1 | 😴 | Not interested |
| 2 | 🙂 | Sure, why not |
| 3 | 😃 | Into it |
| 4 | 🤩 | Really want to |
| 5 | 🔥 | Drop everything |

Each game card shows a "squad votes" heatmap — every voter's avatar next to the emoji they picked — so it's clear who wants what, not just an aggregate score.

## Game status

A game is always in exactly one of seven statuses: **Wishlist**, **Backlog**, **Play Next**, **Playing**, **Beaten**, **Replay**, or **Dropped**. Clicking anywhere on a card that isn't another control opens a menu to jump directly to any status. Playing and Dropped each show a full-width strip across the card (replacing price/purchase info, which isn't relevant once you're playing or have dropped it); a beaten game shows a diagonal ribbon over the cover art — green "Beaten" normally, or gold "Clocked" instead if it's also 100% achievement-complete on Steam. Replay is its own status, not a re-run of Backlog — a beaten game queued to play again sits alongside the rest of the backlog and is just as eligible for Spin the Wheel/Ranked Queue.

A backlog game can carry a **play-after prerequisite** (e.g. "play Borderlands 1 before Borderlands 2") — while the prerequisite isn't yet Beaten, both the wheel and the ranked queue skip the dependent game; the "play after" picker suggests the closest earlier release from the same IGDB collection by default. For a game belonging to a series, the card also shows **franchise progress** (how many of that series' entries already added here are Beaten, out of how many are added). A **collecting dust** filter flags backlog games added 3+ months ago with no recent activity (no status change, edit, or vote in that window) — a year-round nudge distinct from Year in Review's once-a-year look-back. Wishlist/backlog games with a known future release date show up in a **Coming Soon** countdown strip, soonest-first; an unreleased game (future `releaseDate`, or only a future `releaseYear` on file) can't be picked by Spin the Wheel or Ranked Queue even if it's sitting in the backlog.

Every status transition is logged to a **play journal** (started/finished dates per playthrough, shown on the game's detail modal) — separate from the current-status field, so a game replayed twice gets two distinct entries instead of overwriting the last one.

## Adding games during play — deciding what's next

Two ways to pick from the backlog, both pulling from the same eligible pool (backlog + replay-queued, minus anything unreleased or blocked on an unmet prerequisite):

- **Pick a Game** (a header button, not a grid tile) opens **Spin the Wheel**: a slot-machine-style reveal in your choice of five presentations (Slot Machine, Loot Crate, Card Flip, Roulette Wheel, or Random — picks a different one of the first four each spin), configurable per room in Room Settings. Odds are weighted by vote score (diminishing returns via a square-root curve, so a heavily-voted game can't statistically crush the field — an unvoted game still always has some chance), doubled for a game whose primary genre differs from whatever's currently Playing or was most recently Beaten (nudging toward variety), and nudged up to 1.5x/down to 0.75x by the game's IGDB review score. A room can also set a **spin ownership cap** — a dollar threshold in Room Settings — so the wheel only draws from games every current member already owns, plus ones priced at or under that amount; games with no price on file yet get silently checked against Steam first. The reveal itself shows the winning game's price alongside it, and a confetti burst plays on landing.
- **Ranked Queue** is the deterministic sibling: the same eligible pool, browsable in priority order (vote score, ties broken by newest-added) instead of left to chance.

## Pricing and ownership

Live pricing (current price, all-time-low, last-refreshed timestamp) comes from gg.deals and is **PC/Steam-only** — gg.deals' API is keyed by Steam App ID, so a non-PC room (or a Personal Shelf game with no Steam match) never shows a live price regardless of platform. Pricing is fetched per-user currency/region and cached to avoid hammering the gg.deals API; a manual refresh button re-checks a single game's price on demand, rate-limited per game. A game's Steam match is normally automatic (IGDB's own Steam link, falling back to an exact-title Steam store search) but can be fixed by hand from a **manual match picker** when auto-match finds nothing or picks the wrong edition/remaster — it searches Steam's store directly and lets you pick the right release yourself. A game with no live match at all can instead carry a **manual fallback price**, shown prefixed with "~" to mark it as a user estimate rather than a fetched price — offered specifically when there's no live price to show.

You can set a target price to alert at — once the price drops to or below it, a notification fires (room-wide for a room game, just to you on the Personal Shelf) and the target clears so it doesn't re-fire later; an alert is skipped for anyone who already owns the game.

**Ownership** is tracked per platform, not just a flat yes/no: a room's ownership badge shows how many of its *current* members own the game on that room's specific platform, out of how many members there are, and a "fully owned by everyone" game jumps to the top of sort order (nothing left to buy). A parallel **wishlist overlap** signal shows how many current members also have a wishlisted game on their own Personal Shelf — a coordinated-group-buy nudge, shown once more than one member overlaps. A Steam library import counts as an automatic ownership claim (Steam import always implies PC).

## Room roles

Three roles per room member: **Room Master** (one per room; can rename/re-platform the room, add/remove members, change roles, delete the room, and transfer ownership), **Moderator** (can add members, view invite candidates, and approve/decline game suggestions if approval is required, but can't change roles or delete the room), and **Member** (can vote, add/remove games, leave the room). Ownership transfer is atomic — the outgoing Room Master steps down to Moderator rather than a room ever having zero owners.

Clicking a member in a room's member list expands their personal stats: how many games they've completed in that room, and how many they've 100%'d on Steam — "completed" is scoped to that room's games, while "100%'d" is a genuinely personal fact about the player's own Steam achievement progress.

## Co-op and room-size warnings

If a game's known max co-op player count is lower than the room's current member count, its card shows a warning. Separately, since QueueUp is meant for a small fixed squad rather than an open community, a room shows a banner once it grows past 4 members.

## Notifications

Room activity — games added, members joining, room renames/platform changes, ownership transfers, and room deletion — is logged and surfaced two ways: a badge on the "QU" button (top-left) with a dropdown feed (with a "Dismiss all" action), and a dot on the affected room's icon in the sidebar. Unread state is tracked per member per room; a member's own actions don't count against their own badge. Room deletion is delivered directly to each former member, since there's no room left to attach it to. A room can also configure a **Discord webhook** in Room Settings — every room notification is mirrored out to that Discord channel as a best-effort, one-way post (a bad/deleted webhook never blocks or fails the in-app notification it mirrors).

## Attribution

Every game card shows who added it (avatar + name), and the squad-votes heatmap shows who voted what — QueueUp leans into "who did what" being visible rather than anonymous, since it's built for a friend group, not strangers.

## Layout, view, and filtering

Each user can switch their Personal Shelf and every room between **grid** (cover-art tiles) and **list** view (a compact row showing review score, votes, ownership, and time-to-beat at a glance), independently of card density (how many tiles fit per row on a phone screen) and sidebar room-icon size — all from Profile Settings. Platform/genre/status filters and a search box live behind a single "Filters" button; a tag filter and the "collecting dust" toggle stay inline in the header. On the Personal Shelf, the platform filter groups by console brand rather than exact platform string — a PS4 game and a PS5 game both show up under one "PlayStation" pill (same idea for Xbox and Nintendo Switch generations), instead of needing a separate pill per specific console. Tags are personal (only whoever added a game may tag it), free-form per user, and filterable by name. On the Personal Shelf, a "select multiple" mode lets a status be applied — or games removed — across every selected game in one bulk action, respecting whatever filter is currently narrowing the visible list. The grid itself renders incrementally as you scroll rather than all at once, and search results load further pages automatically as you approach the bottom.

The Personal Shelf also has its own gear-icon **Shelf Settings** entry point in the header, matching Room Settings' pattern: your owned-platforms list (also editable from Profile Settings — this is just a closer-at-hand shortcut) and the CSV/JSON export.

## Dark / light mode

Toggleable from the profile menu; persists across sessions.

## Sign-in

Google, Discord, Steam, or any generic OIDC provider (Authelia, Keycloak, Authentik, etc.) — whichever have credentials configured show up as sign-in options, and a signed-in user can link additional providers to the same account from Profile Settings. See [Configuration](Configuration) for the env vars each one needs.

## Steam achievements and Year in Review

For a Steam-matched game, the detail modal shows each linked player's achievement progress: a compact pill-row per player in a room (percent complete), or an exact unlocked/total count with a progress bar on the Personal Shelf. A **Sync Completions from Steam** scan finds games that are 100% achievement-complete but not yet marked Beaten, presenting each as a reviewable, individually-dismissible suggestion rather than auto-marking anything.

**Year in Games**, from Profile Settings, is a personal, on-demand recap over a trailing 12 months: games finished (including how many were auto-detected via Steam completions), estimated hours, genre spread, which games ate the most hours, who you completed things with (grouped by room), achievements unlocked and the rarest ones earned (by global unlock percentage), and the squad's top-voted games. Each room also has its own **Year in Review** in Room Settings — a room-scoped counterpart built entirely from that room's already-loaded games (no extra fetch): every game the group Beat in the last 12 months, genre spread, and whichever game pulled the most vote weight in that window.

## Currently Playing dashboard

A dedicated page aggregates everything marked Playing or Play Next across the Personal Shelf and every room you're in, grouped by room, each tile linking straight into that room (or the shelf) to actually act on it.

## Data export and account deletion

From Profile Settings, "Download my data" produces a JSON export of your Personal Shelf and room games, votes, room memberships, linked sign-in providers, and owned-platforms preference. A room's own games can be exported (CSV or JSON) from Room Settings. Deleting your account is permanent and requires typing a confirmation phrase; it's blocked while you still own a room you haven't deleted or transferred first.

## Administration

Users with an email in `ADMIN_EMAILS` get an admin settings screen: integration credential management (gg.deals/IGDB/ScanDex keys, with a source indicator for whether a value comes from an env var or the database fallback), a user list with the ability to promote/demote admins or remove accounts, a room list with the ability to delete any room, an audit log of destructive admin actions (who did what, when — kept even if the acting admin's account is later deleted), and an export of the server's own recent application logs for troubleshooting.
