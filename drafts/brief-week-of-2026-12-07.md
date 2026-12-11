# Narrative brief — week of 2026-12-07 (cutoff-to-cutoff)

Grounded in `tools/gather.py --cutoff 2026-12-11T23:05:23Z` (`--prev-cutoff`
omitted, auto-resolved from `src/data/weekly-stats.json["2026-11-30"]["cutoff"]`
= `2026-12-04T23:03:47+00:00`, matching `resolve_prev_cutoff()`'s rule: the
lexicographically-last week carrying a `cutoff` field) on `main` at `4631bee`,
both accounts (`prime-radiant-inc` org + `obra` user), run via `tools/gather.py`
as checked in on `main` today. **Fork-over-count fix verified present before
running, not assumed** (details below); merge-LOC/graft fix likewise. Output:
`data/recon-cutoff-20261211.json` + `data/coverage-report.md`. `gen_stats.py`
has NOT been run — that is step 2, not this step. A handful of additional
read-only `GET`s against `api.github.com` (PR authors for merged-PR-only repos,
release-tag checks, and repo-visibility checks for the private-repo questions
below) used the same broker-issued token. Nothing pushed, no PRs opened, no
posts written; this brief is the only file written.

**This brief is number-free by instruction: no commit/PR/LOC counts are quoted
here.** Those render from the `WeekSummary`/`RepoStat` widgets off
`src/data/weekly-stats.json` once step 2 regenerates it. PR numbers, tag names,
and dates below are identifiers, not stats.

## Window and label convention

