# New Repo Bootstrap & Release Playbook

**This is a template for future repos, not an active task list for this one.** SquadQueue
and FilmCalc are already set up and must never be modified by anything in this file — it
lives here purely for reference. To use it: copy this file into a brand-new repo's root
as `CLAUDE.md` and execute it *there*.

## How to execute this playbook

- Work through the numbered phases below **strictly in order**. Don't start phase N+1
  while phase N still has unfinished work.
- Each phase is a `##` section. The moment a phase is genuinely complete — verified, not
  just attempted — **delete that entire section from this file** and commit it (message
  like `Playbook: complete phase 3 (issue templates & security tab)`). This keeps the
  file shrinking as setup progresses, so later sessions don't reread or re-burn tokens on
  finished work.
- Once every numbered phase is gone, replace whatever's left of this file with a normal
  project CLAUDE.md (stack, conventions, how to run tests/build) — the bootstrap's job is
  done at that point.
- Some steps require a human — paying for/creating an account, clicking a browser-only
  GitHub Settings toggle, a plan-tier decision (public vs. private repo affects which
  security features are free). Stop and ask via a direct question, wait for confirmation,
  then continue. Don't guess at these.
- **Start a new chat for each phase instead of letting the session run long.** After a
  phase is committed and its section deleted, end the turn and tell the user to open a
  fresh session for the next phase (or, if running unattended, start a new session
  yourself) rather than continuing in the same one. Auto-compaction summarizes old
  turns and loses detail; a new session re-reading this file plus the current repo state
  is a cleaner, cheaper way to pick up the next phase than compacting through everything
  already done. Never deliberately run a phase right up against the context limit to
  force a compaction.

---

## Phase 1 — Account & tooling bootstrap

Do this before anything else; every later phase depends on Claude Code actually being
able to act on the new repo.

