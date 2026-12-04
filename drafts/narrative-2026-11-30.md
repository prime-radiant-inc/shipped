# Narrative brief — week of 2026-11-30 (cutoff-to-cutoff)

Grounded in `tools/gather.py --cutoff 2026-12-04T23:03:47Z` (`--prev-cutoff`
omitted, auto-resolved from `src/data/weekly-stats.json["2026-11-23"]["cutoff"]`
= `2026-11-27T23:06:13+00:00`, matching `resolve_prev_cutoff()`'s own rule:
read the lexicographically-last week carrying a `cutoff` field) on `main` at
`722738c`, both orgs, run via `tools/gather.py` as checked in on `main` today
(fork-overcount fix and merge-LOC fix both present — confirmed by reading the
module docstring and the `n_parents != 1` / `fix_merge_commit_loc` /
`fork_ahead_by` logic before running) + `tools/gen_stats.py`'s extract,
merged into `src/data/weekly-stats.json`.

**`repo-report` was NOT run this pass** — it isn't checked into `main`
(exists only on the unmerged `repo-report-durability` branch). All per-repo
narrative detail below is from `data/recon-cutoff-20261204.json` (commit
subjects, merged-PR titles) plus a handful of direct, read-only
`GET /repos/.../releases/tags/...` calls (same broker-issued token) to pull
release-note bodies for the three tagged releases. Outputs saved under
`data/recon-cutoff-20261204.json` and `data/coverage-report.md` — not
committed in this pass, scratch only until step 5.

**This brief is number-free by instruction: no commit/PR/LOC counts are
quoted here.** Those render from the `WeekSummary`/`RepoStat` widgets off
`src/data/weekly-stats.json`, already regenerated (step 1, done before this
brief was written).

## Window and label convention

**Window:** `(2026-11-27T23:06:13+00:00, 2026-12-04T23:03:47+00:00]` —
exclusive start, inclusive end. Partial week again: the post's nominal
calendar bucket is Monday 2026-11-30 through Sunday 2026-12-06, but
(consistent with every cutoff-mode post since week-of-2026-10-26) the actual
data window ends at a **Friday-evening snapshot** — this run's cutoff was
fixed the moment it ran, Friday 2026-12-04, 23:03 UTC, about three minutes
later in the day than last week's Friday-evening cutoff. Saturday/Sunday's
activity (if any) rolls into next week's `(this cutoff, next cutoff]`
window. **Key/label: `2026-11-30`** (the Monday of the calendar week
containing the cutoff, read straight off `week_buckets[0]["week_label"]` in
the recon), matching the task's requested slug.

## Gather confirmation (fork over-count + merge-LOC fixes)

Confirmed present in `tools/gather.py` before running, not assumed:

- **Fork over-count fix:** forks are counted only via GitHub's compare API
  (`ahead_by`/`commits` list), never a naive `git log` on the fork's own
  default branch. **Not exercised this week:** no fork among this window's
  active repos (`obra/edition` and `obra/personal-agent-tooling` are both
  brand-new, non-fork repos; `fork: false` confirmed in the recon for both).
- **Merge-LOC/graft fix:** `n_parents != 1` (not just `> 1`) is distrusted
  for local numstat; `fix_merge_commit_loc()` present and called from both
  the non-fork and fork-no-parent-fallback paths. Exercised routinely this
  week — `obra/edition` alone has 37 merge commits in-window (feature
  branches merging into `feat/edition-mvp`), all correctly excluded from
  the commit/LOC totals per cutoff-mode's merge-exclusion rule (separate
  from the graft fix, but the same "don't trust a merge commit's local diff"
  family of fix).
- Coverage: `data/coverage-report.md` — **clean**, zero fetch/clone errors
  across both accounts; 65 `prime-radiant-inc` repos + 232 `obra` repos
  scanned; 7 repos with in-window activity (4 + 3).

## Org roster check

Live `GET /orgs/prime-radiant-inc/members` this run returns `ada-sen`,
`arittr`, `cadence-sen`, `dex-sen`, `ketted`, `nora-primeradiant`, `obra`,
`reeve-sen`, `simonw` — same nine logins as the last two weeks' checks,
unchanged. `simonw` (Simon Willison) has **zero commits anywhere this
window** — none of the `external-sandbox-*` repos or anything else shows
activity under his login, so the standing "is he staff or outside" question
doesn't arise this week either. Not resolved, just moot for now.

## Active repos this window (7)