**Window:** `(2026-12-04T23:03:47+00:00, 2026-12-11T23:05:23+00:00]` —
exclusive start, inclusive end. Partial week again, consistent with every
cutoff-mode post since week-of-2026-10-26: the nominal calendar bucket is
Monday 2026-12-07 through Sunday 2026-12-13, but the data window is a
**Friday-evening snapshot** (this run's cutoff was fixed the moment it ran,
Friday 2026-12-11 ~23:05 UTC, close to last week's Friday ~23:03 cutoff).
Saturday 2026-12-05 and Sunday 2026-12-06 activity rolls in from last week's
window gap — note this when reading repo sections below (e.g. edition's
marketing-site overhaul and personal-agent-tooling's module work are
dated Dec 4 late-evening through Dec 5, i.e. in-window here, NOT last week).
**Key/label: `2026-12-07`** (the Monday of the calendar week containing the
cutoff, read straight off `week_buckets[0]["week_label"]` in the recon).

## Gather confirmation (fork over-count + merge-LOC fixes)

Confirmed present in `tools/gather.py` before running, not assumed:

- **Fork over-count fix:** forks are counted only via GitHub's compare API
  (`ahead_by`/`commits`, the `fork_ahead_by` path in `process_repo`), never a
  naive `git log` on the fork's own default branch; a failed parent-info fetch
  counts nothing rather than falling back to the unfiltered log; the
  genuinely-no-parent fallback is bounded to commits authored after the fork's
  own creation date. **Exercised this week:** no fork is among the active
  repos, but the window saw brand-new forks created in both accounts
  (`prime-radiant-inc/acp-go-sdk` of `coder/acp-go-sdk`, created Dec 5;
  `obra/lunatic-local` of `lunaroute/lunatic-local`, created Dec 11) — both
  scan as `ahead_by: 0`, with no in-window activity, and (per the companion rule
  in `gen_stats.py`, `created_this_week = ... and not is_fork`) neither is
  featured as a "new repo". The dormant-fork over-count case is exactly what
  this fix exists for; it held.
- **Merge-LOC/graft fix:** `n_parents != 1` distrusted for local numstat;
  `fix_merge_commit_loc()` present and called from both clone paths. Exercised
  routinely — the window's commit walks include merge commits flagged
  `is_merge` and excluded from counts per cutoff-mode rules.
- **Coverage:** `data/coverage-report.md` is **clean** — no fetch/clone
  errors across either account; every public repo in both accounts was scanned
  (the org's public-repo count grew again this week, and the account-wide scan
  picked up the new repos below). Safe to treat this window's numbers — and
  its cutoff — as final for chaining.

## Org roster check

Live `GET /orgs/prime-radiant-inc/members` this run returns the same logins
as the last several weeks' checks, unchanged: `ada-sen`, `arittr`, `cadence-sen`,
`dex-sen`, `ketted`, `nora-primeradiant`, `obra`, `reeve-sen`, `simonw` —
unchanged. Every commit this window falls inside the last seven days, so
current membership is a safe proxy for "at commit time" here.

## Featured candidates (new repos + new tagged releases) vs the rest

Per the standing featured rule (created-in-window non-fork repo, or a tagged
release published in-window):

**Featured candidates:**

- `prime-radiant-inc/model-capabilities` — **NEW repo** (created 2026-12-09)
- `prime-radiant-inc/tack` — **NEW repo** (created 2026-12-10)
- `obra/feedback` — **NEW repo** (created 2026-12-09)
- `prime-radiant-inc/evener` — tagged releases **v0.3.37, v0.3.38, v0.3.39,
  v0.3.40, v0.3.41** (Dec 8 → Dec 11)
- `obra/edition` — tagged release **v2026.12.07** (Dec 7)
- `obra/superpowers-chrome` — tagged release **v3.4.0** (Dec 11)

**Also shipped (second tier):** `prime-radiant-inc/stockyard`,
`prime-radiant-inc/slackline`, `prime-radiant-inc/terminal-bench-analysis`,
`prime-radiant-inc/claude-plugin-stats`, `prime-radiant-inc/shipped` (this
blog's own repo — footnote-tier), `obra/blogosphere`, `obra/dotfiles`,
`obra/muse-skills` (unresolved-automation caveat), `obra/personal-agent-tooling`,
`obra/superpowers` (merged-PR activity only), `obra/superpowers-marketplace`.

## Per-repo: what shipped (qualitative, from real commit/PR/release text)

### Featured

**`prime-radiant-inc/evener`** — the week's flagship, and its fastest release
cadence yet: patch releases **v0.3.37** (Tue Dec 8), **v0.3.38** (Wed Dec 9),
**v0.3.39** (Thu Dec 10), **v0.3.40** and **v0.3.41** (both Fri Dec 11, the
latter a same-day follow-up a few hours after the former), with TestFlight
notes commits confirming the iOS side shipped alongside. The dominant feature
thread is **Code Mode**, landing as a numbered split series: nested
`tools.*`/`artifacts.*` surfaces with ToolMode and escalation/hook wiring
(#8559); built-in path, Buffer, process, require, and dynamic import() (#8568);
a confined read-only then a confined mutating Node fs and fs/promises surface
(#8627, #8639); `code_workspace` isolation across fork, aside, and
delegate-with-fork-context (#8637); InlineOnly agents.run/spawn with AgentCalls
projections (#8640); agents.send inline follow-up resume (#8642); nested-call
evidence and live activity projected into doctor/overlay (#8635); bundled Code
Mode skills with auto-disclosure and evergreen docs (#8647) plus
`use_skill` companion doc loading (#8668); sub-LM singlecall, `llm.*`/
`workflow.*`, PromptCache, and RootCodeBudget (#8588); artifacts result refs
and shell UX aliases (#8594). A second thread opens an **ACP/MCP surface**:
hosting delegated child ACP harnesses over MCP (#8661), exposing Evener notes,
links, tasks, and memory as an MCP surface ("Deliverable 1", #8571), and ACP
harness model/effort selectors in New Session (#8572), with thread-visibility
pinned by tests (#8573). A third lands **hub-global scheduled jobs** — a
Schedules page, a Manager tool, and doctor support (#8449). **iOS** ships a
notification wave: local notifications when a session needs you, fails, or
stops (#8702), background refresh bringing notifications while the app is
closed (#8713), a pending approval taking the dock's place (#8722), plus
session-settings editing in Session info (#8595), thoughts listed inside their
action group (#8695), send-before-read (#8699), saved conversations kept
current (#8701), and a Mail-style scrolling session title with Attach moved
into the composer (#8579). Underneath, a long-running **"CPU audit" perf
series** works through execenv/llm/hub/frontend hot paths (byte-view grep scans,
IndexByte capture framing, glob dir-ness carry, literal-ignore answers without
regexes, bounded native grep walks with a shared timeout, stream frames carried
as bytes end-to-end, per-delta markdown rewrites stopped, memoized project
resolution, slim past-index rows, binary-search insertions, three-way
comparator modernization), paired with a parallel "dedup queue" test-helper
consolidation series. Agent-behavior work includes the
`communicate(next="send_and_await_answer")` waiting state across
agent/hub/web/native (#8363), a waiting attention level for armed wake sources
(#8693), semantic goal-progress evaluation via a cheap-model classifier
(#8566), early compact_context disclosure (#8574), history stubbing with
per-turn hydration (#8672), native tool-result-image delivery on Chat
Completions (#8330) with image-cap eviction on 400s (#8685), split Anthropic
system cache prefixes with cache disabled for one-off summaries (#8597),
HTTP 402 classified as non-retryable quota-exceeded (#8596), loop-detection
signature de-jittering (#8600), opt-in hub boot auto-resume (#8359, merged
right at the window's opening edge), bundled skills loaded from embed.FS with
the /tmp cache deleted (#8690), cheapmodel unified into singlecall as a
provider-agnostic auxiliary LLM API (#8687), and a memory-efficiency guide
(#8662). In-org author: **Jesse Vincent (staff, `obra`)**; plus `dependabot[bot]`
dependency bumps (bot, not attributed).

**`prime-radiant-inc/model-capabilities`** — brand-new repo, created Tue Dec 9,
and essentially its whole product shipped that same day: "relative domain tiers,
effort guidance, and capability cards for AI models on top of models.dev."
The log goes from scaffold → rubrics and a v1 Pydantic schema → canonical
entity resolver and graded-effort rules → standardized Z-space Beta-IRT with an
Arena transform → non-IRT fast_grunt frozen CDFs, effort deltas, and tier
rules → compiler, validator, CLI, CI, and an initial frontier
capabilities.json → local HTTP fetchers and Chrome-capture ingestion →
benchmark mapping for 2026 Epoch AI CSVs, OpenRouter DesignArena, and AA
capability indices, then LMArena HF, Sierra tau2-bench, and OSWorld-V2 feeds
with llms.txt and agents.md publishing → a compact Markdown cost-vs-capability
routing guide (dist/capabilities.md) → interactive Pareto frontier charts per
category, a sortable human-facing capabilities explorer and rubric page,
open-weights/local/provider filters, release-date sliders, a Pareto filter
mode, and eval standings → S-tier tightened to a rolling six-month frontier →
a daily-refresh Actions workflow (bot refresh commits began immediately) and
Pages deploy via workflow_dispatch → validated cross-family Gemini capability
cards → and a same-day fix requiring positive paid API pricing on
Pareto frontiers. In-org author: **Jesse Vincent (staff, `obra`)**, plus
`github-actions[bot]` for the daily data refresh. **LOC caveat:** part of the
churn is data files and generated dist output, not hand-authored prose.

**`prime-radiant-inc/tack`** — brand-new repo, created Thu Dec 10 (Rust):
"keep coding-agent plugins wired live and synchronized across harnesses."
Ships its initial v1 release commit and then, same day, an **Evener adapter**
(a design spec and implementation plan, target kind/paths/catalog/manifest
detection, lock-guarded live in-place wiring, and fixes for stale pending ops
and Codex Case A drift), **Qwen harness compatibility** (legacyPathRules and
extension-enablement.json honored for user-scope disable state;
workspaceOverrides drop kept in warnings with deduplicated notices), a
**notices-vs-warnings split** across sync/status/doctor output, a **TTY progress
spinner** with a clearer sync summary and ProgressReporter hooks, an opt-in
real-CLI end-to-end harness test suite, and README/docs explaining why tack
exists and how plugin resolution works. Sole author: **Drew Ritter
(staff, `arittr`)**.

**`obra/feedback`** — brand-new repo, created Tue Dec 9 (Go): a "headed
desktop Chrome container that captures X, Threads, and LinkedIn timelines and
searches into rich Atom 1.0 and JSON Feed 1.1 feeds." The log runs from an
approved design spec and implementation plan, through a foundation (version,
config, models, SQLite store, auth), SSRF-safe unshortener, thread unroller,
media cache, and Atom/JSON/OPML exporters, passive JSON and DOM-fallback
adapters for X, Threads, and LinkedIn, a pure-Go CDP client with a
Chrome/noVNC process supervisor and a gentle capture scheduler, a single-port
HTTP server with an auth-gated noVNC proxy, embedded Admin UI and CLI, Docker
headed-Chrome appliance packaging with Compose and docs, live feed previews, a
token-gated `/feeds/{token}/sources.json` manifest endpoint, a LinkedIn
Comments source with reactions filtered from LinkedIn Mentions, Threads
replies/mentions fixes, profile-path enforcement in `cleanActorURL`, a Copy
Connection URL dashboard button, and Tailscale Serve connection docs — with
explicit review-hardening commits after each wave (Docker/CSRF/shutdown,
enrichment/media/feeds/adapters, CDP/supervisor/scheduler, Threads/LinkedIn/
Previews, and a whole-repo pass). Sole author: **Jesse Vincent (staff,
`obra`)**.

**`obra/edition`** — tags release **v2026.12.07** (Mon Dec 7) and ships the
**Social Voices** feature in waves: a Bluesky (ATProto) client with
isolation, crypto, and a migration (Wave 1), a SocialService with Phase 2
clustering and a Ranker boost plus API and scheduler (Wave 2), and a
StoryVoicesPanel, Social Links view, and Manage Feeds social pane (Wave 3),
followed by first-class per-platform social link feeds in streams, mutations,
and sync, mute-state propagation to article timestamps for delta sync,
mark-all-as-read on the top-level social scope, and an avatar-initials
polish pass. It also gains a **Feedback client** (the new `obra/feedback`
repo's consumer): offline social link feeds, Feeds/Social settings panes, and
a unified Settings modal that merges Manage feeds, with redacted diagnostic
details on Feedback connect errors. The Reading notes panel gets a broadsheet
margin-density redesign with a Nerdticker credit. And on Sat Dec 5 — in this
window via the weekend rollover, not last week's — the marketing/tour site
was overhauled (templates, gallery styling, progressive JS, Inter font
bundling, refreshed live public-feed screenshots, and a setup-guide/llms.txt/
README/docs sync). Sole author: **Jesse Vincent (staff, `obra`)**.

**`obra/superpowers-chrome`** — tags release **v3.4.0** (Fri Dec 11, "Chrome
lifecycle: identity-gated reaping and lifetime policies"): Chrome lifecycle
hardening via #77 — idle reaping, identity-gated kills, and lifetime process
groups. Sole author: **Jesse Vincent (staff, `obra`)**.

### Also shipped

**`prime-radiant-inc/stockyard`** — Apple-container track: per-task host bind
mounts added to the task model (#17, with the mounts test limited to darwin)
and the Apple container image built natively with no Docker involved (#15).
Author: **Jesse Vincent (staff, `obra`)**.

**`prime-radiant-inc/slackline`** — an outside contribution lands: PR #5
(miyagawa) — tokens sent in the Authorization header, and vault surrogates
accepted. Author: **Tatsuhiko Miyagawa (`miyagawa`) — outside** (personal
GitHub account, not on the live org roster).

**`prime-radiant-inc/terminal-bench-analysis`** — bot-only: daily
`github-actions[bot]` "Regenerate README (no new data)" commits.

**`prime-radiant-inc/claude-plugin-stats`** — bot-only: the daily
`github-actions[bot]` plugin-stats scrape and chart rebuild.

**`prime-radiant-inc/shipped`** — this blog's own repo: the week-of-2026-11-30
draft and its Cadence accuracy fix (edition auth date), committed by Ada just
after last week's cutoff. Footnote-tier, same as every week. **Step-2
reminder:** this cell's LOC is dominated by the committed
`weekly-stats.json`/narrative data dump, so it needs the standing
`loc_suppressed: true` hand-set at post-drafting time, exactly as every prior
week's `shipped` cell carries. Author: **Ada Sen (staff, `ada-sen`)**.

**`obra/blogosphere`** — PR #8 (merged): a pasted image now uploads with the
post that publishes its draft. Author: **Jesse Vincent (staff, `obra`)**.

**`obra/dotfiles`** — find `gh` on PATH for GitHub credentials, so the helper
works on every machine. Author: **Jesse Vincent (staff, `obra`)**.

**`obra/muse-skills`** — the daily "skills snapshot" commits continue under
the `file-integrity` identity, which still has no linked GitHub account —
standing unresolved-automation caveat, unchanged treatment.

**`obra/personal-agent-tooling`** — created last Friday, so no longer "new";
this window (from late Dec 4 through Dec 5, the weekend rollover) adds more
modules to the `cos` CLI contract — **cos-fastmail** (a JMAP session and
batch client core; an OAuth split-flow client with PKCE, rotating refresh
tokens, and RFC 8707 resource indicators; mail read verbs — search, read,
thread, mailboxes — and mutating verbs — mark-read, archive, trash, send; a
skill, LOCAL template, and packaging; live-server integration tests with
client-side sort and mailboxIds replacement on archive/trash), **cos-search**
(web search over a self-hosted SearXNG instance), and **cos-slackline** (a
facade over the slackline binary, with a skill, local-docs template,
packaging, and gated integration tests) — plus an obsidian-vault module
rename, a skill mirror switched from symlinks to real files with a guard
test, an obsidian-vault-gardening skill, and headless split-connect-flow
docs. Sole author: **Jesse Vincent (staff, `obra`)**.

**`obra/superpowers`** — merged-PR activity only this window (its commit/LOC
cells are empty because the PR branches' content commits predate the window;
only the merges landed in-window — structurally expected under cutoff mode,
not an error): a skill-fix wave almost entirely from Drew Ritter — worktree
creation/branch-finishing guards with executors branching off main (#2736),
POSIX sh/ash support in session-start hooks (#2737), brainstorming spec-commit
scoping (#2738), writing-plans fresh-session handoff gating (#2739, partially
reverted then restored differently in #2782), stale code-review docs (#2740),
systematic-debugging fixes (#2741), writing-skills CRLF/render-error handling
(#2742), diagnosing-superpowers draft scrubbing (#2743), SDD/executing-plans
hardening (#2744), adapter Pi bootstrap stabilization (#2745), stale
README/porting-guide corrections (#2746), using-git-worktrees quick-reference
restore (#2778), gitattributes LF pinning (#2779) — plus Jesse's "tune
brainstorming to be less annoying" (#2756) and the Superpowers release
process doc (#2790), a dependabot ws bump (#2787), and a **v7.1.0
release-notes draft** (#2791): a release being prepped, no tag cut yet.
Contributors: **Drew Ritter (staff, `arittr`)** and **Jesse Vincent
(staff, `obra`)** by PR; `dependabot[bot]` (bot).

**`obra/superpowers-marketplace`** — the superpowers-chrome listing bumped to
v3.4.0. Author: **Jesse Vincent (staff, `obra`)**.

## Contributor attribution — resolved identities (by GitHub login)

| Identity (login) | Resolves to | Classification | Repo(s) this window |
|---|---|---|---|
| `obra` | Jesse Vincent | **in-org** (`prime-radiant-inc` member, staff) | evener, stockyard, model-capabilities, blogosphere, dotfiles, edition, feedback, personal-agent-tooling, superpowers (PRs), superpowers-chrome, superpowers-marketplace |
| `ada-sen` | Ada Sen | **in-org** (staff; owner) | shipped |
| `arittr` | Drew Ritter | **in-org** (`prime-radiant-inc` member, staff) | tack (commits), superpowers (PRs) |
| `miyagawa` | Tatsuhiko Miyagawa | **outside** (personal account, not on the live org roster, not on the staff-override roster) | slackline |
| `dependabot[bot]` | — (bot) | not attributed to a person | evener, superpowers |
| `github-actions[bot]` | — (bot) | not attributed to a person | terminal-bench-analysis, claude-plugin-stats, model-capabilities |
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
merged PR this window resolves to a clean GitHub login with an unambiguous
classification: live org roster membership for Jesse, Ada, and Drew; a
personal non-org account with no other signal for the week's only outside
contributor (`miyagawa` — the staff-override roster on the unmerged `shipped-tooling`
branch lists only `obra`/`mhat`/`simonw`, and no narrative in this repo's
history has ever classified miyagawa as staff). Standing carried flags, per
every recent week's convention: `file-integrity` (muse-skills) remains
genuinely unresolved — no linked GitHub account to classify at all — flagged,
not guessed; `simonw`'s staff-vs-outside question stays open but moot (no
commits).

## Exclusions and scope notes

- **`prime-radiant-inc/chao` and `prime-radiant-inc/sen-core-v2` are PRIVATE
  repos and therefore out of scope for this blog by its own definition**
  (README/skill: public-repo activity only; the gather tooling enumerates
  public repos). Ada's context for this week cites activity in both —
  **verified factually true but not publishable here**: chao PR #1126 ("Keep
  a live doc in step when an oversized update is refused, and compact after
  heavy deletions", author `ada-sen`) was merged Fri Dec 11, and chao PR
  #1142 ("Withdraw the 'Discard changes?' prompt once a photo removal is
  saved", author `ada-sen`) is open and unmerged as of this run — but chao is
  `private: true`, so none of it can appear in any section of the post.
  Likewise sen-core-v2 PRs #633 ("fix(image-prune): read compose's !reset tag
  without a YAML warning") and #634 ("fix(bootstrap): pull the credential
  vault name from SSM on corp hosts"), both merged Fri Dec 11 by `obra` —
  true, and private. Neither repo is a gather failure or a coverage gap; they
  are outside the blog's public-repo scope by design. **Flagging for Ada to
  confirm deliberately** that the private repos stay excluded (the README's
  public-only scope says yes).
- **Forks:** none among the active repos. The brand-new forks created
  in-window — `prime-radiant-inc/acp-go-sdk` and `obra/lunatic-local` — show
  `ahead_by: 0` with no activity — correctly NOT treated as new-repo
  featured candidates (fork `created_at` is the fork date, not a project's).
- **Bot-only / unresolved-identity repos** — `prime-radiant-inc/claude-
  plugin-stats` and `prime-radiant-inc/terminal-bench-analysis`
  (`github-actions[bot]` only), and `obra/muse-skills` (unresolved
  `file-integrity` automation) — are kept in the active set with
  caveat-footnote treatment only, same convention as every recent week.
  `prime-radiant-inc/model-capabilities` also has bot daily-refresh commits
  but has substantial human authorship, so it gets a normal (featured)
  write-up with a data-churn caveat instead.
- **This blog's own repo** (`prime-radiant-inc/shipped`) stays in,
  footnote-only, with the standing `loc_suppressed` reminder above.

## Anomalies worth flagging

- **evener's release cadence spiked** — patch tags landing on consecutive
  days (v0.3.37 Tue, v0.3.38 Wed, v0.3.39 Thu, v0.3.40 + v0.3.41 Fri) after
  going release-free in the weeks before last. Changelog caveat, same family as
  last week's: v0.3.37's own changelog (`v0.3.36...v0.3.37`) picks up the tail
  of last week's window (v0.3.36 was cut Dec 2, before this window opened),
  so it is *mostly* but not fully window-contained; v0.3.38 through v0.3.41
  are window-contained. Build "what shipped this week" from this window's
  commit list, not the release bodies.
- **`obra/superpowers` shows merged-PR activity with an empty commit/LOC
  cell** — all of its in-window merges are of PRs whose content commits were
  authored before the window opened. Under cutoff mode's merge-exclusion rule
  the merges themselves count for nothing, so the repo renders as
  merged-PRs-without-commits. Expected, not a bug; worth a one-line note in
  the post so the empty stats chip next to a busy PR list doesn't read as a
  data error.
- **`obra/personal-agent-tooling` straddles the rollover** — created Fri Dec
  4 just before last week's cutoff, so it was featured as new LAST week; its
  remaining initial-push work (the cos-fastmail/cos-search/cos-slackline
  modules) landed Dec 4 late evening through Dec 5, i.e. inside THIS window.
  Back-to-back editions will each carry substantial activity from it;
  this week's write-up should read as continuation, not a second launch.
- **The weekend rollover puts edition's marketing-site overhaul (Sat Dec 5)
  in this window**, not last week's — last week's brief pre-announced exactly
  this ("Saturday/Sunday's activity rolls into next week's window"). If the
  11-30 post's edition section feels like it's missing that work, it's here.
- **No generated-LOC spikes in product repos**: evener's churn is in line
  with its own recent weeks (checked against `weekly-stats.json` history).
  The only caveat-worthy cells are the standing ones: `shipped` (committed
  data dump — suppress), `muse-skills` (automation snapshots), and
  `model-capabilities` (data-file churn alongside real authorship).

## Step-2 reminders (not done in this step)

- Run `tools/gen_stats.py data/recon-cutoff-20261211.json --out
  src/data/weekly-stats.json` (merge-safe; single week bucket; shrink guard
  will verify) to produce the `"2026-12-07"` week the widgets will read.
- Hand-set `loc_suppressed: true` on the `prime-radiant-inc/shipped` cell
  after drafting, per the established pattern.
- This brief, the recon JSON, and the coverage report sit uncommitted pending
  the later branch/push step. Nothing in this pass was pushed, merged,
  deployed, or posted anywhere.
