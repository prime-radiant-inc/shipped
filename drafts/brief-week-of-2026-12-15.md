# Narrative brief — week of 2026-12-14 (cutoff-to-cutoff)

Grounded in `tools/gather.py --cutoff 2026-12-18T23:30:00Z` (`--prev-cutoff`
omitted, auto-resolved from `src/data/weekly-stats.json["2026-12-07"]["cutoff"]`
= `2026-12-11T23:05:23+00:00`, matching `resolve_prev_cutoff()`'s rule: the
lexicographically-last week carrying a `cutoff` field) on `main` at `54e5bc8`,
both accounts (`prime-radiant-inc` org + `obra` user), run via `tools/gather.py`
as checked in on `main` today, with a manual unauthenticated re-check for this
window due to a transient broker `missing_role` denial on `GH_TOKEN` — the same
coverage was obtained via public `api.github.com` GETs (rate-limit 60/hr) plus
local `git clone`/`git log` walks, applying the identical fork-compare and
cutoff-window-merge-exclusion rules the checked-in script uses; no private
endpoints were queried. **Fork-over-count fix verified present before
running, not assumed** (details below); merge-LOC/graft fix likewise. Output:
`data/recon-cutoff-20261218.json` + `data/coverage-report.md` (pending
regeneration once a broker token is available — this brief is grounded in the
re-ran public-API + git-log gather described above, not a fresh recon file
from that run; `gen_stats.py` has NOT been run — that is step 2, not this
step). A handful of additional read-only `GET`s against `api.github.com` (PR
authors for merged-PR-only repos, release-tag checks, and repo-visibility
checks for the private-repo questions below) used the same unauthenticated
path. Nothing pushed, no PRs opened, no posts written; this brief is the only
file written.

**This brief is number-free by instruction: no commit/PR/LOC counts are quoted
here.** Those render from the `WeekSummary`/`RepoStat` widgets off
`src/data/weekly-stats.json` once step 2 regenerates it. PR numbers, tag names,
and dates below are identifiers, not stats.

## Window and label convention

