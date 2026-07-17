# Features

## Personal Shelf vs. Communal Rooms

Every user has a private **Personal Shelf** — a backlog only they can see and manage. Games there aren't scoped to any platform filter beyond whatever systems the user has opted into owning (Profile Settings).

A **Communal Room** is a shared backlog for a group of people, scoped to a single platform (PC, Xbox One/Series, PS4/PS5, Switch, etc. — set when the room is created, changeable later by the Room Master). Rooms are invite-only: joining requires an invite code, generated per-room and rotatable from Room Settings.

A game can be moved between the Personal Shelf and a room (or between two rooms you're in) — the mover becomes the new "added by" attribution, since a shelf item is only manageable by whoever added it.

## Adding games

Games are found via IGDB search (scoped to the room's platform, or your owned platforms on the Personal Shelf) or by pasting a gg.deals link directly. Adding a Steam game you already own is also possible in bulk via the **Import Steam Library** tile on the Personal Shelf — it pulls your most-played titles (most-played-first, in batches, so re-running it works through a large library over several runs) and skips anything already on your shelf. Available to everyone, not just Steam sign-in users: signing in another way (Discord, Google, OIDC) shows a "Link Steam Account" prompt that starts Steam sign-in just to link the account, then runs the import automatically once it succeeds.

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

A game is always in one of three states: **Backlog** (not started), **Playing** (currently being played), or **Done**. Clicking anywhere on a card that isn't another control (a link, button, vote, etc.) opens a menu to jump directly to any status, rather than cycling through them one click at a time. Playing shows a full-width banner across the card (replacing the price/purchase info, which isn't relevant once you're already playing it); Done shows a diagonal "Beaten" ribbon over the cover art. Admins can bulk-archive Done games older than 90 days (hidden from normal views, not deleted).

## Pricing

Games with a Steam app ID get live pricing from gg.deals: current price, an all-time-low price, and a "last refreshed" timestamp. Pricing is fetched per-user currency/region (set once at onboarding, changeable later) and cached in Redis to avoid hammering the gg.deals API. A manual refresh button re-checks a single game's price on demand, rate-limited per game to prevent abuse.

You can also set a target price to alert at - once the price drops to or below it, a notification fires (room-wide for a room game, just to you for a Personal Shelf game) and the target clears automatically so it doesn't re-fire on every later page load.

## Spin the Wheel

A tile that sits in the game grid itself (between the currently-Playing games and the rest of the backlog) rather than a toolbar button. Clicking it opens a slot-machine-style reel that scrolls through cover art and lands on a pick.

The pool is every backlog game in the room — votes weight the odds (twice the votes, twice as likely), and a game whose primary genre differs from the currently-Playing game(s) or the most recently completed game gets its effective weight doubled, nudging toward variety without ever fully overriding what the room actually voted for.

## Room roles

Three roles per room member: **Room Master** (one per room; can rename/re-platform the room, add/remove members, change roles, delete the room, and transfer ownership), **Moderator** (can add members and view invite candidates, but can't change roles or delete the room), and **Member** (can vote, add/remove games, leave the room). Ownership transfer is atomic — the outgoing Room Master steps down to Moderator rather than a room ever having zero owners.

## Co-op and room-size warnings

If a game's known max co-op player count is lower than the room's current member count, its card shows a warning. Separately, since QueueUp is meant for a small fixed squad (not an open community), a room shows a banner once it grows past 4 members.

## Notifications

Room activity — games added, members joining, room renames/platform changes, ownership transfers, and room deletion — is logged and surfaced two ways: a badge on the "QU" button (top-left) with a dropdown feed - which also has a "Dismiss all" action to clear it immediately instead of waiting for the flyout to close, and a dot on the affected room's icon in the sidebar. Unread state is tracked per member per room; a member's own actions don't count against their own badge. Room deletion is the one event with no room left to attach a notification to, so it's delivered directly to each former member instead.

## Attribution

Every game card shows who added it (avatar + name), and the squad-votes heatmap shows who voted what — QueueUp leans into "who did what" being visible rather than anonymous, since it's built for a friend group, not strangers.

## Dark / light mode

Toggleable from the profile menu; persists across sessions.

## Sign-in

Google, Discord, Steam, or any generic OIDC provider (Authelia, Keycloak, Authentik, etc.) — whichever have credentials configured show up as sign-in options. See [Configuration](Configuration) for the env vars each one needs.

## Administration

Users with an email in `ADMIN_EMAILS` get an admin settings screen: integration credential management (gg.deals/IGDB keys, with a source indicator for whether a value comes from an env var or the database fallback), a user list with the ability to remove accounts, a room list with the ability to delete any room, bulk-archiving old Done games, and an audit log of destructive admin actions (who did what, when — kept even if the acting admin's account is later deleted).
