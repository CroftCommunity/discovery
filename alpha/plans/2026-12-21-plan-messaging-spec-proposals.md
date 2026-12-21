# Messaging with no centre — the spec proposals (status words, primary device, clocks, follow rules)

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
next Pass 2 (independent review). This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M0 (tasks M0.1–M0.4).
**Waits on:** true-up item 39 (T7), which is held; the owner, for each walk.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** every Success and Exit states `tag (fidelity rung, stand-ins)` in the spec's A.9
terms (plan decision 23). **Paths:** paths starting `core/`, `ports/`, `ffi/`, `android/`, `ops/` or `docs/` are in the croft repository.

## Problem Statement

The Drystone spec gives the sender no words for what happened to a message. None of "sent",
"held", "offered", "delivered" or "abandoned" is defined in Part 2 as a sender-side message
status (the words occur in prose with other meanings; counts in § Verified Assumptions row 5);
"dial-home acks" are named once and never defined. The first draft of the parent plan defined `delivered` so that it would show
when only the author's own tablet, or a helper, had the message (review B3). The clock principle
(T7) is held open as true-up item 39, and nothing says whose clock measures a Group's liveness
window. The "always follow Bob" rules the owner asked for exist only in a parked thinking note
that contradicts true-up decision 33. The profile claims a mode the social app does not run.

## Approach

A short proposals document beside the true-up, walked with the owner one decision at a time and
then applied to Part 1, Part 2 and the profile by the application pass. It starts from the
owner's answers of 2026-12-21 (parent plan decisions 16, 17, 21, 35), which are quoted in the
tasks below. Nothing here is code.

## Reasoning

These are new spec design. The worktree's own rule bars the application pass from designing
anything, so they cannot ride it directly (plan decisions 35, 39). They come first because the
delivery engine's state machine, the app's status strings and the diagnostics export are all
built on these words; a wrong word here is rebuilt three times.

## Verified Assumptions

Checked 2026-12-21 against discovery `origin/main` `1c3be6b` (the worktree HEAD is the same
commit) and croft worktree HEAD `739c50a`. `P2` is `beta/drystone-spec/part-2-certifiable-design.md`;
`TU` is `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`. Anything not
listed here is unverified.