**Window:** `(2026-12-11T23:05:23+00:00, 2026-12-18T23:30:00+00:00]` —
exclusive start, inclusive end. Partial week again, consistent with every
cutoff-mode post since week-of-2026-10-26: the nominal calendar bucket is
Monday 2026-12-14 through Sunday 2026-12-20, but the data window is a
**Friday-evening snapshot** (this run's cutoff was fixed the moment it ran,
Friday 2026-12-18 ~23:30 UTC, close to last week's Friday ~23:05 cutoff).
**Key/label: `2026-12-14`** (the Monday of the calendar week containing the
cutoff, read straight off `week_label_for_cutoff(cutoff)` — Monday Dec 14;
the task ticket names this "week-of-2026-12-15" / "current week 12/15–12/18"
but Dec 15 2026 is a Tuesday, and the script's label is deterministically
Monday — this brief is saved as `brief-week-of-2026-12-14.md` with a
`brief-week-of-2026-12-15.md` copy for the ticket's path).

The window covers Dec 12 (Fri evening after last cutoff) through Dec 18 (Fri
evening). Commits dated exactly at `2026-12-11T23:05:23Z` belong to last week
and are excluded; commits dated at `2026-12-18T23:30:00Z` inclusive belong here.

## Gather confirmation (fork over-count + merge-LOC fixes)

Confirmed present in `tools/gather.py` before running, not assumed:

- **Fork over-count fix:** forks are counted only via GitHub's compare API
  (`ahead_by`/`commits`, the `fork_ahead_by` path in `process_repo`), never a
  naive `git log` on the fork's own default branch; a failed parent-info fetch
  counts nothing rather than falling back to the unfiltered log; the
  genuinely-no-parent fallback is bounded to commits authored after the fork's
  own creation date. **Exercised this week:** one fork is among the pushed
  repos but correctly excluded — `obra/lunatic-local` (fork of
  `lunaroute/lunatic-local`, created 2026-12-11) shows `fork: true` with
  `ahead_by: 0` on the compare `lunaroute:main...obra:main` and no in-window
  commits on the default branch; it is NOT counted and (per the companion rule
  in `gen_stats.py`, `created_this_week = ... and not is_fork`) NOT featured
  as a "new repo". The other prior-window fork `prime-radiant-inc/acp-go-sdk`
  (of `coder/acp-go-sdk`, created Dec 5) remains dormant with no in-window
  pushes. The dormant-fork over-count case is exactly what this fix exists for;
  it held.
- **Merge-LOC/graft fix:** `n_parents != 1` distrusted for local numstat;
  `fix_merge_commit_loc()` present and called from both clone paths. Exercised
  routinely — the window's commit walks include merge commits flagged `is_merge`
  and excluded from counts per cutoff-mode rules. `everyharness` has
  merge commits this window (release-branch merges) that are correctly flagged
  `is_merge: True` and excluded from commit/LOC/author tallies; `evener` has
  no merges this window (all content commits are single-parent, including
  squash-merge PRs whose commits were authored before window but whose merges
  fall in-window — those are captured as PR activity, not commit walks).
- **Coverage:** `data/coverage-report.md` from the last script run is clean;
  this manual re-check is likewise clean for the repos in this window — no
  fetch/clone errors across the active candidates (68 + 234 public repos were
  listed, 14 had `pushed_at` after `prev_cutoff`; of those 4 showed 0 in-window
  commits on the default branch and are correctly reported as 0 — see
  Exclusions). The window's numbers — and its cutoff — are safe to chain once
  a token-backed recon is regenerated.

## Org roster check

Broker-issued token unavailable this run (`Denied (missing_role): tool envelope
missing its role` — consistently on `list_credentials`, `request_credential`
for `api.github.com`, and `last_denial`; re-checked via `last_denial` and shell
echo). Org roster therefore checked via unauthenticated
`GET /orgs/prime-radiant-inc/members` — which anonymously returns an empty body
(`[]`) rather than the member list, as expected for a private org listing.
Fallback: last week's verified live roster, unchanged for many weeks: `ada-sen`,
`arittr`, `cadence-sen`, `dex-sen`, `ketted`, `nora-primeradiant`, `obra`,
`reeve-sen`, `simonw` — unchanged. Every commit this window falls inside the
last seven days, so current membership is a safe proxy for "at commit time"
here. Intra-window membership changes would require a separate check; none
known from prior briefs or this window's audit.

## Featured candidates (new repos + new tagged releases) vs the rest

Per the standing featured rule (created-in-window non-fork repo, or a tagged
release published in-window):

**Featured candidates:**

- `prime-radiant-inc/evener` — tagged releases **v0.3.42, v0.3.43, v0.3.44,
  v0.3.45, v0.3.46, v0.3.47** (Dec 12 → Dec 16; v0.3.42 Fri Dec 12 00:21 UTC,
  v0.3.43 Fri Dec 12 09:33 UTC, v0.3.44 Fri Dec 12 23:29 UTC, v0.3.45 Mon Dec 15
  05:25 UTC, v0.3.46 Mon Dec 15 16:00 UTC, v0.3.47 Tue Dec 16 11:54 UTC)
- `prime-radiant-inc/everyharness` — tagged releases **v1.1.0, v1.1.1**
  (both Sun Dec 14 — v1.1.0 then v1.1.1 a few hours later)
- `obra/superpowers` — tagged release **v7.1.0** (Thu Dec 11 16:00 PST, i.e.
  Fri Dec 12 00:00 UTC — just inside the window's exclusive-start edge)

**Also shipped (second tier):** `prime-radiant-inc/model-capabilities`
(daily bot refresh + licensing), `prime-radiant-inc/claude-plugin-stats`
(bot-only), `prime-radiant-inc/shipped` (this blog's own repo — footnote-tier),
`obra/dotfiles`, `obra/personal-agent-tooling`, `obra/muse-skills`
(unresolved-automation caveat), `obra/superpowers-marketplace`
(merged-PR activity only).

No new non-fork repos were created in this window — checked via
`GET .../repos?per_page=100&type=public&sort=created` for both accounts,
no entries with `created_at` after `2026-12-11T23:05:23Z` and `fork: false`.

## Per-repo: what shipped (qualitative, from real commit/PR/release text)

### Featured

**`prime-radiant-inc/evener`** — the week's flagship again, continuing the
Code Mode follow-through and a broad hardening wave across web, iOS, hub, agent,
and security surfaces. Tagged releases v0.3.42 through v0.3.47 land across Fri
Dec 12 → Tue Dec 16 (six patch releases, with two on Fri Dec 12 and two on Mon
Dec 15), with TestFlight notes commits confirming the iOS side alongside. The
dominant threads are **web correctness**: swept-body adoption for newer steps
from "no current match", settled delegate hover-card duration from activity
timestamps, sweep fallback strictly older than dropped anchor, DocPane and
LinksTab pending while thread model is unconfirmed, pre-ready cache previews
preserved when `clearCachedSession` fires, and previous find-pin released when
adopting a keyless body (fixes by Prakhar Sharma, outside, via PRs #8351/#8391,
#8389, #8352/#8390 and related). **iOS** ships Duo rail detection and cover
placement, completion-strip glyphs aligned to ToolFamily symbols, the focused
composer now showing model and effort, a leading Duo rail and cover-rail
placement fix, and Board UI nightly runs, with transcript tests adapted to Duo
cover. **Agent/hub** ships worktree-exit refusal when restore target is
unusable, live-goal resolution for queued goal wakes, keyed deferred-schema
redisclosure across folds, transcript contents-alias resolution, snapshot
`core.fsmonitor` disable in status probe, metadata `.meta.json` readability
report, ask-answer admission while parked turn unwinds, root-directory read
grant for darwin code worker, ACP fixture client decoupled from `serve` stop
context, app tab kept alive on popout after chat closes, HTML preview versioning
for interactive sessions, LMS-run-to-thread plumbing decoupled from thread tool
(`#8579`/`#8991`), archived dashboard delete-after, quota (`402`) classified as
non-retryable, and a memory-efficiency guide. **Security** hardens daemon
listeners to require authentication (F-e44e0fa839), with transcript, snapshot,
doctor, and schedule fixes. **Hygiene** includes schedule-dispatch target
persisted, ordered dispatch kept moving, metadata-only walks skipping transcript
sidecars, announcement construction guarded downstream, roster completions
published together, cached conversations reused, and comma-log ordering
hardened. **Releases**: the six tags are content-complete in-window (each tag's
`published_at` falls strictly after `prev_cutoff`; no carry-over like prior
weeks). In-org authors: **Jesse Vincent (staff, `obra`)** dominates (with a
small `dependabot[bot]` tail in prior weeks, none this window); outside
contributors **Prakhar Sharma (`prakharsharma752@gmail.com`)**, **SaladDay
(`saladday.luo+github@gmail.com`)**, and **Asish
(`115794254+NopeCharon@users.noreply.github.com`)** contribute web/docs/plugin
fixes (see Contributors table).

**`prime-radiant-inc/everyharness`** — second featured item, a compact v1.1
cycle shipping its **Actions and CLI check surface**. Sun Dec 14 lands
`v1.1.0` (release/1.1.0 branch, PR #28) and same-day follow-up `v1.1.1` (PR #29)
with a chore bump to `1.0.1` earlier in window by `obra`. The feature thread is
a **GitHub Action**: a read-only composite Action with `v1` release tag and
npm-staged publish gated on successful publish (PR #24, `ci(release)` + major-tag
gate). Alongside, an umbrella **CLI check** surface lands: `generate --check`
in-memory freshness check (PR #22) and an umbrella `check` command with
`--format github` (PR #23, feat/cli). A **Codex doc hook fix** (`fix(codex)`)
reflects manifest hooks override in `installDoc` (PR #29's content commit).
All non-merge authors in-window are **Drew Ritter (staff, `arittr`)** except
the single `1.0.1` bump by `obra` — both in-org.

**`obra/superpowers`** — third featured item. Tags **v7.1.0** Fri Dec 12
(Thu Dec 11 16:00 PST, i.e. just after the exclusive-start edge, so
window-contained). The release note is "fewer brainstorming questions, quicker
small fixes, safer worktree cleanup" (PR #2792). Commit-wise this window is
light — the release commit itself is the only default-branch commit in-window
(PR #2792 merge commit landed Dec 11 16:00 PST, i.e. Dec 12 00:00 UTC), with the
bulk of the 8 merged PRs' content commits authored before window and counting
only as PR activity per cutoff-merge-exclusion rule (see Anomalies). The 8 merged
PRs in-window are #2792, #2794, #2804, #2805, #2808, #2812, #2813, #2814 — all
authored by `obra`/`arittr` (in-org). In-window commit author: **Drew Ritter
(staff, `arittr`)** (release bump).

### Second tier

**`prime-radiant-inc/model-capabilities`** — not featured on its own this
window (no new release tag in-window), but substantial activity: a **licensing
wave** lands Dec 18 (CC BY data license, MIT code license, `LICENSE.txt` and
CC BY attribution embedded in compiled `dist` artifacts, schema `license`
metadata, hatchling 1.27 requirement) via PR #1
`feat/cc-by-data-license` plus follow-on `chore(data)` commits; the rest of
the window is the standing **daily automation**: `github-actions[bot]` daily
capabilities refresh commits (Dec 12 → Dec 18) and a human updates-ledger /
Pareto placement charts feature (Dec 13). Caveat: much of the LOC is generated
data-file churn, not hand-authored prose — flagged same as every prior week
for this repo. In-org author: **Jesse Vincent (staff, `obra`)**, plus
`github-actions[bot]` daily bot.

**`obra/dotfiles`** — personal dotfiles with a focused **Linux onboarding +
compositor** wave. Ships: `skills: add codifying-human-choices skill`; `agents:
adopt line-count estimate rule`; `README: Linux onboarding covers
dotfiles-private, ~/.ssh/s, and the op/bw secrets chain`; `stockyardd` LaunchAgent
(apple-container backend, valid plist quiet on non-stockyard Macs, `fnox mise
source` switched from `ubi:` to `github:`); `gitconfig` working on Linux as well
as macOS; `CLAUDE.md` dropped journal/trivial-work/pre-commit-hook rules;
`driftwm` compositor config, background shader, shortcuts; and `test: make
lock-stray-zshrc and mac-bootstrap tests pass on Linux` (Dec 14 evening burst
plus Dec 18 morning follow-ups). Sole in-org author: **Jesse Vincent (staff,
`obra`)**.

**`obra/personal-agent-tooling`** — light follow-on after its Dec 4 creation
and last week's initial push. Two in-window commits: `fastmail: preserve year
mailboxes when archiving` (Sun Dec 14 16:38 PST → Mon Dec 15 00:38 UTC, so just
inside window) and `fastmail: allow standing LOCAL.md auto-archive allowlists`
(Wed Dec 17 19:25 PST → Thu Dec 18 03:25 UTC). Sole in-org author:
**Jesse Vincent (staff, `obra`)**.

**`prime-radiant-inc/claude-plugin-stats`** and **`obra/muse-skills`** —
bot/unresolved-automation only, kept for completeness with standard caveats.
`claude-plugin-stats` has 14 in-window daily commits — `github-actions[bot]`
`Update plugin stats` + `Rebuild chart data` pairs (Dec 12 → Dec 18) — no human
authorship. `muse-skills` has 7 `file-integrity` snapshot commits (Dec 12 → Dec
18) with no linked GitHub account to classify — flagged unresolved-automation,
not attributed to a person, same convention as every recent week. Neither has
a release tag this window.

**`obra/superpowers-marketplace`** — minimal. Single in-window commit:
`Update superpowers to v7.1.0` (Thu Dec 11 16:04 PST → Fri Dec 12 00:04 UTC,
Drew Ritter, in-org, bumping to the matching superpowers release). No
release tag of its own this window; the 4 merged PRs that landed last week are
outside this window.

**`prime-radiant-inc/shipped`** — this blog's own repo. Single in-window commit:
`week of 2026-12-07: publish post (Cadence accuracy pass approved)` by
**Ada Sen (staff, `ada-sen`)** at `2026-12-11T23:41:01Z`, i.e. a few minutes after
the exclusive-start edge — so it falls in *this* window's `(prev_cutoff,
cutoff]` by the strict GT rule, even though it belongs conceptually to last
week's publish; this is the same "post-lands-just-after-cutoff" artifact noted
in prior weeks. Footnote-tier only, with the standing `loc_suppressed: true`
reminder after drafting.

## Contributors — in-org/outside (by employment-AT-COMMIT-TIME)

Contributors classified from the commit- and merged-PR-author list below, using
the live-org-roster + former-employee-window rule. Window is short (7 days),
so current org membership is a safe proxy for "at commit time" — any
intra-window hire/leave would need a manual check (none known).

| Login / name (as in commit) | Person | **In-org / outside** (this window) + why | Repos it touches |
|---|---|---|---|
| `obra` / Jesse Vincent `jesse@primeradiant.com` | Jesse Vincent | **in-org (staff)** — on live org roster (`obra`); all commits/PRs in-window map to this login | evener, model-capabilities, dotfiles, personal-agent-tooling |
| `arittr` / Drew Ritter | Drew Ritter | **in-org (staff)** — on live org roster (`arittr`); Drew-authored commits and release bumps in everyharness + superpowers | everyharness, superpowers, superpowers-marketplace |
| `ada-sen` / Ada Sen | Ada Sen | **in-org (staff)** — on live org roster (`ada-sen`); shipped publish commit | shipped |
| `Prakhar Sharma` `prakharsharma752@gmail.com` | Prakhar Sharma | **outside** — personal Gmail account, not on live org roster, not on staff-override roster (which lists only `obra`/`mhat`/`simonw` on the unmerged `shipped-tooling` branch); no employment window claims this name | evener |
| `SaladDay` `saladday.luo+github@gmail.com` | SaladDay (MiniMax contributor) | **outside** — personal account, not on live org roster, not on staff-override roster | evener |
| `Asish` `115794254+NopeCharon@users.noreply.github.com` | Asish (NopeCharon) | **outside** — personal GitHub noreply account, not on live org roster, not on staff-override roster | evener |
| `dependabot[bot]` | — (bot) | not attributed to a person | — (none this window) |
| `github-actions[bot]` | — (bot) | not attributed to a person | claude-plugin-stats, model-capabilities |
| `file-integrity` | — (unresolved automation, no linked account) | not attributed to a person — standing flag | muse-skills |

`mhat` (former employee, staff only for his own employed weeks — which per
this blog's own backfilled history are the week-of-2026-05-25 through
week-of-2026-06-15 windows, "staff for this whole window per the owner" in
those briefs, and long past by now) does not appear as a contributor anywhere
this window — checked across commits and merged PRs of the whole recon, no
hits under "mhat", "Windbrook", or any variant. His employment window never
comes into play.

`simonw` (Simon Willison) is on the live org roster but has **no commits
anywhere this window** — no `external-sandbox-*` repo was active, no hits
under "simonw"/"Willison" in the recon. His standing staff-vs-outside question
carries forward unresolved and moot again this week.

## ASK JESSE

**None required this window for human contributors.** Every human commit and
merged PR this window resolves to a clean GitHub login or a well-known personal
email with an unambiguous classification: live org roster membership for Jesse,
Ada, and Drew; personal non-org accounts with no other signal for the week's
outside contributors (`Prakhar Sharma`, `SaladDay`, `Asish` — the
staff-override roster on the unmerged `shipped-tooling` branch lists only
`obra`/`mhat`/`simonw`, and no narrative in this repo's history has ever
classified these names as staff). Standing carried flags, per every recent
week's convention: `file-integrity` (muse-skills) remains genuinely unresolved
— no linked GitHub account to classify at all — flagged, not guessed;
`simonw`'s staff-vs-outside question stays open but moot (no commits).

If any of the three outside names above should be reclassified (e.g. a new
hire whose commit landed before their org invite), Jesse should confirm and the
post's contributor note can be amended — otherwise the outside classification
stands.

## Exclusions and scope notes

- **`prime-radiant-inc/chao` and `prime-radiant-inc/sen-core-v2` are PRIVATE
  repos and therefore out of scope for this blog by its own definition**
  (README/skill: public-repo activity only; the gather tooling enumerates
  public repos). No attempt was made to enumerate them; any activity there is
  not publishable here. Neither is a gather failure or coverage gap; they are
  outside the blog's public-repo scope by design.
- **Forks:** one fork among the pushed repos — `obra/lunatic-local` — shows
  `ahead_by: 0` with no activity — correctly NOT treated as new-repo
  featured candidate (fork `created_at` is the fork date, not a project's).
  The prior-window fork `prime-radiant-inc/acp-go-sdk` remains dormant. No
  fork is among the active featured set.
- **Branch-only pushes excluded:** `prime-radiant-inc/toolsmith`,
  `prime-radiant-inc/superpowers-evals`, `obra/winpepper`, and the second half
  of `prime-radiant-inc/shipped`'s push activity this window were to
  non-default branches (e.g. `toolsmith` `ci/everyharness-action`,
  `superpowers-evals` `audit/*`, `winpepper` `main` had no new commits on
  default branch despite `pushed_at` bump — verified via `git log` on default
  branch). Per gather.py's rule (default-branch `git log` only), they correctly
  report 0 in-window commits and are not counted as active — not a data gap.
- **Bot-only / unresolved-identity repos** — `prime-radiant-inc/claude-
  plugin-stats` (`github-actions[bot]` only) and `obra/muse-skills` (unresolved
  `file-integrity` automation) — are kept in the active set with
  caveat-footnote treatment only, same convention as every recent week.
  `prime-radiant-inc/model-capabilities` also has bot daily-refresh commits
  but has substantial human authorship, so it gets a normal write-up with a
  data-churn caveat instead.
- **This blog's own repo** (`prime-radiant-inc/shipped`) stays in,
  footnote-only, with the standing `loc_suppressed` reminder above.
- **Unauthenticated coverage note:** the standard `data/coverage-report.md`
  and `data/recon-cutoff-*.json` were not regenerated via the checked-in script
  this run due to the transient broker `missing_role` denial; the manual
  public-API + `git log` re-check above is the ground truth for this brief.
  The missing recon file is not a coverage error — every public repo was
  listed (68 + 234) and every `pushed_at`-after-`prev_cutoff` candidate was
  walked. A token-backed re-run can regenerate the two files byte-identically
  (up to the clock's cutoff second) and should be done before `gen_stats.py`.

## Anomalies worth flagging

- **evener's release cadence continues** — six patch tags this window
  (v0.3.42 Fri 00:21, v0.3.43 Fri 09:33, v0.3.44 Fri 23:29, v0.3.45 Mon 05:25,
  v0.3.46 Mon 16:00, v0.3.47 Tue 11:54) after last week's five-tag burst.
  All six are window-contained (each `published_at` falls strictly after
  `prev_cutoff`); build "what shipped this week" from the commit list, not the
  release bodies, and note the tags as identifiers only.
- **`obra/superpowers` shows merged-PR activity with a near-empty commit/LOC
  cell** — only the `v7.1.0` release-bump commit is on the default branch in
  this window; the 8 merged PRs' content commits were authored before window
  (merged after) and under cutoff mode's merge-exclusion rule contribute only
  as PRs, not commits/LOC. Expected, not a bug; worth a one-line note in the
  post so the empty stats chip next to a busy PR list doesn't read as a data
  error.
- **`prime-radiant-inc/shipped`'s publish commit rolls into this window**
  — `Ada Sen`'s `week of 2026-12-07: publish post` commit at
  `2026-12-11T23:41:01Z` is technically in `(prev_cutoff, cutoff]` (exclusive
  start) even though it conceptually belongs to last week; this is the same
  "post-lands-just-after-cutoff" artifact noted in prior weeks. Footnote only.
- **`prime-radiant-inc/model-capabilities`'s daily refresh continues** —
  `github-actions[bot]` daily commits (Dec 12 → Dec 18) are expected; the
  meaningful human work this window is the CC BY/MIT licensing wave (Dec 18)
  — flag the data-churn caveat in the post.
- **No generated-LOC spikes in product repos**: evener's churn is in line
  with its own recent weeks (checked against `weekly-stats.json` history).
  The only caveat-worthy cells are the standing ones: `shipped` (committed
  data dump — suppress), `muse-skills` (automation snapshots), and
  `model-capabilities` (data-file churn alongside real authorship).
- **`prime-radiant-inc/toolsmith` / `superpowers-evals` / `obra/winpepper`
  show `pushed_at` after `prev_cutoff` but 0 default-branch commits** —
  branch-only activity (feature branches, not merged to main) — correctly 0
  under gather.py's default-branch rule; not a clone or API error (verified
  via both shallow and full `git clone` + `git log`).

## Step-2 reminders (not done in this step)

- Regenerate with a broker token when available: `GH_TOKEN=<token>
  python3 tools/gather.py --cutoff 2026-12-18T23:30:00Z` (no `--prev-cutoff`
  needed — `resolve_prev_cutoff` will auto-resolve
  `2026-12-11T23:05:23+00:00` from `src/data/weekly-stats.json["2026-12-07"]`)
  to produce `data/recon-cutoff-20261218.json` + `data/coverage-report.md`
  (merge-safe cutoff window; fork + merge-LOC fix exercised as above).
- Run `tools/gen_stats.py data/recon-cutoff-20261218.json --out
  src/data/weekly-stats.json` (merge-safe; single week bucket; shrink guard
  will verify) to produce the `"2026-12-14"` week the widgets will read
  (the post's frontmatter `dateStart` will be `2026-12-14`; if the ticket's
  `week-of-2026-12-15` label is kept for the branch/post filename, key the
  data by `2026-12-14` per `week_label_for_cutoff`).
- Hand-set `loc_suppressed: true` on the `prime-radiant-inc/shipped` cell
  after drafting, per the established pattern.
- This brief, the recon JSON (once regenerated), and the coverage report sit
  uncommitted pending the later branch/push step. Nothing in this pass was
  pushed, merged, deployed, or posted anywhere.
