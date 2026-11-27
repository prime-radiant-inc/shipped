# Narrative brief — week of 2026-11-23 (cutoff-to-cutoff)

Grounded in `tools/gather.py --cutoff 2026-11-27T23:06:13Z` (prev-cutoff
auto-resolved from `src/data/weekly-stats.json["2026-11-16"]["cutoff"]` =
`2026-11-20T23:05:00+00:00`, confirmed automatic — matches
`resolve_prev_cutoff()` walking the file for the lexicographically-last key
carrying a `cutoff` field) on `main` at `f5b5c3e`, both orgs, fork-overcount
fix and merge-LOC fix both confirmed present in this checkout's
`tools/gather.py` (verified by reading the module docstring and the
`n_parents != 1` / `fix_merge_commit_loc` / `fork_ahead_by` logic before
running — see the "Gather confirmation" section below) +
`tools/gen_stats.py`'s extract, merged into `src/data/weekly-stats.json`.

**`repo-report` was NOT run this pass.** Checked what last week's own
steps-1-2 pass actually did (`/home/sen/shipping-blog-work/2026-11-20/
narrative-brief-2026-11-20.md`, the brief behind `dc525f3`'s eventual post)
and it used `gather.py`'s own recon (commit subjects, merged-PR titles,
release bodies) directly, with no `repo-report` invocation — a change from
the week-of-2026-11-09 pass, which did run it per-repo. Followed the more
recent precedent: all per-repo narrative detail below is from
`recon-cutoff-20261127.json` (commit subjects + merged-PR titles) plus a
handful of direct, read-only `gh api repos/.../releases` calls (same
broker-issued token) to pull release-note bodies for the three featured
releases — nothing beyond that was fetched. Outputs saved under
`/home/sen/shipping-blog-work/2026-11-27/` (recon, coverage report, gather
log — not committed, scratch only, same convention as last week).

**This brief is number-free by instruction: no commit/PR/LOC counts are
quoted here.** Those render from the `WeekSummary`/`RepoStat` widgets off
`src/data/weekly-stats.json` once the post itself is drafted (not done in
this pass — steps 1-2 only, no `.mdx` authored, nothing deployed, nothing
posted).

## Window and label convention

**Window:** `(2026-11-20T23:05:00+00:00, 2026-11-27T23:06:13+00:00]` —
exclusive start, inclusive end. Another partial week: the post's nominal
calendar bucket is Monday 2026-11-23 through Sunday 2026-11-29, but
(consistent with every cutoff-mode post since week-of-2026-10-26) the
actual data window ends at a **Friday-evening snapshot** — this run's
cutoff was fixed at the moment it ran, Friday 2026-11-27, 23:06 UTC, one
week to the minute after last week's Friday-evening cutoff. Saturday/
Sunday's activity (if any) rolls into next week's `(this cutoff, next
cutoff]` window, same as every recent week. **Key/label: `2026-11-23`**
(the Monday of the calendar week containing the cutoff, read straight off
`week_buckets[0]["week_label"]` in the recon), matching the task's
requested slug.

## Gather confirmation (fork over-count + merge-LOC fixes)

Confirmed present in `tools/gather.py` before running, not assumed:

- **Fork over-count fix:** forks are counted only via GitHub's compare API
  (`ahead_by`/`commits` list), never a naive `git log` on the fork's own
  default branch — module docstring's bug-2 writeup and `fork_ahead_by`
  plumbing, read before running. **This week the fix was actually
  exercised, not just moot:** `prime-radiant-inc/sccache` is a brand-new
  fork created inside this window (`fork_parent: "mozilla/sccache"`), and
  the recon reports `fork_ahead_by: 4` — exactly matching its
  `commit_count: 4`. That's the compare-API logic correctly bounding the
  fork to only the commits it's ahead of upstream, not crediting it with
  `mozilla/sccache`'s full (vastly larger) history. First week in this
  blog's run where this code path has fired on a genuinely new, non-dormant
  fork rather than sitting idle with nothing to exclude.
- **Merge-LOC/graft fix:** `n_parents != 1` (not just `> 1`) is distrusted
  for local numstat; `fix_merge_commit_loc()` present and called from both
  the non-fork and fork-no-parent-fallback paths.
- Coverage: `coverage-report.md` (saved to
  `/home/sen/shipping-blog-work/2026-11-27/`) — **clean**, zero fetch/clone
  errors across both accounts; 65 `prime-radiant-inc` repos + 228 `obra`
  repos scanned; 12 repos with in-window activity (6 + 6).