| # | Claim | How it was checked |
|---|---|---|
| 1 | The true-up's owner decisions are one numbered line per item under `## Owner decisions` (TU l.68), and items 21, 23, 24, 26, 27, 31, 33 and 39 say what this plan says they say | Read TU l.68-131 in full. 21 = T-6-7 three-state send seam; 23 = T-6-9 fan-out models enumerated, profile declares; 24 = T-6-10 session control; 26 = T-6-12 dedup before MLS; 27 = T-6-13 retention, "settled 2026-11-29"; 31 = T-7-2 the live-signal MUST; 33 = T-7-4 fork not verdict, "neither a hash"; 39 = T-10-1 "held open for discussion" |
| 2 | The held T7 draft is at TU l.134 and reads as M0.2 quotes it (the task's ellipsis elides "leases, timeouts, freshness windows, retry" and the clause "able to affect only whether and when a node is heard, never the authority or validity of what it says") | `sed -n 134p` on TU, read in full |
| 3 | T7 lives today in the P2 §10.3 table at l.1860: "Not require a wall-clock for any authority-bearing decision", pointing at Part 1 §2.0.1 | `sed -n 1860p` on P2; `grep -n '\bT7\b'` on P2 and Part 1: P2 l.544, 1860, 1880, 1914; no hit in Part 1 |
| 4 | P2 l.2158 states "retention ≥ the liveness window, a per-Group governance value" and does not say whose clock measures the window | Read l.2158 |
| 5 | No delivery-status vocabulary exists in P2. Whole-word, case-insensitive line counts: sent 5, held 54, offered 3, delivered 7, abandoned 0, lapsed 1, "primary device" 0, "hold window" 0, "hold schedule" 0, "horizon" 11 | `grep -ciE` per word on P2; every hit for sent, offered, delivered and lapsed read (l.264-2436): all are prose with other meanings; none defines a sender-side status |
| 6 | "dial-home acks" appears once in P2, at l.940 in §6.10.4 (heading l.936), undefined; "dial-home" appears on 4 lines (728, 730, 940, 2788) | `grep -c 'dial-home acks'` = 1; `grep -n 'dial-home'` |
| 7 | "Exactly-once" appears on 2 lines of P2 (724, 842), both describing the selector's floor, not a sender status | `grep -niE 'exactly-once'` |
| 8 | §7.6.5 (heading l.1345) carries the standing-preference sentence at l.1357 as MAY; the subject "MUST NOT be given a 'both' option" is at l.1369 (in §7.6.6, heading l.1361) | Read both lines and the headings between l.1340 and l.1430 |
| 9 | The protocol/product division is §7.6.9 (heading l.1399; l.1411 and l.1417) | Same heading read. The plan said "§7.6"; corrected in place |
| 10 | §9 is at P2 l.1680 and names the profile as the declaration artifact at l.1688; the profile says the same at l.17-25 | Read |
| 11 | The profile's croft reference column says "Deployment mode: Mode 1 (relay + meer; relay.croft.ing)" at `implementation-profile.md:133`; TU l.1267 records it as a mismatch; TU l.226 records that the social port configures no discovery service | Read all three lines |
| 12 | The follow-policy grammar exists only in `alpha/thinking/the-shape-of-disagreement.md:113-131`; its header (l.8) says "Nothing here is committed to Part 2"; `follow_canonical` is described there as "smaller-hash" (l.120) | Read l.1-12 and l.113-131. `grep -rIl follow_canonical`: 4 files in discovery (that note, this plan, the parent, the grounding review), 0 in croft |
| 13 | chat-core has `Standing{Seated, PendingResolution, Voided}` (`core/chat-core/src/model.rs:37-46`), `OPTIMISTIC` as the only send state (l.76) and `fork: Option<String>` (l.97) | Read those lines in the croft worktree |
| 14 | The social app's fork banner is `blocking = true` (`android/social/src/main/java/ing/croft/social/Rendering.kt:80-86`) and the Send control is disabled while it shows (`SocialScreen.kt:113`) | Read both |
| 15 | The true-up's T series ends at T-6-15, T-7-6 and T-10-2; `T-6-16` has 0 hits in croft and discovery | `grep -oE 'T-6-[0-9]+'` and `T-(7|10)-[0-9]+` on TU; `grep -rIl T-6-16` |
| 16 | The owner's T7 sentence quoted in M0.2 is in the feature ledger (`worktrees/drystone-apply/ROADMAP-DECISIONS.md:107`) and summarised in parent decision 8 | `grep -rn 'really has to consider'` |
| 17 | Parent decisions 15, 16, 17, 21, 23, 35 and 39 say what the tasks cite them for | Read rows at parent l.333-357 |
| 18 | The broken-reference gate (`site/build.py`, CI job "build + broken-ref gate") publishes and checks a fixed set: Part 1, Part 2, EVIDENCE-MAP, conventions-and-decisions, open-threads, part-2-changelog, the dag-cbor primer and the 2026-07 proposed-changes file, plus named thinking notes. It does not read the 2026-10 true-up, any new proposals document, or `alpha/plans/` | Read `site/build.py:40-125`. Not run locally: `python3 site/build.py --check` exits 1 with `ModuleNotFoundError: No module named 'markdown'` on this laptop; CI installs `site/requirements.txt` first |
| 19 | A scripted section-reference check works on a proposals document: of the true-up's 97 distinct `§n` references, 87 resolve to a Part 1 or Part 2 heading and 10 do not (§6.9.3 and §11.9.1 are sections the application pass creates; §15-§17 and §8.5 point at runbooks and RFCs; §11.6 and §11.11 not traced) | The loop in M0.1's Done when, run on TU |
| 20 | Nothing in `beta/drystone-spec/` other than the true-up itself mentions the true-up (README, CHANGELOG, reference-index, EVIDENCE-MAP: 0 hits) | `grep -rnil 'true-up\|trueup' beta/drystone-spec` |

Not observed live: nothing here runs. Every output is `Design` (rung C).

## Documentation Impact

This plan adds one file and edits one. Search terms and hits (2026-12-21, croft and discovery
worktrees, build and dependency directories excluded):

- `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` — NEW (name
  decided by agent, § Open Questions). Created by whichever of M0.1 and M0.3 runs first; M0.3 and
  M0.4 add their sections to it. "proposals document": 6 files in discovery (this plan, the
  parent, the two review files, two generated prompts), 0 in croft; none names a file, so no
  reference goes stale.
- `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` — M0.2 rewrites item 39
  in § Owner decisions, the "Outcome in one line" tally above it, and the T7 line under "Open
  threads"; the first task to create the new document adds one pointer line to it under "Open
  threads", because the application pass reads the true-up and would not otherwise find the new
  file. Referenced by 5 discovery files (the parent, the grounding review, three generated
  prompts), all by file name, none by a line that moves.
- `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the parent) — family table row 2
  State column, updated at Close-out. The parent is the only file that references this plan
  (1 hit; 0 in croft, 0 in `CroftC/.claude`).
- Part 1, Part 2, `implementation-profile.md`, `part-1-changelog.md`, `part-2-changelog.md`,
  `CHANGELOG.md`, `EVIDENCE-MAP.md` — NOT edited by this plan. They are edited by the application
  pass (the feature's queue step after this plan), from the accepted proposals.
- `beta/drystone-spec/README.md` — no change. It does not list the 2026-10 true-up today
  (row 20), so a new proposals document beside it leaves nothing stale. Recorded as an advisory
  gap, not fixed here.
- `site/build.py` — no change (decided by agent, § Open Questions).
- croft: no file. The delivery-engine and social-app plans cite M0.1, M0.3 and M0.4 by task id
  (12 lines in `plans/2026-12-21-plan-delivery-engine.md`, 1 in `…-plan-social-app.md`); ids are
  unchanged.

## Delivery shape

- **Pull requests:** one per accepted walk, each in discovery, each a merge commit, opened
  without asking and merged on the owner's word: (1) M0.2, the T7 wording; (2) M0.1 with M0.4,
  status words, the primary-device rule and the profile rows; (3) M0.3, the follow rules. M0.3
  has no dependency on the other two and may land first.
- **Branch and worktree:** `claude/drystone-apply` in `worktrees/drystone-apply/discovery`.
- **Gates:** discovery CI on the pull request: `build + broken-ref gate`, `test + clippy` per
  experiment, `security / deps`, `security / secrets`. None of them reads the files this plan
  writes (row 18), so green CI says only that nothing else broke. The check that bears on this
  plan's output is the section-reference loop in each task's Done when, run by hand and its
  output read in full.
- **Owner steps:** every task is a walk, one decision per message, each answer saved verbatim to
  `worktrees/drystone-apply/ROADMAP-DECISIONS.md` before the next question.
- **Coordination:** before the first edit under `beta/drystone-spec/`, `ListAgents` and a message
  to any live session whose scope touches that directory.
- **The application pass is not a task of this plan or of any plan of the family.** It is the
  next step in the queue of the `drystone-apply` feature (its `FEATURE.md`), run in the same
  worktree, and it applies accepted true-up items and accepted proposals to Part 1, Part 2, the
  profile and the changelogs without designing anything. A sibling task that says it waits on
  M0.1 "walked and applied" therefore waits on two things: this plan's task (walked) and that
  feature step (applied).
- **No deploy, no device, no unattended job.** The published site changes only when the
  application pass edits a published file.
- **Rollback:** revert the pull request's merge commit; nothing downstream consumes the document
  until the application pass runs.
- **Calendar:** none. The order is set by the owner's availability and by item 39.

## Concurrency Map

All tasks sequential: M0.1, M0.3 and M0.4 write the same proposals document, M0.2 and the first
of them write the same true-up file, and each is a walk that needs the owner one decision at a
time.

## Tasks

### Phase 0 — Discovery (before the first walk; no document is accepted here)

- [ ] **D1: Where in Part 1 and Part 2 would a signed primary-device statement live?**
  - **Probe:** read Part 2 §6.6.5 (l.760, "The device-Group: a persona's own devices, kept in
    sync") and every section it cites for the persona's ring, the client credential and what
    other Group members can read about a persona's clients (l.1759 says members can identify
    which of a principal's clients sent a message); list each existing fact type a primary
    statement could extend, and each place that would have to change if none fits.
  - **Success criteria:** a short table in the Execution Log: candidate home, what it already
    carries, what a primary-device fact adds, who can read it. Either one candidate fits, or the
    answer is "new construct" with the sections it touches named.
  - **Disposition:** keep-as-fixture (the table becomes the "situation today" of the M0.1 walk).
- [ ] **D2: What does the reconciliation handshake report today that a primary could acknowledge with?**
  - **Probe:** read P2 §6.6.2, §6.6.3 and §7.4 for the returning member's `(G, D)` cursor (named
    at l.2788) and croft `plans/2026-12-21-plan-delivery-engine.md` task M1.13; record whether a
    per-author high-water mark is already in the cursor the spec describes.
  - **Success criteria:** a yes or no with line cites, and if no, the smallest addition named.
  - **Disposition:** keep-as-fixture (feeds M0.1's "how the author's client learns it").
- [ ] **D3: Which profile rows does M0.4 touch, and which of them the true-up already changes?**
  - **Probe:** read `implementation-profile.md` l.54-177 and TU § 6.1 (the profile table changes,
    with the rows items 10, 18, 19, 37, 38 and 40 add); list the rows M0.4 adds or splits and
    mark any the true-up already rewrites.
  - **Success criteria:** a row list with no row written by both documents, or each overlap
    named with which document owns it.
  - **Disposition:** keep-as-fixture.
- [ ] **D4: Re-check the T series ends on the day of writing.**
  - **Probe:** the two greps of § Verified Assumptions row 15, on `origin/main` that day.
  - **Success criteria:** the next free numbers, recorded in the Execution Log before any item
    is numbered.
  - **Disposition:** throwaway.

**Done when:** D1 to D4 are recorded in the Execution Log with their evidence, and any answer
that changes a task below has changed it, with a Review Log line.

### M0 — Name the thing

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Give the spec and the profile the words the build needs, and write nothing new into
the client. (The release preconditions the unsplit M0 also settled are task M0.5, in croft
`plans/2026-12-21-plan-release-path.md`; M0.6 and M0.7 stay with the parent.)

**Grounding.**
- HAVE: chat-core models `Standing{Seated, PendingResolution, Voided}` and a fork banner
  (`model.rs:37-46, 97`); the only send state is `OPTIMISTIC` (`model.rs:76`). The follow-policy
  grammar (`follow(P)`, `multi_home`, `follow_default`, `follow_canonical`, `follow_larger / drop /
  escalate`) exists only in `alpha/thinking/the-shape-of-disagreement.md:113-131`, whose header says
  "Nothing here is committed to Part 2"; Part 2 §7.6.5:1357 carries "always follow this persona's
  lineage" as MAY, `Design`. The profile's croft column declares Mode 1 (relay + meer) for a client
  whose social app runs direct with no relay, no meer, no discovery (`implementation-profile.md:133`;
  true-up l.226, 1267); the calling and social apps are not separated on the sheet.
- PLANNED: true-up owner decisions 21 (three-state send), 23 (fan-out models enumerated, profile
  declares), 24 (session-control class), 26 (dedup before MLS), 27 (retention, settled 2026-11-29),
  31 (no state presented without a live signal, a MUST), 33 (fork not verdict; lineage follow is
  local policy), 39 (T7, held). The application pass that applies them has not run.
- SPEC SAYS: sent/held/offered/delivered/abandoned — none defined in Part 2 as a sender-side
  message status (prose hits only; § Verified Assumptions row 5). §6.10.4:940 names
  "dial-home acks" once, never defined. "Exactly-once" appears only as a selector property. The
  protocol/product division is fixed at §7.6.9 (heading l.1399; the frame at l.1411, the through-line at l.1417): protocol = mechanisms safe in every
  configuration; product = defaults by temperament. Conformance = §9 vectors + a filled profile
  sheet (Part 2 l.1680-1688; profile l.17-25).
- PRACTICALS VS PROTOCOL: gossip reports success into an empty swarm and the spec gives the
  sender no vocabulary for the result; the optimistic line is the "stored intent, not live signal"
  shape true-up owner decision 31 forbids, but messages are not yet covered by it. There is no release CI, no
  signing key, and three documents disagree about whether v0.5.0 was CI-signed
  (`ops/RELEASING.md:3,70` vs `ops/JOURNAL.md:844`, `RUNBOOK-two-device-call-test.md:950,980`).

**Tasks.**
- [ ] **M0.1 Delivery-status words and the primary-device rule, as a proposals document.**
  *Probe:* a short proposals document beside the true-up (not an application-pass item; plan
  decision 39), walked with the owner one decision at a time, then applied. It carries the
  owner's answers of 2026-12-21 (plan decisions 16, 17) as the starting text:
  - `held` — the author's client holds its own signed record and has not yet handed it to anyone.
  - `offered` — handed to a carriage with at least one live neighbour (true-up decision 21,
    state 2). A neighbour is not the recipient; the word claims nothing about them.
  - `on my other devices` — a client of the author's own ring has it. Never called delivery.
  - `held by <helper>` — a helper took custody. Never called delivery (a helper may erase at its
    window, true-up decision 27).
  - `received on another of <persona>'s devices` — a non-primary client of the recipient
    acknowledged it. A status of its own, never `delivered`.
  - `delivered to <persona>` — the recipient's ring decides what counts. Default: the persona's
    advertised **primary device** holds it. Opt-in by the persona: any device of their ring
    counts. No primary named: the first-joined ring device is primary.
  - a group shows a per-member count ("3 of 6"), never a single flag.
  - `lapsed` — the author's declared hold window passed by the author's own clock; the author is
    told.
  New constructs to define: the primary-device fact and the opt-in (a signed statement in the
  persona's ring that members can read; the spec has no such concept today); how the author's
  client learns it — a primary that pulled the message from a ring sibling acknowledges
  implicitly, in what it reports when it next connects to the author (its high-water mark in the
  reconciliation handshake), with no separate receipt; and the open detail of a primary that
  never connects to the author directly. The **hold window** and **hold schedule** are
  owner-declared, per payload class (§6.8.4), on the local clock as T7 permits. Do not reuse
  "horizon". *Success:* the owner has walked and accepted each word and the primary-device
  rule; every status has a named observable and none is shown without a live signal (true-up
  decision 31); `Design` (rung C; nothing run). *Disposition:* a true-up item with a number
  allocated at writing (the T-6 series ends at T-6-15 today). *Gates:* M0.2.
  - **Produces:** a document, no code.
  - **Call chain:** the owner's answers (parent decisions 16, 17; ledger) → the status-words and
    primary-device sections of `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` → the pointer line under "Open threads" in
    `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` → the application pass (the feature's next queue step) → Part 2 §6.10.4, §6.6
    and §6.6.5 → croft `plans/2026-12-21-plan-delivery-engine.md` M1.3, M1.15, M1.4 and M1.16,
    which build on the words.
  - **Wiring test:** nothing automated reads this document (§ Verified Assumptions row 18). The
    check that it is connected is three reads, each failing today: (1) the pointer line exists in
    the true-up (`grep -n 'delivery-status-and-follow-rules' ` on it: 0 hits today); (2) each of
    the eight statuses has, in the document, one named observable and the spec section it
    amends; (3) every status word used in the delivery-engine and social-app plans is one of the
    eight (`held`, `offered`, `on my other devices`, `held by <helper>`, `received on another of
    <persona>'s devices`, `delivered to <persona>`, the group count, `lapsed`) and no other.
    This plan is the authority for the words; the delivery-engine and social-app plans use
    exactly these, written "pending M0.1's walk" where not final. Read (3) fails today on more
    than absence: the cross-plan check of 2026-12-21 found delivery-engine tasks writing a bare
    `delivered` (M1.16) and "received on another device" (M1.15), which those plans correct.
    A screen sentence that is not a status of a message ("no path to this person right now") is
    not one of the eight; it is the social-app plan's wording and is outside this read.
  - **Depends on:** M0.6 (the parent ACCEPTED; § Open Questions 1); M0.2 (the hold window and
    schedule rest on the clock wording; § Open Questions 3); D1, D2, D4.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (create, or edit if M0.3 created it); `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` (one pointer
    line, only if not already added).
  - **Risks:** a word accepted here and changed later is rebuilt in the core, the app and the
    export. The primary-device fact is a new signed construct, and D1 may show it needs more than
    a sentence. The "primary that never connects" case (parent open question 11) may not close in
    one walk; if it stays open the document says so and M1.15 carries it as a gate. The words
    `held`, `offered` and `delivered` already appear in Part 2 prose with other meanings (row 5),
    so the proposal has to say which uses it leaves alone.
  - **Done when:** (behavioural) the owner has answered every item of the walk, each answer is in
    the ledger verbatim, and the document carries an "Owner decisions" list in the true-up's
    one-line-per-item form that the application pass can apply without designing anything.
    (verification) the three reads above pass; `cd beta/drystone-spec && f=<the document> && grep -oE '§[0-9]+(\.[0-9]+)*' $f | sort -u | while read s; do n=${s#§}; grep -qE "^#+ ${n}\. " part-2-certifiable-design.md part-1-reasoning-underpinnings.md || echo "UNRESOLVED $s"; done` prints only lines the document itself
    explains (sections it proposes to create, or references outside the spec); the pull request's
    CI is green.
  - **Validation:** narrow (a document). The owner's walk is the validation; the reference loop
    and the three reads are the mechanical floor.
- [ ] **M0.2 T7, the held draft verbatim.** *Probe:* M0.2 carries the held draft at true-up l.134
  word for word ("Not require a wall-clock shared or compared between nodes for any decision that
  bears on Group standing, ordering, or the validity of a fact … MUST be few, declared on the
  profile … The fabric plane MAY compare clocks across helpers for reachability leases (§6.5.2),
  never for a Group act") plus the owner's sentence: *"a device can and really has to consider
  its own local time as authoritative for its own operations … it's other devices that you can't
  ever assert time is accurate on."* T7 lives at Part 2 l.1860 today, not in Part 1 §2.0.1. Add
  the answer to whose clock measures a Group's liveness window (plan decision 21): each member
  counts by its own clock only what it observed itself and may propose the removal; the Group
  accepts or refuses under its ordinary removal rules, never by comparing timestamps (P2:2158
  does not say whose clock). *Success:* the wording accepted by the owner as item 39; `Design`
  (rung C). *Disposition:* promote. *Gates:* true-up item 39, which is held; this is the queue
  step "T7 wording" and happens with the owner.
  - **Produces:** accepted wording in an existing document, no code.
  - **Call chain:** the held draft (true-up l.134) and the owner's sentence (ledger l.107; parent
    decisions 8, 21) → item 39 in the true-up's § Owner decisions, rewritten from "held open" to
    the accepted wording → the application pass → Part 2 §10.3 table row T7 (l.1860), the
    whose-clock sentence at the liveness window (l.2158) and Part 1 §2.0.1 if the owner's wording
    touches it.
  - **Wiring test:** `sed -n '/^39\. /p' ` on the true-up shows "held open for discussion" today
    and must show the accepted wording; the "Outcome in one line" tally above it (today "2 held
    open for discussion (27 retention, 39 T7); 1 gap withdrawn (36) and 1 held (39)") and the T7
    line under "Open threads" must agree with it. All three are read, not one.
  - **Depends on:** M0.6 (§ Open Questions 1); the owner taking up item 39 (§ Open Questions 2).
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`.
  - **Risks:** the owner's wording may differ from the held draft, which is the point of the
    walk; the task then records the owner's words and marks the draft superseded, it does not
    defend the draft. Item 27 sits in the same tally sentence and is settled: the edit must not
    touch its text. The whose-clock answer (parent decision 21) is new relative to the held
    draft, so it is walked as its own item, not folded in silently.
  - **Done when:** (behavioural) item 39 is no longer held: the true-up states the accepted T7
    wording and the whose-clock rule in the owner's words, and the application pass can apply it.
    (verification) the three reads above; the ledger holds the answers verbatim; CI green.
  - **Validation:** narrow. The owner's acceptance is the validation.
- [ ] **M0.3 Follow rules: a design task with its own walk (plan decision 35).** *Probe:* the
  grammar in `the-shape-of-disagreement.md:113-131` is from a parked note; only its verb list is
  defined, the match side is one example, and its `follow_canonical` is a hash where true-up
  decision 33 says "neither a hash". Decision 33 added one sentence, not a grammar. Draft the
  rule shape, the defaults and the screen behaviour and walk them with the owner before anything
  enters Part 2: what a rule may match on, which verbs exist, that the protocol never evaluates
  it, that bystanders default to both lineages and the subject MUST NOT receive "both"
  (P2:1369), and what the client shows and allows while a fork is unresolved (today's banner
  blocks sending, `android/social/…/Rendering.kt:80-86` with the Send control disabled at
  `SocialScreen.kt:113`, the opposite of this model). The
  owner's examples ("Alice is my wife, any split I go with her"; "drop any group left without my
  connections") are fixtures. *Success:* the owner has walked it; §7.6.5 text drafted in the
  proposals document; `Design` (rung C). *Disposition:* promote after the walk. *Gates:* none.
  - **Produces:** a document section, no code.
  - **Call chain:** the owner's examples and true-up decision 33 → the follow-rules section of
    `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (rule shape, verbs, defaults, screen behaviour, drafted §7.6.5 text) → the
    pointer line in the true-up → the application pass → Part 2 §7.6.5 → croft delivery-engine
    task M1.5 (which cites "as walked in M0.3" and gates on M0.3) and the social-app plan's fork
    surface. Neither sibling has a task today that BUILDS the rules or the changed fork screen
    (delivery-engine M1.5 expects no production code; the social-app plan lists the blocking
    banner as a problem no task changes): § Open Questions 9.
  - **Wiring test:** read, failing today: the document's follow-rules section exists; each of the
    two owner examples is written as a rule in the drafted shape and evaluates to the outcome the
    owner stated; the drafted §7.6.5 text contains no verb that resolves by hash (true-up
    decision 33) and no "both" for the subject of a contested removal (P2 l.1369).
  - **Depends on:** M0.6 (§ Open Questions 1). Not on M0.2 or M0.1.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (create, or edit if M0.1 created it); `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` (the pointer
    line, only if not already added).
  - **Risks:** the parked note's grammar reads as finished and is not: its match side is one
    example and one of its verbs contradicts decision 33, so drafting from it imports the
    contradiction. The screen behaviour reverses what the app does today (send blocked under the
    banner), which is a product decision the owner has not been shown as a screen; the walk needs
    the current screen beside the proposed one. The delivery engine waits on this task.
  - **Done when:** (behavioural) the owner has walked what a rule may match on, the verb list,
    the bystander and subject defaults, and what the client shows and allows during an unresolved
    fork; each answer is in the ledger; the section carries an "Owner decisions" list.
    (verification) the reads above; the reference loop of M0.1 on the document; CI green.
  - **Validation:** narrow. The owner's walk is the validation.
- [ ] **M0.4 The profile tells the truth about two apps.** *Probe:* split the croft reference
  column into calling (Mode 1, relay live, no meer) and social (direct, no relay, no meer,
  pairing-card discovery, local announcement from M2.1), add the fan-out-model row (true-up
  decision 23), the hold-schedule row, and one row per delivery technique (plan decision 15).
  Rides the M0.1 proposals document. *Success:* no row claims something the tree does not run
  (true-up l.1267 mismatch closed); `Design` (rung C). *Disposition:* promote. *Gates:* M0.1.
  - **Produces:** a document section, no code.
  - **Call chain:** M0.1's accepted words and D3's row list → the profile section of
    `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (the proposed rows, each marked realized or not realized by the reference) →
    the application pass → `beta/drystone-spec/implementation-profile.md` (croft column, l.133
    and the rows the true-up's §6.1 already changes).
  - **Wiring test:** read, failing today: for every proposed row that says the reference runs
    something, the document cites the croft file that runs it; every row for something not yet
    built (local announcement from M2.1, the delivery techniques of parent decision 15, the hold
    schedule) is marked not realized. A row with neither a cite nor the mark fails. The rows
    per helper (relay, meer, discovery) and the rows for the cellular legs of delivery-engine
    M4.4 are NOT written here: they are the helpers plan's M5.3, which lands them in its own
    discovery pull request.
  - **Depends on:** M0.1; D3.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md`.
  - **Risks:** the fan-out-model row rests on true-up decision 23, which the application pass
    has not yet written into §6.6.5, so the row cites the decision, not a section that exists.
    Rows for techniques that land in M1 and M2 can be read as claims; the realized mark is what
    prevents that, and the task's own Success ("no row claims something the tree does not run")
    is checked against the tree on the day, not against this plan. D3 may find a row both
    documents write.
  - **Done when:** (behavioural) the owner has accepted the two-column split and each new row;
    the section carries its "Owner decisions" list. (verification) the read above; CI green.
  - **Validation:** narrow.
- [ ] **Close-out (always last).** Outcome Summary in this file; Status updated; the parent's
  family table row 2 State column updated; deferred work listed (anything a walk left open,
  with the task that now gates on it); Discoveries, each answering "which pass should have
  caught this?". The worktree is NOT removed: it is the feature's claim and the application pass
  runs in it next.
  - **Write-set:** this file; `alpha/plans/2026-11-29-plan-async-messaging-base-case.md`
    (one table cell).
  - **Depends on:** M0.1 to M0.4.
  - **Done when:** the Status line says what was accepted and where; `grep -n 'Spec proposals'`
    on the parent shows the new state.

**What we expect to learn or settle.** Whether the status words can be stated so that each
delivery technique reports honestly through the same words. Whether a primary-device fact is
small enough to live in the ring without new machinery. Whether follow policy can be normative in
shape while never evaluated by the protocol.

**Questions this milestone is expected to raise.** Does a `lapsed` message leave a fact in the
chain or only a local record? Recommendation: local only. Does the hold schedule belong on the
profile or per conversation? Recommendation: the profile declares the allowed range and default;
payload class and the owner's setting pick within it. What does the author see when the
recipient's primary never connects to the author directly?

**Exit.** The proposals document walked and accepted (`Design`, rung C); T7 worded with the owner
(item 39); the application pass has what it needs for these items.

## Open Questions

Owner-owned, to be walked one per message:

1. **BLOCKING. Does this plan wait on the parent being ACCEPTED (M0.6)?** The feature's queue
   puts the ACCEPTED flip before the T7 wording and the proposals document, and the sibling
   release-path plan says so in its header; this plan's header names only item 39 and the owner.
   Recommendation: yes, it waits, and the header gains that line. Until answered, the tasks
   above list M0.6 under Depends on.
2. **PHASE-GATED (M0.2). True-up item 39 is held.** The T7 wording is the owner's to take up;
   nothing in M0.2 starts before that. Carried from the true-up, not new.
3. **PHASE-GATED (M0.1). Does all of M0.1 wait on M0.2, or only the hold window and hold
   schedule?** As written the status words and the primary-device rule wait on a held item, and
   the delivery engine (M1.3, M1.15) waits on M0.1. Recommendation: only the hold-window and
   hold-schedule paragraph waits; the eight words and the primary-device rule are walked as soon
   as the parent is accepted.
4. **PHASE-GATED (M0.1). Is a `lapsed` message a fact in the chain or a local record?** Parent
   open question 2. Recommendation: local only.
5. **PHASE-GATED (M0.1). Does the hold schedule live on the profile or per conversation?** Parent
   open question 3. Recommendation: the profile declares the allowed range and the default;
   payload class and the owner's setting pick within it.
6. **PHASE-GATED (M0.1). What does the author see when the recipient's primary device never
   connects to the author directly?** Parent open question 11. Recommendation: a ring sibling
   relays an acknowledgement signed by the primary.
7. **PHASE-GATED (M0.3). The follow-rules walk itself:** what a rule may match on, which verbs
   exist, and what the client shows and allows while a fork is unresolved (today sending is
   blocked). These are the items of the M0.3 walk, listed here so they are not mistaken for
   settled.
8. **ADVISORY. `beta/drystone-spec/README.md` does not list the 2026-10 true-up**, so it will
   not list the new proposals document either. Recommendation: leave it to the application
   pass, which already rewrites the README (true-up items 2 to 6).
9. **PHASE-GATED (before delivery-engine M4.6). Who builds the follow rules and the changed
   fork screen?** M0.3 hands its result to delivery-engine M1.5 and to "the social-app plan's
   fork surface". M1.5 as written expects no production code, the social-app plan has no task
   that changes the banner that blocks sending, and M4.6 (seven on the desk) needs both on a
   screen. No task is invented now, because what is built depends on M0.3's answers. After the
   M0.3 walk the delivery-engine plan gains the rule task and the social-app plan the screen
   task. The same question is recorded in both of those plans.

Decided by agent (engineering-internal; the owner may override):

- Decided by agent: this plan is the single authority for the status words; siblings use
  exactly the eight of M0.1 and mark them "pending M0.1's walk" until accepted, because three
  plans each spelling a status differently is the rebuild-three-times cost this plan exists to
  avoid (cross-plan ruling R8).
- Decided by agent: the application pass is named everywhere as a step of the `drystone-apply`
  feature outside the ten plans, not as a task of this plan, because no task here edits Part 1,
  Part 2 or the profile (cross-plan ruling R10).
- Decided by agent: profile rows per helper and for the cellular legs are the helpers plan's
  M5.3; M0.4 writes the two-column split, the fan-out row, the hold-schedule row and one row
  per delivery technique only, because M5.3 already owns "profile rows per helper" and two
  plans writing one row is the overlap D3 exists to prevent (cross-plan ruling R11).
- Decided by agent: sibling plans are cited by task id and plan name, never by line number,
  and a decision is cited as "true-up owner decision N" or "parent decision N", because both
  lists have a row 31 and a row 27 that say different things (cross-plan ruling R12).

- Decided by agent: the proposals document is
  `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md`, because the
  directory's two existing proposals files are named `proposed-changes-<year>-<month>-<topic>.md`.
  If the first section is written in a later month, the prefix follows that month and this
  plan's references change in the same commit.
- Decided by agent: one document carries M0.1, M0.3 and M0.4, each as its own section with its
  own "Owner decisions" list, because the plan's Approach says one short document and M0.4
  "rides the M0.1 proposals document".
- Decided by agent: M0.2 edits the true-up in place and does not move item 39 into the new
  document, because item 39 is a true-up item and the application pass reads it there.
- Decided by agent: the first task to create the new document adds one pointer line to the
  true-up's "Open threads", because nothing else connects the new file to the application pass.
- Decided by agent: the new document is not added to `site/build.py`'s published set, because
  the 2026-10 true-up is not in it either and adding a document changes the site's resolver and
  its tests; the section-reference loop in M0.1's Done when is the check instead.
- Decided by agent: item numbers continue the true-up's T series and are allocated on the day
  of writing after D4, as the task already says; today's ends are T-6-15, T-7-6 and T-10-2.
- Decided by agent: the three pull requests of § Delivery shape, because each walk is accepted
  separately and M0.3 has no dependency on the others.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan, after compaction; not a fresh context (owner's
choice, flow item 3).
Reverse search terms (croft worktree and discovery worktree, build and dependency directories
excluded; files with a hit, croft / discovery): "primary device" 0 / 5; "primary-device" 1 / 5;
"hold window" 1 / 3; "hold schedule" 1 / 3; "lapsed" 8 / 95; "on my other devices" 0 / 2;
"held by" 10 / 85; "received on another" 0 / 1; "delivered to" 3 / 14; `follow_canonical` 0 / 4;
`multi_home` 0 / 4; `T-6-16` 0 / 0; "proposals document" 0 / 6; this plan's file name 0 / 1
(the parent); the true-up's file name: 5 discovery files, none in `beta/drystone-spec/` but
itself. The croft hits for "primary-device", "hold window" and "hold schedule" are the family's
own plans. "lapsed" and "held by" are common prose in both repos (invite lapse, membership
lapse, "held by" a meer); recorded as harmless, and as a risk in M0.1 because the proposal must
say which existing uses it leaves alone. Base: discovery `origin/main` `1c3be6b`, worktree HEAD
the same; croft worktree HEAD `739c50a`.
**Found:**
- "Zero hits in Part 2" for sent, held, offered and delivered was wrong as written: the words
  occur (5, 54, 3 and 7 lines); what is true is that none is a defined sender-side status.
  "abandoned" has 0.
- The protocol/product division was cited as "§7.6:1411-1417"; it is §7.6.9 (heading l.1399).
- The M0 Goal still said "settle the release preconditions", which left this file in the split.
- Nothing automated reads the true-up or a new proposals document: the broken-reference gate
  checks a fixed published set that excludes both. Green CI is not evidence for this plan.
- Nothing connects a new proposals document to the application pass, which reads the true-up.
- The header's "Waits on" omits the parent's ACCEPTED, which the feature's queue puts first.
- M0.1 is gated on M0.2, which is gated on a held item, and the delivery engine waits on M0.1:
  one held item stalls three plans as written.
- M0.4's rows include things built in later milestones (local announcement, the delivery
  techniques, the hold schedule) and a fan-out row resting on a decision not yet applied to
  Part 2.
- The task named no file for the proposals document and no rule for which task creates it.
- The PRACTICALS line about release CI and "three documents" belongs to the release-path plan
  now (which counts six places); left as moved text, reported to the main session.
**Concurrency:**
- No parallel set. One line written: all tasks share the proposals document or the true-up and
  each needs the owner.
**Changed:**
- Problem Statement and Grounding: the "zero hits" sentences restated with counts in § Verified
  Assumptions row 5; "§7.6" corrected to §7.6.9; the Goal no longer claims the release
  preconditions; the banner citation gains `SocialScreen.kt:113`.
- Added: Verified Assumptions (20 rows), Documentation Impact, Delivery shape, Concurrency Map,
  Phase 0 (D1 to D4), per-task Call chain, Wiring test, Depends on, Write-set, Risks, Done when
  and Validation for M0.1 to M0.4, a Close-out task, Open Questions (8 owner-owned, 7 decided by
  agent), Execution Log, Next pass.
- No task split: every write-set is one or two files.
**Confirmed:**
- True-up items 21, 23, 24, 26, 27, 31, 33 and 39 as cited; the held draft at l.134; T7 at P2
  l.1860; l.2158 silent on whose clock; "dial-home acks" once at l.940; "exactly-once" as a
  selector property only; §7.6.5 l.1357 and l.1369; §9 at l.1680-1688; the profile at l.17-25
  and l.133; true-up l.226 and l.1267; the parked note's header and l.113-131; chat-core
  `model.rs:37-46, 76, 97`; `Rendering.kt:80-86`; the T-6 series ending at T-6-15; parent
  decisions 15, 16, 17, 21, 23, 35, 39. Item 27 is settled and nothing here reopens it.
- Hedges: none left. "Allocated at writing" is now D4.

### Pass 1: Gap-analysis step, cross-plan re-check — 2026-12-21
Input: the cross-plan agreement check of the family by a fresh agent (worktree-local
`grounding/review-2/K-cross-plan-agreement-check.md`), findings 1 to 28. Each finding naming
this plan was opened on both sides before anything changed. Same session as the entry above; not
a fresh context.
**Found:**
- Finding 6 (waiting on ACCEPTED), confirmed and left for the owner: the header names only item
  39 while § Open Questions 1 is BLOCKING. Stated accurately already; no change. In the walk as
  the main session's item P1-1.
- Finding 11 (status words), confirmed: this plan says "one of the eight and no other" while
  delivery-engine tasks write other spellings. This plan is the authority; fixed on the other
  side, and the read is now explicit about it.
- Finding 12 (no builder for the follow rules or the fork screen), confirmed against
  delivery-engine M1.5 ("No production code is expected") and the social-app plan (the banner is
  a problem "no task changes"): recorded as § Open Questions 9, PHASE-GATED before M4.6.
- Finding 14 (the application pass has no family row), confirmed: no task here applies anything.
  Stated in § Delivery shape as a feature step outside the ten plans.
- Finding 15 (profile rows for the cellular legs), confirmed: M0.4 lists none and the helpers
  plan's M5.3 owns rows per helper. M0.4's wiring test now says which rows are not written here.
- Finding 22 ("decision 31 forbids" in Grounding), confirmed: it is true-up owner decision 31
  (T-7-2, the live-signal MUST); the parent's row 31 is about rungs by tier. Corrected.
- Finding 26 ("its lines 154-161" in M0.3's call chain), confirmed stale: the sibling grew in
  its own Pass 1. Replaced by the task id.
- Finding 28 (only three children update the parent's State cell), confirmed for this plan: the
  Close-out already does. No change.
- Finding 18 (this plan's BLOCKING question absent from the parent's open questions): the
  parent's to fix; nothing here.
- Refuted: none.
**Changed:**
- Grounding: "decision 31" now reads "true-up owner decision 31".
- M0.1 wiring test: authority for the words stated; what the read excludes stated.
- M0.3 call chain: line cite replaced by task id; the missing builder named.
- M0.4 wiring test: helper and cellular-leg rows assigned to helpers M5.3.
- § Delivery shape: the application pass paragraph.
- § Open Questions: item 9 added; four decided-by-agent lines added.
**Confirmed:**
- Every other "plan decision N" citation in this file matches its parent row (the check's item
  33); the Close-out updates the parent's State cell; no ADR number, line cite into a sibling,
  or `Link` type name remains in this file.

## Execution Log

(empty; nothing is started)

## Next pass

Paste to resume: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery/alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`

- **Plan:** the path above (discovery repo, `alpha/plans/`).
- **Base commit:** discovery `origin/main` `1c3be6b`; re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery rev-parse origin/main`
  after a fetch. Croft facts were read at worktree HEAD `739c50a`.
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery`.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/pass2.md` (after
  `skills/phase-plan.md`).
- **Standing commit OK:** none recorded for this plan. Pushing and opening a pull request need
  no asking; merging does.
- **Locked decisions:** parent decisions 8, 15, 16, 17, 21, 23, 35, 39; true-up items 21, 23,
  24, 26, 31, 33; item 27 is settled and not reopened; the status words as quoted in M0.1 are
  the owner's starting text, not the reviewer's to rename.
- **Open items:** § Open Questions 1 to 9 (1 is BLOCKING and not yet walked; 9 was added by the
  cross-plan re-check); item 39 is held.
- **Risk targets for Pass 2 to attack first:** (1) the wiring claim: is the pointer line in the
  true-up really enough for the application pass to find and apply the new document, and does
  the application pass's own rule ("nothing new is designed") hold for what these walks hand
  it; (2) the gate chain M0.2 → M0.1 → M0.4 and what it stalls in the delivery engine; (3) the
  eight status words against every use of a status word in the delivery-engine and social-app
  plans (value domain, not existence), including whether those plans did correct the spellings
  the cross-plan check found; (4) M0.4's rows for things not yet built; (5) the
  section-reference loop as a stand-in for a gate: what it cannot catch; (6) every row of
  § Verified Assumptions, re-opened at the cited line.
- **Next deliverable and done-when:** Pass 2, three reviewers (outcome and failure walk; outward
  consistency; facts against code), each returning BLOCKER / REVISE / CONFIRMED; the main
  session re-checks every claim and writes `### Pass 2: Independent review — <date>` in the
  Review Log.