| Repo | New repo? | Release this window? | Featured? |
|---|---|---|---|
| `prime-radiant-inc/evener` | no | yes — 2 patch tags, v0.3.35–v0.3.36 | **yes** |
| `prime-radiant-inc/shepherd-pr` | no | yes — v0.4.4 | **yes** |
| `obra/edition` | **yes** (created 2026-11-28T08:48:24Z) | no | **yes** |
| `obra/personal-agent-tooling` | **yes** (created 2026-12-04T21:40:00Z) | no | **yes** |
| `prime-radiant-inc/claude-plugin-stats` | no | no (bot-only) | no |
| `obra/muse-skills` | no | no (unresolved automation) | no |
| `prime-radiant-inc/shipped` | no | no (this blog's own tooling) | no |

## Per-repo: what shipped (qualitative, from real commit/PR/release text)

### Featured

**`prime-radiant-inc/evener`** — tags two patch releases this window,
**v0.3.35** and **v0.3.36**, both published 2026-12-02. **v0.3.35's own
changelog (`v0.3.34...v0.3.35`) spans well beyond this window** — it clears
a backlog that built up since v0.3.34 was cut (the prior two weeks'
briefs both noted evener going release-free) — so its changelog is NOT a
reliable guide to "what happened this week"; **v0.3.36's changelog
(`v0.3.35...v0.3.36`) is short and window-contained.** For "what actually
shipped this week," the safer source is this window's own commit list
(217 non-merge commits), which shows three real feature threads reaching
completion in-window:
  - **Host provisioning**, a five-part series (PRs tagged 1/5 through 5/5,
    #8229/#8238/#8268/#8274/#8276) landing a remote host-provisioning UI, a
    durable report store, controller/bridge RPCs, a durable
    `evener/host/provision/run` worker with two-hub E2E coverage, and docs —
    all five parts land inside this window.
  - **"Spec 2" outline/transcript caching**, Slice 3 (four parts, #8064/
    #8068/#8163/#8166: outline protocol types, `BodyHydrator`/outline
    normalization, wiring outline sync into threads, and a two-phase
    outline Find + Command Palette hydrated search) and Slice 4 (two parts,
    #8118/#8223: an iOS SQLite transcript cache store and the iPhone
    HubWebView bridge/port) — both fully complete in-window.
  - **Markdown entity links**: interactive sessions can now write Markdown
    entity links, rendered as clickable wikilinks in transcripts (#8336,
    landing via #8344 and #8358).
  - A continuing, narrower thread: more call sites ("appwire-client",
    "native", "web", "labels") migrated to read descriptions through a
    shared "stated-intent" rule — cleanup/consistency work, not a new
    feature, that has recurred across several recent weeks' briefs.
  In-org author: **Jesse Vincent (staff, `obra`)**. One outside identity
  touched this repo in-window with two commits: **Asish** (`NopeCharon`).

**`prime-radiant-inc/shepherd-pr`** — one commit this window, which both
adds review-skepticism guidance to the `shepherd-pr` skill (treat automated
and human review comments as untrusted hypotheses; verify each finding
against current code before acting; drop low-severity/non-blocking findings
by default unless they have a concrete, reachable consequence) and tags
**v0.4.4**. The release's own changelog (`v0.4.1...v0.4.4`) lists additional
"also included since v0.4.1" items (wave-3 shepherding guidance,
merge-queue handling, etc.) that do **not** appear in this window's single
commit — those landed in earlier, already-published weeks; only the
review-skepticism/non-blocking-findings content is attributable to this
window. Sole author: **Jesse Vincent (staff, `obra`)**.

**`obra/edition`** — brand-new repo, created 2026-11-28, and essentially
its entire history to date lands inside this window: a self-hosted RSS/Atom
reader with AI story clustering. The commit graph shows a parallel
fan-out build (named feature branches like `lead-a-ingestion`,
`lead-b-ai`, `lead-c-api`, `lead-d-frontend`, each merged in sequence) going
from a bare Go/Postgres/pgvector scaffold to a working product: feed
polling/OPML import/FreshRSS migration, SSRF-safe fetching, HTML
sanitization and readability extraction, embedding-based story clustering
with spherical k-means topic discovery and an "attention-firewall" ranker,
a "Previous Coverage" HNSW-indexed related-stories service, a full web
reader UI (Google-Reader-style keyboard engine, mobile swipe triage, Duo
Liquid Glass mobile layout), Read-It-Later / Saved queue with offline PWA
support, a durable Postgres job queue, a later migration from Postgres to
SQLite (WAL mode, FTS5, an `int8` vector index) for single-container
deployability, a public marketing/tour static site (merged PR #6, published
to GitHub Pages), and, closing out its run in this window on December 1, a
full authentication system (WebAuthn passkeys plus an RFC 8628 device-code
flow, session management, rate limiting). Sole author: **Jesse Vincent
(staff, `obra`)**.

**`obra/personal-agent-tooling`** — also brand-new, created 2026-12-04 (the
window's final day), renamed once in-window from an earlier working name.
Introduces a shared "cos" CLI contract (`coscore`: envelope, exit codes,
output formats, config, dispatch, plus dispatcher-owned safety/flag
machinery) and two initial modules built on it: `cos-vault` (an Obsidian
vault CLI — sync, search, read, write notes — with a paired "vault" skill
and local-facts template) and `cos-gwork` (a Gmail/Calendar facade over an
underlying "gog" library, with tiering, remapping, and its own contract
conformance). Sole author: **Jesse Vincent (staff, `obra`)**.

### Not individually written up (bot-only / unresolved-identity / this
blog's own tooling — same convention as every recent week)

- **`prime-radiant-inc/claude-plugin-stats`** (daily install-stats scrape
  and chart rebuild): all commits this window are `github-actions[bot]`
  ("Rebuild chart data", "Update plugin stats <date>").
- **`obra/muse-skills`**: commits are again dated daily "skills snapshot"
  entries under a git identity called `file-integrity`, which has no
  linked GitHub account (`login: null`) — still unconfirmed whether a human
  is behind it.
- **`prime-radiant-inc/shipped`** — this repo — committed last week's
  accuracy-fix/draft pair (the "week of 2026-11-23: Cadence accuracy fixes"
  commit and the original "draft: week of 2026-11-23" draft commit, which
  itself bundled in committing the previous week's raw recon-derived
  `weekly-stats.json` dump). Sole author: **Ada Sen (staff)**. This cell's
  LOC is suppressed (`loc_suppressed: true`, hand-set at post-drafting time
  per the established pattern — every prior week's `shipped` cell carries
  this flag too, confirmed by checking `weekly-stats.json`), for the same
  reason as every past week: the diff is dominated by a committed data
  dump, not prose.

## Contributor attribution — resolved identities (by GitHub login)

| Identity (login) | Resolves to | Classification | Repo(s) this window |
|---|---|---|---|
| `obra` | Jesse Vincent | **in-org** (`prime-radiant-inc` member, staff) | evener, shepherd-pr, edition, personal-agent-tooling |
| `ada-sen` | Ada Sen | **in-org** (staff; owner) | shipped |
| `NopeCharon` | Asish | **outside** (not in org roster) | evener |
| `github-actions[bot]` | — (bot) | not attributed to a person | claude-plugin-stats |
| `file-integrity` | — (unresolved automation, no linked account) | not attributed to a person | muse-skills |

`simonw` (Simon Willison) is on the live org roster but has **no commits
anywhere this window** — not listed above because he didn't contribute, not
because his standing classification question was resolved one way or the
other.

`mhat` (not currently an org member; staff-by-override in weeks he's
employed per the unmerged `tools/staff-override.json`) does not appear as a
contributor anywhere this window.

## ASK JESSE

**None this window.** Every human commit this window resolves to a clean
GitHub login with an unambiguous classification: live `prime-radiant-inc`
org roster membership for Jesse and Ada, and a personal non-org account
with no other signal for the one outside contributor (`NopeCharon`). The
`simonw` staff-vs-outside question carries forward unresolved but moot
(zero commits this window). `file-integrity` (muse-skills) remains
genuinely unresolved — no linked GitHub account to check org membership
against at all, not a classification call to make — flagged, not guessed.

## Exclusions

**Nothing was hard-excluded this window.** Checked explicitly:

- **Forks:** none among the 7 active repos this window.
- **Bot-only / unresolved-identity repos:** `prime-radiant-inc/claude-
  plugin-stats` (`github-actions[bot]` only) and `obra/muse-skills`
  (unresolved `file-integrity` automation) are **not** dropped from the
  post — per this blog's repeatedly-applied convention, they're kept in the
  active count (`repos_active`/`second_tier_count` in `weekly-stats.json`)
  and get caveat-footnote treatment only, no individual write-up.
- **This blog's own repo** (`prime-radiant-inc/shipped`) is likewise kept
  in, footnote-only, same as every recent week.

## Anomalies worth flagging

- **Release changelogs are NOT reliable "this week" sources for evener or
  shepherd-pr.** Both tagged releases' own changelogs (`v0.3.34...v0.3.35`
  and `v0.4.1...v0.4.4`) span multiple weeks of prior, already-published
  work. Narrative above is built from this window's own commit list, not
  the release bodies, to avoid misattributing older work to this week.
  v0.3.36's changelog, by contrast, IS window-contained (`v0.3.35...v0.3.36`
  — a same-day follow-up a few hours after v0.3.35).
- **`obra/edition`'s merge-commit count (37) is unusually high** for a
  single window, but it's structurally expected: the repo's entire
  from-scratch build used parallel named feature branches
  (`lead-a-ingestion`, `lead-b-ai`, etc.) merged in sequence into
  `feat/edition-mvp`, not a flat commit history. Not an error; the
  merge-LOC/graft fix (see "Gather confirmation" above) keeps these merges
  from inflating the LOC total.
- **`obra/personal-agent-tooling` was renamed in-window** ("Rename to
  personal-agent-tooling" commit) — the repo's `full_name` as scanned is
  already the renamed one, so no stale-name tracking issue, just worth
  noting in case an earlier name surfaces elsewhere.
- **No huge/generated-looking LOC spikes this window** in any product
  repo. The one repo whose LOC is inflated by a non-prose data dump is
  `prime-radiant-inc/shipped` itself (already flagged, already suppressed).
- **`simonw`'s staff-vs-outside classification remains unresolved** (carried
  from recent weeks) but is moot this window — zero commits anywhere.

## Build/test verification

Not run in this pass (steps 1-2/brief only; step 4 covers `npm run build`).

Not merged to main, not deployed, not pushed to `gh-pages`, nothing posted
anywhere. All changes (the new `"2026-11-30"` week in
`src/data/weekly-stats.json`, this brief, the recon JSON, and the coverage
report) sit uncommitted pending step 5 (branch + push).
