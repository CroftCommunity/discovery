# Tally — usage measurement, from a local trial to a collecting service (roadmap)

**Status:** Pass 1 drafted 2026-11-29 (inventory, milestones, gap analysis). Owner decisions
O1–O10 are all answered (R3, R10–R16, the milestone order, and the backup risk); Pass 2 (independent review) has not run. No milestone has started.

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
| Design proof | `arecipe/measure-proof/` (arecipe PR #58, merged 2026-07-23) | An experiment, excluded from arecipe's own gate. 1,815 lines of TS, 48 unit + 4 e2e. Not imported by the arecipe app. |
| YAML registry + generator | `arecipe/measure-proof/registry/metrics.yaml`, `src/registry/` | Four metric types declared: `page`, `feature`, `timing`, `edge`. Generates typed calls, panel data, fixtures. |
| Re-linkage attack harness | `arecipe/measure-proof/src/attack/` | Ran against a synthetic corpus. Findings pinned in `findings/e3-attacks.json`. Not ported anywhere. |
| Flush chunker | `arecipe/measure-proof/src/client/flush.ts` | Splits a bag over 64 KiB. Proof only. |
| Receiver | `arecipe/measure-proof/src/infra/receiver.ts` | A 50-line in-memory model for a restore drill. Not a server. |
| Working client | `croft-pwa/src/measure/{registry,store,expiry,consent,measure}.ts` (498 lines, commit `022cc94`) | On main and deployed. Counts into `localStorage`, month bucket. |
| Metrics page | `croft-pwa/metrics.html`, `src/pages/metrics.ts` | Shows the sharing toggle, each metric's disclosure and expiry, local counts, the last 10 events, and the exact payload. |
| Wire shape | `croft-pwa/src/measure/store.ts` `serialiseFlush`, `validateWirePayload` | `{ v: 1, period, counts }` and nothing else; validator rejects extras. |
| Transmission | `croft-pwa/src/measure/measure.ts` `logFlush` | `console.info` only. No `sendBeacon`, no `fetch`. An e2e asserts no request leaves the origin. |
| Metrics recorded | croft-pwa registry | Nine page views and one feature (theme toggle). `timing` and `edge` are in the type and unused. |
| Package export | `croft-pwa/package.json` `exports` | Only `./pds-walker`. The measure module is not exported. |
| arecipe app | `arecipe/src/` | Records nothing. Has `settings.html`. CSP `connect-src` already ends in `https:`. |
| fun | `fun/src/` | Records nothing. Has a settings sheet. No Content-Security-Policy found in the repo. |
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
address without asking a third-party service, which hands that service the address. An IPv4
address has only 2^32 values, so a hash of one is reversed by trying them all. And a hash
that is stable is a per-device identifier under another name — the exact thing §E3 shows
re-links reports. The address is used in memory for rate limiting and is gone when the
request ends.

**R3. Geography is a counter the user can read, not something derived from the connection.**
*(Owner decision, 2026-11-29, O1.)*
The client reads the browser's time zone, keeps only its first segment (`Europe`, `America`,
`Asia`, …) and once per day bumps `active_day__europe`. *Why:* it travels in the visible
report, so the "nothing sent that you cannot see" promise holds; a server-side lookup from
the IP would be a fact about the user that never appears on their screen. It is a separate
counter and not a dimension on every other counter, so the totals answer "roughly where is
the audience" and cannot answer "which pages are popular in Europe" — that cross-tabulation
is what makes small cells identifying. *Cost:* continent-level only, and a VPN or a wrong
clock setting is taken at its word.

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

**R7. The wire shape becomes `{ v: 2, app, period, counts }`, and counts are deltas.** `app`
fixes defect 2; deltas fix defect 1. The client keeps, per period, what it has recorded and
what a successful send has already covered, and sends the difference. *Why deltas and not
"latest total per device":* a latest-total scheme needs the receiver to know which device a
report came from, which is the identifier R2 forbids.

