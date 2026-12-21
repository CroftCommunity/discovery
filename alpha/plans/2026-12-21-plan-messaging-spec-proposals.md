# Messaging with no centre — the spec proposals (status words, primary device, clocks, follow rules)

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. This is one plan of a family; it was split out of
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

The Drystone spec gives the sender no words for what happened to a message. "Sent", "held",
"offered", "delivered" and "abandoned" have zero hits in Part 2; "dial-home acks" are named once
and never defined. The first draft of the parent plan defined `delivered` so that it would show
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

## Tasks

### M0 — Name the thing

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Give the spec and the profile the words the build needs, settle the release
preconditions, and write nothing new into the client.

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
- SPEC SAYS: sent/held/offered/delivered/abandoned — zero hits in Part 2. §6.10.4:940 names
  "dial-home acks" once, never defined. "Exactly-once" appears only as a selector property. The
  protocol/product division is fixed at §7.6:1411-1417: protocol = mechanisms safe in every
  configuration; product = defaults by temperament. Conformance = §9 vectors + a filled profile
  sheet (Part 2 l.1680-1688; profile l.17-25).
- PRACTICALS VS PROTOCOL: gossip reports success into an empty swarm and the spec gives the
  sender no vocabulary for the result; the optimistic line is the "stored intent, not live signal"
  shape decision 31 forbids, but messages are not yet covered by it. There is no release CI, no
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
- [ ] **M0.3 Follow rules: a design task with its own walk (plan decision 35).** *Probe:* the
  grammar in `the-shape-of-disagreement.md:113-131` is from a parked note; only its verb list is
  defined, the match side is one example, and its `follow_canonical` is a hash where true-up
  decision 33 says "neither a hash". Decision 33 added one sentence, not a grammar. Draft the
  rule shape, the defaults and the screen behaviour and walk them with the owner before anything
  enters Part 2: what a rule may match on, which verbs exist, that the protocol never evaluates
  it, that bystanders default to both lineages and the subject MUST NOT receive "both"
  (P2:1369), and what the client shows and allows while a fork is unresolved (today's banner
  blocks sending, `android/social/…/Rendering.kt:80-86`, the opposite of this model). The
  owner's examples ("Alice is my wife, any split I go with her"; "drop any group left without my
  connections") are fixtures. *Success:* the owner has walked it; §7.6.5 text drafted in the
  proposals document; `Design` (rung C). *Disposition:* promote after the walk. *Gates:* none.
- [ ] **M0.4 The profile tells the truth about two apps.** *Probe:* split the croft reference
  column into calling (Mode 1, relay live, no meer) and social (direct, no relay, no meer,
  pairing-card discovery, local announcement from M2.1), add the fan-out-model row (true-up
  decision 23), the hold-schedule row, and one row per delivery technique (plan decision 15).
  Rides the M0.1 proposals document. *Success:* no row claims something the tree does not run
  (true-up l.1267 mismatch closed); `Design` (rung C). *Disposition:* promote. *Gates:* M0.1.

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
