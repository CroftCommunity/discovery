# Prompt — independent review of the async-messaging plan, then take over and continue

Copy everything below the rule into a fresh session opened at `/Users/cpettet/git/chasemp/CroftC`.
Written 2026-11-29 by the session that authored the plan (croft-1b [f0f1ec]); that session ends
when this one starts. The prompt is comprehensive but still a pointer: the canonical rules live
in `discovery/AGENTS.md`, `CroftC/.claude/COORDINATION.md`, `TRACKING.md`, `VERIFICATION.md`.

---

You are taking over the `drystone-apply` feature from a session that has ended. Two jobs, in
order: first an **independent review** of a plan and the thinking behind it, hunting gaps and
issues; then **continue the work** from where it stopped. Do not start the second job until the
owner has walked the review with you.

Open by stating, in one line each: the model and effort you are running on, your permission
mode, and the name you will answer to on `ListAgents`. Every subagent you spawn runs on your own
model, passed explicitly (`~/.claude/CLAUDE.md` § Subagent Model Selection).

## 0. Reconstruct before your first edit (COORDINATION.md)

Run and report what you find, in this order, before reading anything else:

```
git -C discovery worktree list
git -C worktrees/drystone-apply/discovery status --porcelain
git -C worktrees/drystone-apply/discovery log --oneline -5
git -C discovery log --oneline -5 origin/main
ls .coordination/claims/
cat worktrees/drystone-apply/FEATURE.md
```

`worktrees/drystone-apply/` is the claim for this feature. Take it over: edit the `session:` line
of its `FEATURE.md` to your name and today, and add one status line saying the review has begun.
Call `ListAgents` and message any live peer whose scope touches `discovery/beta/drystone-spec/`,
`croft/`, or the release path before you touch those.

Standing constraints, all from the owner, none negotiable:

- Never run `gh auth switch`. Inside `~/git/chasemp/*` plain `gh` is already the right account;
  verify with `gh api user --jq .login`.
- Credentials: locations only, never values, in any file that commits. Never commit a `.env`.
- Never commit to a shared main. All work in the worktree; landing is a PR with a merge commit;
  push and open the PR without asking; **ask before merging** unless told to land it.
- On release signing the owner said: *"a, make sure you use github secret storage"* — the
  keystore and its passwords live in GitHub Actions secrets, their names recorded in croft
  `ops/RELEASING.md`, values never, one offline backup held by the owner.