**R8. The receiver is a Rust service inside croft-stack.** `croft-stack/tally/`, axum plus
SQLite, one manifest in `services/`, deployed by the existing Ansible roles. *Why Rust:*
croft-stack's language rule puts anything operational and internet-facing in Rust and
utilities in Python (`alpha/plans/croft-stack/README.md` § Languages); the broker beside it is
already axum 0.7. *Why in croft-stack:* DEPLOYMENT.md rule 1, and the broker and admit
services already ship from that repo's releases. *Rejected:* Umami or another packaged
analytics product (stores per-visit rows and a visitor hash — the opposite of R1); a
serverless function (a second deploy tool on a second platform, against rule 1).

**R9. The receiver only accepts names an app has declared.** Each app publishes its registry
as a static JSON file at its own origin; that file is also the public disclosure. The
receiver holds a pinned copy per app and rejects unknown or expired names. *Why:* the
endpoint is open to the internet, and without a list anyone can make it store arbitrary
strings. *Accepted limit:* anyone can still inflate a declared counter. No design that
refuses to identify senders can stop that; rate limits and a per-report ceiling bound it,
and the totals are read as indicative.

**R10. The time grain is a per-app dial: day by default, week or month by choice.** *(Owner
decision, 2026-11-29, O2.)* Each app declares its grain in the registry it publishes; the
library stamps reports at that grain and the receiver refuses a report finer than the app
declared. *Why a dial:* an app with a small or sensitive audience can choose a coarser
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
changes the default and M4 rewrites that doc. *Why not off by default:* at these audience
sizes opt-in yields too few reports to tell a dead page from an unlucky sample (§E8 puts the
threshold near 3,200 reporting visits a month). *Risk the owner carries:* European rules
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
Decided by agent (for override): `publish` runs once a day and writes only periods that have
closed, because a day's total that is still growing invites reading a partial number as
final, and the owner's live view is `show`. A fourth subcommand, `send`, posts a report from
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
now".)* The library export is `croft-pwa/tally`, the server program and its folder are
`croft-stack/tally/`, the tenant is `tally`, and the address is `tally.croft.ing`. *Why not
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
Decided by agent: the contract caps the number of names one app may declare, so a registry
cannot quietly grow to every possible pair (ten pages allow ninety); the cap's value is set
in M0 D6.

### Assumptions

- Traffic is small. At arecipe's modelled "small" profile (641 sessions a month) the proof
  found nearest-ten rounding destroys the dead-feature signal (§E8), which drives O5.
- `sendBeacon` loses reports: about 82% delivery at unload per the E61 fact-check. Deltas
  that stay in the ledger until a send is queued are the mitigation; totals remain a floor.
- The legal reading of "consent-exempt audience measurement" (CNIL) is the owner's to take;
  this plan does not assert compliance.

## Verified Assumptions

