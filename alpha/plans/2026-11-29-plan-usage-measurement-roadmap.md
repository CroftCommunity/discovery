# Tally — usage measurement, from a local trial to a collecting service (roadmap)

**Status:** Pass 1 drafted 2026-11-29 (inventory, milestones, gap analysis). Owner decisions
O1–O10 are answered. Pass 2 (independent review) ran 2026-11-29: findings folded in as R17–R22 and
in-place corrections; it raised two new owner questions, both answered (R17, R23).
Pass 3 (quality gates) ran 2026-11-29. **M0 (discovery) is done, 2026-11-29**: all eight tasks answered,
the contract drafted. Two findings changed later milestones (see Execution Log). **The owner
accepted the contract 2026-11-29. M1 increment 1.1 landed** (croft-pwa #32), which unblocks
M2. **Increment 1.2 (the client core) landed** (croft-pwa #33) and is observed on the deployed site.
The dependency-gate fix landed and is observed live (croft-pwa #34). **M2 (the receiver) is in
progress** in croft-stack: plan reviewed, contract clarified (croft-pwa #35, 88 cases),
Phases 0–3 built on a branch.
**As of 2026-12-23: M0 to M3, M5, M6, M9 and M10 are done; croft-pwa, arecipe, fun, forage and
croft.ing send.** Next is S2 of the standards roadmap. § Next pass has the order.

Serves backlog row **E60** (usage-measurement kit). This is a **parent roadmap**: it fixes
the design, the order and the gates across four repos. Each milestone is delivered by its own
child phase-plan in the repo that owns the code, sized under the three-file rule there.

## Problem Statement

The owner wants to open arecipe or a game on fun and see exactly what usage data the app
records and sends, and wants a small server that adds those reports up so the questions
"which pages are popular, which are dead, how fast do they load, roughly where is the
audience" have answers. The measurement must describe **activity, never a person**: no
identity, no cross-visit tracking, nothing sent that the user cannot read on their own screen.

Today the work stops half way (inventory below). A client that counts and displays is live in
croft-pwa, but its "send" step only writes to the browser console, no server exists, and
neither arecipe nor fun records anything. The design decisions the 2026-07-23 proof left open
(name, rounding, pilot, the fourth event type) were never taken, so nothing downstream could
start.

Constraints: static sites on three different origins (`arecipe.app`, `fun.croft.ing`,
croft-pwa on GitHub Pages) reporting to one shared host; the shared host is governed by
croft-stack's rules (one manifest per tenant, Ansible only, staging before production,
production owner-gated); no iOS device is registered, so iOS behaviour cannot be measured.

## Inventory (what exists, 2026-11-29)

Read at: croft-pwa `39756b4`, arecipe `efec756`, fun `cf29ad7`, croft-stack `6a6de8d`,
discovery `origin/main` `df94a99`.

| Piece | Where | State |
|---|---|---|
| Design proof | `arecipe/measure-proof/` (arecipe PR #58; run 2026-07-23, merged 2026-09-01 as `ebbbbae`) | An experiment, excluded from arecipe's own gate. 1,815 lines of TS, 48 unit + 4 e2e. Not imported by the arecipe app. |
| YAML registry + generator | `arecipe/measure-proof/registry/metrics.yaml`, `src/registry/` | Four metric types declared: `page`, `feature`, `timing`, `edge`. Generates typed calls, panel data, fixtures. |
| Re-linkage attack harness | `arecipe/measure-proof/src/attack/` | Ran against a synthetic corpus. Findings pinned in `findings/e3-attacks.json`. Not ported anywhere. |
| Flush chunker | `arecipe/measure-proof/src/client/flush.ts` | Splits a bag over 64 KiB. Proof only. |
| Receiver | `arecipe/measure-proof/src/infra/receiver.ts` | A 50-line in-memory model for a restore drill. Not a server. |
| Working client | `croft-pwa/src/measure/{registry,store,expiry,consent,measure}.ts` (498 lines today; introduced in `022cc94`, four later commits) | On main and deployed. Counts into `localStorage`, month bucket. |
| Metrics page | `croft-pwa/metrics.html`, `src/pages/metrics.ts` | Shows the sharing toggle, each metric's disclosure and expiry, local counts, the last 10 events, and the exact payload. |
| Wire shape | `croft-pwa/src/measure/store.ts` `serialiseFlush`, `validateWirePayload` | `{ v: 1, period, counts }` and nothing else; validator rejects extras. |
| Transmission | `croft-pwa/src/measure/measure.ts` `logFlush` | `console.info` only. No `sendBeacon`, no `fetch`. An e2e asserts no request leaves the origin. |
| Metrics recorded | croft-pwa registry | Thirteen page views and one feature (theme toggle); nine pages at `022cc94`. `timing` and `edge` are in the type and unused. |
| Package export | `croft-pwa/package.json` `exports` | Only `./pds-walker`. The measure module is not exported. |
| arecipe app | `arecipe/src/` | Records nothing. Has `settings.html`. CSP `connect-src` already ends in `https:`. `docs/PHILOSOPHY.md`, `README.md` and `llms.txt` state "no backend … no analytics warehouse" (R23). |
| fun | `fun/src/` | Records nothing. Has a settings sheet. Ships no Content-Security-Policy: none in the repo, none on the live response. `docs/BUILDING-GAMES.md` states "No backend, no telemetry-home" as the shelf bar (R23). |
| Server-side "telemetry" | `croft-stack/telemetry/` | Unrelated: a cgroup resource reader for the box's own services. |
| Backlog | E60, E61 in `alpha/ROADMAP_TODO.md` | E60 still reads "PR #58 OPEN" (it merged). Owner call recorded there: bounded local history plus a visible clear control. |

**Defects in the working client that a real receiver would expose** (found reading the code
for this plan, not previously recorded):

1. **Every flush re-sends the whole month.** `logFlush` serialises the cumulative counter bag
   each time the page hides. A receiver that adds reports together would count the first page
   view once per later flush. The client needs a ledger of what has been sent.
2. **A report cannot say which app it came from.** The payload has no app field, and three
   apps will share one receiver.
3. **The registry is croft-pwa's own.** `measure.ts` imports `META` directly, so another app
   cannot supply its own metric list.
4. **No clear control.** Events are capped at 50; the owner-decided "visible clear control"
   was not built.
5. **Two tabs overwrite each other.** Each page loads the stored counts once and writes its
   whole in-memory bag back on every record, so the last writer wins. Counts are lost today;
   with a sent-ledger a stale tab would re-send what another tab already sent.
6. **One hide flushes twice.** `visibilitychange` and `pagehide` both call the flush.
7. **A new period throws the old one away.** `loadState` discards stored counts when the
   period differs, and the period is fixed when the page loads. At day grain, anything
   unsent at midnight is lost and a tab open across midnight stamps yesterday.
8. **Storage is shared with other sites on the same origin.** croft-pwa is served from
   `croftcommunity.github.io/croft-pwa/`, beside discovery's pages and PR previews; the
   `croft-measure-*` keys are not scoped by app.
9. **It is not shaped like a library.** `measure.ts` reads storage, mints an id and wires
   listeners at import, as a singleton bound to croft-pwa's list; the panel lives in a page
   file and depends on croft-pwa's stylesheet; `tsconfig.lib.json` includes only
   `src/pds-walker`.

## Reasoning

### The story the design has to make true

Alice opens a recipe on arecipe. Her browser adds one to a counter named `page_recipe` in its
own storage. On the app's "Usage data" page she can read every counter, what each one means
in plain words, and the exact text of the next report. When she puts the app away, her
browser posts that text to the receiver. The receiver adds her numbers to running totals —
"arecipe, 29 November, `page_recipe`: 412" — and throws the report away. It keeps no row for
Alice's report, and never writes down her address or the time it arrived. Later the owner
reads the totals and sees that the meal planner was opened 9 times and the timers page never.

### Decisions this plan makes, and why

**R1. The receiver keeps totals, not reports.** Each accepted report is added into
`(app, period, name) → count` and dropped. *Why:* the proof's attack run (RUN-MEASURE-01 §E3)
found that even after every mitigation about 7.6% of stored reports could be singled out by a
combination of coarse geography and a rare counter. That attack needs stored reports. With
totals only there is no report to single out, so the residual the proof could not close
disappears by construction. *Cost:* no per-visit analysis, ever — no "people who opened X
also opened Y". That is the trade the owner asked for.

**R2. The receiver never writes the sender's address, and the client never sends one.**
The proof measured this directly: stored source IP re-links one device's reports at f1 0.989;
dropping it collapses that to 0.008, and nothing else moves it. *Rejected: hashing the IP at
the client* (the owner's suggestion, O1). Three reasons. A page cannot read its own public
address without a round trip to some server that tells it, which hands that server the address. An IPv4
address has only 2^32 values, so a hash of one is reversed by trying them all. And a hash
that is stable is a per-device identifier under another name — the exact thing §E3 shows
re-links reports. The address is used in memory for rate limiting and is gone when the
request ends.

**R3. Geography is a counter the user can read, not something derived from the connection.**
*(Owner decision, 2026-11-29, O1.)*
The client reads the browser's time zone, maps it through a small closed table to a broad
region, and once per day bumps that region's counter (`active_day__europe`). The table is
needed because the zone's first word is not a clean region: the 418 zones give ten first
words, `Arctic` is one town, `Atlantic` mixes Iceland with Bermuda, `America` spans two
continents, and a browser can report a bare `UTC`. Small or mixed groups and anything
unrecognised go to `other`. *Why:* it travels in the visible
report, so the "nothing sent that you cannot see" promise holds; a server-side lookup from
the IP would be a fact about the user that never appears on their screen. It is a separate
counter and not a dimension on every other counter, so the totals answer "roughly where is
the audience" and cannot answer "which pages are popular in Europe" — that cross-tabulation
is what makes small cells identifying. *Cost:* broad regions only, and a wrong time-zone
setting is taken at its word.

**R4. Timings are bucket counters.** A page load of 840 ms bumps `time_recipe_load__le_1000`.
*Why:* the report stays a bag of name → integer, so R1 still applies and no new wire shape is
needed. The proof's registry already declares timings this way ("coarse buckets").

**R5. The client code becomes one library in croft-pwa, consumed by pinned commit.** croft-pwa
exports `croft-pwa/tally`; arecipe and fun install it at a commit. *Why:* SHARED-CODE.md
rules 1, 2 and 4 — a copy is registered debt, and croft-pwa is already the workspace's
reference-and-library repo with one export shipped that way. *Rejected:* porting the files
into each app (the eighth-copy-of-OAuth outcome); promoting the arecipe proof (it is larger,
YAML-plus-codegen, and was written as an experiment).

**R6. Each app owns its registry; the library owns the boundary.** The app passes its metric
list in; the library provides the store, the serialiser, the validator, expiry, consent, the
sent-ledger, the transport and the panel renderer. *Why:* what is measured is a product
decision per app; what may leave the device must be identical everywhere.

**R7. The wire shape becomes `{ v: 2, app, period, counts, ticket }`, and counts are deltas.** `app`
fixes defect 2; deltas fix defect 1. The client keeps, per period, what it has recorded and
what has already been sent, and sends the difference. "Sent" means acknowledged by the server (R17). *Why deltas and not
"latest total per device":* a latest-total scheme needs the receiver to know which device a
report came from, which is the identifier R2 forbids.

**R8. The receiver is a Rust service inside croft-stack, as a member of its existing Rust
workspace.** A `tally` crate under `croft-stack/relay/source/crates/`, axum plus SQLite, one
manifest in `services/`, deployed by the existing Ansible roles. *Why Rust:* croft-stack's
language rule reads "**Rust** — anything operational / with real-time expectations" and
"**Python** — general / utility" (`alpha/plans/croft-stack/README.md` § Languages). A
long-running collector on a public port is operational; the agent reads the rule that way,
and it is listed for override. *Why inside that workspace and not a top-level folder
(changed in Pass 2):* the repo's gate (`.github/workflows/gate.yml`) builds only
`relay/source`, the enforcement-matrix test pins rows only against `relay/source`
(`tests/enforcement_matrix.bats`), and dependency updates target it; a top-level crate would
sit outside all three. The workspace is on axum 0.8. *How it ships:* the croft-admit way — a
tagged release tarball (`release-admit.yml` is the model; a `release-tally.yml` is M2 work),
fetched and checksum-verified by the tenants role (`binary_url`, `binary_sha256`). The broker
is the other pattern in the repo (compiled on the box, no CI gate) and is not followed.
*Why in croft-stack:* DEPLOYMENT.md rule 1. *Rejected:* Umami or another packaged
analytics product (stores per-visit rows and a visitor hash — the opposite of R1); a
serverless function (a second deploy tool on a second platform, against rule 1).

**R9. The receiver only accepts names an app has declared.** Each app publishes its registry
as a static JSON file at its own origin; that file is also the public disclosure. The
receiver holds a pinned copy per app and rejects unknown or expired names. *Why:* the
endpoint is open to the internet, and without a list anyone can make it store arbitrary
strings. The receiver also checks the request's Origin against the app's, but that is tidiness and
not a defence: a script can forge it, and croft-pwa's origin is shared with every other
project page under `croftcommunity.github.io`. *Accepted limit:* anyone can still inflate a
declared counter. No design that
refuses to identify senders can stop that; rate limits and a per-report ceiling bound it,
and the totals are read as indicative.

**R10. The time grain is a per-app dial: day by default, week or month by choice.** *(Owner
decision, 2026-11-29, O2.)* Each app declares its grain in the registry it publishes; the
library stamps reports at that grain. The receiver never stores finer than the app declared:
a finer report is folded into the declared grain's period (a day into its week) and a
coarser one is stored as it came. Nothing is refused on grain alone. *(Pass 2 changed this
from "refuse if finer": installed copies keep an old build until the user accepts an update,
so after an app moves from day to week every cached copy would have been refused, silently.)* *Why a dial:* an app with a small or sensitive audience can choose a coarser
calendar without a code change anywhere else. *Why day by default:* with totals only (R1) the
stored-report risk that made month the cautious choice is gone, and month hides whether a
change helped. *What makes it cheap:* the period string carries its own grain (`2026-11-29`,
`2026-W48`, `2026-11`), and croft-pwa's `validateWirePayload` already takes
`periodGranularity: 'month' | 'week' | 'day'`. *Consequences the child plans must handle:* the
reading page (M7) can only compare two apps at the coarser of their grains; and an app that
changes its dial leaves totals at both grains side by side, which the page rolls up and
never rewrites.

**R11. Sending is on by default; the disclosure lives in settings, not in a pop-up.** *(Owner
decision, 2026-11-29, O3.)* Owner's words: "transparency is the goal. That doesn't necessarily
mean that we need to burden the user with that transparency from the get go." A first-time
visitor is not interrupted. The app's settings carry a plainly named "Usage data" entry that
opens the panel: what is counted, the exact next report, what has been sent, and a one-tap
off switch that stops sending at once. The browser's Global Privacy Control signal is read as
"off" (carried over from the option the owner chose; agent's inclusion, listed for override).
*This reverses the shipped croft-pwa behaviour* (`consent.ts` defaults to off, and
`docs/TELEMETRY.md` says "Default is off — nothing is shared until the user opts in"); M1
changes the default and M4 rewrites that doc. *Why not off by default:* few people change a default, and at these audience sizes a small
share of a small audience is too few reports to tell a dead page from an unlucky sample.
(Pass 2 removed a citation of §E8 here: that threshold is about nearest-ten rounding, not
sample size.)
*Precedence and wording (croft-pwa `docs/DESIGN.md` Foundations: an explicit stored choice
wins, is stored as a value, and the surface names which is in force):* an explicit "on" or
"off" from the user beats everything; Global Privacy Control only sets the default when the
user has not chosen; the panel says which of the three is in force.
*Off, on and clear:* turning sharing off marks everything counted so far as not-to-be-sent,
so turning it on later sends only what is counted from then; "clear" drops local history and
any unsent counts. The panel states both. *Risk the owner carries:* European rules
generally require consent for analytics unless it qualifies as anonymous audience
measurement; with no first-visit notice that argument rests entirely on the design (totals
only, no address, no identifier). This plan does not assert that it qualifies.
Decided by agent: the default is a per-app setting in the library (so one app can ship "off"
without a fork), because R10 set the precedent and it costs one option.

**R12. The server collects; a command-line tool reads; public means static files written on
a schedule.** *(Owner decision, 2026-11-29, O4.)* Owner's words: "real time and public are
different … maybe the CLI utility runs periodically and generates the static sites from it …
authorization becomes a separate question." One program, three jobs:
- `serve` — the long-running collector. Its only public route is the one that accepts a
  report (plus `/healthz`). **It has no route that reads totals.**
- `show` — prints totals in a terminal, live, on the box. Reaching it means having a shell
  on the box, which is the only authorization this needs.
- `publish` — writes the totals as static JSON and HTML into a directory. A systemd timer
  runs it; the web server serves the directory. It renders the same numbers `show` prints
  (one query layer, two renderers), which is the parity the owner asked for.
*Why this shape:* the internet-facing surface shrinks to one write-only route; the public
copy cannot be watched moving in real time, so nobody can observe a single visit land or
tune an inflation attempt against live feedback; and who may see the published files becomes
a web-server setting, changeable later without touching the collector. It also matches the
box's existing pattern (the cgroup reader is a timer-fired one-shot, not a daemon).
*Transport stays HTTP.* The owner asked whether a browser can send over UDP: it cannot. A
page can make HTTP requests (`sendBeacon`, `fetch`), open a WebSocket, or use WebTransport
(datagrams over HTTP/3, not available in every browser); none is raw UDP. One small HTTP POST
is the lightest option that works everywhere.
Decided by agent (for override): `publish` runs once a day, leaves out the period still in
progress, and rewrites every other period each run — a closed day can still grow while late
reports arrive inside the look-back window (R18), so files are regenerated, never appended. A fourth subcommand, `send`, posts a report from
the terminal, because the deploy read-back and the refusal matrix need a non-browser sender.

**R13. Stored exact, published with a tunable small-count floor (default 5).** *(Owner
decision, 2026-11-29, O5.)* The database and `show` always hold exact counts. `publish` takes
a floor: a count from 1 up to floor − 1 is written as "fewer than <floor>"; zero is always
written as zero, so "dead" and "barely used" stay distinguishable. The floor is a setting of
the publisher with a per-app override; a floor of 1 publishes exact numbers. *Why a floor and
not nearest-ten rounding:* §E8 measured that rounding makes a lightly used feature
indistinguishable from an unused one below roughly 3,200 reporting visits a month. *Why
tuning is safe:* it changes only how files are rendered; nothing stored is altered, so the
next run of `publish` applies a new value to all history. Decided by agent: one number, not a
choice of blurring methods; rounding can be added as a second mode if a reason appears.

**R14. The name is "tally".** *(Owner decision, 2026-11-29, O6: "let's just go with tally for
now".)* The library export is `croft-pwa/tally`, the server program is the `tally` crate in
croft-stack's Rust workspace (R8), the tenant is `tally`, and the address is `tally.croft.ing`. *Why not
"telemetry":* croft-stack already uses that word for the cgroup reader that watches the box's
own services. *Why not "measure":* the owner preferred a product word that says what the
design does — it only adds up. The owner also floated `use.croft.ing` as the address; the
hostname is one value in the tenant manifest and the apps' build settings, no DNS record
exists yet, so it can change any time before M3 without touching code. *What gets renamed:*
croft-pwa's `src/measure/` and its `croft-measure-*` storage keys, in M1 (the trial has no
receiver, so no stored data is worth migrating; pre-1.0, no compatibility layer).
`arecipe/measure-proof/` keeps its name: it is the dated experiment record and is cited by
filename from landed history.

**R15. Timings come in two tiers: a common set from the library, and actions each app
declares.** *(Owner decision, 2026-11-29, O7.)* Owner's words: "how does the performance
feel, like time to first paint … some things that apply to basically every site project we
build and some that are specific to each, especially for something like games or the calling
reference page." Both tiers are bucket counters under R4.
- **Common tier** — the library records these for any app that turns timings on, with the
  same names and the same bucket edges everywhere, so two apps can be compared: page load
  and first paint at minimum. Which browser timing entries are available in each engine is
  not verified; M0 D7 settles the list.
- **App tier** — an app declares a named action in its registry ("search returned", "game
  ready to play", "call connected") and calls start and stop around it. The library does the
  bucketing; the app never invents bucket edges.
*Why one fixed set of bucket edges in the contract:* totals from different apps, or from one
app before and after a change, are only comparable if the ranges are the same; an edge that
moves makes history unreadable. The server's own load is a different question and stays
with croft-stack's existing cgroup reader.

**R16. Page-to-page moves are counted, for pairs an app declares.** *(Owner decision,
2026-11-29, O9. The agent recommended leaving moves out of this roadmap; the owner chose to
include them.)* An app lists the moves it cares about in its registry
(`nav_recipe__to__meals`, each with a plain-language disclosure). When a visitor goes from
one page to another and that pair is declared, its counter goes up by one; an undeclared
move is not recorded anywhere. A move is one more name in the bag, so R1, R7 and R9 apply
unchanged and the wire shape does not grow. *What it needs:* the library must remember the
previous page across a full page load (these are multi-page sites), in session storage,
local only; that value is shown on the panel like the rest of the local view and is never
sent. *Costs accepted:* pair counts are rarer than page counts, so more of them publish as
"fewer than 5" (R13); and the regulator's guidance the proof leaned on describes three event
kinds — whether a move is a fourth was left open in RUN-MEASURE-01 §11 and stays open, which
matters more now that sending is on by default (R11). That is a risk the owner carries.
*When a move counts (Pass 2):* the previous page is updated on `pageshow`, including a
page restored from the back/forward cache; a reload counts no move; and a move counts only
when the page was reached from the same site, so returning from elsewhere in the same tab
does not pair with a stale page. Each is a named test in M1.
*Amended 2026-12-04 (increment 1.4):* a back or forward step counts no move, because it
can follow another site and the client cannot tell; only a link followed from one of the
app's own pages counts. Execution log, increment 1.4.
Decided by agent: the contract caps the number of names one app may declare, so a registry
cannot quietly grow to every possible pair (ten pages allow ninety); the cap's value is set
in M0 D6.

**R17. A count is sent when the server says so; each report carries a one-time ticket.**
*(Owner decision, 2026-11-29, O11, option C.)* The app sends while the page is open — on
load and when it returns to view — with a request whose reply it can read, and marks counts
as sent only on the server's acknowledgement. Nothing is sent as the page is put away, so the
~82% fire-and-forget path is not used at all. A report that gets no acknowledgement is kept
exactly as it was, ticket included, and sent again later. The ticket is a random value made
fresh for each report; the receiver remembers tickets it has added and answers a repeat with
"already have it" without adding again.
- *What this buys:* a stopped server, a refusal and a lost reply all leave the counts on the
  device to retry; a retry cannot be counted twice.
- *What it costs:* the wire shape gains one field, shown on the panel like everything else.
  A ticket is new per report, so it does not tie one device's reports together; it does let
  the receiver recognise the *same* report twice, which is its only purpose. The counts from
  the last page of someone's last visit are never sent.
- *How long tickets are remembered (agent's reading of the owner's choice, flagged):* the
  option was described to the owner as "a few minutes, in memory only". A retry can come
  days later, on the next visit, so a few minutes would not cover it. Tickets are therefore
  held **in memory for the whole look-back window (R18)** and never written to disk: R1's "no
  report rows" holds on disk, and the cost is that a receiver restart forgets them, after
  which a late retry of an already-added report would count twice. That residual is accepted
  and visible (`show` prints restarts and ticket-set size). Persisting tickets would close
  it and is deliberately not done without the owner asking.
- *Before Pass 2* the draft said two incompatible things — that unsent counts wait in the
  browser while the server is down, and that a count is sent once handed to `sendBeacon`,
  which never shows the server's answer. This decision makes the first one true.

**R18. The client keeps a ledger per period, in UTC, re-read from storage every time.**
(Fixes defects 5–8.) Counts and sent-marks are stored per `(app, period)`, under keys scoped
by app. Every record and every flush re-reads storage first, and the sent-mark is written
before the send is attempted, so two tabs cannot overwrite each other's counts or re-send
each other's deltas. Nothing is sent on hide (R17), which removes the double flush. A day is a UTC day, on client and server.
Periods older than a look-back window (value set in M0 D6) are dropped by the client and
refused by the receiver; the panel says when that happens.

**R19. The receiver drops what it does not know and keeps the rest; and it is deployed
first.** An undeclared or expired name is dropped from a report and the remaining names are
added; a report is refused whole only when it is malformed, over the limits, or outside the
look-back window. Every drop and refusal increments a per-app, per-reason counter that
`show` prints. *Deploy order is a rule:* the receiver's pinned copy of an app's registry is
updated before the app ships a new name. *Why:* the browser cannot learn of a refusal under
either answer to O11 without cost, so silent loss has to be visible on the server side.

**R20. The operator can stop an app and can remove bad totals.** Two controls, both in M2:
a per-app `accept` setting in the receiver's config — off means reports from that app are
answered and discarded — and a `forget` subcommand that zeroes chosen `(app, period, name)`
totals and logs that it did. *Why:* croft-pwa's service worker deliberately does not take
over until the user accepts an update (`src/sw.ts`, "ask, don't ambush"), so shipping a build
with sending turned off does not stop installed copies; and with no report rows, totals
inflated by a bug or by abuse cannot be subtracted any other way.

**R21. A stale or half-written publication is visible.** `publish` writes to a temporary
file and renames it into place; every published file carries when it was generated and the
last closed period; the HTML shows its own age. M3 adds the published file to the box's
external pinger. *Why:* croft-stack's timers have no failure hook and its runbook names
journald plus the pinger as the whole alerting surface, so a timer that stops would
otherwise go unnoticed.

**R22. Abuse is bounded by arithmetic, and visible.** The rate limit is held in memory,
keyed on the address Caddy forwards, and that address is never written or logged (R2). M0 D6
states the bound as a number: the most one address can add to one counter in a day is the
per-report ceiling times the allowed reports. Rate-limited and refused counts appear in
`show`; the remedy for inflation that gets through is `forget` (R20).

**R23. The published promises are rewritten before the app they describe sends anything.**
*(Owner decision, 2026-11-29, O12, option A.)* fun's shelf bar ("No backend, no
telemetry-home", `docs/BUILDING-GAMES.md`) and arecipe's "no backend … no analytics
warehouse" (`docs/PHILOSOPHY.md`, `README.md`, `llms.txt`, `docs/sources/arecipe-spec.md`)
become untrue as written once tally is on. Each is edited to state what is true — no
accounts, no user database, no personal data; anonymous usage counts the user can read in
full and turn off — in **the same change that turns sending on for that app**, with a
changelog entry. The other promises in those sentences (static, local-first, no ads, no dark
patterns) are left alone. *Why the same change:* a wording edit that lands earlier describes
behaviour that does not exist yet, and one that lands later leaves a window where the
document is false. *Gate:* M5 and M6 are not done while a grep of the app's docs for the old
phrases still finds them. The exact new wording is the owner's to approve in each PR.

### Three more sites (owner walk, 2026-12-22)

The owner asked for usage counting on fun.croft.ing, forage.fyi and croft.ing, taken from
croft-pwa as the one source. Eight decisions, walked one at a time. His reason, for every
site's documents: "difficult to know where to prioritize without understanding ANY usage
patters so we pull it it back to quantification and telemetry, never identifying or private
data".

**R24. Every site shows exactly what it sends and offers the way out.** Owner: "we show them
exactly what that telemtry entails and offer an opt-out". Each site has a Usage data page
(every counter in plain words, the exact next report, "Turn sharing off" as the primary
button), linked from its footer and from settings where there are any. On by default (R11).
*Changes M6:* the panel is a page, not a section of the settings sheet.

**R25. croft.ing counts, and its promise is rewritten.** Its footer says "No cookies, no
scripts, no tracking", its README says no JavaScript and no analytics, and
`checks/check_site.py` fails on a script tag. Owner: "yes we are amending, counters and
telemetry only, no personal information sent or logged". R23 applies: the words, the README
and the check change in the change that turns sending on. "No cookies" stays true. The new
words say what the receiver keeps and logs, because any request shows it an address.
**Done 2026-12-23** (crofting_site #10), with the footer and the introduction the owner approved.

**R26. croft.ing takes the library through croft-pwa's build and deploy.** *Rejected:* a
checked copy (leaves the site an exception once it has a package manager for its browser
tests anyway); loading from another host (no such published file exists, and it breaks the
site's own rule). *Cost:* "no `package.json`, no build step" leaves the README. Pages still
read in full with scripts off.

**R27. croft.ing is one app, 74 wire names:** ten pages (home, plot, wall, valley, library,
the arecipe guide, the Bluebird guide at `/skylite/`, terms, ENS, usage), six moves from home
(plot, wall, valley, library, both guides), two clicks out (opened arecipe, opened Bluebird),
the common timings, the five once-a-day kinds. The guides are croft.ing pages, not the apps.

**R28. fun counts each game opened, started and finished; 113 wire names.** Opened: its
screen was shown. Started: a new game began; a resume is not a start. Finished: it reached
its end, won or lost; giving up is not finished. Never a score, a result or a move. Also three pages (home, how-to,
usage), the common timings, the five kinds. The approved replacement for the "no
telemetry-home" line in fun `docs/BUILDING-GAMES.md` is in fun `plans/2026-12-22-plan-usage-counts.md`.

**R29 (wording).** forage renamed "jumpstart" to "starter pack" on 2026-12-22 (forage #102), after
this decision. The three names below that say jumpstart are built as starter pack; what they
count is unchanged.

**R29. forage counts screens, main actions, speed and four moves; about 100 wire names; and
nothing in the memory sandbox**, which promises "Nothing leaves this device". Sixteen screens
(trending, board, mix, hashtag, thread, person, me, feeds, mixes, mix editor, jumpstarts, one
jumpstart, hashtags list, reply, about, usage); ten actions (liked, reposted, saved, replied,
followed, followed a whole jumpstart, Clip view, Gram view, opened a shared link, changed
skin); five timings (the common three, board shown, thread shown); moves trending to board,
and board, mix, hashtag to thread. Never which board, thread, post or person.

**R30. Bringing the three sites up to croft-pwa's other standards is a second roadmap**
(`2026-12-22-plan-croft-pwa-standards-three-sites.md`), so this one can finish. Order across
both: fun counts (M6); forage counts (M9); croft.ing's build (standards S1); croft.ing counts
(M10); forage's publish step and bundling (S2); fun's remaining gaps (S3).

**Known undercount, accepted for launch.** A report is sent when a page opens or is returned
to, at most every five minutes. A short visit that is never repeated may deliver only its
first page; the rest waits on the device and is dropped after 35 days. It is largest on
croft.ing. Changing it changes the contract for every app, so it is not changed here.

### Assumptions

- Traffic is small. At arecipe's modelled "small" profile (641 sessions a month) the proof
  found nearest-ten rounding destroys the dead-feature signal (§E8), which drives R13.
- `sendBeacon` loses reports: about 82% delivery at hide/unload per the E61 fact-check, with
  no way for the page to know which. R17 does not use it.
- The legal reading of "consent-exempt audience measurement" (CNIL) is the owner's to take;
  this plan does not assert compliance.

## Verified Assumptions

| Claim | How verified | Date |
|---|---|---|
| croft-pwa's flush is console-only | Read `src/measure/measure.ts` `logFlush` at `39756b4`; `grep -rn 'sendBeacon\|fetch(' src/measure/` → 0 hits | 2026-11-29 |
| Flush serialises cumulative counts | Read `buildFlush` → `serialiseFlush(store, period)` → `store.countsOnly()`; no sent-state key among the four `localStorage` keys and one `sessionStorage` key | 2026-11-29 |
| Only `./pds-walker` is exported | Read `croft-pwa/package.json` `exports` | 2026-11-29 |
| arecipe app does not import the proof | `grep -rIl 'measure-proof\|/measure/' arecipe/src arecipe/package.json` → 0 hits | 2026-11-29 |
| fun has no measurement code | `grep -rIl -E 'sendBeacon|src/measure' fun/src` → 0. **Corrected in Pass 2:** the row first claimed `grep -rIil telemetry fun` → 0, which was never run successfully; it returns 10 files (plans, a spike, and `docs/BUILDING-GAMES.md` promising "no telemetry-home") | 2026-11-29 |
| arecipe CSP allows any https connect | `arecipe/scripts/build.mjs:264` `connect-src … https:` | 2026-11-29 |
| fun ships no CSP | Repo grep → 0 hits; `curl -sI https://fun.croft.ing/` shows no CSP header and the page has no meta (Pass 2, lens C). Answers D3 | 2026-11-29 |
| croft-pwa CSP is an allowlist that must gain the receiver | `croft-pwa/build.mjs` `cspFor`, `connect-src 'self' …` | 2026-11-29 |
| Caddy on the box has no access log configured | Read `ansible/roles/caddy/templates/Caddyfile.j2` (no `log`), `grep` of `scripts/render.py` for a `log` directive → 0, and none in the seven rendered vhosts under `generated/caddy/` (Pass 2). **Not observed live**; Caddy error logs can still carry a remote address — M0 D1 | 2026-11-29 |
| Tenants are one manifest each; ports in use 8100, 8101, 8102, 8111, 8112, 8301, 8302, 8401, plus the relay's 8443/8444 | `croft-stack/generated/ports.json` and the relay config (api ports added in Pass 2) | 2026-11-29 |
| Identities 640–647 are taken | `ansible/roles/identity/defaults/main.yml` | 2026-11-29 |
| Off-box backup is not active | `croft-stack/docs/RUNBOOK.md` says of `ciss`: "rendered but not activated (R2 set aside)". Read as box-wide; **not observed live** — confirm on the box in M3 | 2026-11-29 |
| Proof numbers (f1 0.989 → 0.008; 7.6% isolable; rounding threshold 1,600–3,200) | Read `arecipe/RUN-MEASURE-01-SUMMARY.md` §E3, §E8. Synthetic corpus, not field data | 2026-11-29 |

Added by M0 (2026-11-29). Probe scripts, raw results and the contract are in croft-pwa
`spike/tally-m0/` (branch `claude/tally-m0`):
| Claim | How verified | Date |
|---|---|---|
| **D1.** The box records no visitor address for a proxied request | On the box, read-only, under a host claim: `journalctl -u caddy --since -24h` → 40 lines, all certificate upkeep; 0 lines with an IPv4-shaped value; 0 mentioning `remote_ip`, `remote_addr` or `client_ip`; two marked requests made just before (one 200, one 404) appear nowhere; no `log` directive in `/etc/caddy`. **Not observed live:** what Caddy writes when a proxied service is down — its error log can carry the request, address included. Checked on staging in M3 | 2026-11-29 |
| **D2.** A cross-site POST with a `text/plain` body is sent with no preflight, and its reply is readable only if the receiver answers `Access-Control-Allow-Origin` | `d2-cross-origin-send.mjs`, Chromium 149, WebKit 26.5, Firefox 151 (Playwright builds): identical in all three. `application/json` costs an extra OPTIONS request. **Without the header the report still arrives and the page cannot read the reply** — so a receiver that omitted it would add reports the client then retries; the ticket (R17) is what stops the double count | 2026-11-29 |
| **D2.** The page's address travels in `Referer` by default, and can be suppressed | Same probe: `Referer` present on every default request; absent with `referrerPolicy: 'no-referrer'`. No cookies sent in any case | 2026-11-29 |
| **D4.** `npm ci` in CI fetches the git-pinned package despite the `git+ssh` lockfile address | Draft probe PRs arecipe #113 and fun #98 (closed): arecipe's `preview` job log, "Run npm ci … added 202 packages"; fun's `wasm` and `e2e` jobs passed after their `npm ci` | 2026-11-29 |
| **D4.** The workspace dependency gate **blocks** the package | fun #98 `security / deps`: `BLOCK licence rung2=production UNKNOWN croft-pwa 0.1.0 … not in the workspace inbound allowlist`. Cause, read in `croft-pwa/.github/scripts/dep_gate.py`: first-party resolution (`is_first_party`) is applied only to `Cargo.lock` entries, and croft-pwa's `package.json` has no `license` field (its `LICENSE` is AGPL-3.0). arecipe #113's same check was already red on main for unrelated advisories | 2026-11-29 |
| **D5.** Six regions cover every zone | `d5-zone-regions.json`: 418 zones → africa 52, americas 144, asia 82, europe 58, pacific 49, other 33. Engines differ on odd inputs: a `GMT` setting reads back as `+00:00` in Chromium and `UTC` in WebKit; `Asia/Calcutta` as itself in Chromium and `Asia/Kolkata` in WebKit — both land in the same region | 2026-11-29 |
| **D7.** Navigation timing, first contentful paint and largest contentful paint are readable in all three engines; `first-paint` only in Chromium | `d7-timing-and-signal.mjs` against the built croft-pwa home page. **Playwright's WebKit is not Safari**; older Safari versions lack largest contentful paint, in which case nothing is recorded for it | 2026-11-29 |
| **D7.** `navigator.globalPrivacyControl` exists in WebKit 26.5 and Firefox 151 and is absent in Chromium 149 | Same probe: property present (value `false`) / absent. Hermetic tests must set it explicitly | 2026-11-29 |
| **D6.** The contract is written with no number left open | `spike/tally-m0/contract/CONTRACT.md`, `fixtures.json` (36 receiver cases, four tables of client cases), `registry.example.json`. Calendar facts in the fixtures re-derived independently (ISO weeks, day differences). sha256 of `fixtures.json`: `1f894f87a54e1c9c9cedfa49f12ab2918e43c6ce5125f3213293a852b983610e` | 2026-11-29 |

Added by Pass 3:
| Claim | How verified | Date |
|---|---|---|
| The package installs from a pinned commit, builds on install and resolves its export | Scratch project, Node 22.23.2: `npm install github:CroftCommunity/croft-pwa#6005f12` → `lib/` present; `import('croft-pwa/pds-walker')` → ok. Lockfile `resolved` is `git+ssh://git@github.com/…`. **Local only; CI not observed** (D4) | 2026-11-29 |
| Every gate command the plan names exists | croft-pwa and arecipe `npm run test`, fun `npm run gate` (`package.json` scripts); croft-stack `make check` (`Makefile`, incl. `check-render`, `check-enforcement-matrix`) | 2026-11-29 |
| Release tag conventions | `git tag` in croft-pwa (`pds-walker-v0.1.0`) and croft-stack (`croft-admit-v*`, `croft-relay-v*`); `release-admit.yml` trigger | 2026-11-29 |
| The plan's base commits are still current | croft-pwa `39756b4`, arecipe `efec756`, fun `cf29ad7`, croft-stack `6a6de8d`, each equal to its `origin/main`; discovery `origin/main` `df94a99` | 2026-11-29 |

Added by Pass 2, each re-checked by the main session against the file named:
| Claim | How verified | Date |
|---|---|---|
| Installed copies keep an old build until the user accepts an update | `croft-pwa/src/sw.ts` install handler: "NB: no skipWaiting() here … ask, don't ambush"; cache-first fetch | 2026-11-29 |
| arecipe and fun bundle with esbuild, so a direct package install fits; forage vendors because it serves unbundled JS | `arecipe/scripts/build.mjs`, `fun/build.mjs`; forage pins `github:CroftCommunity/croft-pwa#6005f12` (lens B) | 2026-11-29 |
| The generator cannot express a static directory or a tenant timer today | `grep -rn file_server croft-stack` over templates and `render.py` → 0; the only tenant timer is the `snapshot` one | 2026-11-29 |
| State dirs are `0700`, owner only — Caddy cannot read one | `croft-stack/HARDENING-BASELINE.md` Axis 2; `ansible/roles/identity/defaults/main.yml` | 2026-11-29 |
| croft-stack's CI gate and matrix test cover only `relay/source` | `tests/enforcement_matrix.bats` `SRC="$KIT_ROOT/relay/source"`; workflows `gate.yml`, `release-admit.yml` | 2026-11-29 |
| The broker is built on the box; only croft-admit ships a release artifact | `ansible/roles/broker/tasks/main.yml` `cargo build --release --locked`; `services/croft-admit.toml` | 2026-11-29 |
| No existing timer has a failure hook | `grep -rn OnFailure croft-stack` → 0; `docs/RUNBOOK.md` "journald + the external pinger is the whole alerting surface" | 2026-11-29 |

Unverified and carried to M0: cross-origin `fetch` with a readable reply and a
`text/plain` body in Chromium and WebKit (D2); whether arecipe and fun can install
a git-pinned package cleanly in CI (forage's lockfile resolves the pin as
`git+ssh://git@github.com/…`, worth checking there); what the box's journal actually records
for a proxied request; which engines expose `navigator.globalPrivacyControl` (from memory:
Firefox and some Chromium forks, not stock Chrome or Safari — if so the hermetic e2e must
inject it).

## Documentation Impact

- `croft-pwa/docs/TELEMETRY.md` — rewritten from "local trial" to the library and wire
  contract (M1), then the live transport (M4).
- `croft-pwa/README.md`, `CHANGELOG.md` — new export (M1).
- `CroftC/.claude/SHARED-CODE.md` — library register gains the `croft-pwa/tally` export
  and its consumers (M1, M5, M6).
- `CroftC/.claude/DECISIONS.md` — one row for the measurement posture (M1).
- `CroftC/.claude/ARCHITECTURE.md` — the client → receiver edge (M3).
- `croft-stack/README.md`, `HARDENING-BASELINE.md` identity table, `docs/RUNBOOK.md`,
  `docs/ENFORCEMENT-SCENARIOS.md` — new tenant and what it refuses (M2, M3).
- `arecipe/CLAUDE.md`, `arecipe/measure-proof/README.md` — pointer to the library; the proof
  stays as the experiment record (M5).
- `arecipe/docs/PHILOSOPHY.md`, `arecipe/README.md`, `arecipe/llms.txt`,
  `arecipe/docs/sources/arecipe-spec.md` — the "no backend … no analytics warehouse" wording,
  per R23 (M5, in the change that turns sending on).
- `fun/CLAUDE.md` — measurement and the per-game bundle rule (M6).
- `fun/docs/BUILDING-GAMES.md` — "No backend, no telemetry-home", per R23 (M6, in the change that turns sending on).
- `CHANGELOG.md` in croft-pwa, fun and croft-stack, and a `Changelog(<category>):` trailer in
  arecipe — CHANGELOGS.md rule 3, in each milestone that changes what a consumer runs.
- `CroftC/.claude/VERSIONING.md` § Cross-repo pins — a row per new pin when it is created:
  arecipe → croft-pwa (M5), fun → croft-pwa (M6), croft-stack → the contract fixtures (M2).
  The wire `v: 2` is a contract change with its own commit (M1).
- `CroftC/.claude/SHARED-CODE.md` register of copies — the hash-pinned fixture copy in
  croft-stack is a copy of our own files (rule 4): a register row and a croft-stack TODO (M2).
- `discovery/alpha/ROADMAP_TODO.md` E60 — pointer to this plan (this PR); status at close-out.
- Reverse search for stale references is in the Review Log.

## Delivery shape

- **PRs:** this plan is one discovery PR. Each milestone is one or more PRs in its owning
  repo, each from a worktree under `worktrees/usage-measurement/<repo>`, landed by merge
  commit after the owner's OK (COORDINATION.md rule 2; saved preference "landing via PR, ask
  to merge").
- **Gates:** each repo's declared gate — croft-pwa `npm run test`; arecipe `npm run test`;
  fun `npm run gate`; croft-stack `make check` plus the Rust gate.
- **Deploy:** M3 is the only shared-host change. It needs a claim in
  `.coordination/claims/`, a staging rehearsal, and the owner's go for production
  (DEPLOYMENT.md rules 3 and 4). DNS for the receiver host is a manual owner step.
- **Rollback:** the reliable stop is on the server: set the app's `accept` to off (R20), or
  stop the unit. A client build with the transport set back to console stops only copies
  that take the update; installed copies keep sending until then. While the unit is stopped,
  counts stay on each device and are retried (R17); while `accept` is off they are
  acknowledged and discarded, so use the unit stop when the counts should survive. Totals already wrong are removed with
  `forget` (R20).
- **Calendar:** none. M5 and M6 do not need M3 to be in production; they can ship recording
  and display first.

## Concurrency Map

M2 may run in parallel with M1 **once M1 increment 1.1 has landed** (the fixtures in
croft-pwa at a commit M2 can pin). Write-sets are in different repos (croft-pwa,
croft-stack). Shared-state contract, as invariants: neither milestone changes a fixture file
after 1.1 without the same change to the other repo's pin in the same working session;
neither invokes anything on the shared host; neither writes outside its own repo's worktree.
Re-entry checks, one per invariant: the fixture set's sha256 in croft-pwa equals the pin in
croft-stack's drift test; `.coordination/claims/` holds no host claim from either; `git
status --porcelain` is empty in the other repo's shared checkout. These are separate repos,
so each lands by its own PR; there is no shared feature branch to merge back into. M5 and M6 may run in parallel after M1 (different repos, no
shared state). Everything else is sequential: M3 needs M2's binary, M4 needs M1 and M3, M7
needs data from M4.

## Phases (milestones)

Each milestone below names its goal, owner repo, gate and the evidence that closes it. The
call chain, wiring test and write-set for each increment are written in that milestone's
child plan, where the three-file rule applies.

**Test discipline every child plan inherits** (Pass 3). A child plan that omits one of these
is incomplete:
- **Test first, through the entry point.** Each increment starts with a failing test driven
  from the surface a user or operator touches — a page in a browser, the built binary over
  HTTP, the subcommand's output — not from a module imported alone.
- **A test must fail against a stub.** For each named test the child plan says what it shows
  when the feature is missing. Two that are easy to get wrong: "no route returns totals" must
  enumerate the router's routes and fail if one is added, not probe one guessed path; "the
  database holds no address or time" must read the real file's schema, not the code's types.
- **Expected values come from the hand-written fixtures (D6)**, never from running the code
  under test.
- **Fakes refuse what the real thing refuses.** croft-pwa's hermetic tests use a fake
  receiver driven by the same fixtures: it drops and refuses exactly the cases the contract
  lists, and can be told to withhold a reply or be absent. A fake that accepts everything
  hides R17 and R19.
- **Boundaries are named, not sampled.** At minimum: a timing exactly on a bucket edge and
  one either side; the publishing floor at 0, 1, floor − 1 and floor; a period exactly at
  the look-back limit and one day past it; names at the cap and one over; a count at the
  per-report ceiling and one over; the minute either side of UTC midnight; a day in ISO
  week 53 and in week 1 of the next year when folding to weeks; a region that maps to
  `other`; a reload, a back-navigation and a return from another site for moves.
- **Mutation testing closes each logic-heavy increment** — the ledger, the validator, the
  grain folding, the bucket and region mapping in croft-pwa (`stryker`, already a dev
  dependency); the validator, the adder and the publisher's floor in croft-stack (`cargo
  mutants`). Survivors are classed equivalent or real in the child plan's log.
- **What can be seen when it goes wrong.** Client: the panel shows counts waiting to be
  sent, the last attempt's outcome and time, and why a period was dropped; console lines
  carry the `[tally]` tag at debug level except a refused or invalid report, which is a
  warning. Receiver: one structured log line per report with app, outcome and reason and
  never an address; `show` prints accepted, dropped, refused, rate-limited and repeated-ticket
  counts per app, the ticket set's size, and the time since start.

### M0: Discovery and the wire contract

**Goal:** close the unknowns and freeze what a report looks like before two repos build
against it.
**Discovery tasks:**
- [x] **D1: What does the box record for a proxied request?** Probe: read-only, on the box,
  `journalctl -u caddy --since -1h` against a request to an existing tenant; look for a
  remote address. Success: a yes or no with the line quoted. Disposition: throwaway.
- [x] **D2: Does a cross-origin `fetch` with a readable response and a `text/plain` body
  work in Chromium and WebKit, and what does the receiver have to answer (CORS headers,
  preflight or none) for the page to read the acknowledgement?** Probe: a Playwright script against a local listener
  on a second origin. Success: request seen, method and headers recorded per engine.
  Disposition: keep-as-fixture (becomes the transport's e2e harness in M4).
- [x] **D3: Does fun serve any CSP?** Answered in Pass 2: no header on
  `curl -sI https://fun.croft.ing/`, no meta in the page, nothing in the repo. M6 needs no
  CSP change; whether fun should gain one is outside this plan.
- [x] **D8: Name the release tags.** Answered in Pass 3 from the repos' own conventions:
  croft-pwa tags an export by its name (`pds-walker-v0.1.0`), so the library is
  `tally-vX.Y.Z` there; croft-stack prefixes its artifacts (`croft-admit-v*`,
  `croft-relay-v*`, and `release-admit.yml` triggers on `croft-admit-v*`), so the server is
  `croft-tally-vX.Y.Z`. The two names differ.
- [x] **D4: Can arecipe and fun install `github:CroftCommunity/croft-pwa#<sha>` and import a
  second export in CI?** Half answered in Pass 3: in a scratch project on Node 22.23.2,
  `npm install github:CroftCommunity/croft-pwa#6005f12` ran the package's `prepare`, emitted
  `lib/`, and `import('croft-pwa/pds-walker')` resolved. The lockfile recorded
  `git+ssh://git@github.com/CroftCommunity/croft-pwa.git#6005f12c…` — an SSH address, which a
  CI runner without a key cannot fetch. Remaining probe: a scratch branch in arecipe and in
  fun with the dependency added, pushed, and the PR's own CI run read. Success: a green
  `npm ci` in CI, with whatever made it green (an https form of the pin, or a git URL
  rewrite in the workflow) written into the contract. Disposition: throwaway.
- [x] **D5: Write the zone-to-region table.** Partly answered in Pass 2: Node 22 lists 418
  zones under ten first words (Africa 52, America 144, Antarctica 11, Arctic 1, Asia 82,
  Atlantic 10, Australia 11, Europe 58, Indian 11, Pacific 38), and `resolvedOptions()` can
  return a bare `UTC` that the list does not contain. Remaining: the table itself, with an
  `other` bucket, tested against what `resolvedOptions().timeZone` returns in each engine.
  Disposition: keep-as-fixture.
- [x] **D7: Which timing entries, and which privacy signal, can a page read in each engine?**
  Probe: a Playwright script in Chromium, WebKit and Firefox reading navigation, paint and
  largest-contentful-paint entries and `navigator.globalPrivacyControl` on a built croft-pwa
  page. Success: a table of entry × engine; from it the common tier's list and one set of
  bucket edges (R15), and whether the hermetic tests must inject the privacy signal (R11).
  Disposition: keep-as-fixture.
- [x] **D6: Write the contract.** Runs last; it consumes D1, D2, D4, D5 and D7.
  - **Probe:** none — this is authoring. Written by hand from the decisions above, never
    produced by running client or receiver code, so the fixtures are an independent
    statement of what is right.
  - **Contents:** the `v: 2` shape with `ticket` (R7, R17); the three period grains and the
    fold-to-declared-grain rule (R10); UTC days (R18); the name grammar including region,
    timing-bucket and move patterns (R3, R15, R16); the registry JSON an app publishes; what
    is dropped versus refused (R19); and these numbers, each stated with its reason:
    the look-back window in days; the most names one app may declare; the most names in one
    report; the highest count one name may carry in one report; the largest body; the rate
    limit per address; and from those the abuse bound of R22 as a worked sum.
  - **Success criteria:** a contract document plus golden fixture files — at least one
    accept case and one case per drop reason and per refuse reason — in which no number is
    left as "to be decided"; and the sha256 of the fixture set recorded here.
  - **Disposition:** promote. The fixtures land in croft-pwa as M1 increment 1.1; croft-stack
    holds a hash-pinned copy with a drift test in M2.
**Done when:** D1, D2, D4, D5 and D7 are answered in Verified Assumptions with evidence (D3
and D8 already are), and D6 meets its success criteria. D1 needs a shell on the box and is
read-only; it still takes a claim on the shared host first (DEPLOYMENT.md rule 3).

### M1: The client becomes a library (croft-pwa)

**Goal:** `croft-pwa/tally` is an export another app can install, and it fixes the nine
defects. This is a rewrite of how the client starts and stores, not a rename (defect 9).
**Scope:** `src/measure/` becomes `src/tally/` with its tests and docs (R14); a factory the
app calls with its registry and settings, with no work done at import; the per-period,
app-scoped ledger re-read on every use (R18); `.js` import suffixes and a widened
`tsconfig.lib.json` so the lib emits; an ISO-week function (only the regex exists); the
panel as an export that brings its own minimal styles and obeys the 44px tap floor, the axe
gate and, in fun, the skin rule ("restyles anything, restructures nothing"); the console
transport forced for PR-preview builds; a `license` field in `package.json` and the
dependency gate taught that a git pin to this org in a `package-lock.json` is our own code —
`dep_gate.py` does this for `Cargo.lock` only today, and blocks the package (M0 D4). That is
enforcement code: it ships with one lockfile it must block and one it must pass, and is
proved by a real CI run, as increment 1.2;
registry passed in by the app; `v: 2` payload with `app`; the sent-ledger and
delta flush; a transport port with two adapters (console, and acknowledged send with ticket and retry per
R17), console still the default; bounded local history and a clear control; the sharing default flipped to on as a per-app
setting (R11); the panel renderer exported; the
common timing tier and the start/stop helper for app-declared timings (R15), the
once-a-day region counter, and declared-move counting with a local-only previous-page
memory (R16); croft-pwa's own Metrics page
re-pointed through the export path.
**Increments, in order, each its own child-plan phase set and PR** (Pass 3: the milestone
grew in Pass 2 and is too large for one context; this orders work inside it and renumbers
nothing):
- **1.1 Contract in the repo.** The D6 document and fixtures, the `v: 2` validator, and the
  rename to `src/tally/`. Unblocks M2.
- **1.2 Core.** The factory, the per-period ledger, the two transports with ticket and
  retry, and the export through `tsconfig.lib.json`. The croft-pwa Metrics page moves onto
  the export here, still on the console transport.
- **1.3 Panel and controls.** The exported panel with its own styles, the sharing default
  and precedence, the off/on rule and the clear control.
- **1.4 Kinds of counter.** The common timing tier and declared timings, the region table,
  declared moves.
**Wiring test (milestone level):** an e2e on croft-pwa's Metrics page that records, flushes,
records again and asserts the second payload carries only the difference — through the
package export, not a relative import. Beside it, named because Pass 2 showed the simple
case hides them: two tabs recording and flushing in turn lose nothing and re-send nothing;
a report whose reply is dropped is retried with the same ticket and added once; with the
receiver stopped, counts stay and go up when it returns; counts recorded before UTC midnight are sent under
the right day after it; off-then-on sends nothing counted while off.
**Done when:** a scratch consumer installs the export at a commit and renders the panel;
`npm run test` is green; mutation testing has run on the ledger and the validator with each
survivor classed equivalent or real.
**Validation:** moderate — gate plus the built site exercised by hand in a browser.
**Depends on:** M0.
**Gate:** `npm run test` in croft-pwa, on Node 22 through `fnm` (the repo's `.nvmrc`).

### M2: The receiver (croft-stack)

**Goal:** a binary that accepts a valid report, adds it into totals, and refuses everything
else.
**Scope:** `POST /v1/report`; contract validation against the pinned fixtures; per-app
origin and declared-name checks; totals in SQLite keyed `(app, period, name)`; no report
rows, no address, no arrival time written; in-memory rate limit; `/healthz`; no read route
(R12); the `show`, `publish` (static JSON only at this milestone) and `send` subcommands
over one query layer; the small-count floor applied by `publish` and never by `show` (R13);
the in-memory ticket set and the "already have it" answer (R17); drop-and-keep with
per-reason counters (R19); the per-app `accept` switch and the `forget`
subcommand (R20); atomic publication with a generated-at stamp (R21); the rate limit and
its bound (R22); a `release-tally.yml` on the croft-admit model (R8); structured logs that carry counts and refusal reasons and never an
address; the refusal matrix registered per ENFORCEMENT.md.
**Wiring test (milestone level):** start the built binary, post each golden fixture over
HTTP with `send`, read the totals back with `show` and from the file `publish` writes, and
assert the two agree; assert no HTTP route returns totals; then open the database file and assert it contains
no table other than totals and no column that could hold an address or a timestamp.
**Done when:** every accept and refuse fixture behaves as the contract says through the
running binary; `cargo test`, clippy and fmt are green on the pinned toolchain; mutation
testing has run on the validator.
**Validation:** broad — gate plus a local run driven by the M0 D2 harness.
**Depends on:** M0 and M1 increment 1.1. Parallel with the rest of M1.
**Gate:** `make check` plus the Rust gate in `.github/workflows/gate.yml`, with cargo resolved
through rustup for the pinned toolchain, not Homebrew's.

### M3: Deploy the receiver (croft-stack, shared host)

**Goal:** the receiver answers on its hostname on staging, then production.
**Scope:** generator work the manifest cannot express today — `scripts/render.py`, a
static-directory vhost template, a tenant timer template, `tests/render.bats`; a
`HARDENING-BASELINE.md` entry for an output path Caddy can read, on the existing
"copy delivered to a known path" pattern, since a `0700` state dir cannot be served;
`services/tally.toml`, an identity and a port from the registries, the
hardening profile, a staging check of what Caddy writes when the tally unit is stopped (the
one path M0 D1 could not observe; if it carries an address, the vhost gets a log filter that
removes it before production), the totals database classed `canonical` in the data profile (O10), the
`publish` timer and its output directory, the Caddy vhost serving
that directory (with whatever D1 shows is needed to keep addresses out
of the journal), the cgroup limits, the runbook section.
**Wiring test:** `tests/render.bats` renders `services/tally.toml` and asserts the three
things the generator could not express before — a static-directory vhost, the publish timer,
and an output path outside the `0700` state dir — and fails on today's generator.
**Done when:** built → merged → deployed → observed: a report posted from outside the box
appears in `show` on the box and, after the timer fires, in the published file fetched
from outside; a read of the box's journal for that request shows no
address; and, posted from outside the box, an undeclared name is dropped and a malformed
report is refused, each visible by reason in `show` (ENFORCEMENT.md: done is the forbidden
thing attempted live and required to fail). The published file is on the external pinger
(R21). Staging first; production on the owner's go.
**Validation:** external write — dry run (`--check`), one supervised converge, read-back.
**Depends on:** M2; a claim on the shared host; the owner adding the DNS record (R14).
**Accepted risk (O10):** no off-box copy of the totals while R2 is set aside; the runbook
section says so in plain words.

### M4: Close the loop on croft-pwa

**Goal:** croft-pwa, the reference app, really sends, and its Metrics page shows what was
sent and when.
**Scope:** the acknowledged-send transport enabled by build setting; CSP `connect-src` gains the receiver;
the consent behaviour per R11 (on by default, off switch in settings, Global Privacy
Control honoured); a "last sent" receipt list on the Metrics page; the e2e that
asserted "no request leaves" replaced by one asserting exactly one request, to exactly one
host, with exactly the previewed body.
**Wiring test:** the hermetic e2e drives the deployed-shape build against the fixture-driven
fake receiver and asserts one request, to one host, whose body equals the panel's preview
byte for byte; then with sharing off, zero requests. The earlier "no request leaves the
origin" test is deleted in the same change, not left skipped.
**Done when:** a real visit to the deployed site moves a number in `show` on the box,
with sharing off no request is made, and the panel shows the acknowledgement. One run on the
registered Android phone (TESTBED.md; claim the device first). No iOS device is registered,
so iOS behaviour stays unobserved and is said so in the doc.
**Validation:** broad — hermetic e2e against a local receiver, plus one `:live` run.
**Depends on:** M1, M3.

### M5: arecipe

**Goal:** arecipe records its own pages and features and shows them on a "Usage data" page.
**Scope:** install the library at a commit; arecipe's registry (starting from the proof's
YAML list, as a typed module); record calls in the page entries; the panel linked from
settings; the published registry JSON; timings on the pages the proof named.
**Done when:** the arecipe gate is green and the deployed app's page shows live local
counts and the exact next report. Sending turns on only after M4 is observed on croft-pwa
(O8), and in the same change that rewrites arecipe's "no backend" wording (R23).
**Wiring test:** an e2e that opens a recipe, opens Settings → Usage data, and finds
`page_recipe` at 1 with its disclosure and in the next-report preview; and a unit test that
every name arecipe records is declared in its published registry JSON, and the reverse.
**Validation:** moderate — `npm run test`, plus the built app exercised by hand at 320–390px
(the mobile-fit and axe gates cover the new page).
**Depends on:** M1, including its dependency-gate change (M0 D4: without it this repo's
`security / deps` check blocks the install). Parallel with M6.

### M6: fun (the games) — DONE 2026-12-22

**Goal:** each game reports that it was opened, started and finished; the shelf has a Usage
data page.
**Child plan:** fun `plans/2026-12-22-plan-usage-counts.md`. Contract version 3, no
`active_day`. Meanings and names: R28.
**Scope:** as M5, with three counters per game derived from the game list.
**Done when:** the fun gate is green and the Usage data page (R24) shows per-game
counters. Sending turns on only after M4 is observed (O8; observed 2026-12-21), and in the
same change that rewrites the "no telemetry-home" shelf bar (R23).
**Wiring test:** an e2e that starts and finishes one game, opens the Usage data page and finds that game's opened, started and finished counters at 1; and the same
declared-equals-recorded unit test as M5, per game.
**Validation:** moderate — `npm run gate`, plus the panel checked under two skins.
**Depends on:** M1, including its dependency-gate change (M0 D4). Parallel with M5.

### M7: Reading it

**Goal:** the owner can answer the four questions from a page.
**Scope:** `publish` gains an HTML renderer beside its JSON one (R12), showing per app: pages ranked by
count; declared metrics with zero (the dead list comes from the registry, not the data);
timing buckets as a distribution; active days by region. Small counts per R13.
**Wiring test:** run the built binary's `publish` against a fixture database and assert the
HTML and the JSON carry the same numbers as `show`, apart from the floor; a declared metric
absent from the data appears as zero; a count of 3 appears as "fewer than 5".
**Done when:** the published page shows real totals for at least two apps, and `show` prints
the same numbers.
**Validation:** broad — the page fetched from outside the box after a real timer run.
**Depends on:** M4, and M5 or M6 sending.

### M9: forage

**Goal:** forage counts what R29 lists and shows it on a Usage data page.
**Scope:** two increments. First the croft-pwa pin moves from `6005f12` to the commit fun
pins, by `npm run vendor:sync`, with the new files in `sw.js`'s offline list and no other
change. Then the registry, the calls, the page, sending. No Pages deploy job exists: a merge
to `main` is the release, so the receiver learns first, always.
**Measured 2026-12-22** (scratch clone at `4b2f061`, croft-pwa `9b59a77`): every
`pds-walker` file is byte-identical; unit tests 1104 pass before, 1103 after, the one failure
being the offline list. The browser suite was not run on the new pin.
**To settle in the child plan:** forage changes screens without a page load, so it calls
`tally.arrive` itself on each route change, and must decide when a long visit sends; the page
label must never carry an address that names a person or a post.
**Wiring test:** a browser journey opens a board, then a thread, likes a post, and finds each
counter at 1 on the Usage data page; the same journey in the sandbox leaves every counter at 0.
**Done when:** forage's gate is green, one supervised visit is added with nothing dropped, and
a visit with sharing off sends nothing.
**Depends on:** M6 (the pin and the pattern).

### M10: croft.ing

**Goal:** croft.ing counts what R27 lists, and its promises say so.
**Scope:** registry, calls, Usage data page, the wording and `check_site.py` (R25), sending.
**Wiring test:** a browser opens home, follows the link to the arecipe guide, follows the
link out, and finds both pages, the move and the click at 1; with scripts off every page
still shows all its text.
**Done when:** the gate is green, one supervised visit is added with nothing dropped, and a
visit with sharing off sends nothing.
**Depends on:** S1 of the standards roadmap.

### M8: Close-out (last, after M10)

Outcome summary; E60 status (the only doc edit deferred to here, so the row changes once);
worktree removal; Discoveries, each answering "which pass should have caught this?".

## Open Questions

Walked one per message per the skill; each answer is written here before the next.

| # | Question | Recommendation | Tag |
|---|---|---|---|
| O1 | ~~Geography: a hashed IP, or a region counter the client declares?~~ | **RESOLVED 2026-11-29 (owner): the region counter.** The app keeps the first segment of the browser time zone and bumps one `active_day__<region>` counter a day; no IP in any form, no server-side lookup. R3 is now a locked decision | resolved → R3 |
| O2 | ~~Time grain on the wire: month or day?~~ | **RESOLVED 2026-11-29 (owner): a per-app dial, default day.** See R10 | resolved → R10 |
| O3 | ~~Is sending off until the user turns it on, or on with a notice and an off switch?~~ | **RESOLVED 2026-11-29 (owner): on by default, no pop-up; the disclosure and the off switch live in settings.** See R11 | resolved → R11 |
| O4 | ~~Are the totals public, or readable only by the owner?~~ | **RESOLVED 2026-11-29 (owner): public, but as periodically generated static files, not a live read API.** See R12 | resolved → R12 |
| O5 | ~~Exact counts, nearest-ten rounding, or small-count suppression when shown?~~ | **RESOLVED 2026-11-29 (owner): hide small counts when publishing, as a tunable; default "fewer than 5".** See R13 | resolved → R13 |
| O6 | ~~The kit's name and the receiver's hostname~~ | **RESOLVED 2026-11-29 (owner): "tally".** Hostname `tally.croft.ing` for now; see R14 | resolved → R14 |
| O7 | ~~"Performance scaling": page-load timings in buckets, or something else?~~ | **RESOLVED 2026-11-29 (owner): how the app feels — a common set every app gets, plus timings each app declares.** See R15 | resolved → R15 |
| O8 | ~~Pilot order~~ | **RESOLVED 2026-11-29 (owner): croft-pwa first, then arecipe and fun together.** The milestone order (M4 before M5/M6 send) already says this; M5 and M6 may ship counting and the panel earlier, and turn sending on only after M4 is observed | resolved → milestone order |
| O9 | ~~Page-to-page transition counters (`edge`): in or out?~~ | **RESOLVED 2026-11-29 (owner): in, declared per app for chosen pairs** (the agent recommended deferring; the owner chose to include). See R16 | resolved → R16 |
| O10 | ~~The receiver's totals are not backed up off the box while R2 is set aside. Accept?~~ | **RESOLVED 2026-11-29 (owner): accepted for now.** Tally's database is classed `canonical` in its manifest from day one, so it joins the off-box backup when that is switched on for the box, with no rework. Until then a lost box loses the history of totals. Under R17 browsers hold unacknowledged counts and retry, within the look-back window | resolved → M3 scope |
| O11 | ~~When the app sends a report, does it mark those counts as sent the moment it hands them to the browser, or only once the server confirms?~~ | **RESOLVED 2026-11-29 (owner): once the server confirms, with a one-time ticket so a retry is not counted twice.** See R17 | resolved → R17 |
| O12 | ~~fun and arecipe publish "no backend, no telemetry-home / no analytics warehouse". Rewrite that wording, or keep those apps from sending?~~ | **RESOLVED 2026-11-29 (owner): rewrite the wording to say what is true, before either app sends.** See R23 | resolved → R23 |

Decided by agent (listed for override):
- Receiver in Rust inside croft-stack (R8), because of the repo's language rule and DEPLOYMENT.md rule 1; as a crate in the `relay/source` workspace, shipped as a release artifact like croft-admit (Pass 2).
- An explicit user choice beats Global Privacy Control, which only sets the default (R11), because croft-pwa's design standard says an explicit stored choice wins.
- The receiver folds a finer report into the declared grain and drops unknown names without refusing the report (R10, R19), because cached old builds must not lose everything silently.
- Library home is croft-pwa (R5), because SHARED-CODE.md already names it the reference-and-library repo.
- Typed TS registry per app, no YAML generator, because croft-pwa's trial already showed the typed module removes the drift the generator existed to catch.
- Contract fixtures owned by croft-pwa, hash-pinned in croft-stack with a drift test, because two hand-kept copies of a contract drift silently.
- The arecipe proof stays in place as the experiment record; it is not deleted or promoted.
- This plan lives in `discovery/alpha/plans/` because it spans four repos and serves a discovery backlog row.

## Review Log

### Pass 1: Gap-analysis step — 2026-11-29
Same session as the draft (not a fresh context). Base: discovery `origin/main` `df94a99`.
Reverse search terms, across every repo under `CroftC/` and `worktrees/`, excluding build
output: `telemetry` (croft-pwa 13 files, arecipe 0 app files, fun 0, croft-stack: the
unrelated cgroup reader), `measure-proof` (arecipe, discovery E60/E61, croft-pwa docs),
`croft-pwa/measure` (0 — the export name is free), `measure.croft.ing` (0),
`active_day__` (0), `/v1/report` (0), `sendBeacon` under `croft-pwa/src/measure` (0).
**Found:**
- The working client re-sends cumulative counts on every flush; harmless while the sink is
  the console, a double-count against a summing receiver. Added as defect 1 and R7.
- No app field on the wire. Added as defect 2 and R7.
- croft-stack already has a directory and a role named `telemetry` meaning something else.
  The receiver must not reuse the word; O6 proposes "measure".
- The proof's unresolved 7.6% singling-out residual assumed stored reports. R1 removes the
  precondition, which also changes the month-versus-day trade (O2).
- "No access log configured" is a reading of templates, not of the box. Carried as D1.
- E60 still says PR #58 is open. Pointer added in this PR; the status text is left for
  close-out so the row changes once.
- Neighbours: `worktrees/session-state/croft`, `worktrees/drystone-apply/discovery`,
  `worktrees/wbsync/arecipe` — none touches measurement. No claim files present. The
  drystone-apply worktree is in discovery; this PR touches one new plan file and one
  backlog row there.
**Concurrency:** M1 ∥ M2 and M5 ∥ M6 declared, with the fixture hash as the re-entry check.
**Changed:** defects list, R1, R7, R9, D1, D6 and O2 were added or reshaped by this step.
**Confirmed:** croft-pwa is a package with a working export path; croft-stack ships
in-repo Rust services from its own releases; arecipe's CSP needs no change; identities and
ports have free values after 647 and 8401 (to be re-read at M3, since both are registries
other sessions write to).

### Owner walk, late changes — 2026-11-29
O1–O6 answered in conversation; each written as it was given (R3, R10–R14). Changes that
reshaped phases, re-checked against the code:
- **R12 removed the read route and added three subcommands and a timer.** M2, M3, M4 and M7
  text updated in place. Adds a new write path on the box (the publish directory), so Pass 2
  must cover it.
- **R11 reverses a shipped default** (`croft-pwa/src/measure/consent.ts`, off) and a sentence
  in `croft-pwa/docs/TELEMETRY.md`; both are in M1/M4 scope and Documentation Impact.
- **R14 rename.** Reverse search for `tally` as a whole word, same scope as Pass 1:
  croft-stack 0 files, croft-pwa 0, `.claude` 0; fun 19, discovery 45, forage 11, arecipe 4,
  CISS 4 — ordinary prose and game-score uses, no package, service, host or export by that
  name. `tally.croft.ing` and `use.croft.ing`: 0 hits. The Pass 1 entry above still names
  the terms searched at the time (`croft-pwa/measure`, `measure.croft.ing`) and is left as
  the record.
- **R15 added discovery task D7** (which timing entries each engine exposes); the common
  tier's list is unverified until it runs.
- **R16 added declared moves**, against the agent's recommendation to defer. It adds a
  local-only previous-page memory to M1 and a per-app name cap to the contract; no new wire
  shape, no new server path.
- **O8 and O10** changed no structure: the order was already the milestone order, and the
  backup risk is recorded on M3.
Walk closed 2026-11-29 with no question open. The answers that added work (R12, R15, R16)
are named as Pass 2 risk targets in § Next pass; Pass 2 has not run.

### Pass 2: Independent review — 2026-11-29
Run in the session that wrote the plan, at the owner's request ("do pass 2 here"): the
context is not fresh, and the main session vetted findings on text it wrote. Reviewers:
three `general-purpose` agents, model passed explicitly (`fable`, the session's model), one
per lens, read-only. Raw totals (BLOCKER/REVISE/CONFIRMED): A 2/7/6, B 1/6/7, C 0/8/12.
**Found (merged):**
- *"Sent" is undefined and three recovery claims depend on it* (A1 BLOCKER, C1). Re-checked:
  the draft's Assumptions, Rollback and O10 texts contradicted each other. → R17, O11
  (BLOCKING); the three sentences corrected in place.
- *Rollback does not stop installed copies; bad totals cannot be removed* (A2 BLOCKER).
  Re-checked `croft-pwa/src/sw.ts` install handler. → R20, Rollback rewritten.
- *Default-on contradicts published promises in fun and arecipe; the "0 hits" row was false*
  (B1 BLOCKER). Re-ran the grep: 10 files in fun; read the four arecipe lines and
  `fun/docs/BUILDING-GAMES.md`. The false row came from a search wrapper that returned
  nothing for every repo and was read as a clean result. → O12, row corrected, docs added.
- *Two tabs, double flush, period rollover, UTC* (A3, A4, C6). Re-read `measure.ts`. →
  defects 5–7, R18, M1 tests.
- *Registry and grain drift are silent loss* (A5). → R10 changed to fold, R19.
- *A stopped publish timer is invisible; half-written files* (A6). Re-ran the `OnFailure`
  grep (0) and read the runbook lines. → R21.
- *Abuse bound named, not designed; Origin is forgeable and croft-pwa's is shared* (A7, B4).
  → R9 wording, R22, defect 8, preview builds forced to console.
- *Moves miscount on back, reload, return* (A8). → R16.
- *Off/on and clear undefined; precedence against the design standard* (A9, B7). → R11.
- *Region is not "continent-level"* (C2). Re-ran the zone enumeration: ten first words,
  `Arctic` 1, bare `UTC` observed. → R3 and D5 rewritten around a table with `other`.
- *Top-level crate sits outside the gate; broker is built on-box* (B2, C4). Re-read the
  matrix test, the broker role, the workflows list. → R8 rewritten.
- *Generator cannot express the timer or a static directory; `0700` state dir* (B3). → M3.
- *No live refusal in M3's done-when* (B6). → M3.
- *Register, versioning and changelog rows owed* (B5, B7). → Documentation Impact, D8.
- *Stale or wrong facts* (C3, C7): 13 pages not 9; PR #58 merged 2026-09-01; api ports;
  four plus one storage keys; the R2 line is written about ciss. → corrected in place.
- *§E8 misapplied in R11* (C5). → citation removed.
- *The library refactor is understated* (C6). Re-read `tsconfig.lib.json` and the panel's
  class dependencies. → defect 9, M1 goal and scope.
**Dropped:**
- C4's suggestion that the language rule's Python default is arguable for a collector: kept
  Rust, quoted the rule verbatim and marked the reading as the agent's, for override.
- C8 (which engines expose Global Privacy Control) was offered from memory, not checked: not
  folded in as a fact; added to the unverified list.
**Changed:** R3, R7, R8, R9, R10, R11, R12, R16 edited in place; R17–R22 added; defects 5–9
added; D3 answered, D5 and D2 widened, D8 added; M1, M2, M3 scope and done-when; Rollback;
Documentation Impact; Verified Assumptions (corrections plus seven rows); O10 text; O11 and
O12 opened.
**Confirmed:** the proof's numbers and R1's reading of the singling-out attack; that the
wire validator already handles the three grains including `2026-W48`; arecipe's CSP; the
identity and port registries; the library shape under SHARED-CODE rules 1, 2 and 5; that no
open PR, worktree or claim touches the same files; the parent-plan placement under
TRACKING.md; that the registry JSON is not an atproto record.

### Owner walk after Pass 2 — 2026-11-29
- **O11 → R17 (option C):** acknowledged send with a one-time ticket. Changed in place: R7's
  wire shape (adds `ticket`), the `sendBeacon` assumption, Rollback, O10's text, D2 (now
  probes a readable cross-origin reply, which needs CORS answers from the receiver), M1/M2/M4
  scope, M1's named tests. Scoped re-check: no new phase, external system or write path, so
  Pass 2 is not re-run; the ticket's memory lifetime is the agent's reading and is flagged
  in R17 and as a Pass 3 target. The plan no longer uses `sendBeacon` anywhere; the proof's
  64 KiB chunker is therefore not carried forward.
- **O12 → R23 (option A):** the published promises are rewritten in the change that turns
  sending on, per app. M5 and M6 done-when and Documentation Impact updated. No structural
  change. Walk closed with no question open.

### Pass 3: Quality Gates — 2026-11-29
Run in the session that wrote and reviewed the plan, at the owner's request ("Let's do pass
3 here"): not a fresh context.
Deliverable: an owner can open arecipe or a game, read every counter and the exact next
report, and read published totals per app; observed when a real visit moves a number in
`show` and the next day's published page. Spot-check: all five repos' HEADs equal the commits
the plan cites; gate commands exist; no file the plan names has moved.
**TDD ordering:**
- Added "Test discipline every child plan inherits" ahead of M0: test first through the
  entry point, per increment.
- M3, M4, M5, M6 and M7 had no named wiring test; each now has one that drives the page,
  the generator or the built binary.
**Tests that can fail:**
- Named the two assertions most likely to pass against a stub (no read route; no address
  column) and how each must be written.
- Fixtures are hand-written in D6 and are the only source of expected values.
- croft-pwa's hermetic tests use a fixture-driven fake that refuses, withholds and goes
  absent; an accept-everything fake is ruled out.
- Boundary cases listed by name for buckets, floor, look-back, caps, UTC midnight, ISO week
  53, the `other` region and the three move cases.
- Mutation testing named per increment, with the tool each repo already has.
- Dry-run now: `npm install` of the pinned package in a scratch project (worked; SSH
  lockfile address found); gate commands confirmed to exist. Not dry-run: D1's
  `journalctl` on the box, which needs a host claim.
**Observability:**
- Client panel shows waiting counts, last attempt and outcome, dropped periods; log levels
  stated. Receiver: one line per report without an address; `show` counters listed.
**Debugging readiness:**
- M1 ordered into increments 1.1–1.4, each its own PR, so a failure is attributable; M2 is
  unblocked by 1.1 alone. Built → merged → deployed → observed kept on M3 and M4.
**Validation calibration:**
- M5, M6, M7 given validation lines; M4 gains one run on the registered Android phone; iOS
  recorded as unobserved. M3 keeps the external-write tier.
**Concurrency honesty:**
- The M1 ∥ M2 claim was wrong as written: M2 needs fixtures that M1 creates. Now M2 follows
  increment 1.1; contract rewritten as invariants with one re-entry check each.
**Discovery:**
- Every task has a disposition; D6 (promote) names its follow-up (1.1, M2). D6 gained probe,
  contents, success criteria and the list of numbers it must fix, which removes the plan's
  remaining "set in D6" hedges. D8 resolved now from tag conventions. D4 half-resolved now.
  D7 widened to cover the privacy signal, closing the "from memory" note. D1 needs a claim.
**Coherence:**
- Status and the M0 done-when rewritten to match; a stale "drives O5" pointer fixed. No
  "consider" or "TBD" remains outside D-tasks with success criteria.
- Scope check against the Problem Statement: moves (R16) and tickets (R17) are beyond the
  first ask and are owner decisions, recorded as such.
**Documentation impact:**
- Each doc is assigned to the milestone that makes it stale; the only deferred edit is E60's
  status at close-out, deliberately, so the row changes once.
**Confirmed ready:** yes, to start M0. Nothing BLOCKING. Carried, not gating: R17's ticket
lifetime is the agent's reading, flagged to the owner and not objected to; the two risks the
owner carries (consent without a first-visit notice, moves as a fourth event kind).

## Execution Log

### M0: Discovery — done 2026-11-29
Run in the planning session at the owner's go ("Yes": merge the plan, then start M0). Under
the Discovery Exemption: no tests written for probe code.

**Answered:** D1, D2, D4, D5, D6, D7 (this run); D3, D8 (during the passes). Evidence is in
Verified Assumptions § "Added by M0".

**Dispositions honoured:**
- D1 throwaway: one read-only shell command; host claim filed and removed.
- D4 throwaway: draft PRs arecipe #113 and fun #98 closed, branches and worktrees removed.
- D2, D5, D7 keep-as-fixture: scripts and results in croft-pwa `spike/tally-m0/`.
- D6 promote: `spike/tally-m0/contract/`, flagged as a draft not in force; M1 increment 1.1
  moves it to its home and puts tests around it.

**What discovery changed in later milestones** (applied above, in place):
1. **The dependency gate blocks the library** (D4). M1 gains a `license` field and a
   first-party rule for npm git pins in `dep_gate.py`, with block and pass fixtures, in
   increment 1.2. M5 and M6 depend on it.
2. **One failure path on the box is unobserved** (D1). M3 gains a staging check of Caddy's
   log when the tally unit is down, and a log filter if needed.

**What discovery confirmed without change:** the acknowledged cross-site send works in all
three engines with one request; the three common timings exist everywhere tested; CI can
install the pinned package.

**Decided by agent while writing the contract (for override):**
- One report covers one period; a client with three unconfirmed periods sends three reports.
  Keeps R7's shape and makes each ticket mean one thing.
- The client sends at most once every five minutes, plus once per older unconfirmed period.
  R17 said "on load and on return to view"; without a floor a fast browse would send a
  report per page and trip the rate limit.
- Numbers: look-back 35 days; 512 names per app; counts 1–1000; body 65,536 bytes; 30 reports
  an hour per address; clock slack one day. Reasons are in the contract.
- A name that fails the grammar refuses the whole report; an undeclared or expired name is
  dropped and the rest kept.
- Replies carry a `reason` word; 400/403/410/413 mean "drop and show", 429/5xx/no reply mean
  "keep and retry".
- Timing bucket edges 250, 500, 1000, 2000, 4000, 8000 ms; six regions.

**Stated plainly in the contract, and worth the owner's eye:** the rate limit does not protect
the numbers. One address can add up to 720,000 to one counter in a day. It bounds the
server's work; inflation is caught by someone reading `show` and removed with `forget`.

**Not established:** real Safari and any iOS device (Playwright's WebKit only); Caddy's
failure-path logging; whether off-box backup is off for the whole box (still read from the
runbook).

Which pass should have caught the dependency-gate block? Pass 2's outward-consistency lens:
it read SUPPLY-CHAIN.md for "a dependency-admission rule" and reported none owed. The rule
was in the gate's code, not the doc, and only a real CI run showed it.

### M1 increment 1.1: contract in the repo — built 2026-11-29 (croft-pwa #32, not yet merged)

Child plan: croft-pwa `plans/2026-11-29-plan-tally-contract-and-rename.md` (quick plan:
Pass 1 with gap analysis, Pass 3 gates, no independent review). Evidence: croft-pwa
`RUN-TALLY-01-SUMMARY.md`.

**Owner decision recorded:** the draft contract's choices (one report per period, the
five-minute send floor, 35-day look-back, 512 names, counts 1–1000, 30 reports an hour, the
bucket edges, six regions, refuse-versus-drop) accepted as written, 2026-11-29. The reading
of R17 that tickets are held in memory for the look-back and never on disk stands.

**Delivered:** `src/measure/` → `src/tally/`; the contract at croft-pwa
`docs/TALLY-CONTRACT.md`; 65 cases (36 at M0) at `tests/fixtures/tally/v2/`, every condition
now a field a program reads; the contract as pure functions (`src/tally/contract.ts`,
`src/tally/judge.ts`) with all cases run through them. croft-pwa gate green (331 unit,
121 e2e); mutation testing 328 mutants, 7 survivors, each classed equivalent.

**For M2 to pin** (at croft-pwa branch commit `22b9c72`; re-take at the merge commit, and
again if review changes a case):
- `tests/fixtures/tally/v2/fixtures.json` sha256
  `f109b96d27c44c5e6215122f8f40d4f9028391d9b85d598837fcc7be2ae9a87a`
- `tests/fixtures/tally/v2/registry.example.json` sha256
  `217a4387e12066ff7c9a5e2cc38ccf1c16c30f9a5eb4fb3fc6313a38dd797f1f`

**Decided by agent while building, each changing the contract's text (override freely):**
- **Every reply carries `Access-Control-Allow-Origin: *`.** The draft set it only for a
  registered origin. D2 measured that a browser hides a reply without the header; a report
  refused for good (malformed, or from an unregistered origin such as a preview build)
  would then look like "no reply" and be retried for 35 days. The reply holds nothing
  private and the request carries no cookies. The origin check itself is unchanged. M2
  builds this; M4's cross-site test asserts a refusal is readable.
- A field of the wrong JSON type is `malformed`; a string of the wrong shape gets its own
  reason.
- A week sent to a month-grain app is stored under the week: a week can straddle two months.
- When two checks would fail, the earlier in the table names the reason.

**Found and not fixed here:** croft-pwa's shared checkout has a `node_modules` without the
mutation tool its `package.json` declares; a worktree linking to it cannot run stryker.

### M1 increment 1.2: the client core — built 2026-11-29 (croft-pwa #33, not yet merged)

Child plan: croft-pwa `plans/2026-11-29-plan-tally-core.md` (Pass 1, a reduced Pass 2 with one
independent reviewer, Pass 3). Evidence: croft-pwa `RUN-TALLY-02-SUMMARY.md`. Increment 1.1
landed first as croft-pwa `fb96282`; the two cases-file hashes recorded above are unchanged.

**Delivered:** the export `croft-pwa/tally`; `createTally` over a ledger of what was counted,
confirmed, refused and in flight (defects 1–9 of this plan's inventory, except the panel as
an export); console and HTTP transports; croft-pwa's pages on its own export with the
version-1 client deleted; the Metrics page showing the exact next report. Gate green (520
unit, 123 e2e); mutation testing 581 mutants, 20 not killed, each classed.

**What the independent review changed, against this plan's R18:** the ledger is two stored
values, not one, so a count recorded in one tab cannot overwrite another tab's posted report;
sending takes a browser-wide lock (Web Locks), where R18 relied on re-reading alone; nothing
is posted unless the report was stored and read back. R18's "re-read from storage every use"
stands and was not enough by itself: the first design double-counted in three reachable
ways.

**Scope moved between increments:**
- *Into 1.2 from 1.3:* "turning sharing off marks what is waiting as not-to-send" (R11),
  because the HTTP transport ships in 1.2 and must not exist without that rule.
- *Out of 1.2, to its own plan and PR ("1.2b"):* the dependency-gate rule for npm git pins
  and the `license` field. It changes the workspace's CI reference script and needs a real CI
  run against a blocking and a passing lockfile. It blocks M5 and M6 only.

**Contract text added while building (decided by agent; override freely):**
- A reply is a verdict only when it is the receiver's own JSON and agrees with its status, so
  a café or hotel network's sign-in page neither marks a report sent nor destroys it.
- Names a 200 reply lists as dropped, and a discarded report, are shown to the user as not
  added, with the reason.
- A send the user asks for by hand is not held to the five-minute wait.
The receiver (M2) is unaffected by all three; they are client rules.

**Client behaviour added beyond the contract:** a period that has not started by tomorrow —
a device clock that was set back — is held rather than sent to be refused as `future`.

**Open for the owner:** the licence identifier for croft-pwa's `package.json` (its `LICENSE`
file is AGPL-3.0: "only" or "or later"?). Needed by "1.2b".

**Not established:** the HTTP transport in a real browser against a real receiver (M4);
real Safari and iOS (unchanged).

### After increment 1.2 — 2026-11-29: observed, the gate fix, and M2 under way

**Increment 1.2 observed (croft-pwa #33, merged `6950351`).** On the deployed site, in a real
browser: the new Metrics page is served; with sharing on, one report is written to the
console and marked sent; storage holds `tally:croft-pwa:counts`, `tally:croft-pwa:sends` and
the sharing choice; no request goes to any other host.

**"1.2b" landed and observed (croft-pwa #34, plan
`croft-pwa/plans/2026-11-29-plan-tally-dep-gate.md`).** The dependency gate reads where a
package in a `package-lock.json` came from; a production git pin to this org is our own
code. Owner chose the licence identifier: `AGPL-3.0-or-later`. Live proof: arecipe probe
#114 (closed unmerged), run 46319377830 — a production pin of croft-pwa not reported, the one
pre-existing advisory still blocking. M0's D4 block is cleared; M5 and M6 are no longer
waiting on it. Rule text: CroftC #87.

**M2, the receiver (croft-stack branch `claude/usage-measurement-receiver`, plan
`croft-stack/plans/2026-11-29-plan-tally-receiver.md`).** Pass 1, a reduced Pass 2 (one
independent reviewer, fourteen findings folded in) and Pass 3 done. Phases 0–3 built: the
crate `croft-tally` (binary `tally`), the contract's vocabulary and decision table in Rust
with all 88 cases passing, and the store (two tables, asserted against the real file).
Remaining: memory (rate limit, tickets), `serve` with the wire tests, `send`/`show`/`forget`,
`publish`, the release workflow, mutation testing.

**What the receiver review changed in this plan's own rules:**
- **No log line per report.** "Test discipline every child plan inherits" asks for "one
  structured log line per report with app, outcome and reason". A timestamped line is an
  arrival-time record, which contract § 6 forbids; the counters carry the same facts without
  time. That bullet is superseded for the receiver. M3's journal check should now expect
  **nothing** per report, not "a line without an address".
- **M2's wiring test said "no table other than totals".** The contract, accepted later,
  keeps counters on disk too. Two tables; the test asserts exactly those.
- **R8 said "a `tally` crate".** The package is `croft-tally` (binary `tally`): a package
  named `tally` shares its name with an unrelated public crate, and the scanner matches by
  name and version. It also has its own version (0.1.0), not the workspace's.
- **R22's arithmetic needed a bound it did not state**: the address table and the ticket
  memory are both capped, and a spent rate-limit bucket cannot be evicted and reborn full.
- **`publish` has a minimum interval (20 hours).** Two publications close together differ
  by exactly the late reports between them (R12 already said "once a day").

**Contract additions (croft-pwa #35, 88 cases, sha256 `0d3596c5…6d37`):** period shape and
years 0000–0099; an app known only by its own registry; a ticket is one report under any
period; the body is UTF-8 JSON text and nothing else; a repeated key takes its last value;
the size limit to the byte; 503 when a report cannot be stored. Two bugs in the TypeScript
checker were found by the new cases and fixed.

**Owner decision recorded:** croft-stack's Rust crates declare `AGPL-3.0-or-later`
(they said `MIT OR Apache-2.0`); corrected on the receiver branch.

**Still the owner's:** the four scanner exceptions in croft-stack
`relay/source/osv-scanner.toml` expire 2026-11-29; `security / deps` may be red on the
receiver's PR for that reason alone.

### M2: the receiver — built 2026-11-30 (croft-stack #49, merged `f546f65`)

Child plan, with its own review and execution log:
croft-stack `plans/2026-11-29-plan-tally-receiver.md`. Summary only here.

- **Built:** `tally` (crate `croft-tally` 0.1.0): `serve`, `show`, `publish`, `send`,
  `forget`. Totals and outcome counters in one SQLite file; rate limit and ticket memory in
  memory, bounded; no log line per request.
- **The milestone's checks:** all 88 contract cases through the built binary; an empty and
  a loaded server answer 336 requests identically; nothing identifying in the output or the
  database bytes; "post with `send`, read with `show`" holds; `show` and `publish` agree on
  every count at or above the floor; croft-pwa's real sender met the real receiver on
  localhost.
- **Mutation testing:** 359 mutants; 25 survived the first run — 21 real gaps closed with
  tests, 1 redundant branch removed, 3 equivalent.
- **Changed from this roadmap:** `publish` refuses a `--today` later than the real day;
  `send` has `--origin`; `forget` exits 1 when nothing matched. The intermittent failure
  logged above against the wire sweep was the test's HTTP library on macOS, not the
  receiver; the test client is now a plain socket.
- **Not proven, carried to M3:** the release workflow's first run (musl build); what the
  web server in front sends as `X-Forwarded-For`; `send` from the Linux host.
- **Also landed:** CroftC #87 (supply-chain rule paragraph) and discovery #79 (this log's
  previous entry). CroftC #89 (decision row, prior-art entry, copy register) is open and
  waits on croft-stack #49.

### After M2 — 2026-11-30: merged, and a local loop to test with

**Merged on the owner's word ("merge at will"):** croft-stack #49 (`f546f65`), CroftC #89,
discovery #80. Merging in this feature no longer waits on an ask; deploys still do.

**A slice of M4 pulled forward (croft-pwa #36)** so the loop can be tried before M3: the
`TALLY_ENDPOINT` build setting chooses the HTTP transport, adds the receiver's one origin to
`connect-src`, and the Metrics page's send button names the host. Unset, the build is
unchanged. `node tools/tally-local.mjs <tally binary>` runs the real receiver and the pointed
site on one machine.

**Observed by hand (Chromium, real receiver, localhost):** three page counts arrived and
`show` listed them; counts made while sharing was off were not sent; a report cut off by
leaving the page was retried with its ticket and added once (the receiver answered
`repeat`). This is the first run of the HTTP transport in a browser against the real
receiver, which increment 1.2 listed as not established.

**Still M4's:** no gated test builds with the setting on; the consent default, the receipt
list, and replacing the "no request leaves" test.

**Correction to this log:** `security / deps` on croft-stack reports 31 blocking advisories
in crates already in the lockfiles, not only the four expired exceptions. One touches the
receiver: `RUSTSEC-2026-0459` in the bundled SQLite. M3 gains a deploy condition from it:
the state directory is writable by the service identity only. Detail in the child plan.

### M3 (first half) and the live loop — 2026-12-03

Owner decisions, 2026-12-03: the name `tally.croft.ing`, identity `tally` (648), state
`/var/lib/tally`, loopback port 8402, and **no staging pass** ("we'll just do it live, no
users yet"). Child plan: croft-stack `plans/2026-12-03-plan-tally-deploy.md`; trail:
croft-stack `sessions/2026-12-03-tally-first-deploy.md`.

- **Released:** `croft-tally-v0.1.0`; the release workflow's first run was green.
- **Deployed:** croft-stack #50 and #51, two converges. The receiver answers at
  `https://tally.croft.ing/v1/report`. Config and the app registry are delivered from the
  repo, not typed on the host.
- **Observed, built → merged → deployed → observed:** from outside, an accepted report, a
  wrong-origin refusal, an undeclared name dropped, an unknown app and a malformed body
  refused, each visible by reason in `show`. `send` ran on the Linux host.
- **The outage check failed first, then passed.** With the service stopped, Caddy logged
  the caller's address for each failed report. Fixed in the vhost (#51) before any app
  sent; re-checked on the real vhost: nothing logged. This is the M0 D1 path that could
  not be observed earlier.
- **The published croft-pwa site sends (croft-pwa #37):** a real browser on the deployed
  site, sharing off: no request. Sharing turned on: one report per period to
  `tally.croft.ing`, 200, and the counts appeared in `show` on the host. No policy
  violation in the page. This is M4's "a real visit moves a number", ahead of the rest of
  M4.

**Not done from M3:** the `publish` timer, its readable output directory and the
static-file vhost, so no totals are public; the published file on the external pinger. The
`X-Forwarded-For` value Caddy sends was not captured.
**Not done from M4:** sharing on by default, the privacy signal, the receipt list, a gated
test of the pointed build, the run on the registered Android phone.
**Side effects of the first converge, existing playbook behaviour:** Caddy upgraded
2.11.4 → 2.11.9, every tenant restarted once, the broker rebuilt.
**A dependency this creates:** the receiver holds a copy of each app's registry and drops
names it does not know. A new counter in an app must be copied to croft-stack and deployed
before the site that sends it.

### M1 increment 1.3: the sharing choice, clear, the panel as an export — 2026-12-04 (croft-pwa #38, merged `a85fabb`)

Child plan: croft-pwa `plans/2026-12-04-plan-tally-panel-and-controls.md` (Pass 1, a reduced
Pass 2 with one independent reviewer, Pass 3). Evidence: croft-pwa `RUN-TALLY-03-SUMMARY.md`.

**Delivered:** `createSharing` (R11's precedence: the visitor's stored choice, then Global
Privacy Control, then the app's default, which is on; and which of the three is in force);
`tally.clear()`; `renderPanel` with `croft-pwa/tally/panel.css`; croft-pwa's Metrics page
is that panel, Settings has the "Usage data" entry, and a choice made with the earlier
switch is carried over. Gate green (632 unit, 132 e2e). Mutation testing on the sharing
module and the core, each survivor classed.

**Observed on the published site, clean browser profiles (2026-12-04):** no stored choice:
"on by default", one report to `tally.croft.ing`, 200, and the count in `show` on the host.
With the privacy signal: the page says so and no request is made. No policy violation.
**This completes M4's consent behaviour** (on by default, off switch reached from settings,
the privacy signal honoured) ahead of the rest of M4.

**What the independent review and testing changed, against this roadmap's rules:**
- **R11 "turning sharing off marks everything counted so far as not-to-be-sent" is now
  enforced by the library for any cause of off**, not only the switch: the privacy signal
  appearing, or another tab choosing off, would otherwise have left counts waiting to be
  sent later.
- **"Clear" removes everything stored for the app except the choice**, wider than R11's
  "local history and any unsent counts": the unsent counts are the difference between what
  was counted and what was confirmed, so one cannot be removed without the other. Contract
  § 5 now says so.
- **Defect found in increment 1.2:** a period past the look-back was removed only when it
  held unsent counts; fixed.
- **One race accepted and pinned by a test:** a clear in the same instant another tab is
  recording can bring cleared counts back, and they are sent twice. Closing it needs a
  stored generation number.

**For the owner's eye:** the wording of the sharing sentences (`sharingSentence`) and the
panel's paragraphs, which arecipe and fun will inherit. No mock was drawn.

**Not established:** the panel under another app's stylesheet or fun's skins (M5, M6).

### M3 (second half): the totals are public — 2026-12-04 (croft-stack #53, merged `17a5382`)

Child plan: croft-stack `plans/2026-12-03-plan-tally-deploy.md` § "The published totals".
Trail: croft-stack `sessions/2026-12-04-tally-public-totals.md`.

- `tally-publish.timer` runs `tally publish` daily at 00:20 UTC into `/srv/tally`, and
  tally's vhost serves that directory read-only at
  `https://tally.croft.ing/totals/<app>.json` with `Access-Control-Allow-Origin: *`. Only
  the scheduled job can write there; the collector cannot (R12).
- Two manifest features carry it, usable by any tenant: `[static]` and `[[jobs]]`.
- **Observed on the host:** the file is served (one finished day, both counts "fewer than
  5"), a missing file is 404, and with the receiver stopped the published file is still
  served, a report gets 502, and Caddy's journal holds no line at all.
- **Known consequence:** the file was first published by hand at 18:46Z, so the timer's
  first run (00:20Z, 2026-12-05) is inside the 20-hour interval and refuses; the run after
  it succeeds. 4 December's counts appear a day late. The guard was left alone.
- **Not done:** the published file on the external pinger (R21).

### M1 increment 1.4: timings, a once-a-day region, declared moves — 2026-12-04 (croft-pwa #39, merged `239982e`)

Child plan: croft-pwa `plans/2026-12-04-plan-tally-kinds-of-counter.md`. Evidence:
croft-pwa `RUN-TALLY-04-SUMMARY.md`. Receiver side: croft-stack #55 (`7479d6a`), trail
`sessions/2026-12-04-tally-registry-kinds.md`.

- The library gains `time`, `timer` and `arrive`, the pure rules `timingBucket`, `regionOf`
  and `moveFor`, and browser helpers (`browserArrival`, `watchPage`, `commonTimings`).
  croft-pwa declares the three common timings, the region and two moves: 14 wire names
  became 43. **M1 is complete.**
- **R16 amended by what the build found.** Pass 2 wrote "the previous page is updated on
  `pageshow`, including a page restored from the back/forward cache" and left open whether
  a back step counts. An independent review showed a back step can follow another site
  (guide, another site, home by its address, back twice), which the client cannot tell
  from a back step inside the app. **A back or forward step now counts no move.** Only a
  link followed from one of the app's own pages does. The contract (§ 2) carries the table.
- Five more defects from the same review, all fixed test-first: a page that is not counted
  left the remembered page stale; first contentful paint recorded a visitor's absence; the
  region was never sent on the day sharing was turned on; `watchPage` accepted any name;
  tab storage that takes no writes paired every later page with one stale page.
- **The deploy order held:** the receiver's copy was converged at 19:28Z, croft-pwa landed
  after. **Observed, 19:36Z:** a clean-profile visit to the published site (home, the
  guide by its link, Metrics, Send now) posted two reports, both 200 with nothing dropped,
  carrying `active_day__europe`, `time_load`, `time_fcp` and `time_lcp` buckets and
  `nav_home__to__guide`; `tally show` on the host lists each; no content-policy error.
  This is also largest contentful paint observed in a real browser, which the gate does
  not establish.
- **Cost of the converge:** the tenants role restarts every tenant when one changes, so
  canary, ciss, ciss-admit and croft-admit restarted too (owner's go, shown the dry run).
  Filed in croft-stack `TODO.md` with the shape of the fix.
- **Written into the contract and left as they are:** clearing lets the region count again
  that day; at a week or month grain a device's report carries how many days it was used;
  a link opened in a new tab counts no move.
- **Found, not fixed:** a PR preview of croft-pwa is served under the published site's
  directory on the same origin, so it shares the site's stored counts, and the published
  site's next report sends a preview visit. Filed as croft-pwa `TODO.md` § 4.
- **Decided by the agent, for the owner to override:** the two declared moves (home to
  guide, home to standards); a restored page counts as a page view; no timing for a page
  that starts hidden; the wording of the six new disclosures.

### M4 (the Android run), M5 (arecipe), and reading the totals — 2026-12-21

- **M4's Android run: done.** On the registered Samsung (Chrome 159) against the published
  croft-pwa site: a first load posted to `tally.croft.ing` and got 200; "Send now" posted
  the rest and the panel showed the acknowledgement; with sharing off, two visits and "Send
  now" made no request. The phone's time zone is Asia/Ho_Chi_Minh, so its visits count
  under region `asia`. iOS stays unobserved: no device is registered.
- **M5: done and observed.** arecipe counts its own use (arecipe #116, 2026-12-07) and the
  published site sends since arecipe #118 (2026-12-21), sharing on by default, with the
  switch that turns it off as the main button on its Usage data page and a link to that
  page in every footer. The receiver was given arecipe's registry first (croft-stack #60).
  First supervised visit 17:05Z: two reports, 200, nothing dropped; sharing off made no
  request. Plan and log: arecipe `plans/2026-12-04-plan-usage-counts.md`.
- **A change to one tenant now restarts one tenant** (croft-stack #61): the cost recorded
  under M3 is gone, observed the same day.
- **Not in this roadmap, built the same day at the owner's direction: a gated overview.**
  The owner asked for one page of usage in an analytics-overview shape, readable only by
  him, and chose the broker as the gate, then per-app client identities in the broker.
  Result: the broker at `account.croft.ing` hosts apps (each its own client, scope,
  sessions and expiring tickets; the generic scope is gone), croft-tally 0.2.0 has one gated
  read route, and `https://tally.croft.ing/overview/` shows exact counts including a
  six-region view captioned as coming from the time zone and never from an address. The
  owner signed in at 20:39Z. Plan, reviews and log: croft-stack
  `plans/2026-12-21-plan-broker-gates-and-tally-overview.md`; deploy record
  `sessions/2026-12-21-broker-apps-and-tally-overview.md`. This overlaps what M7 (the
  totals page) was to be; M7 should be re-read against it before it is planned.
- **Still open:** the rest of M4's observation period; M6 (fun); test visits by the
  building session sit in the public totals for 2026-12-04 and 2026-12-21; the owner's
  read of the croft-pwa Metrics page wording.

### Contract version 3: a place and what the browser is — 2026-12-22

Not in this roadmap as first written; asked for by the owner while reading the gated
overview. Each app now counts, once per day of use, a place (seventeen sub-regions from
the device's time zone, the United Nations grouping) and four words about the browser
(the browser as it names itself, the engine underneath, the system, the device type), each
reduced to one word on the device before anything is sent. No versions. The six-region
counter is no longer declared by either app; the receiver's copies keep it so counts
already on devices are still accepted.

The owner's decisions, in his words, are in croft-pwa
`plans/2026-12-21-plan-tally-places-and-agents.md`, with two independent reviews. The one
that most changes how this roadmap should be read: the reviewers showed that at a handful
of devices a day, a day's non-zero names can describe one device, to the operator and in
the public file; the owner accepted that at this scale ("we are incrememtning counts server
side, not collecting user data") and set the scope of every promise as what the usage
receiver gets and keeps, not the web host.

Landed and observed the same day: croft-pwa #44 and #45, croft-stack #73 and #74
(croft-tally 0.3.0), arecipe #121. Both published sites send the five kinds; the receiver
adds them and drops nothing; sharing off sends nothing. Record: croft-stack
`sessions/2026-12-22-tally-030-places-and-agents.md`.

Earlier the same two days, also outside the roadmap: the usage panel's wording was
approved by the owner with two changes (croft-pwa #42, arecipe #120); the broker's
remaining gaps were closed and croft-tally 0.2.1 fixed two page defects (croft-stack #68
to #71).

**For M6 (fun):** start from contract version 3 and declare the five kinds from the first
day, with no `active_day`.

### Three more sites — 2026-12-22

The owner walk behind R24 to R30: eight decisions, all answered the same day. M6 amended, M9
and M10 added, a second roadmap opened for the other standards. No code was written.

### M6: fun counts and sends — 2026-12-22

- fun #99 (a shared result no longer overwrites a saved game, found on the way), #101
  (counting and the Usage data page), #102 (sending and the approved wording). The receiver
  learned fun's 113 names first: croft-stack #77, converged 17:26 (UTC-6); trail in croft-stack
  `sessions/2026-12-22-tally-fun-registry.md` (#78).
- One supervised visit to the published site: two reports, both 200, eleven names added, none
  dropped. Two visits with sharing off, one per engine: no request, totals unchanged.
- The workspace audit gained check 51 (CroftC #97): a site that publishes a counter name the
  receiver's copy lacks is flagged, because the receiver drops such names silently.
- Not seen by the agent: fun on the overview page, which needs the owner's sign-in.

### M9: forage counts and sends — 2026-12-23

- forage #103 (the pin), #104 (counting and the Usage data page, nothing sent), #106 (sending,
  and the `/about` words the owner approved). The receiver learned forage's 100 names first:
  croft-stack #79, converged 2026-12-22 22:21 (UTC-6); trail in croft-stack
  `sessions/2026-12-22-tally-forage-registry.md`.
- One supervised visit to the published site: two reports, both 200, 16 names added, none
  dropped. Two visits with sharing off, one per engine: no request, totals unchanged.
- Found while reading the page before sending: `/about` told every reader there was a dev bar,
  no login and no backend, all true only of the sandbox. Read a site's own promises in each view.
- Not seen by the agent: forage on the overview page, which needs the owner's sign-in.

### M10: croft.ing counts and sends — 2026-12-23

- crofting_site #7 and #9 (S1: the build, the browser checks, the checked publish), then #10
  (counting, the Usage data page, the words, sending). The receiver learned croft.ing's 74 names
  first: croft-stack #85, converged 2026-12-23 12:59 (UTC-6); trail in croft-stack
  `sessions/2026-12-23-tally-croft-ing-registry.md`.
- One supervised visit to the published site, with arecipe.app blocked: two reports, both 200, 15
  names added, none dropped. Visits with sharing off, in two engines: no request, totals unchanged.
- Found by the plan's reviewers, in words the owner had already approved: "Sharing is on unless you
  turn it off here" is untrue where the browser sends Global Privacy Control, and the introduction
  left out the once-a-day counts. fun's and forage's introductions had the same two gaps. The owner
  approved the correction for all three sites the same day.
- Found while building: a link to `index.html#growing` loads the home page again, so it would have
  been counted twice; and a publish that removes the old fingerprinted stylesheet leaves pages still
  held in caches without styles for up to ten minutes. Both are fixed in #10.
- Not seen by the agent: croft.ing on the overview page, which needs the owner's sign-in.

## Next pass

M0 to M3, M5, M6, M9 and M10 are done, and M4's two observations are made. Next, in order:
- S2 of the standards roadmap: forage's publish step and bundling. Then S3 (fun's gaps).
- The rest of M4: the receipt list and the observation period.
- M7 re-read against the gated overview before it is planned.
- Small and open, any time: croft-pwa `TODO.md` § 4; croft-stack `TODO.md` ("The broker,
  after the apps change"; the gate does not run the root bats suites).

- Locked decisions: R1–R30 as amended above, and croft-pwa `docs/TALLY-CONTRACT.md` version 3.
- Branch names start with `claude/usage-measurement` (the worktree directory names the
  feature; the workspace audit flags anything else).
- Rule that binds every app: a new counter name reaches the receiver's copy of the registry
  (croft-stack `tally/deploy/registries/`) and is converged BEFORE the site that sends it
  deploys; the receiver drops names it does not know.