- Ledgers for any walk go beside `FEATURE.md` in the worktree, never in the session scratchpad
  (a scratchpad ledger vanished across a week's pause once).
- When the owner answers in a word or a line, echo in one line what you took it to mean before
  acting (`coding-agents/CLAUDE.md` § Explaining Design and Protocol Work).

## 1. What you are reviewing

The owner redirected the Drystone work on 2026-11-29 from helpers back to the kernel. Verbatim,
as recorded in the proposals document § Owner decisions, "Direction, 2026-11-29":

> *"think back to the base case, two clients in a room … local Wi-Fi or even one phone acting as
> a hotspot … the app has to have the ability to store and forward locally itself and have rules
> there, regardless of a [CISS] server … try and retry"*; *"two clients and a client in a client
> group. What is the centerless, local-authority core functionality here? Let's spec that out and
> build that"*; *"credibility is derived from a human and it doesn't rely on any kind of … big
> tech broker, either to work in the base case or to judge provenance"*.

The standing principle the owner set for every milestone: *all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.* The base case is "always
possible", never necessarily first: *"the desire for [a helper] doesn't preclude the desire for
the base case to be the base case always possible … keeps helpers as helpers."*

The authoring session turned that into a plan the same day, landed as DRAFT (discovery #74,
merge `438e0c6`). The owner has **not** yet read it end to end; the status flip to ACCEPTED is
owed after they do. Your review happens before that read, so the owner reads a plan that has
already been challenged once.

Read in this order. Everything is relative to `CroftC/`.

1. `discovery/alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the plan. Six
   milestones M0–M5, a nine-rung base-plus ladder B0…B+8, three harness tiers, a proxies table,
   and three living sections (Decision log, Open questions, Learnings and course changes).
2. `discovery/alpha/plans/REVIEW-async-messaging-grounding-2026-11-29.md` — seven read-only
   grounding sweeps (M0 vocabulary, M1 outbox/simulator, M2 testbed/release, M3 persona/pairing/
   archive, M4 devices/Android, G groups/governance, H harness/maintainability), facts with
   path:line citations. **Read this only after you have formed your own view of the plan**, then
   use it to check what the sweeps missed and whether their citations hold.
3. `worktrees/drystone-apply/ROADMAP-DECISIONS.md` — the walk ledger: decisions 1–13 with the
   owner's verbatim quotes, the owner's ten answers to the open questions, the corrections the
   grounding forced, and the four review-item outcomes. The owner's words are here; the plan's
   paraphrases of them are what you are checking.
4. `discovery/beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` — the 46
   true-up proposals with owner decisions on all 46; § Owner decisions items 27 (retention,
   settled) and 39 (T7 wall-clock, **still held**), and the "Direction, 2026-11-29" paragraph.
5. The sources the plan is bound by: `discovery/beta/impl/delivery-layer/08-experiment-methodology.md`
   (rungs A/B/C; a bare CONFIRMED is inadmissible), `discovery/beta/drystone-spec/conventions-and-decisions.md`
   A.9 (the evidence ladder: `Verified`, `Verified-RFC`, `Modeled`, `Measured`, `Established`,
   `Design`, `Synthesis`, `Load-bearing, unearned`), `CroftC/.claude/VERIFICATION.md`,
   `CroftC/.claude/TRACKING.md`, `CroftC/.claude/PATTERN.md`.
6. The spec itself where the plan cites it: `discovery/beta/drystone-spec/part-1-*.md`,
   `part-2-certifiable-design.md`, `implementation-profile.md`. Chase every § the plan leans on.
7. The code the plan grounds in. Minimum: croft `core/chat-core/src/{model,update}.rs`,
   `ports/store-redb/src/local.rs` (the "local truth" table), `ports/transport-iroh/src/{transport,pairing}.rs`
   (`PairingBlob` v2), `ffi/src/link.rs` (the `Link` surface), `android/app` and `android/social`,
   `ops/RELEASING.md`, `ops/JOURNAL.md`, the runbook §17 cellular measurements, `.github/workflows/`;
   discovery `alpha/experiments/drystone-convergence/` (`RESULTS.md`, `src/`, `tests/`) and
   `alpha/experiments/croft-chat/` (`croft-chat/src/anti_entropy.rs`, `RUN.md`,
   `scripts/x2-fault-injection.sh`); CISS as the meer reference; connect for the published-record
   noun. Read the code, not the sweeps' description of it.

## 2. The review — what to hunt

The owner added three asks on 2026-11-29 that the review MUST cover as their own sections: UI/UX
and the apps, a full grounding pass across plans / built / protocol, and verification of the
testing harness. They are spelled out below.

Produce findings, not a summary. Each finding carries: location (file:line or § and task id),
the claim as written, what the evidence actually shows (your own citation), severity, and a
proposed fix or the question for the owner. Severity scale, reused from the beta fact-check
reports: **blocker** (the plan would build the wrong thing or violate a standing constraint),
**major** (a milestone cannot exit as written, or a decision rests on a misread of the owner),
**minor** (wording, tag, ordering, missing cross-reference). Count them in the header line.

Probe at least these, and anything else you find:

**Thinking.**
- Does the plan actually honor the standing principle at every rung, or does some milestone quietly
  require a helper, a relay, a clock, a push service, or a published record to pass?
- Is "base case always possible" preserved when helpers turn on (M5), or does M5's success
  criterion let the helper become load-bearing?
- Where does local authority meet the real world: device loss, key loss, a stolen phone, a
  persona rotation, a member who never comes back. Is each either in a milestone, an open
  question with a recommendation, or explicitly out of scope with a reason? Silence is a finding.
- The self ring (own devices): does the plan cover a message sent from one device appearing on
  the others, and a device catching up safely from another device, with no third party? It
  claims §6.6.5/§6.8.1 already answer the safety; check that claim against the spec text and its
  evidence tag.
- Governance in the group of seven: fork-not-verdict, local follow policy ("always follow Bob"),
  departure, ban, dormancy, re-entry. The spec is supposed to carry all of these; confirm each is
  cited to a § that says what the plan says it says.
- Abuse and resource bounds with no server: unbounded hold, storage growth, a hostile peer
  flooding a seven-member swarm, a client that never erases. Where does the plan put limits, and
  are they local decisions?

**Plan structure and method.**
- Every milestone has Goal, Grounding (HAVE / PLANNED / SPEC SAYS / PRACTICALS VS PROTOCOL),
  tasks with Probe/Success/Disposition/Gates, "What we expect to learn or settle", "Questions
  this milestone is expected to raise", Exit. Check each is substantive, not a heading filled to
  pattern. A Success line that cannot fail is a finding.
- The ladder B0…B+8 against the milestone table: is every rung reachable by some task, and is
  every task on some rung? Orphans either way.
- The three harness tiers (T1 in-process simulated clock and seeded RNG; T2 multi-process iroh
  loopback with fault injection; T3 devices) against the owner's ask for **variety AND scale**:
  config combinations and edge cases on one axis, how many / how much / how fast on the other.
  Which cells of that grid have no scenario? The group of seven and a 7/14/21 sweep are the only
  scale points named; is that enough to learn the shape, and is "a year of daily retries" (the
  owner's test case) actually exercised by any tier?
- The proxies table (decision 5): for each thing declared untestable, is the proxy well-defined
  and explicit, and does the plan say what a proxy result may and may not retire (rung B never
  retires a rung-A `[confirm]`)?
- Maintainability as a first-class deliverable (decision 6, five items): are the five items
  concrete enough to be checked, and is each a gate somewhere? The owner named debugging,
  troubleshooting, extensions, and integrity; map the five items to those four and report any
  that is only named.
- Release path (decision 7, M0.5): no release workflow and no signing key exist today; three
  documents disagree about how v0.5.0 was signed. Check the plan's account of this against
  `ops/RELEASING.md`, `ops/JOURNAL.md`, the runbook, and `.github/workflows/`. Then check that
  the M0.5 task as written cannot leak a secret value into a committed file.
- Recovery after restart (M2.1) and the first release's required rung (M2.6): the owner asked
  *"can we fix that instead?"* Is the fix specified well enough to build (persisted peer
  addresses plus sync-on-connect), and does the spec gain a floor that does not depend on mDNS?
- The persona-bound invite (decision 9, M3.7, five paths): are paths 1–5 mutually exclusive and
  jointly exhaustive? Does path 2 (signed invite verified against a stored binding) say what a
  recipient does when the signer's binding is unknown, stale, or revoked? Is the surfacing work
  ("how to surface decisions being made to the user and trust boundaries") a task or a wish?
- T7 and local time (decision 8, M0.2): the owner's answer is that a device's own clock is
  authoritative for its own operations and that retry cadence does not violate the principle.
  The draft T7 wording is in the proposals document (its open-threads note, item 39). Check that
  M0.2 and that draft say the same thing, and that neither lets a local clock decide standing,
  ordering, or validity.

**UI/UX and the two apps.** The owner's ask, verbatim: *"think on UI/UX and the apps and whether
we have a basic plan to build from, some research may be required."* The plan is protocol- and
harness-shaped; check whether it gives anyone a basis to build the screens.
- What the two personas actually see at each rung: pairing by QR, a message held with no path,
  a message offered and not yet delivered, one that lapsed, a peer that has not been seen for N
  days, a fork with two lineages to follow, a device joining the self ring, an invite that fails
  verification (M3.7 paths 3–5). For each, is there a named surface, a string, or a mock owed, or
  nothing? Every state in the delivery vocabulary (held / offered / delivered / lapsed) that has
  no user-visible rendering is a finding; so is a rendering that promises what the protocol cannot
  ("forever", "sent" into an empty swarm).
- The plan's "surfacing decisions being made to the user and trust boundaries" (decision 9): turn
  it into the list of decisions the app makes on the user's behalf and the ones it must ask about,
  and say which milestone owes each surface.
- Ground this in what exists: `croft/android` (the one Croft Call app, contract v2) and the
  `social` app on the shared Rust core through `croft-ffi`; `CroftC/.claude/DESIGN.md` →
  `croft-pwa/docs/DESIGN.md` (the sign-in surface is a pattern; the noun is "atmo provider");
  `CroftC/.claude/MOCKS.md` (an approved frame is a capture of the engine, Current beside
  Proposed, handed over as a full path on disk); `croft-pwa/docs/MOBILE-FIRST.md` (44 px tap
  floor) and `ACCESSIBILITY.md`; the settings-copy rule (plain product nouns, no metaphor, betas
  off by default). Say whether a basic UI plan exists anywhere for the messaging app, and if not,
  what the smallest plan that lets M1–M4 ship their screens would contain. Research outside the
  workspace is in scope where the local-first field has settled answers (how peers show
  unsynced/pending state, how multi-device catch-up is surfaced, how out-of-band invites are
  presented and verified); cite what you read, and separate what the field does from what
  Drystone's principle permits.
- Deliver the UI/UX finding as its own section of the review: have / missing / recommended, and
  whether a sibling plan is owed before M1 or can wait for M3.

**Full grounding pass.** The owner's ask, verbatim: *"do a full grounding pass between our plans,
what's been done already, and the drystone protocol files."* The seven sweeps were done by the
authoring session against its own plan; redo the triangulation independently.
- Three corpora: the plans (this plan, `croft/plans/*`, the proposals document, the convergence
  harness `RESULTS.md`, the queue plan `discovery/alpha/plans/2026-09-14-plan-workspace-triage-queue.md`,
  the session-state plan croft #29 which is ACCEPTED and unstarted); what has been built (croft
  main, croft-stack main, CISS, connect, the Android apps, the runbooks and JOURNAL); and the
  protocol files (`discovery/beta/drystone-spec/*`: Part 1, Part 2, implementation profile,
  conventions-and-decisions, `EVIDENCE-MAP.md`; `discovery/alpha/experiments/SPEC-DIVERGENCE-REGISTER.md`;
  `discovery/beta/impl/*`).
- For every HAVE in the plan, confirm it in code at path:line as of your date. For every GAP,
  confirm nothing on any main already fills it (a plan that rebuilds a thing that exists is a
  finding). For every SPEC SAYS, confirm the § and its evidence tag; for every PRACTICALS VS
  PROTOCOL, say which side the plan sides with and whether the spec edit it implies is already
  queued in the application pass.
- Collisions: the session-state plan (croft #29) and this plan both touch `chat-core`'s model and
  the Android shell; the one-stream parent plan's R5–R8 are unstarted; E128 (tracing sink) is
  named as a prerequisite elsewhere. Name every place two plans claim the same surface or one
  assumes work the other has not started, and propose the ordering.
- Produce a grounding matrix as a section of the review: one row per plan claim, columns Claim /
  Where stated / What exists (path:line) / Spec § and tag / Verdict (holds / stale / wrong /
  unverifiable), so the owner can see the plan's footing in one table.

**The testing harness — will it give the confidence we need?** The owner's ask, verbatim: *"do
some basic verification about how the testing harness will be done and if it's missing needed
functionality and if what's defined gives us the confidence we need."*
- Start from what exists: `discovery/alpha/experiments/drystone-convergence/` (the harness, its
  scenario format, R1–R3, `RESULTS.md`), `discovery/alpha/experiments/croft-chat/` (the RBSR
  reconciler `anti_entropy.rs`, the two- and four-process real-gossip runs in `RUN.md`, the X2
  fault-injection script), the croft test suites and `core-purity` CI,
  `discovery/alpha/experiments/EXPERIMENT-BACKLOG.md`, the fun/forage harness patterns if any
  transfer, and `08-experiment-methodology.md`. Say precisely what the plan proposes to reuse,
  extend, or build new for each of T1, T2, T3, and whether that is stated or assumed.
- Missing functionality to check for by name: a simulated clock the scenario controls (T1); a
  seeded RNG with the seed in every failure report; fault injection at the transport seam
  (partition, delay, reorder, duplicate, drop, restart) and whether T2 can actually inject it
  through real iroh or only around it; a scenario format shared between tiers so the same case
  runs at T1 and T2; a way to run a scenario for "a year" in simulated time; a multi-process
  orchestrator for seven peers with per-peer logs; capture of device logs (E128 does not exist
  yet, so T3 has no tracing sink); a diagnostics export the owner can hand to a session; a
  regression gate that fails CI on a convergence or delivery-state regression; and an
  invariant checker (every held message is delivered or lapsed, never both, never neither; no
  duplicate delivery; self-ring convergence) that runs under every scenario, not only the ones
  written for it.
- Confidence: for each milestone's Exit, ask which tier produces the evidence, what rung the
  verdict will carry, and what the plan would wrongly believe if that tier is green but wrong
  (`VERIFICATION.md`'s four false-green shapes). A green suite is not a verdict. Say what the
  harness as defined can and cannot tell the owner, and the smallest additions that close the
  gap between those two.
- Where you can, verify by running: build the convergence harness, run an existing scenario, and
  read its output end to end. Note what you ran and what you saw; a harness you could not build
  is itself a finding.

**Fidelity to the owner.** For every row of the Decision log and every milestone principle line,
find the owner's words in the ledger and judge whether the plan's paraphrase is faithful. The
authoring session already caught two over-reads ("first and always"; "nothing disappears
silently") and two wrong assumptions (cellular fails; signing CI exists). Assume there are
more. Anything the plan states as the owner's call without a quote behind it is a finding.

**Evidence discipline.** Every `Verified`, `Measured`, `Modeled` the plan relies on: find the
tag in the spec or RESULTS file and confirm the evidence it points at exists and is about the
same claim. The sweeps flagged one unearned tag (§6.7 on backgrounded-device history); look for
others. A plan task that would "earn" a tag must name the rung it will produce.

**House rules.** Problem Statement, Approach, Reasoning present and load-bearing; no `-N`
ordinal on the plan file; Status line present; TODO pointers filed in the owning repos or listed
as owed in § Documentation impact; nothing new designed that belongs in the application pass.

Fan out read-only agents for the code and spec sweeps if it saves time, one per area, each
told the files and the question and nothing of your hypothesis. Save their reports beside the
worktree's `FEATURE.md` under `grounding/review-2/`, not in the scratchpad. The REVIEW companion's
format (HAVE / PLANNED / SPEC SAYS / PRACTICALS VS PROTOCOL / GAPS, path:line) is the format.

## 3. Deliver the review

Write `discovery/alpha/plans/REVIEW-async-messaging-independent-<date>.md` in the worktree:
header line with counts (blockers / majors / minors), then findings most severe first, each in
the shape above, then the three owner-asked sections (UI/UX and the apps; the grounding matrix; the harness
verdict), then a short section "What the plan gets right that the owner should not let a
later edit undo", then "Questions only the owner can answer", numbered, each with the
recommendation that lets work proceed if they do not answer.

Then walk it with the owner **one item at a time, in plain English, with context**, the way the
plan's own review was walked: lead with the decision and its options, mechanics after, no domain
noun in the question without a one-line gloss. Save each answer to
`worktrees/drystone-apply/ROADMAP-DECISIONS.md` the moment it is given, with the owner's words
verbatim, before asking the next. Minors you may batch into one message; blockers and majors go
one per message.

Fold the agreed changes into the plan in the worktree, append a "Pass 1" entry to its § Review
Log, add rows to § Decision log and § Learnings and course changes as the walk produces them, and
land the review report and the plan edits together: rebase onto `origin/main`, push, open the PR
with the Claude-Session trailer, **ask before merging**. The plan stays DRAFT in that PR; the
owner says when it is ACCEPTED, and that flip is its own one-line PR.

## 4. Continue — the queue after the review, in order, each gated

Do not start any of these until the owner has walked the review. Each starts only when its gate
is met; report "waiting on <gate>" rather than starting early.

1. **ACCEPTED flip** — gate: the owner says so after reading the whole plan. One-line PR
   changing the Status line; update `CroftC/.claude/CLAUDE.md` § Current focus in a separate PR
   to the meta-repo (it is a shared doc layer; same PR rules).
2. **T7 wording (item 39)** — gate: the owner has read the draft T7 text in the proposals
   document's open-threads note and M0.2, and confirmed or amended it. Record the decision in
   § Owner decisions of the proposals document, move item 39 from "held" to its decision, update
   the two status lines that say "T7 still open" (proposals document header; `generated-prompts/README.md`
   entry for the true-up prompt), and release the held croft-stack TODO row.
3. **The application pass** — gate: T7 settled. Edit Part 1, Part 2, the implementation profile,
   their companions and changelogs **only per the recorded decisions** in § Owner decisions
   (all 46) plus the plan's M0.1–M0.4 as new items; design nothing new. File the TODO pointers
   the proposals document lists under "New work the walk created, by home" in croft, croft-stack,
   CISS, connect and CroftC. Same worktree, one PR per repo touched, ask before merging each.
   The discovery plan "identity flows from the persona" is a sibling owed by this pass; write it
   as a DRAFT plan file, not inside the spec.
4. **M0** — gate: plan ACCEPTED. M0.1–M0.4 are spec vocabulary (held/offered/delivered/lapsed,
   hold window and schedule, the sender obligation, T7's two rules) and land with the application
   pass. **M0.5 is croft work and gets its own worktree** (`worktrees/release-path/croft`,
   branch `claude/release-path`, its own `FEATURE.md`): generate the keystore, store it and its
   passwords in GitHub Actions secrets, record the secret names in `ops/RELEASING.md`, build the
   release workflow for both Android apps, reconcile the three documents that disagree about
   v0.5.0's signing, hand the one offline backup to the owner by a channel that never touches the
   repo. The first release must pass the restart-and-recover rung (M2.1/M2.6), so M0.5's workflow
   lands before M2 but its first tag waits for M2.6.
5. **M1 onward** — gate: M0 done. Follow the plan; TDD is non-negotiable in croft (`coding-agents/CLAUDE.md`);
   every scenario result states its rung in the verdict line; every `Measured` or `Verified` the
   work earns gets an EVIDENCE-MAP row pointing at a scenario and a RUN.

Throughout: the three living sections of the plan are kept current as part of every PR that
touches the work, the owner's framing being *"what did we learn … what changed course as we
identified academic versus functional realities."* Report only this feature's open items when
asked what is left; other sessions' work is theirs.

## 5. Known facts you should not have to rediscover

- Discovery `origin/main` has moved past the plan's landing (tally plans, #75–#77); rebase before
  any push. The worktree branch `claude/drystone-apply` has been merged once already (#74).
- The croft client today: `chat-core` has one send state (`OPTIMISTIC`), no outbox, no
  sent/delivered/failed; transport-iroh runs LAN gossip with `RelayMode::Disabled`, the swarm
  does not survive a restart, there is no mDNS, no discovery, and a send into an empty swarm
  reports success. `PairingBlob` v2 carries no persona field. There is no release workflow and no
  signing key anywhere; releases are hand-cut and debug-signed. `core-purity` CI bans
  `SystemTime`/`Instant` in the core; `LamportSource` is the only time port. The RBSR reconciler
  exists only as a `Modeled` discovery experiment (`alpha/experiments/croft-chat/`), not in croft.
  Croft's layout is `core/`, `ports/`, `ffi/`, `bin/`, `android/`, not `crates/`.
- The cellular direct path was measured working (Pixel LTE to Wi-Fi, holepunched both ways within
  about five seconds, runbook §17). Do not re-assume it fails.
- The retention thread (item 27) is settled with four owner calls; do not reopen it.
- Test devices: Samsung (Wi-Fi only) and Pixel (cellular, borrowed); claim via `TESTBED.md` and
  `bash .claude/bin/device-queue.sh --have samsung` before any device run; re-sign-in is step 0;
  a reinstall over the released APK clears the phone's identity.
