# SquadQueue

A self-hosted game backlog and voting system for a friend group — a private **Personal Shelf** plus shared **Communal Rooms**, real pricing from gg.deals, and a 5-emoji voting scale to decide what to play next.

This wiki covers the app itself: what it does, how it's put together, and how to run it. For the day-to-day "clone it and go" instructions, the [README](https://github.com/trentnbauer/SquadQueue#readme) is the fastest path — this wiki goes deeper.

## Pages

- **[Features](Features)** — Personal Shelf vs. Communal Rooms, voting, pricing, room roles, notifications, Spin the Wheel, and everything else the app does today
- **[Getting Started](Getting-Started)** — local development setup, from a fresh clone to a running app
- **[Configuration](Configuration)** — every environment variable, what it's for, and which ones are required
- **[Deployment](Deployment)** — running the production Docker stack, including reverse proxy setup
- **[Architecture](Architecture)** — the monorepo layout, the stack, and a few of the bigger design decisions

## What SquadQueue is (and isn't)

SquadQueue exists to answer one question for a small group of friends: *what are we playing next?* It tracks a shared backlog per room, lets everyone vote on what they're in the mood for, pulls real pricing so "is it worth buying" isn't a separate lookup, and keeps a personal backlog for games that aren't a group decision.

It's deliberately **not** a chat app, a game library manager, or a general-purpose project tracker — no messaging, no calling, no arbitrary task lists. If a feature doesn't serve "help a small squad pick and track games together," it's out of scope.

## Status

This is an actively developed, self-hosted app (Node/TypeScript, Postgres, Redis) — see [Architecture](Architecture) for the stack and [Deployment](Deployment) for running it yourself.