1. Ask the user to install the [Claude GitHub App](https://github.com/apps/claude) on
   the new repository (Settings → Integrations, or the link above → Configure → select
   the repo). Wait for confirmation it's installed.
2. Ask whether they want a **dedicated Claude account for this project** rather than
   reusing their personal one — recommended, since it isolates usage/billing per repo
   and means a compromised token only exposes one project. If yes, walk them through:
   - Signing up/signing in at [claude.ai](https://claude.ai) or the Claude Console with
     the project-specific email they want to use.
   - Generating a Claude Code OAuth token for that account (`claude setup-token` from a
     CLI they control, or the token flow in the GitHub App install), scoped to this repo.
3. Have the user add that token as the repo secret `CLAUDE_CODE_OAUTH_TOKEN` (Settings →
   Secrets and variables → Actions → New repository secret). Every workflow below reads
   from this exact secret name.
4. Confirm access before moving on: something as simple as an `@claude` comment on a
   throwaway issue should get a response once Phase 4's `claude.yml` exists.

---

## Phase 2 — Root scaffolding files

- `README.md` — stack, prerequisites, first-time setup, prod deployment.
- `SECURITY.md` — points to GitHub private vulnerability reporting first (Security tab
  → Report a vulnerability), plain-text fallback for people who can't use it, and a
  **Scope** section stating what counts as a real vulnerability for *this* project vs.
  what's out of scope. No SLA beyond "single maintainer, best-effort."
- `.gitignore`, `.gitattributes`.
- `.env.example` if the app takes runtime config — document every var, not just names.
- `CONTRIBUTING.md` — only if outside contributions are actually in scope; ask the user
  if unsure rather than assuming.

---

## Phase 3 — Issue templates & the GitHub security tab

### Issue templates (`.github/ISSUE_TEMPLATE/`)

- `config.yml` — set `blank_issues_enabled: false` if free-form issues would just cost a
  round-trip; otherwise leave `true` and use `contact_links` for discussions. Always link
  private vulnerability reporting here too, not just from SECURITY.md.
- YAML issue forms (not plain markdown): `bug_report.yml`, `feature_request.yml`, plus
  whatever domain-specific data/correction forms the project needs. Ask the user what
  domain-specific forms make sense for this project before inventing labels.
- Every form's applied labels must match what later phases (auto-merge workflows,
  release-roadmap triage) filter on — keep `bug`, `security`, `enhancement`/`feature`
  consistent across templates and workflows.

### Security tab

Attempt each of these via `gh api`, and fall back to asking the user to click the
Settings → Code security and analysis toggle if the API call is rejected (some require
repo admin, and code scanning / secret scanning on **private** repos need GitHub
Advanced Security, which isn't free — check with the user before assuming it's on):

- Private vulnerability reporting: `gh api -X PUT /repos/{owner}/{repo}/private-vulnerability-reporting/enable`
- Dependabot alerts + security updates (free on all repos): enable via the
  `security_and_analysis` block on `gh api -X PATCH /repos/{owner}/{repo}`.
- Secret scanning + push protection: same `security_and_analysis` block; public repos
  get this free, private repos need GHAS — ask first if the repo is private.
- Code scanning default setup (CodeQL): `gh api -X POST /repos/{owner}/{repo}/code-scanning/default-setup`
  — same GHAS caveat on private repos.

---

## Phase 4 — Core workflows

Copy these as a set, adjusting only the project-specific bits called out inline.

### `.github/dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: "npm"   # or whatever the project actually uses
    directory: "/"
    schedule:
      interval: "weekly"
```

### `dependency-review.yml`

Stock `actions/dependency-review-action@v4` on PRs to `main`,
`comment-summary-in-pr: always`. No project-specific changes needed.

### `dependabot-auto-merge.yml`

New addition beyond what SquadQueue/FilmCalc currently have: auto-merge Dependabot PRs
that are patch/minor version bumps once required checks pass, using
`dependabot/fetch-metadata` to read the update type and `gh pr merge --auto --squash`
gated on `update-type != 'version-update:semver-major'`. Major version bumps always stay
PR-only for human review.

### `claude.yml` — interactive `@claude` mentions

Triggers on `issue_comment`, `pull_request_review_comment`, `issues` (opened/assigned),
`pull_request_review` (submitted). Gate to `author_association == 'OWNER'` only —
single-maintainer personal repo, so anyone else's mention is ignored by design.
`concurrency` groups by issue/PR number, `cancel-in-progress: false` (a second mention is
usually a distinct follow-up, not a stale duplicate). Permissions: `contents: write`,
`pull-requests: write`, `issues: write`, `id-token: write`, `actions: read`.

### `claude-code-review.yml` — automatic PR review

Triggers on `pull_request: [opened, synchronize, ready_for_review, reopened]`,
`cancel-in-progress: true`. Uses the `code-review@claude-code-plugins` plugin via
`plugin_marketplaces`/`plugins`, prompted with
`/code-review:code-review <repo>/pull/<number>`. Must set `allowed_bots: "claude[bot]"`
(never `"*"` on a public repo) so it can review PRs opened by `daily-claude-run.yml`
itself without opening the door to arbitrary bots.

If this is a required status check and some class of change shouldn't burn a review
(pure data files, docs), do **not** filter with `paths-ignore` at the `on:` level — a
required check that never gets queued stays permanently pending and blocks merging.
Instead let the job always trigger and skip the actual review step internally.

### `daily-claude-run.yml` — scheduled unattended triage + auto-merge

Cron pinned to a fixed UTC time with a comment translating it to local time. Also
`workflow_dispatch`, `concurrency: {group: daily-claude-run, cancel-in-progress: false}`.

Tiers, strictly in order, each fully finished before the next starts:

1. **Code-scanning alerts** — the Claude Code Action's token has no `security_events`
   scope, so a prep step (`prepare-security-alerts.sh`) does the scoped API work with
   the job's own `GITHUB_TOKEN` and hands Claude a manifest + SARIF files. Claude
   judges/adjusts Copilot's autofix if present, opens a PR, and writes false-positive
   verdicts to a dismissals file for a final step (`apply-security-dismissals.sh`) to
   apply — it can't call the dismissal API directly either.
2. *(optional)* **Mechanical, additive project data fixes** — always PR + auto-merge, no
   confidence gate, if the project has such a class of change.
3. **Bug reports + security hardening** — PR, auto-merge only past the confidence bar
   below. A reported *exploitable* vulnerability is always PR-only regardless of
   confidence.

**Auto-merge confidence bar**: standard/unambiguous fix, minimal localized diff, verified
end-to-end (reproduced the bug, ran the real test command, confirmed no regressions),
format-specific sanity checks pass (valid YAML for workflow files, well-formed
HTML/whatever the project's data format is). Otherwise leave the PR for human review and
say so explicitly in the PR body.

Every run idempotently creates a `claude-attempted` tracking label
(`gh label create ... --force`) and applies it to every issue it touches, so removing the
label is the retry signal. Scope `--allowed-tools` in `claude_args` to just what the
tiers need — no broader than necessary for an unattended job.

### `test.yml`

If a required status check, never use `paths:`/`paths-ignore:` on the trigger — trigger
on every `pull_request`, and skip the actual install/build/test steps internally when
nothing under the watched paths changed.

### `build-docker-image.yml` — only if the project ships a Docker image

Scheduled daily; a `check-for-changes` job diffs against a `docker-build-marker` git tag
(moved to `HEAD` after every build that runs) so it builds/pushes at most once per 24h.
`workflow_dispatch` always forces a rebuild. Pushes multi-platform
(`linux/amd64,linux/arm64`) to `ghcr.io`. See Phase 5 for what goes in the image
description label.

### Temporarily disabling a workflow

Don't delete or comment out the file. Add `if: false` on the job with a comment:
`# DISABLED while other repo changes are landing — remove this line to re-enable.`

### `.github/scripts/`

- `prepare-security-alerts.sh`, `apply-security-dismissals.sh` — copy verbatim, no
  project-specific logic.
- `generate-changelog.sh`/`.py` — builds `changelog.json` from merged-PR history; see
  Phase 5.

---

## Phase 5 — Version visibility

Users (and the maintainer) need to see what changed without reading git log:

1. **`changelog.json`** generated from merged-PR history (see `generate-changelog`
   script above) — one entry per release/build with PR title, number, and link.
2. **Docker image label**: `build-docker-image.yml`'s `org.opencontainers.image.description`
   label should list merged PRs since the last build (already wired via
   `check-for-changes`'s `oneline` output) — `docker inspect` then shows a changelog
   without needing the repo.
3. **GitHub Release per build**: tag and `gh release create` alongside the Docker push,
   body generated from the same PR list, so "what's new" is visible on GitHub without
   inspecting image labels.
4. **Web UI "what's new"**: on load, compare a last-seen version (stored in
   `localStorage`) against the current build's version; if newer, show a dismissible
   modal/banner populated from `changelog.json` entries newer than what the user last
   saw. This is app-specific implementation work — ask the user for the app's actual
   version source (git SHA, package.json version, a build-time env var) before wiring it
   up rather than assuming one.

---

## Phase 6 — Test system & initial bug sweep

1. Set up `test.yml` (Phase 4) against the project's actual test command.
2. Do one deliberate read-through of the codebase looking for bugs — don't fix anything
   yet. For each real bug found, open a GitHub issue labeled `bug` with repro steps,
   exactly like a human reporter would file one. This seeds Phase 7's triage queue.
3. Also open `enhancement`/`feature` issues for anything obviously missing that the
   project's own README/spec implies but the code doesn't yet do.

---

## Phase 7 — Release roadmap: Alpha → Beta → V1

1. Create three GitHub milestones: `Alpha`, `Beta`, `V1`.
2. Ask the user to sort the open issues from Phase 6 (plus any pre-existing ones) into
   these milestones — which features are must-haves for a first usable alpha vs. can
   wait. Don't guess at product priority; this is the one call only the user can make.
3. Processing order, both for manual work and any automated triage (e.g. an extension of
   `daily-claude-run.yml`): work the **earliest incomplete milestone only**
   (`Alpha` → `Beta` → `V1`) — and within it, `bug`-labeled issues before
   `enhancement`/`feature`-labeled ones. Don't start pulling from the next milestone
   until the current one's issue list is empty.
4. Close out a milestone (tag a release per Phase 5) before opening work on the next.

---

## Recommended extras (confirm with the user before building any of these)

Not part of the required setup above, but worth raising once the core playbook is done:

- `.github/pull_request_template.md` for consistent PR descriptions.
- Conventional commit messages + a script to bump semantic version automatically from
  commit prefixes, feeding both the changelog and the Docker/Release tagging in Phase 5.
- `CODEOWNERS` — only useful once there's more than one maintainer.
- A root `CHANGELOG.md` (human-readable) alongside `changelog.json` (machine-consumed by
  the web UI and Docker label), generated from the same source.