## Org roster check

Live `GET /orgs/prime-radiant-inc/members` this run returns `ada-sen`,
`arittr`, `cadence-sen`, `dex-sen`, `ketted`, `nora-primeradiant`, `obra`,
`reeve-sen`, `simonw` — same nine logins as last week's check, unchanged.
Notably, **`simonw` has zero commits anywhere this window** — none of the
`external-sandbox-*` repos (or anything else) show any activity under his
login, so last fortnight's open "is he staff or outside" question (see
`narrative-brief-2026-11-20.md`'s ASK JESSE section) simply doesn't come up
this week. Not resolved, just moot for now — it will resurface the next
time his login shows up active.

## Active repos this window (12)

| Repo | New repo? | Release this window? | Featured? |
|---|---|---|---|
| `prime-radiant-inc/evener` | no | yes — 4 patch tags, v0.3.31–v0.3.34 | **yes** |
| `prime-radiant-inc/sccache` | **yes** (created 2026-11-25T22:35:48Z, a fork of `mozilla/sccache`) | yes — v0.20.1-primeradiant.1 | **yes** |
| `obra/iMessagePrinter` | no | yes — v1.1.0, v1.1.1 | **yes** |
| `prime-radiant-inc/everyharness` | no | no | no |
| `obra/dotfiles` | no | no | no |
| `obra/episodic-memory` | no | no | no |
| `obra/superpowers` | no | no | no |
| `obra/superpowers-marketplace` | no | no | no |
| `prime-radiant-inc/terminal-bench-analysis` | no | no (bot-only) | no |
| `prime-radiant-inc/claude-plugin-stats` | no | no (bot-only) | no |
| `obra/muse-skills` | no | no (unresolved automation) | no |
| `prime-radiant-inc/shipped` | no | no (this blog's own tooling) | no |

## Per-repo: what shipped (qualitative, from real commit/PR/release text)

### Featured

**`prime-radiant-inc/evener`** — headline release this window is **iPhone
"Duo"** (v0.3.31): the iPhone app now opens the mobile workspace served
live by its paired hub, with iOS share-sheet integration, keyboard
dictation, foreground alerts, and local storage for drafts and pending
sends. On iOS 26+ it adopts Apple's Liquid Glass system chrome (Glass-HQ
for the hosted composer/menus) and respects Reduce Transparency; on larger/
unfolded devices, session actions follow the system toolbar as the device
folds or rotates, and the unfolded display can show the Sessions list
beside the conversation — the "Duo" dual-pane layout the release is named
for. Three fast-follow patches (v0.3.32–v0.3.34) polished that same
surface: unifying round action-icon styling across desktop and mobile,
keeping Duo session actions/navigation anchored to a consistent edge/rail
as the list folds and unfolds, aligning the shared glass UI across Apple
browsers, and a Safari-27.3-specific fix for reading the correct keyboard-
inset viewport height. Beyond the release line, the broader week's work
(not release-gated) continued across several fronts: a redesigned
multi-tab Overview (Links view, a calmer About section, an inline Goal
editor), hub Settings work (built-in skill directories surfaced, automatic
reconnection of previously-attached remote hubs, broken-provider
inspect/repair/remove tooling, a Hub-updates/resident-daemons redesign), a
new GitHub Copilot subscriptions provider and a Google-side migration to
the Interactions API (retiring `google-vertex-express`), retry-safe
idempotent `thread/start`, `read_file` v2 (paging, line clamping, tail
reads), an atomic single-file multi-edit tool, a `communicate()` API
refactor (quiet `{}` yields, removing `end_reason`), and an expansion of
in-session search (find-in-session now covers tool calls, notification
cards, system notices, steers/human-notes/memory-refreshes, and thoughts/
action rows). A large tail of refactor/test cleanup rode alongside, as
usual. Primary author: Jesse Vincent (`obra`). Two other identities touched
this repo this window, each a low-digit-commit contribution: `NopeCharon`
(Asish) and `dependabot[bot]` (routine dependency bump) — `NopeCharon` is
not a `prime-radiant-inc` org member, classified **outside**;
`dependabot[bot]` not attributed to a person.