| Claim | How verified | Date |
|---|---|---|
| croft-pwa's flush is console-only | Read `src/measure/measure.ts` `logFlush` at `39756b4`; `grep -rn 'sendBeacon\|fetch(' src/measure/` → 0 hits | 2026-11-29 |
| Flush serialises cumulative counts | Read `buildFlush` → `serialiseFlush(store, period)` → `store.countsOnly()`; no sent-state key among the five `localStorage` keys | 2026-11-29 |
| Only `./pds-walker` is exported | Read `croft-pwa/package.json` `exports` | 2026-11-29 |
| arecipe app does not import the proof | `grep -rIl 'measure-proof\|/measure/' arecipe/src arecipe/package.json` → 0 hits | 2026-11-29 |
| fun has no measurement code | `grep -rIil telemetry fun` (excluding build output) → 0 hits | 2026-11-29 |
| arecipe CSP allows any https connect | `arecipe/scripts/build.mjs:264` `connect-src … https:` | 2026-11-29 |
| fun ships no CSP | `grep -rli content-security-policy fun` over `.mjs/.html/.ts` → 0 hits. **Sample of file types, not the deployed headers** | 2026-11-29 |
| croft-pwa CSP is an allowlist that must gain the receiver | `croft-pwa/build.mjs` `cspFor`, `connect-src 'self' …` | 2026-11-29 |
| Caddy on the box has no access log configured | Read `ansible/roles/caddy/templates/Caddyfile.j2` (no `log`), `grep` of `scripts/render.py` for a `log` directive → 0. **Not observed live**; Caddy error logs can still carry a remote address — M0 D1 | 2026-11-29 |
| Tenants are one manifest each; ports in use 8100, 8101, 8111, 8301, 8302, 8401 | `grep -hE '^(port\|name) ' croft-stack/services/*.toml` | 2026-11-29 |
| Identities 640–647 are taken | `ansible/roles/identity/defaults/main.yml` | 2026-11-29 |
| Off-box backup is not active | `croft-stack/docs/RUNBOOK.md` "rendered but not activated (R2 set aside)" | 2026-11-29 |
| Proof numbers (f1 0.989 → 0.008; 7.6% isolable; rounding threshold 1,600–3,200) | Read `arecipe/RUN-MEASURE-01-SUMMARY.md` §E3, §E8. Synthetic corpus, not field data | 2026-11-29 |

Unverified and carried to M0: cross-origin `sendBeacon` behaviour with a `text/plain` body
(no preflight) in Chromium and WebKit; whether arecipe and fun can install a git-pinned
package cleanly in CI; what the box's journal actually records for a proxied request.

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
- `fun/CLAUDE.md` — measurement and the per-game bundle rule (M6).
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
- **Rollback:** client side, the transport is a build-time setting; setting it back to
  console stops all sending. Server side, stop the unit; the apps' sends fail and the deltas
  stay in each browser's ledger.
- **Calendar:** none. M5 and M6 do not need M3 to be in production; they can ship recording
  and display first.

## Concurrency Map

Milestones M1 and M2 may run in parallel after M0: write-sets are in different repos
(croft-pwa, croft-stack) and they share only the wire contract fixed in M0. Shared-state
contract: neither edits the contract fixtures after M0 without the other's plan being
updated; neither touches the shared host. Re-entry check: the fixture file's sha256 recorded
in both child plans matches. M5 and M6 may run in parallel after M1 (different repos, no
shared state). Everything else is sequential: M3 needs M2's binary, M4 needs M1 and M3, M7
needs data from M4.

## Phases (milestones)

Each milestone below names its goal, owner repo, gate and the evidence that closes it. The
call chain, wiring test and write-set for each increment are written in that milestone's
child plan, where the three-file rule applies.

### M0: Discovery and the wire contract

**Goal:** close the unknowns and freeze what a report looks like before two repos build
against it.
**Discovery tasks:**
- [ ] **D1: What does the box record for a proxied request?** Probe: read-only, on the box,
  `journalctl -u caddy --since -1h` against a request to an existing tenant; look for a
  remote address. Success: a yes or no with the line quoted. Disposition: throwaway.
- [ ] **D2: Does a cross-origin `sendBeacon` with a `text/plain` body arrive without a
  preflight, in Chromium and WebKit?** Probe: a Playwright script against a local listener
  on a second origin. Success: request seen, method and headers recorded per engine.
  Disposition: keep-as-fixture (becomes the transport's e2e harness in M4).
- [ ] **D3: Does fun serve any CSP?** Probe: `curl -sI https://fun.croft.ing/` and a `meta`
  check on the built page. Success: the header or its absence. Disposition: throwaway.
- [ ] **D4: Can arecipe and fun install `github:CroftCommunity/croft-pwa#<sha>` and import a
  second export in CI?** Probe: a scratch branch in each, install, typecheck. Success: a
  green install with the lockfile's `resolved` line recorded. Disposition: throwaway.
- [ ] **D5: What first segments do real time zones produce?** Probe: enumerate
  `Intl.supportedValuesOf('timeZone')`. Success: the closed list of region counters,
  including where `Etc/UTC` goes. Disposition: keep-as-fixture.
- [ ] **D7: Which timing entries can a page read in each engine?** Probe: a Playwright script
  in Chromium, WebKit and Firefox reading navigation, paint and largest-contentful-paint
  entries on a built croft-pwa page. Success: a table of entry × engine, and from it the
  common tier's list and one set of bucket edges (R15). Disposition: keep-as-fixture.
- [ ] **D6: Write the contract.** The `v: 2` shape, the three period grains and the
  refuse-if-finer rule (R10), name grammar including the move pattern and the per-app
  name cap (R16), limits (names per report,
  count ceiling, body size), the registry JSON an app publishes, accept and refuse cases as
  golden fixtures. Disposition: promote (croft-pwa owns the fixtures in M1; croft-stack
  holds a hash-pinned copy with a drift test in M2).
**Done when:** D1–D5 and D7 are answered in Verified Assumptions with evidence, the contract and
its fixtures are written, and every BLOCKING question below is resolved.

### M1: The client becomes a library (croft-pwa)

**Goal:** `croft-pwa/tally` is an export another app can install, and it fixes the four
defects.
**Scope:** `src/measure/` renamed to `src/tally/` with its tests, storage keys and docs (R14);
registry passed in by the app; `v: 2` payload with `app`; the sent-ledger and
delta flush; a transport port with two adapters (console, beacon), console still the
default; bounded local history and a clear control; the sharing default flipped to on as a per-app
setting (R11); the panel renderer exported; the
common timing tier and the start/stop helper for app-declared timings (R15), the
once-a-day region counter, and declared-move counting with a local-only previous-page
memory (R16); croft-pwa's own Metrics page
re-pointed through the export path.
**Wiring test (milestone level):** an e2e on croft-pwa's Metrics page that records, flushes,
records again and asserts the second payload carries only the difference — through the
package export, not a relative import.
**Done when:** a scratch consumer installs the export at a commit and renders the panel;
`npm run test` is green; mutation testing has run on the ledger and the validator with each
survivor classed equivalent or real.
**Validation:** moderate — gate plus the built site exercised by hand in a browser.
**Depends on:** M0.

### M2: The receiver (croft-stack)

**Goal:** a binary that accepts a valid report, adds it into totals, and refuses everything
else.
**Scope:** `POST /v1/report`; contract validation against the pinned fixtures; per-app
origin and declared-name checks; totals in SQLite keyed `(app, period, name)`; no report
rows, no address, no arrival time written; in-memory rate limit; `/healthz`; no read route
(R12); the `show`, `publish` (static JSON only at this milestone) and `send` subcommands
over one query layer; the small-count floor applied by `publish` and never by `show` (R13); structured logs that carry counts and refusal reasons and never an
address; the refusal matrix registered per ENFORCEMENT.md.
**Wiring test (milestone level):** start the built binary, post each golden fixture over
HTTP with `send`, read the totals back with `show` and from the file `publish` writes, and
assert the two agree; assert no HTTP route returns totals; then open the database file and assert it contains
no table other than totals and no column that could hold an address or a timestamp.
**Done when:** every accept and refuse fixture behaves as the contract says through the
running binary; `cargo test`, clippy and fmt are green on the pinned toolchain; mutation
testing has run on the validator.
**Validation:** broad — gate plus a local run driven by the M0 D2 harness.
**Depends on:** M0. Parallel with M1.

### M3: Deploy the receiver (croft-stack, shared host)

**Goal:** the receiver answers on its hostname on staging, then production.
**Scope:** `services/tally.toml`, an identity and a port from the registries, the
hardening profile, the totals database classed `canonical` in the data profile (O10), the
`publish` timer and its output directory, the Caddy vhost serving
that directory (with whatever D1 shows is needed to keep addresses out
of the journal), the cgroup limits, the runbook section.
**Done when:** built → merged → deployed → observed: a report posted from outside the box
appears in `show` on the box and, after the timer fires, in the published file fetched
from outside; and a read of the box's journal for that request shows no
address. Staging first; production on the owner's go.
**Validation:** external write — dry run (`--check`), one supervised converge, read-back.
**Depends on:** M2; a claim on the shared host; the owner adding the DNS record (R14).
**Accepted risk (O10):** no off-box copy of the totals while R2 is set aside; the runbook
section says so in plain words.

### M4: Close the loop on croft-pwa

**Goal:** croft-pwa, the reference app, really sends, and its Metrics page shows what was
sent and when.
**Scope:** beacon transport enabled by build setting; CSP `connect-src` gains the receiver;
the consent behaviour per R11 (on by default, off switch in settings, Global Privacy
Control honoured); a "last sent" receipt list on the Metrics page; the e2e that
asserted "no request leaves" replaced by one asserting exactly one request, to exactly one
host, with exactly the previewed body.
**Done when:** a real visit to the deployed site moves a number in `show` on the box,
and with sharing off no request is made.
**Validation:** broad — hermetic e2e against a local receiver, plus one `:live` run.
**Depends on:** M1, M3.

### M5: arecipe

**Goal:** arecipe records its own pages and features and shows them on a "Usage data" page.
**Scope:** install the library at a commit; arecipe's registry (starting from the proof's
YAML list, as a typed module); record calls in the page entries; the panel linked from
settings; the published registry JSON; timings on the pages the proof named.
**Done when:** the arecipe gate is green and the deployed app's page shows live local
counts and the exact next report. Sending turns on only after M4 is observed on croft-pwa
(O8).
**Depends on:** M1. Parallel with M6.

### M6: fun (the games)

**Goal:** each game reports that it was opened, started and finished; the shelf shows the
same panel.
**Scope:** as M5, with one registry section per game, honouring fun's rule that a game's
files belong to that game.
**Done when:** the fun gate is green and the settings sheet shows the panel with per-game
counters.
**Depends on:** M1. Parallel with M5.

### M7: Reading it

**Goal:** the owner can answer the four questions from a page.
**Scope:** `publish` gains an HTML renderer beside its JSON one (R12), showing per app: pages ranked by
count; declared metrics with zero (the dead list comes from the registry, not the data);
timing buckets as a distribution; active days by region. Small counts per R13.
**Done when:** the published page shows real totals for at least two apps, and `show` prints
the same numbers.
**Depends on:** M4, and M5 or M6 sending.

### M8: Close-out

Outcome summary; E60 status; SHARED-CODE register rows; the `arecipe/measure-proof` pointer;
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
| O10 | ~~The receiver's totals are not backed up off the box while R2 is set aside. Accept?~~ | **RESOLVED 2026-11-29 (owner): accepted for now.** Tally's database is classed `canonical` in its manifest from day one, so it joins the off-box backup when that is switched on for the box, with no rework. Until then a lost box loses the history of totals and nothing else; browsers hold their unsent deltas (R7) | resolved → M3 scope |

Decided by agent (listed for override):
- Receiver in Rust inside croft-stack (R8), because of the repo's language rule and DEPLOYMENT.md rule 1.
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

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/discovery/alpha/plans/2026-11-29-plan-usage-measurement-roadmap.md`

- Plan path: as above once landed; until then
  `worktrees/usage-measurement/discovery/alpha/plans/2026-11-29-plan-usage-measurement-roadmap.md`.
- Base: discovery `df94a99`; re-check with `git -C discovery log -1 origin/main`.
- Branch / worktree: `claude/usage-measurement-roadmap` in `worktrees/usage-measurement/discovery`.
- Pass file: `~/.claude/coding-agents/skills/phase-plan/pass2.md`.
- Commit OK: workspace standing rule — commit on the feature branch, push and open the PR
  without asking, ask before merging. Covers this plan's doc edits only.
- Locked decisions: R1–R16. R3 and R10–R16 are owner decisions (O1–O7, O9); O8 fixed the order.
- Open items: none. All ten owner questions are answered.
- Risk targets for Pass 2: (1) R1's claim that totals-only closes the singling-out residual
  — check small cells in public totals (one device, one day, one rare counter); (2) the
  delta ledger under a lost beacon and under two tabs open at once; (3) whether the
  "user can see everything sent" promise survives the transport's own headers (User-Agent,
  Origin, Referer); (4) abuse of an open endpoint; (5) R16 moves under two tabs, the back button and a
  restored page, and whether a rare declared pair on a quiet day is a small cell R13 fully covers.
- Next deliverable: Pass 2 findings folded in. Done when the Review Log has a
  `Pass 2: Independent review` entry and no BLOCKER stands.