**`prime-radiant-inc/sccache`** — brand-new repo this window: a Prime
Radiant fork of Mozilla's `sccache` (a ccache-like compiler-wrapper/
caching tool), tagged `v0.20.1-primeradiant.1` with its own release
workflow the same day it was created. **Important attribution nuance:**
of the fork's four ahead-of-upstream commits, three are fixes authored by
`Felixoid` (Mikhail f. Shiryaev) — reading the commit subjects (basedir
handling from the compile environment, non-UTF8 basedir support, a review-
feedback follow-up), these read as the upstream `sccache` maintainer's own
patches, landed on this fork's `primeradiant` default branch rather than
authored originally for Prime Radiant. The fourth commit, by Jesse Vincent
(`obra`), is the actual fork setup: version bump to `0.20.1-primeradiant.1`
plus the release workflow and a commit explaining why the fork exists. Per
the skill's own instruction to be explicit that "the repository is ours but
the underlying project is the wider community's": this is Prime Radiant
standing up its own maintained fork of a community tool, not an in-house
product launch — and `Felixoid` is credited with upstream-authored fixes
that happened to land inside the window via this fork's creation, not
classified as a Prime Radiant contributor. `Felixoid` is not a
`prime-radiant-inc` org member — **outside** (and, more precisely, not
actually contributing *to* Prime Radiant at all; see Exclusions/Anomalies
below for how this should probably be framed in the eventual post).

**`obra/iMessagePrinter`** — a feature release window for Jesse's personal
macOS iMessage-export app: Word/`.docx` export joins the existing PDF
export, sharing the same underlying data pipeline (a package writer/zip
packager, embedded images, a chronological-timeline renderer, a fixture-
tested export planner and progress estimator, and a benchmark baseline),
with a modal export flow that reports progress and supports cancellation.
Alongside that: bulk-fetching and parallelizing attachment/image fetches
for performance, and a documentation pass covering the Word-export design
(including a revision narrowing scope to "this conversation only" and a
design-review resolution) and benchmark results. Shipped as two tagged
releases, v1.1.0 and v1.1.1 (the latter adding full date/time display on
every exported message). Sole author: Jesse Vincent (`obra`).

### Also shipped — full write-up

**`prime-radiant-inc/everyharness`** — one merged PR synthesizing OpenCode
V2 support: registering V2 agents and covering all three session hooks.
Sole author: Jesse Vincent (`obra`) — in-org.

**`obra/dotfiles`** — a wide-ranging personal-tooling week: several new/
updated Claude-Code skills (archival-document hunting, maintaining-
documentation planning, evidence-driven problem-solving, auditing-codebase-
debt with a first-come-first-served merge-lock/merge-queue mechanism),
shell/git tooling fixes (sourcing installer env shims, an absolute path to
`gh` in credential helpers), and assorted app-specific notes (`msgvault-
archive` sync/daemon behavior, `clipfan` tmux-hook cleanup, `sprout`
provider/model defaults, `roborev` hook-scope tightening, `tmux`
server/resurrect config). Note: most of these commits carry the identical
author-date timestamp (2026-11-24T20:56:52Z) despite distinct, sequential
subjects — looks like a batch import/rebase rather than 13 separate
real-time commits; flagged under Anomalies below. Sole author: Jesse
Vincent (`obra`) — in-org.

**`obra/episodic-memory`** — eleven merged PRs, entirely from outside
contributors, fixing: an orphan-`.tmp`-file bug and missing-index entries
on archived conversations, a summarizer reply-validation gap, a subagent-
resume bug in the indexer, a parser fix so harness-injected user lines
(Claude's `isMeta`, Codex wrappers) don't wrongly split an exchange, parser
coverage for current OMP sessions, a Windows test-suite portability fix, a
migration of `better-sqlite3` to N-API (plus exercising the vector MCP
path), a production-install fix to skip dev dependencies, a CLI self-heal
for missing deps in the sync/dispatcher entry point, and a Windows fix to
hide spawned child-process console windows. **Attribution note:** every
commit/PR here is from a distinct outside login — `RoJLD` (Robin Denis),
`MikeBishop` (Mike Bishop), `vicnaum` (Victor Naumik), `materemias` (Máté
Rémiás), `darthmolen` (Steven Molen), `Pelmog` (Pelmoggian), `SamStull9007`
(Sam Stull), `Borcioo`, `thana249` (Thanakrit Dangsuwan) — none are
`prime-radiant-inc` org members; all nine classified **outside**. All
eleven PRs merged within about fifty seconds of each other on 2026-11-22 —
flagged under Anomalies below (reads like a maintainer batch-clearing a PR
backlog in one sitting, not organic same-second activity).

**`obra/superpowers`** — one merged PR, no commit landing inside the
window itself (a timing/boundary artifact, not a data gap — the PR's
author-side commit predates the cutoff window while the merge event falls
inside it): emitting portal-compatible release metadata for the Codex
integration. Author not attributable from commit data (no in-window
commit); PR author not independently re-looked-up this pass — flag if the
eventual post needs a credited name.

**`obra/superpowers-marketplace`** — one external fix (missing `author`
fields on some marketplace plugin entries) plus a same-day correction
updating the recorded version for `private-journal-mcp` to 2.0.2. Primary/
merging author: Jesse Vincent (`obra`, in-org); external fix author:
`machinepainting` (`MachinePainting`) — not a `prime-radiant-inc` org
member, classified **outside**.

### Also shipped — caveat-footnote only (no attributable human, or this
   blog's own tooling)

- **`prime-radiant-inc/terminal-bench-analysis`** — one commit,
  `github-actions[bot]` regenerating the README with a "no new data" note.
  Same bot-only treatment as `claude-plugin-stats`; not a person, not
  attributed.
- **`prime-radiant-inc/claude-plugin-stats`** — all activity is
  `github-actions[bot]` chart-data rebuilds (`Rebuild chart data`,
  repeated daily). Same bot-only treatment as every recent week.
- **`obra/muse-skills`** — all commits are dated `skills snapshot
  YYYY-MM-DD` entries under the `file-integrity` identity, which has no
  linked GitHub account (unresolved automation, same as every prior week).
- **`prime-radiant-inc/shipped`** — this repo's own commits this window
  are Ada Sen's fix/draft pair for last week's post (week-of-2026-11-16):
  the evener commit-count gap fix and the original draft (which itself
  bundled in committing the *previous* week's raw recon-derived
  `weekly-stats.json` dump). This blog's own tooling/authorship, not
  product work; footnote-only, same bucket as every recent week. Note for
  whoever drafts the post: this cell's LOC is almost certainly dominated by
  that data-dump commit again, the same recurring pattern flagged in
  `week-of-2026-11-16`'s own draft commit message — **no `loc_suppressed`
  flag has been hand-set on this cell in this pass**, since that's been an
  editorial call made at post-drafting time (step 3), not at gather time,
  in every prior week checked; flagging here rather than guessing it.

## Contributor attribution — resolved identities (by GitHub login)

| Identity (login) | Resolves to | Classification | Repo(s) this window |
|---|---|---|---|
| `obra` | Jesse Vincent | **in-org** (`prime-radiant-inc` member, staff) | evener, sccache, everyharness, dotfiles, superpowers-marketplace, iMessagePrinter |
| `ada-sen` | Ada Sen | **in-org** (staff; owner) | shipped |
| `NopeCharon` | Asish | **outside** (not in org roster) | evener |
| `dependabot[bot]` | — (bot) | not attributed to a person | evener |
| `Felixoid` | Mikhail f. Shiryaev | **outside** (not in org roster; upstream `mozilla/sccache` maintainer, see sccache write-up above) | sccache |
| `RoJLD` | Robin Denis | **outside** | episodic-memory |
| `MikeBishop` | Mike Bishop | **outside** | episodic-memory |
| `vicnaum` | Victor Naumik | **outside** | episodic-memory |
| `materemias` | Máté Rémiás | **outside** | episodic-memory |
| `darthmolen` | Steven Molen | **outside** | episodic-memory |
| `Pelmog` | Pelmoggian | **outside** | episodic-memory |
| `SamStull9007` | Sam Stull | **outside** | episodic-memory |
| `Borcioo` | (no full name given) | **outside** | episodic-memory |
| `thana249` | Thanakrit Dangsuwan | **outside** | episodic-memory |
| `machinepainting` | MachinePainting | **outside** | superpowers-marketplace |
| `github-actions[bot]` | — (bot) | not attributed to a person | terminal-bench-analysis, claude-plugin-stats |
| `file-integrity` | — (unresolved automation, no linked account) | not attributed to a person | muse-skills |

`simonw` (Simon Willison) is on the live org roster but has **no commits
anywhere this window** — not listed above because he didn't contribute,
not because his standing classification question was resolved one way or
the other.

`mhat` (former employee, staff only for his own employed weeks) does not
appear as a contributor anywhere this window — checked, no commits under
"mhat" or any variant identity across any of the 12 active repos, so his
employment window never comes into play this week either.

## ASK JESSE

**None this window.** Every human commit/PR this window resolves to a
clean GitHub login with an unambiguous classification: live
`prime-radiant-inc` org roster membership for Jesse and Ada, and a personal
non-org account with no other signal for every outside contributor
(`NopeCharon`, `Felixoid`, the nine `episodic-memory` contributors, and
`machinepainting`). The one standing open question from recent weeks
(`simonw`'s staff-vs-outside status) does not arise this window because he
has zero commits anywhere in it — carried forward as unresolved, not
decided here, but moot for this specific post.

## Exclusions

**Nothing was hard-excluded this window.** Checked explicitly:

- **Forks:** `prime-radiant-inc/sccache` is the only fork among the 12
  active repos, and it is **not excluded** — it's a legitimate new
  Prime Radiant-maintained fork with its own release, correctly bounded by
  the fork-ahead-by fix to just its 4 ahead-of-upstream commits (see
  "Gather confirmation" above). No other fork in either account showed any
  in-window activity; all were caught by the safe dormancy pre-filter.
- **Bot-only / unresolved-identity repos:** `prime-radiant-inc/claude-
  plugin-stats` and `prime-radiant-inc/terminal-bench-analysis`
  (`github-actions[bot]` only) and `obra/muse-skills` (unresolved
  `file-integrity` automation) are **not** dropped from the post — per
  this blog's repeatedly-applied convention, they're kept in the active
  count and get caveat-footnote treatment only.
- **This blog's own repo** (`prime-radiant-inc/shipped`) is likewise kept
  in, footnote-only, same as every recent week.

## Anomalies worth flagging

- **`prime-radiant-inc/sccache`** is a genuinely new kind of entry for this
  blog: a brand-new *fork* with its own release, created and shipped in
  the same window. Worth deciding explicitly in the post whether a fork
  qualifies for "featured" treatment the same as an original new repo, or
  whether it needs its own framing (own maintained fork of a community
  project vs. in-house product) — flagging rather than deciding here.
- **`Felixoid`'s three commits on `sccache`** are almost certainly his own
  upstream `mozilla/sccache` patches, landed onto the Prime Radiant fork's
  default branch rather than written for Prime Radiant — see the sccache
  write-up above. Classified outside per login/org-membership rules, but
  the post should probably not credit him as "a contributor to Prime
  Radiant" without that caveat.
- **`obra/episodic-memory`'s eleven merged PRs landed within about fifty
  seconds of each other** (2026-11-22, all timestamped ~20:12–20:13 UTC) —
  reads like a maintainer batch-clearing a backlog of already-reviewed
  external PRs in one sitting, not eleven independent same-second events.
  Not an error, just worth describing as a batch rather than implying a
  burst of coincidental real-time activity.
- **`obra/dotfiles`'s run of thirteen commits sharing one identical
  author-date timestamp** (2026-11-24T20:56:52Z) likely reflects a
  scripted import/rebase rather than thirteen separate real-time commits —
  same category of oddity as the episodic-memory batch above, different
  mechanism (author-date reuse vs. near-simultaneous PR merges).
- **`obra/superpowers`** shows a merged PR with zero in-window commits —
  a window-boundary artifact (the underlying commit's timestamp sits just
  outside the cutoff window while the merge event sits just inside it),
  not a tooling bug. Worth a one-line caveat in the post if this repo gets
  a write-up at all, given there's nothing else to say about it.
- **No huge/generated-looking LOC spikes this window** in any product
  repo — the one repo whose LOC is almost certainly inflated by a
  non-prose data dump is `prime-radiant-inc/shipped` itself (see its
  footnote above), the same recurring, already-flagged pattern.
- **`simonw`'s staff-vs-outside classification remains unresolved**
  (carried from the last two weeks) but is moot this window — he has no
  commits anywhere in it.

## Build/test verification

`python3 -m pytest tools/ -v`: 36 passed, before and after this run (no
code changes to `tools/`, data-only change). No `npm run build` run this
pass — out of scope for steps 1-2 (no `.mdx` authored).

Not merged to main, not deployed, not pushed to `gh-pages`, nothing posted
anywhere. All changes (the new `"2026-11-23"` week in
`src/data/weekly-stats.json` plus this brief) sit uncommitted on the
`week-of-2026-11-23` branch.
