# Async messaging on the Drystone stack — the base case, its ring, and its group of seven

date: 2026-11-29 (walked with the owner the same day; seven grounding sweeps over the workspace)
**Status: DRAFT for owner review (revised 2026-12-21, review Pass 1 folded).** Nothing below is
started. The independent review (`REVIEW-async-messaging-independent-2026-11-29.md`, beside this
file) was walked with the owner item by item on 2026-11-30 and 2026-12-21; every answer is
verbatim in the worktree ledger (`CroftC/worktrees/drystone-apply/ROADMAP-DECISIONS.md` § Independent
review walk) and summarised in § Decision log rows 14–40. The review's `PLAN:nnn` line citations
refer to this file as it stood at `438e0c6`. Grounding sweeps are in the worktree
(`grounding/*.md`, `grounding/review-2/A–H`) until this plan lands, then in this file's citations
only. "Plan decision N" below means this file's § Decision log; "true-up decision N" means the
46 owner decisions of the true-up document. The two lists share numbers and are never the same list.

**Executes:** the owner's direction of 2026-11-29 (recorded in
`beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` § Owner decisions,
"Direction, 2026-11-29"): return to the kernel — two clients, then a client in a client group,
with local authority and no central component, before any helper.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Bound by:** `beta/impl/delivery-layer/08-experiment-methodology.md` (fidelity rungs; a bare
CONFIRMED is inadmissible); `beta/drystone-spec/conventions-and-decisions.md` A.9 (evidence
ladder); `CroftC/.claude/VERIFICATION.md` (four false-green shapes); `CroftC/.claude/PATTERN.md`
(a rule with no check decays into prose).
**Code lands in:** `croft/` (core, ports, ffi, android/social, a new headless peer bin);
`discovery/` (spec edits, this plan, harness scenarios if the scenario format is shared);
`connect/` only for the published-record noun, out of scope here.
**Companion ledgers kept while this executes:** § Decision log, § Open questions, § Learnings
and course changes — the owner's instruction: *"let's not lose those decisions as we go through …
what did we learn throughout this process, what changed course as we identified academic versus
functional realities."*

---

## Problem Statement

The Drystone spec says the no-helper path is first-class: a meer is optional (Part 2 §5.4:316),
two clients on one network with no internet are "not a degraded mode" (§6.5.1:694-698), and
"Alice, or any node on the path, buffers the sealed bytes and retries when Bob returns"
(§6.6.1:722-724, tagged `Verified`). Part 1 §2.4:476-478 makes participation on a bare node a
MUST and says the no-helper path "MUST stay exercised and real."

The reference implementation does not do this. `croft`'s social app exchanges MLS-sealed chat
between two phones on one Wi-Fi after a typed pairing code (S2 runbook rungs 1–6 green,
2026-09-08/09), and that is where it stops:

- A send is fire-and-forget into iroh gossip. There is no outbox, no retry, no held copy, no
  redelivery (`core/chat-core/src/update.rs:50-77`; `ports/transport-iroh/src/transport.rs:356`;
  crate header `lib.rs:8-10` "NOT for offline delivery"). The only send state is an optimistic
  line that turns "confirmed" on the sender's own refresh whether or not anyone received it
  (`update.rs:106-113`; `ffi/src/session.rs:770-775`). A send into an empty swarm reports success
  (`transport.rs:329-335`).
- The swarm does not survive a restart and nothing rediscovers a peer: the spec's direct mode
  assumes mDNS discovery (§6.11.2:958-968, §6.9.2:904); croft has none, peers come only from the
  pairing code (S2 runbook l.276-278; social manifest l.16-20).
- Identity is a throwaway 32-byte device key in a plain file, principal id == device id, "not a
  persona" by its own comment (`android/social/.../SocialActivity.kt:179-196`;
  `ffi/src/session.rs:123-138`). No persona root, no signed client credential, no descent verified
  (`ports/keylayer-openmls/src/lib.rs:452-454`), no archive, no QR camera.
- The spec's own evidence for the sender side is thin: §6.6.1's `Verified` rests on an mls-rs
  spike whose crates are absent (true-up l.252, 1229); the sender's obligation is one sentence and
  everything after it is recipient-side recovery (§6.8.1, §6.6.3, §6.6.5). There is no retry
  schedule, no horizon for a held message, no abandonment state, no definition of "delivered"
  when gossip offers no ack (§6.10.4:940 defers to "dial-home acks" that are named once and never
  defined). "Horizon" is already a governance term (§7.6.9; `project/horizon.rs`).
- The group case lands exactly where the protocol is unexercised: §11.6:2160 says no-meer
  phase-1 catch-up "requires some member to retain and serve the commit stream, a mechanism no
  experiment has exercised", and the 2026-07 fan-out run found full settle degrading past N≈8
  with range reconciliation named as the fix (`FANOUT-M1.md:62-80`), a construction that is
  `Modeled` at loopback in discovery and absent from croft.
- Nothing publishes the social app: no release workflow has ever existed, releases are cut by hand
  and debug-signed, no signing key exists anywhere, and the `social` module has no release config
  (`ops/RELEASING.md:3,70`; `android/social/build.gradle.kts:1,25-36`).
- The harness the thesis called for — deterministic clock and RNG, scenarios, bit-reproducible
  gate (`alpha/thinking/thesis-lineage-groups.md:141-150,274-284`) — and the "scale and conflict
  harness across variety × quantity × peer count" workstream of the 2026-07-09 validation plan
  were never built for croft. Pieces exist elsewhere and are prior art, not a harness: a seeded
  `Scenario` runner in `alpha/Proofs/lineage-groups/crates/lineage-sim/src/lib.rs:37-52` (the same
  tree holds a root-signed lineage credential on openmls 0.8.1, which bears on open question 6),
  and a declarative scenario format with a conformance runner in `forage/scenarios/*.js` +
  `forage/conformance/run.js`. croft has per-crate pins, N=2 loopback tests, no fault injection,
  no multi-process harness, no `Clock` port, no diagnostics export.
- The client refuses what store-and-forward delivers (review B1). The fold rejects any envelope
  whose lamport is not greater than the last seen from that device
  (`core/social-tree-core/src/update.rs:1422-1431`) and the session treats that as fatal
  (`ffi/src/session.rs:1014`). A message that arrives late, by any road, is dropped for good; the
  spec says history is order-tolerant (§11.9), so the client is the side that is wrong. The
  lamport is also one counter per device across all groups, so one group sees gaps.
- Sealed bytes go stale (review B2). croft's MLS config keeps no past epochs
  (`ports/keylayer-openmls/src/lib.rs:50-56,248`), the spec makes periodic key refresh a MUST, a
  restored client is a new leaf, and ordinary commits have no carriage in the client at all. MLS
  cannot be the mechanism for anything outside the current epoch; that is what gap-aware history
  convergence (§6.8.1) is for, and croft has no reconciler in the client.
- The platform decides when a phone may run (owner, 2026-12-21: *"a significant hurdle here for
  real implementation will be the lack of ability to run background processes and such on android
  and apple"*). Two phones deliver directly only when both are online and reachable at once, so
  delivery is eventually consistent and the offline queue has to be robust.

So the kernel the owner wants to return to is both the least-built part of the client and the
least-earned part of the spec. Building it is also the first chance to earn the spec's
sender-side claims honestly, and to find where the protocol is naive about platforms.

## Approach

Work backwards from one scene and forwards through six milestones, each exiting with named
evidence on the A.9 ladder and, from M2 on, a published Android release.

**The scene (decision 1).** Two Android phones, each the client of a distinct persona. The two
people meet, one scans the other's code, and that act binds a persona to its root key and the
client beneath it. From then on each client can compose, seal, store and deliver messages to the
other with no component outside the two clients, over any path that exists between them, retrying
on a schedule its owner declares for as long as its owner declares. Every helper is a declared,
removable utility. A user may prefer a helper for everything; the two-client path stays viable
regardless, and the harness and the phones exercise it as the base case every helper is measured
against.

**The ladder (decision 3).** Nine scenario families the harness carries from M1 on, N a parameter:

| Rung | Scenario | Today |
|---|---|---|
| B0 | pair, both present | exists on the bench (S2 rungs 1–6) |
| B+1 | pair, absence: held, offered on schedule, delivered or lapsed | absent |
| B+2 | self ring: 2–3 clients of one persona; sent on one appears on all; a week-off client catches up from a sibling by range reconciliation, verifying never trusting | the rule is written (§6.6.5, §6.8.1); none of its tags is earned on a real stack (true-up l.279; EVIDENCE-MAP grades §6.8.1 `Modeled`); construction `Modeled` at loopback in discovery; absent in croft |
| B+3 | the group of seven forms from the social graph: a persona-bound invite (signed by a member the newcomer has already bound) carried out of band, verified against the stored binding, then chain admission | admission chain + MLS ops exist; Welcome rides gossip; `Vouch` is a fact type, not an admission input |
| B+4 | partial presence: 3 of 7 online; absent members catch up from whoever holds | 2-node D-peer measured; §11.6:2160 names the gap |
| B+5 | partition and heal, 4 and 3 | no >2-node partition test anywhere |
| B+6 | governance conflict: mutual expulsion → fork not verdict → local follow policy; the governance harness | CONTESTED detected and projected with tests; fork projection and follow policy absent |
| B+7 | departure vs ban, dormancy → cold, re-entry with a peer serving GroupInfo | kind discriminant exists; liveness/dormancy code absent; peer serving planned, not started |
| B+8 | helpers used by some members, not all; base case still passes with all off | relay live for calling; meer designed, not deployed |

**The harness is a first-class deliverable (plan decisions 4 and 26; owner 2026-12-21: *"extend
the plan and build the test rig in a robust way as a first class citizen"*).** One scenario
format, three tiers, the same invariants: T1 in-process with a scenario-driven clock, a wake model
and seeded RNG (scale and long time spans live here); T2 multi-process on one host over real iroh
gossip loopback with faults injected at a transport seam and at the network level; T3 the
registered devices plus laptop peers. The harness has its own milestone (MH) ahead of the features
it tests, its own tests (each injectable fault ships with a scenario it must catch and one it must
pass), and stays in CI after this plan.

**Evidence is stated in the spec's terms, never by tier (plan decision 23).** A.9 keys `Verified`
on real crypto or real transport in a running reference implementation, not on device count;
`Modeled` is a reasoning-complete model not backed by real crypto; `Measured` is a kind of
evidence (a number someone took), not a rung. Every Success and Exit line below states
`tag (fidelity rung A real-library / B model-form / C static, per 08-experiment-methodology;
stand-ins named)`. A line with a stand-in for the seal or the transport cannot read `Verified`.

**Time-based checks have a fast variant and a confirmation (plan decision 38).** Everything the
client decides by its own clock is exercised by moving that clock: fully in T1 and T2, and on a
phone by setting the date with automatic time off. What the operating system grants (background
windows, standby ranking, OEM app-sleeping) runs on elapsed uptime and learned usage and is not
moved by the date; it is exercised by Android's forced-state developer commands for repeatable
worst cases, and confirmed once in real time.

**The milestones, in order (plan decision 40, the owner's explicit yes of 2026-12-21).**

| # | Milestone | Contains |
|---|---|---|
| 1 | M0 words and decisions | status words and the primary-device rule as a walked proposals document; T7 gated on item 39; the follow-rules design walk; the release workflow for the social app |
| 2 | MR real constraints | eight experiments on the phones, no outbox code |
| 3 | MH the test rig | transport seam, wake-model clock, real MLS at T1, invariant checker, real partition, seed replay, the all-helpers-off gate, tracing, the endpoint stall diagnosed |
| 4 | M1 the delivery core | late-accept rule, MLS probe, commit carriage, several groups per identity, the robust queue with declared bounds, client-to-client reconciliation, the re-sealed push, acknowledgements and status strings |
| 5 | M2 real copies and first phones | stable port and local announcement, restart and address-change recovery, local take-back, the first two-phone absence run, first release |
| 6 | M3 identity and pairing | gated on the identity plan's draft; the one card; the invite decision table; the ring on hardware |
| 7 | M4 phones in the real world | two cellular legs, the hotspot rung, seven on the desk, time checks by clock with one confirmation each |
| 8 | M5 helpers | ADR for relay in the social transport; helper-on variants beside the helpers-off gate |

MR and MH do not depend on each other and run side by side (phones and laptop); MR's wake numbers
feed MH's wake model when they exist. Every rung runs at T1 and T2 before a phone sees it, or the
task states why not (plan decision 31). The group of seven runs in T1 from MH on and on the real
client once M1's structural prerequisites land (plan decision 24).

**The two-way contract between protocol and reference implementation.** The owner's framing:
*"the practicals are gonna tell us about where the protocol is being naive or ill-informed, and the
protocol will tell us what needs to define what the boundaries are, regardless of the reference
implementation, because that is maybe limited by Android as a platform … desktop or non-Android
Linux phone maybe could."* Every milestone therefore carries both directions: what the build
teaches the spec, and what the spec must define even if Android cannot do it.

## Reasoning

- **Why the pair first and the group from M1.** The owner: *"yes there is the base case but that
  expands to base case group built on top of the social graph quickly."* N is a harness parameter,
  so the group costs nothing extra in T1 and the self ring (B+2) is the first group the system
  forms, trusted because every member is you. Deferring the group would have hidden the §11.6:2160
  gap until the phones.
- **Why harness before phones, and why it has its own milestone.** Every rung is proven in T1,
  then T2, before a phone sees it, so a device failure always has a fixture to drop into.
  `design-philosophy.md:448-458`: harnesses are part of the first walking skeleton's definition of
  done, never retrofitted. The first draft said this and its task list did not do it (review M12:
  B+6 skipped T2, B+7 never left T1, B+8 had no scenario, the fault layer could not partition).
  The owner's answer was to make the rig first-class, so the first line of queue code is written
  against a rig that can already fail it.
- **Why real constraints are measured before the queue is shaped (plan decision 37).** The first
  draft measured Android's wake budget in M4, after shaping the outbox around a free-running timer
  in M1. Nobody owns a timer on a phone. MR measures what the OS grants and how often two phones
  overlap; T1's clock is driven by a wake model, never free-running.
- **Why pairing after the hostile network (M3 after M2).** M1 and M2 run on throwaway keys and
  harden delivery before identity changes. The counter-argument (identity shapes addressing) was
  put to the owner: *"after's fine."* The risk is a rewrite of queue addressing when the persona
  root arrives. The first draft's mitigation ("the outbox keys on `(device, lamport)`, which does
  not change shape") did not survive review B1: the key and the acceptance rule are M1's first
  task, and M3 re-runs the whole scenario library on signed credentials (plan decision 31).
- **Why a release every milestone from M2.** The owner asked for it. A release forces the signing,
  versioning and changelog questions early, and installing from the release page rather than a
  cable is the honest form of "two phones running the published build".
- **Why "local authority" is a line in every milestone, not a section.** The owner repeated it
  unprompted: *"again, all with local authority and REQUIRING no central authority or processing
  BUT being able to leverage it when desired."* It is the test every task answers, not a feature.
- **Why the self ring's catch-up is the first earning of its rule, not a port (plan decisions 22
  and 26).** Researched 2026-11-29 at the owner's request: §6.6.5 states the two invariants (trust
  a record only on its own signature and fold, never the sibling's word; reconcile history only,
  never governance). The first draft read their `Verified` tags as earned. They are not: the
  true-up records §6.6.5's as "unearned as tagged", EVIDENCE-MAP grades §6.8.1 `Modeled`, and
  §6.6.1's `Verified` is about exactly-once dedup on a run with a placeholder payload, no MLS and
  no transport. The discovery reconciler is one function holding both peers' data; the client
  needs a two-party wire protocol, which is design work with its own probe (M1.13).
- **Why cellular is two declared legs (plan decision 20).** The first draft said the direct path
  fails on cellular; the second said it was measured working. What the call runbook measured
  (§17:1060-1062) is "connected THROUGH THE RELAY first … and holepunched to direct", on the
  calling transport. Holepunching needs a meeting point. The social transport has the relay off
  and exchanges interface addresses only, by design. The owner had already said direct "will
  sometimes fail without the iroh meeting point, that's okay, we want to look at both cases". M4
  measures no helper and our relay as meeting point only; n0's discovery service is not tested.
- **Why several delivery techniques, not one (plan decision 15).** The owner: *"I think it's b but
  it isn't necessarily one answer, it could be several techniques depending on the need."*
  Reconciliation is the complete mechanism between two trusted clients; a re-sealed push fits a
  short wake window; both feed one acceptance rule and one set of status words.

---

## Decision 6 (ACCEPTED 2026-11-29, option (a)): maintainability as a first-class deliverable

The owner: *"our goal is to build something maintainable and the maintenance itself should be a
first class concern … debugging and troubleshooting and extensions but also integrity."* Five
deliverables, all in M1 except where noted, none retrofitted:

1. **Diagnostics export.** A client dumps its full state (store, outbox, projections, profile,
   versions) as a readable artifact. `croft-arc` and the FFI have no such command today.
2. **Integrity replay.** Replay the store from genesis and confirm the projections byte-for-byte;
   `fold_derived.rs:983 rebuild` and its tests (2431, 2479) are the seed; it becomes a command a
   user can run from the app and the harness runs on every scenario.
3. **Versioned formats with migration tests.** redb values already carry `u8 version || payload`
   and the comparator version (`tables.rs:96-197`); add a fixture store per released version and a
   test that opens each under the current code. The outbox table and the pairing blob v3 join the
   `WIRE-REGISTER.md`.
4. **Tracing that reaches logcat (E128), in MH, once, for this plan and the relay-flap work.**
   `tracing-subscriber` writing to `__android_log_write` (call runbook l.1192-1197); the tracing
   pins already fix what is DEBUG and what is WARN. `make logcat` filters the calling app's tag
   today and gains the social app's. From day one it carries wake and battery instrumentation
   (sweep G row 4): named wake locks with held time, the standby bucket on every background
   start, start failures, drain per 20-minute window.
5. **A phone bug becomes a fixture the same day.** The diagnostics export is importable as a T1
   scenario; `behavior-scale-methodology.md:113-139` already says scenarios double as UX repro
   cases with Export/Import. (M4 onward.)

---

## Milestones

Each milestone: the principle; goal; grounding (HAVE / PLANNED / SPEC SAYS / PRACTICALS VS
PROTOCOL, cited); tasks as `- [ ]` with **Probe / Success / Disposition / Gates**; what we expect
to learn or settle; questions it is expected to raise; exit evidence.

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
- [ ] **M0.5 The release path, as a checklist with refusals (plan decisions 18, 19).** Own
  worktree `worktrees/release-path/croft`, branch `claude/release-path`.
  *Facts:* the published v0.5.0 asset is `croft-call-0.5.0-rc.2-debug.apk`, signed by this
  laptop's Android debug keystore; CI never signed it. "CI-signed v0.5.0" is written in six
  places and wrong in all six (`ops/JOURNAL.md:844`,
  `ops/RUNBOOK-two-device-call-test.md:950,980,1221`, `TODO.md:21`,
  `CroftC/.claude/CLAUDE.md:75`). The triage queue's decision of 2026-09-28 ("from CI with the
  key that signed v0.5.0") is SUPERSEDED by the owner on 2026-12-21 with that premise corrected:
  one new release key signs both apps; this workflow signs the social app only; the calling app
  moves to the same key at the v0.6.0 cut with a planned uninstall on both phones.
  *Checklist, in order, each a refusal if skipped:*
  1. `.gitignore` rows for `*.jks`, `*.keystore`, `keystore.properties` land first.
  2. The keystore is generated outside every repository and never sits in a working tree.
  3. Secrets go into GitHub Actions secret storage from stdin (owner: *"make sure you use github
     secret storage"*); names recorded in `ops/RELEASING.md`, values never; one offline backup
     held by the owner.
  4. Signing runs only from a protected `release` environment and a tag ruleset; no step echoes,
     uploads or logs the keystore.
  5. A certificate-digest gate: the built APK's signer is compared with a recorded digest before
     anything is published.
  6. The workflow builds and signs `social` only, on `croft-social-v*`. CI cannot build an APK
     today (no NDK cross-compile of `libcroft_ffi.so`); that is the first thing this task builds.
  7. `.claude/VERSIONING.md` (croft is listed single-artifact), the `DEPLOYED.md` generator
     (`deployed-versions.sh:29-33` takes the newest `^v[0-9]` tag) and CHANGELOGS are updated for
     a second artifact; the dry run uses a tag the generator ignores.
  8. The six "CI-signed" sentences are corrected; the social manifest gains
     `allowBackup="false"`; `ops/RELEASING.md:3` stops saying croft has no CI.
  9. Before the first social release, a check that an in-place update keeps app data (the
     runbook §16 cause of "a reinstall wipes identity" was recorded as a signer difference; the
     signers were the same, so the cause is unknown).
  *Success:* a dry-run tag produces a signed social APK attached to a pre-release, its digest
  matching the recorded one, installed on the Samsung from the release page; a push from an
  unprotected ref is refused (watched through a pushed tag, not a hand-run script). Not a
  normative claim and carries no A.9 tag. *Disposition:* promote. *Gates:* M0.6.
- [ ] **M0.6 This plan ACCEPTED** by the owner. *Gates:* owner review of this revision.
- [ ] **M0.7 Tracking and registers.** *Probe:* a TODO pointer to this plan in croft and
  discovery; SHARED-CODE / DECISIONS entries before any reuse (the discovery reconciler's ideas,
  CISS's SimClock); SUPPLY-CHAIN obligations named per new dependency (QR scanner, argon2, BIP39,
  local discovery, the logcat tracing layer); the ENFORCEMENT matrix gains a social section,
  since this plan adds refusals (invite rows, unsigned-invite setting, bounds, take-back, release
  refusals) and the matrix covers calling only. Every device task below carries a `[device:]`
  tag and states the TESTBED claim and device-queue step. *Gates:* M0.6.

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
(item 39); the release dry run passed with its refusals watched; plan status ACCEPTED.

### MR — Real constraints, measured before the queue is shaped

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Measure what the phones actually grant, with NO outbox code: a probe app or the
existing social app plus adb and batterystats. Plan decision 37; the owner: *"let's see real
behavior in action so we are building to real constraints."*

**Grounding.** A survey of OS-level background technique (sweep G, worktree-local, techniques
only, no identifiers or code): on Android nobody owns a timer; the mature shape is a
non-persistent, time-boxed session (15–60 s) started by a wake source, re-armed by a periodic job
(15-minute floor), an allow-while-idle alarm and boot receivers; on Android 12+ a
battery-optimized app cannot start foreground work from an alarm or a job. Wakes that come with
location permission do not transfer to a messenger. On iOS, with no server and no push, two
suspended phones have no way to wake each other. `docs/PLATFORM-POSTURE.md:67-96` names Doze,
app-standby and OEM killers and records no measurement.

**Tasks.** Each states its fast variant (forced state or clock) and whether a real-time run is
needed (plan decision 38). Exact adb commands are confirmed against Android's documentation when
the task is written, not assumed. All `[device: android x2]` unless noted; TESTBED claim and
`bash .claude/bin/device-queue.sh --have samsung` first.
- [ ] **MR.1 Wake budget per posture.** Default; battery-optimization exemption granted; a
  foreground service (dataSync or shortService type, never location). Samsung and Pixel. Fast:
  forced idle and forced standby bucket give worst-case numbers. Real time: one run of a day or
  two for typical numbers. *Output:* windows per day, window length, bucket over time → MH's wake
  model; the posture setting's honest strings.
- [ ] **MR.2 Connect and sync inside one window.** Cold iroh endpoint from a granted window,
  connect to a saved peer, pull a small range, disconnect. Fully fast. *Output:* wall time per
  step; whether it fits a maintenance window or a job → the offer-session shape (M1.3).
- [ ] **MR.3 How often two phones are awake together.** Both backgrounded 48 h, windows logged on
  each, overlap computed; variant with one phone foreground. No fast variant: this is the OS's own
  timing. Bluetooth as a wake is a note only. *Output:* P(both awake) per posture pair, expected
  hours to first overlap → whether phone-to-phone with no helper is a product posture or a demo.
- [ ] **MR.4 Finding the peer again.** Reboot, Wi-Fi roam, DHCP change; reconnect from a saved
  address with relay off; NSD availability and behaviour in the background. Fully fast.
  *Output:* which discovery works backgrounded → M2.1.
- [ ] **MR.5 The room with no internet.** One phone as hotspot, mobile data off, relay disabled;
  direct connect; address change on hand-off. Fully fast. *Output:* → M4's hotspot rung and MH's
  address-change event.
- [ ] **MR.6 Battery cost per posture** over MR.3's 48 h: named wake-lock stats, drain per
  20-minute window. *Output:* drain per posture → decision 6 item 4; the posture setting.
- [ ] **MR.7 OEM app-sleeping.** Forced restricted state first; then the app unopened on the
  Samsung for several real days, once. Whether a date change moves usage-based ranking or
  Samsung's sleeping-apps is unknown and is itself measured here. *Output:* → the honest posture
  notice.
- [ ] **MR.8 iOS, by reading.** No iPhone is registered. Background refresh and processing
  budgets, silent-push limits, local network, Bluetooth with state restoration. *Output:* the
  plan states the iOS options honestly (foreground-only exchange plus opportunistic sync;
  Bluetooth proximity; a content-free wake hint as a declared helper). Rung C.

Moved out by the owner's answer (b), 2026-12-21: push as a measured helper goes to M5.5; the
multi-day hold stays after the queue exists (M4.5).

**Exit.** A dated table per experiment in `docs/PLATFORM-POSTURE.md`, each row `Measured (rung A
on the named device; n = runs stated)`, MR.8 `Design` (rung C); the wake model's parameters
handed to MH.2.

### MH — The test rig, first-class

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A harness that can fail the queue before the queue exists, with its own tests and exit
(plan decisions 26, 34, 36). Built against the client as it is today (B0 works on the bench).

**Grounding.** What ran in the review's harness sweep (rustup 1.97.1, offline):
drystone-convergence 46/46, croft-chat default 101/101, croft `chat-core` 21/21, `transport-iroh`
41/41. None of that is this harness. Not run: croft-chat's real-gossip feature and its fault
scripts, which did not build offline; its two real-gossip test binaries report `ok` with zero
tests in a default run (a VERIFICATION false-green shape). There is no transport port
(`ports/transport-iroh/Cargo.toml:5-8`, a deliberate ADR-0003 deviation), so nothing can be
injected under it. An in-process fault layer sits above gossip, which forwards before the
application sees a frame, so it cannot partition and never fires `NeighborDown`/`NeighborUp`.
Gossip dedups by content hash for 90 s. About twenty live endpoints on one host stall swarm
formation past 60 s, cause unproven (`ports/transport-iroh/src/testing.rs:5-26`). iroh-gossip's
own seeded simulated-time simulator is prior art to read first.

**Tasks.** (M1.1 and M1.2 keep their first-draft ids so the review's citations resolve.)
- [ ] **M1.1 Scenario format and the T1 runner.** *Probe:* a Rust-typed scenario (builder +
  `#[test]`) with a TOML/JSON export for the T2/T3 runners and the diagnostics import, so one
  scenario value drives all three tiers; `forage/scenarios` and `lineage-sim` read first.
  Scenario = peers (N, personas, clients per persona, which client is primary), events (send,
  go-absent, return, flap, partition, heal, kill, restart, address change, clock skew between
  peers, mixed app versions, expel, leave), faults (drop / delay / reorder / duplicate), a **wake
  model** per peer (windows granted per simulated day, from MR.1/MR.3), invariants. Report: per
  scenario and assertion, pass / fail / tolerated, agent-readable; every failure prints the seed
  as a one-line re-run command. *Success:* B0 runs twice to the same logical end state and fails
  when its invariant is inverted (VERIFICATION shape 3); `Modeled (rung A for the seal, rung B
  for the carriage: a function stands in for the transport)`. *Disposition:* promote to
  `croft/harness/`. *Gates:* M0.6.
- [ ] **M1.2 `Clock` and `Rng` as ports, driven by the wake model.** *Probe:* `trait Clock` and a
  seeded RNG port beside `LamportSource`; cores take them as parameters, never read them; the
  clock advances only as the scenario's wake model grants. Extend the clock lint to `chat-core`.
  *Success:* `core-purity` green with `chat-core` in it, and a deliberate `SystemTime::now()` in
  `chat-core` is refused by the CI job (watched through a pushed branch). *Gates:* none.
- [ ] **MH.1 Real openmls at T1.** *Probe:* T1 seals with the real key layer, so the class of
  failure behind review B2 is visible in simulation. Two runs are not byte-identical; the plan's
  reproducibility claim is "same messages, same order, same end state", asserted at the logical
  layer and said so. *Success:* a scenario that advances the epoch and then offers a stale seal
  fails in T1. *Gates:* M1.1.
- [ ] **MH.2 A global invariant checker under every scenario.** Every held message ends
  delivered or lapsed, never both, never neither; no duplicate delivery; ring convergence; fold
  determinism; no status shown without its evidence. *Success:* each invariant has a scenario
  that violates it and is caught. *Gates:* M1.1.
- [ ] **MH.3 A transport seam.** *Probe:* a port under the social transport (an ADR, since
  ADR-0003 deviated on purpose), so T2 can inject drop, delay, reorder, and duplicate **on
  receive** (below gossip's dedup). *Success:* each fault has a must-catch and a must-pass
  scenario. *Gates:* none.
- [ ] **MH.4 A real partition.** *Probe:* per-peer blocking at the network level (socket
  filtering or separate network namespaces; the choice stated with its reason), so gossip itself
  is separated and `NeighborDown`/`NeighborUp` fire. *Success:* a 4|3 split in which a message
  sent on one side is provably absent on the other until heal. *Gates:* MH.3, M2.2.
- [ ] **MH.5 The same scenario at T1 and T2, end states compared.** *Success:* a deliberate
  divergence between the tiers is reported. *Gates:* M1.1, M2.2.
- [ ] **MH.6 The all-helpers-off library as a permanent CI gate (plan decision 34).** Every rung
  runs with every helper off on every change, from here on. Helper-on variants are added beside
  it in M5, never instead. A real `schedule:` trigger for the scale sweep. *Success:* a change
  that makes the queue wait on a helper fails the gate (watched through a pushed PR). *Gates:*
  M1.1.
- [ ] **MH.7 The endpoint stall diagnosed.** *Probe:* find why about twenty endpoints on one host
  stall formation, before any 14 or 21 run. *Success:* the cause named from captured evidence,
  or the limit recorded as a harness bound with its reason. *Gates:* M2.2.
- [ ] **MH.8 Tracing to logcat (E128)** per decision 6 item 4, with the wake and battery
  counters. *Success:* every refusal and every state change of the social app visible in `make
  logcat`. `[device: android]`. *Gates:* none.
- [ ] **M2.2 A headless chat peer** (id kept). *Probe:* a `bin/croft-peer` on the `Link` +
  `ChatSession` surfaces (not `croft-arc`), driven by the M1.1 scenario export, reporting states
  as JSON lines, with per-peer logs and a seven-peer orchestrator. It is also the extra client of
  the M3 ring (plan decision 27). *Success:* two peers run B0 over loopback with
  `RelayMode::Disabled`; `Verified (rung A; real MLS, real iroh, loopback, one host)`.
  *Gates:* M1.1.

**Exit.** Every fault and every invariant has a must-catch and a must-pass scenario; the
helpers-off gate is live and has refused once; B0 at T1 and T2 with compared end states; the
stall diagnosed or bounded; a `HARNESS.md` in croft saying what each tier can and cannot prove.

### M1 — The delivery core

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A client that accepts what arrives late, a robust offline queue, two delivery
techniques feeding one acceptance rule, and honest status words, proven on the rig at T1 and T2.

**Grounding.**
- HAVE: `core/chat-core` Intent/Effect/update/project with `Effect::Send` fire-and-forget
  (`model.rs:150-159`); `core/social-tree-core` fold, replay in `merge_cmp` order, projections
  (`horizon`, `completeness_ahead`, `head_ack`), envelope v2 with `author_device` and `lamport`;
  `ports/store-redb` with `local.rs` declared as "local truth: facts this device holds that are
  never folded and never sent" (l.1-7) — the outbox's natural home; time is a parameter in
  `call-core` (`camp.rs:41-44`) and `SystemTime`/`Instant` are clippy-banned in cores, enforced by
  the `core-purity` CI job; `LamportSource` is the only time-like port. Discovery:
  `drystone-convergence/src/simulation.rs:10-44` Node model (deliver / reconcile_from / fold, no
  clock, no scheduler); `CISS/src/clock.rs` SimClock; seeded-RNG patterns (`ap-ambassador`,
  `lineage-core/rng.rs`); proptest with committed regressions in `fold_pins`, `fold_derived`,
  `tests_stage7`. Governance tests already cover mutual expulsion, CONTESTED projection,
  `Resolution`, removal kind (`fold_pins.rs:280,333,382`; `removal_kind.rs`; croft-chat
  `contested_projection.rs:175-418`); `drystone-convergence/tests/stage4.rs` ceilings G/H/I/K.
- PLANNED: nothing. No outbox row in any TODO, plan or ROADMAP; "outbox" in discovery means the
  atproto write-outbox of an unrelated spike. The thesis harness (deterministic clock + RNG,
  bit-reproducible gate) was specified, never built in Rust. Stage 3 adversarial scheduler:
  specified only (`drystone-convergence/RESULTS.md:232-236`).
- SPEC SAYS: §6.6.1 D-self one sentence; §6.8.4 payload classes decide what is held at all
  ("the selector never guesses"); §11.9:2344-2366 delivery MUST NOT be relied on for order; §6.6.4
  dedup on byte-identical seals; §7.6 fork MUSTs (hard-stop, never auto-resolve, both-membership
  permanent); §6.6.5 / §6.8.1 the two convergence invariants, `Verified`.
- PRACTICALS VS PROTOCOL: the local fold is not delivery (`session.rs:770-775`); the protocol
  needs the sender's states (M0.1) before the core can model them. "Retries when Bob returns"
  presumes a sender awake to notice (`docs/PLATFORM-POSTURE.md:69-71`): the core must express
  the schedule as data the shell can honour or report that it cannot (M4 measures how much).

**Tasks.** In this order; the first five are structural prerequisites (plan decision 24), each
RED-first.
- [ ] **M1.9 The acceptance rule for a late record (plan decision 14; first task).** *Probe:*
  RED-first on the fold: a dataplane record below its device's high-water mark is accepted when
  its signature verifies and that slot is empty; governance facts keep strict order. Decide the
  reconciliation key in the same task: `(group, device, lamport)` or a per-group sequence, since
  one counter per device across groups leaves gaps a reconciler cannot tell from loss. The
  session stops treating the refusal as fatal for dataplane records (`ffi/src/session.rs:1014`).
  Record the divergence in SPEC-DIVERGENCE-REGISTER until it lands. *Success:* message 6 then
  message 5 both fold, in T1 and T2; a replayed 5 into a full slot is refused; a governance fact
  out of order is still refused; mutation audit on the rule; `Verified (rung A, loopback)`.
  *Gates:* MH exit.
- [ ] **M1.10 The MLS probe.** *Probe:* one test before `Hold` is shaped: seal, advance the epoch
  and the ratchet, open late and out of order; record what opens. This turns "the epoch window"
  from a library default the review saw reported (out-of-order tolerance 5, forward distance
  1000, past epochs 0 at openmls 0.8.1) into a recorded fact. *Success:* a table in the Review
  Log; `Verified (rung A)`. *Gates:* none.
- [ ] **M1.11 Carriage for MLS commits and key refresh.** *Probe:* ordinary commits have no way to
  travel (`invite` returns only the Welcome; the gossip frame has three kinds; `open` rejects
  non-application messages). Design and build it, including how a returning client drains the
  commits it missed with no meer (§11.6:2160: "a mechanism no experiment has exercised") and the
  24 h refresh cadence. *Success:* a client absent across N refreshes returns and reads new
  traffic, T1 and T2. *Gates:* M1.10.
- [ ] **M1.12 More than one group per identity.** *Probe:* the client holds one MLS group and one
  iroh endpoint per identity (`keylayer-openmls/src/lib.rs:64-71,596-599`;
  `ffi/src/link.rs:91-113`); the ladder needs a pair, a device-Group and a group of seven at
  once. Also: the 4096-byte gossip ceiling with no fetcher for larger records
  (`record.rs:13-27`), and the session's hard-coded `Standing::Seated` / `fork: None`
  (`ffi/src/session.rs:463,476`), which keeps any fork off every screen. *Success:* one client in
  three groups at once in T2; an oversized record is fetched or refused with a reason; a
  contested state reaches the projection. *Gates:* M1.9.
- [ ] **M1.13 History reconciliation between two clients (was M2.3; plan decisions 15, 26).**
  *Probe:* this is a new two-party wire protocol, not a port: the discovery reconciler is one
  function holding both peers' data. Its own probe first, then a Negentropy-style
  one-dimensional reconciler over M1.9's key, run on connect and on `NeighborUp`; every record
  accepted only on its own signature and fold (§6.6.5); history only, never governance. How
  reconciled records are protected on the wire between the two clients is decided here and
  recorded. The wire fingerprint is `[gates-release]` (Appendix B). *Success:* a ring sibling a
  simulated week behind catches up shipping only the divergence; a tampered record from a sibling
  is rejected; `Verified (rung A, loopback)` — the first earning of §6.6.5 and §6.8.1 on a real
  stack (plan decision 22), with P2:822 and P2:824 added to the application pass's retag list.
  *Gates:* M1.9, M1.12.
- [ ] **M1.3 The robust offline queue in chat-core and store-redb (plan decisions 15, 32).**
  *Probe:* RED-first on M0.1's statuses. `Intent::SendMessage` yields `held` and a `Hold` record
  in `local.rs` holding the author's **signed plaintext record**, never sealed bytes (the
  envelope is already durable and indexed, `session.rs:371`), with payload class, hold schedule,
  hold window, attempts, and a persisted last-successful-exchange time from which the next offer
  is computed from disk (sweep G row 5). The offer session is time-boxed to what MR.2 measured.
  **Bounds, owner-declared with defaults:** hold depth, bytes, per-peer rate; the default values
  are put to the owner when this task is written, informed by MR. At a bound the author is told;
  nothing is dropped silently. `lapsed` surfaces to the author. Payload class decides retention.
  *Success:* B+1 at N=2 in T1 and T2: a message held across 365 simulated days under MR's wake
  model, delivered on the peer's return or lapsed with the author told; the queue survives kill
  and restart; a full queue refuses with the stated reason; mutation audit on the state machine;
  `Verified (rung A, loopback)` for delivery, `Modeled` for the year (simulated time).
  *Gates:* M1.9, M1.10, M0.1.
- [ ] **M1.14 The re-sealed push.** *Probe:* a second delivery technique beside reconciliation:
  when a peer appears, the held record is sealed under the **current** epoch and pushed once.
  It feeds the same acceptance rule (M1.9) and the same statuses. The delivery layer is a small
  set of techniques selected by need, declared on the profile (M0.4). *Success:* a push inside a
  single short wake window delivers where a multi-round reconciliation would not have finished;
  a push and a later reconciliation of the same record deliver it exactly once. *Gates:* M1.3.
- [ ] **M1.15 Acknowledgement and the primary-device rule.** *Probe:* build M0.1's evidence: the
  primary-device fact and opt-in in the ring; a non-primary acknowledgement shown as its own
  status; the primary's implicit acknowledgement on its next connection to the author; the
  per-member count for a group. *Success:* a scenario where only the author's own tablet has the
  message never reads delivered; one where only the recipient's tablet has it reads "received on
  another device"; the count is right at seven with two absent. *Gates:* M1.13, M0.1.
- [ ] **M1.4 The three-state send surfaced, honestly.** *Probe:* `neighbour_count` becomes an
  input to `Offer`; swarm-empty is a state the shell must show (true-up decision 21). Gossip's
  active view is about five, so at seven a neighbour is not the recipient; `offered` says only
  what M0.1 lets it say. *Success:* a scenario with zero neighbours never reaches `offered`.
  *Gates:* M1.3.
- [ ] **M1.16 The queue wired through `ffi` into `android/social`, with status strings.**
  *Probe:* no first-draft task did this. Minimal text status beside each message in M0.1's
  words, before any phone run; visual design later (the UI plan). *Success:* a JVM journey test
  shows `held` then `delivered` on the Android surface. *Gates:* M1.3, M1.15.
- [ ] **M1.5 Self ring and group in T1 and T2 (B+2 … B+7).** *Probe:* N=3 one persona (ring), N=7
  distinct personae. Governance: mutual expulsion → CONTESTED → fork projected as two lineages →
  each seat's follow rule (as walked in M0.3) picks one; the scenario asserts that bystanders
  see both and the subject is not offered "both"; departure vs ban; dormancy proposed by a
  member's own clock and effected as a Group act (plan decision 21); re-entry. *Success:* every
  rung has a scenario passing and an inverted-invariant scenario failing, at T1 and at T2; the
  fork scenario ends with John in exactly the lineage his rule names. *Gates:* M1.12, M1.13,
  M0.3.
- [ ] **M1.6 Scale sweep in T1.** *Probe:* N ∈ {2, 3, 7, 14, 21}; 21 is the ceiling (the proxies
  table). Messages 10⁵; queue depth to its declared bound; 365 days. *Success:* a table in the
  Review Log; `Modeled`. *Disposition:* the scheduled sweep of MH.6, not a gate. *Gates:* M1.5.
- [ ] **M1.7 Diagnostics export and integrity replay** (decision 6 items 1, 2). *Probe:* a
  command that dumps store + queue + projections + versions; `rebuild` exposed as
  `verify_integrity`. *Success:* the export of any scenario re-imports and replays to the same
  projections. *Gates:* M1.3.
- [ ] **M1.8 Format versioning** (decision 6 item 3). *Probe:* the `Hold` table and its layout
  enter `WIRE-REGISTER.md` with a version byte; a fixture store is committed and opened by every
  later version's test. *Success:* the migration test exists before the second version does.
  *Gates:* M1.3.

**What we expect to learn or settle.** How far "inside the epoch window" reaches in practice.
Whether one acceptance rule serves both techniques without a special case. What `delivered`
costs to detect when the primary is rarely the device that receives first.

**Questions this milestone is expected to raise.** The default bounds (to the owner at M1.3). A
held message to a forked group: offered to which lineage? Recommendation: the lineage the
author's own rule follows. Should `lapsed` be re-armable by the author?

**Out of scope here, with the reason (plan decision 32).** A member flooding a small swarm: the
per-peer rate bound is the only defence in this plan; anything stronger is governance. Who is
obliged to retain history and commits for absent members, and for how long: D-peer is opt-in per
member (P2:754); recommendation, any present member serves what it holds, and the profile says
so; an open question for the spec, not a task here.

**Exit.** B0–B+7 at N up to 7 in T1 and T2 with the helpers-off gate green; §6.6.5 / §6.8.1
`Verified (rung A, loopback, one host)`; the year `Modeled`; export/replay round trip; mutation
audits on the acceptance rule and the queue with survivors triaged. No release.

### M2 — Real copies, finding the peer again, first release

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** The same scenarios over croft's real iroh gossip between processes on one laptop, with
faults; peers survive a restart and find each other again; the first social APK on GitHub.

**Grounding.**
- HAVE: the 2026-07 loopback testbed (`alpha/experiments/croft-chat/`, frozen, iroh 1.0.0 vs
  croft's 1.1.0; bash scripts portable): same-host recipe (`RUN.md`), X2 fault injection = kill -9
  only, FANOUT-M1 at N=2/4/8/16 with the N≈8 settle flag and its diagnosis (hub re-flood on
  `NeighborUp` ≈ O(N²); RBSR named as the fix). croft: `transport-iroh` with `SwarmLock` for
  cross-process tests, N=2 loopback tests, `Link` FFI object as the chat-peer surface
  (`ffi/src/link.rs:75-233`); `croft-arc` is a calling arc, not a chat peer. RBSR construction
  recommended and `Modeled` in discovery (`rbsr-construction.md`; `croft-chat/src/anti_entropy.rs`
  RUN-09/12); absent in croft. Dedup: croft opens MLS before deduping, "masked today by
  iroh-gossip's message-id dedup" (true-up T-6-12; `session.rs:823-845`).
- PLANNED: nothing names fault injection or 7/14/21 processes. X2 backlog: "A4/M2 return-backfill".
- SPEC SAYS: §6.5.1 C-direct; §6.10.4 gossip best-effort, absent nodes get nothing; §6.6.4 dedup
  on seals; §11.9 order tolerance for history, order required for commits (2354-2358); hot-N
  ~1500 "Load-bearing, unearned" (§11.6:2181). §6.11.2 Mode 2 assumes mDNS discovery (§6.9.2).
- PRACTICALS VS PROTOCOL: gossip's message-id dedup means a rejoining node never receives earlier
  frames (X2 GAP: 1 of 815), so "outbox survives restart" is impossible without sync-on-connect;
  the swarm does not survive a restart and nothing rediscovers the peer (S2 l.276-278), which the
  spec's Mode 2 hides behind mDNS the client does not have. The protocol must define pull-on-
  connect as the carriage-independent floor (decision 23's model 3) regardless of whether a
  platform offers mDNS.

**Tasks.**
- [ ] **M2.1 Finding the peer again (plan decision 25).** *Probe:* a persisted dial card is stale
  on restart today (no bind address; iroh binds port 0) and on any address change (true-up
  decision 15). Each client keeps a stable port across restarts and announces itself on the
  local network (mDNS/NSD: no server, nothing leaves the network), as MR.4 found it to behave in
  the background. On `NeighborUp`, reconcile (M1.13). The floor is stated plainly in the profile
  and on the screen: on different networks with no helper, the pair waits until it shares one,
  or a declared helper finds the peer. *Success:* kill -9 both peers, restart, B0 resumes without
  re-pairing; an address change mid-conversation (the MH event) recovers; the held message from
  B+1 is delivered after the peer's restart; `Verified (rung A, loopback)`. *Gates:* M1.13, MR.4.
- [ ] **M2.4 Faults at N=2 and 7.** *Probe:* B0–B+5 under each MH fault alone and combined,
  including the real 4|3 partition; dedup on the outermost sealed bytes before MLS (true-up
  decision 26), with the duplicate injected on receive so the new dedup, not gossip's, catches
  it. *Success:* every rung passes; `Verified (rung A, loopback; faults injected, not real
  networks)`. *Gates:* MH exit, M1.5.
- [ ] **M2.5 The 7 / 14 / 21 sweep** (owner: "just to see what we see"). *Probe:* star and mesh
  bootstrap; `live_sent`, resync bytes, time to head convergence, time to full settle, with
  M1.13 in place. *Success:* a table against FANOUT-M1's; the N≈8 flag closed or re-filed.
  *Disposition:* record; nothing gates on it. *Gates:* MH.7, M1.13.
- [ ] **M2.7 Local take-back, before the first release (plan decision 30).** *Probe:* the
  2026-09-08 rule: "Do not offer to
  share a capability that cannot be revoked, or say plainly that it cannot." A person removes a
  paired peer on their own phone; their client then stops accepting from that peer and stops
  reconciling with them. A local act, no server, built on the pairing the app has today so that
  no release offers pairing without it; M3.4's pairing record inherits it. Removal from a shared Group is a governance act
  and stays with B+6/B+7. *Success:* after take-back the removed peer's offers and reconciliation
  attempts are refused with a reason (ENFORCEMENT row), at T1, T2 and on the phones. *Gates:* M2.1.
- [ ] **M2.6 First release and the first two-phone absence run.** *Probe:* `social` built and
  signed by M0.5's workflow as `croft-social-v0.1.0`; `[Unreleased]` written on the branch;
  `DEPLOYED.md` regenerated. `[device: android x2]`. *Success:* both phones install from the
  release page and run B0, B+1 (one phone off for an hour, and by date change for three days)
  AND restart-and-recover (both apps force-stopped, relaunched, no re-pairing, the held message
  delivered) on one Wi-Fi, each state readable on screen and in `make logcat`; `Verified (rung
  A, two named devices, one Wi-Fi)`. *Gates:* M0.5, M2.1, M2.7, M1.16, MH.8.

**What we expect to learn or settle.** Whether range reconciliation closes the N≈8 settle gap.
Whether a stable port plus local announcement is enough on one Wi-Fi after a restart.

**Questions this milestone is expected to raise.** What the spec says about discovery when a
platform has no local announcement in the background (recommendation: §6.9.2 lists mDNS as one
realization; persisted address plus pull-on-connect is the floor every profile MUST have).

**Exit.** B0–B+5 at N=7 over real sockets under faults including partition, `Verified (rung A,
loopback)`; the 7/14/21 table (`Measured`, numbers only); `croft-social-v0.1.0` installed from
the release page with restart-and-recover and local take-back shown on both phones.

### M3 — Pairing that asserts a persona

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** A persona root the user holds, client credentials it signs, a QR that carries the
assertion, a camera to read it, a protected archive, and the device-Group admitted by lineage.

**Grounding.**
- HAVE: `PairingBlob` v2 {dial card, key package, group id}, base32 + blake3 checksum, QR-shaped,
  pinned (`pairing.rs:62-71, 15-19, 282-287`; `pairing_pins.rs`); FFI `pairing_code` /
  `read_pairing_code`; `PairingPanel` typed text with the comment "a 569-character code is not
  something anyone should have to read aloud if a camera works" (`SocialScreen.kt:321-322`);
  `pairedPeer` in memory only. Credential = `BasicCredential(principal bytes)`; `joiner_lineage` is
  the asserted 32 bytes, no chain verified (`identity.rs:59-64`; `lib.rs:452-454`). Key storage
  pattern: `EncryptedSharedPreferences` + `MasterKey` (`IdentityStore.kt:17-23`). ADR-0003
  Decision 5 names `KeyCustody` as a future port. No BIP39 anywhere in croft; a discovery spike
  did a 24-word + XSalsa20-Poly1305 round trip (`drystone-reviews-and-experiments-log.md:151`).
  The shipped "M3 identity proof" is the atproto DID via OAuth for calling, not a persona root.
  `alpha/thinking/multi-device.md §10.1` (DECIDED 2026-06-16): independent device keys each with a
  credential signed by the lineage root; optional HD seed as lose-all-devices backup only.
- PLANNED: true-up item 42 (archive = root + signed identity mappings, HIGH priority); items 12,
  13 (root signs client credentials; signing over derivation; "one persona one vote the backstop");
  38 (published record); one-stream R6 (desktop QR a phone scans, "largely UI work"). The plan
  "identity flows from the persona" is not written. connect has nothing on did:webvh yet (E161 =
  connect #10; its TODO expects a croft S3 proposal).
- SPEC SAYS: a persona is "a root key pair standing for a single cryptographic lineage" (Part 2
  l.65); the principal key is its own CA for its clients, and adding a device is "the deliberate,
  high-trust act, for example scanning a code, that the principal then attests" (§4.5.1:194); a
  scan "binds existing trust to a key" (Part 1 §2.0:165-167); thresholds count personae by
  lineage, "more devices does not grant more rights" (l.431); device-Group admission is
  lineage-restricted at the credential-validation hook (§6.6.5:768, `Verified`); recovery backs up
  to "an air-gapped QR or printed sheet, a file export, or a blind encrypted-blob-vault", ciphertext
  only, memory-hard KDF, portable, restores "exactly the lost principal's authority and never more"
  (§7.3.9:1156-1170). Left to the implementation: root format, credential wire format, custody
  medium, archive format, KDF.
- PRACTICALS VS PROTOCOL: Android has no persona concept; the OS keystore protects a device key
  and cannot export it, so the root must be generated in software, wrapped by the OS key at rest,
  and exportable only through the archive. The spec's "principal signs each client's credential"
  needs a credential type openmls can validate at the hook: bare-signature today (profile l.94,
  139), so the descent proof rides in the credential identity bytes or an extension until the
  wire-freeze pin.

**Tasks.**
- [ ] **M3.1 Persona root and signed client credential.** *Probe:* RED-first in `keylayer-openmls`:
  root Ed25519 keypair in a `Zeroize` newtype; a client credential = client key + root signature
  over it; the credential-validation hook verifies descent; `PrincipalId` = root public key,
  `DeviceId` = client key. This carries out true-up items 10, 12, 13 and 42, which belong to the
  plan "identity flows from the persona". *Success:* a device-Group forms under
  lineage-restricted admission and rejects a non-descendant, on croft's stack; the FULL scenario
  library re-runs on signed credentials at T1 and T2 (plan decision 31); `Verified (rung A,
  loopback)`. *Gates:* the sibling plan exists as a DRAFT; the application pass for the DeviceId
  rename.
- [ ] **M3.2 The one card, with its chat section (plan decision 30).** *Probe:* the owner decided
  on 2026-09-08 "one card, with either capability omittable"
  (`croft/plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`): one format, two
  optional sections, one encoder, one scanner, each section with its own version. Chat pairing
  is the chat section: root public key + root signature over (client key, dial card). The card
  says what it grants before it is shown. Refuse the old chat blob loudly; QR capacity measured.
  *Success:* pins for round trip, corruption, downgrade and section omission; the card fits one
  QR at the chosen ECC. *Gates:* M3.1.
- [ ] **M3.3 QR display and camera scan on Android.** *Probe:* the scanner dependency under
  SUPPLY-CHAIN rules; `CAMERA` permission; show-and-scan both ways; a JVM journey test.
  `[device: android x2]`. *Success:* two fresh installs pair by camera on the two phones.
  *Gates:* M3.2.
- [ ] **M3.4 The pairing as a human act, stored.** *Probe:* a `PairingRecord` in `local.rs`
  (renamed from the first draft's `Binding`, which collided with E120's binding as a fold fact
  and ADR-0002's connections module): whose root, which client, when (local clock), how (scan /
  typed / archive); shown on the contact; never folded. All three provenances are legitimate
  pairings (plan decision 39; owner: *"they are legit pairings all, even if they have additional
  context"*); provenance and date are shown as context, never used as a gate. *Success:* the
  record survives restart and is in the diagnostics export. *Gates:* M3.2.
- [ ] **M3.5 The protected archive (item 42, HIGH).** *Probe:* `KeyCustody` port around
  export/import: root + signed identity mappings + pairing records, sealed under a passphrase
  with a memory-hard KDF (argon2id), portable file; BIP39 as an optional encoding of the root
  only. Stated in the task and on the screen: a restored client is a new leaf and can never
  open anything sealed before it rejoined; it recovers history only by reconciliation from a
  ring sibling or a member (plan decision 32). *Success:* export on the Samsung, wipe an
  emulator, import, the device-Group re-admits the restored client and the ring converges by
  M1.13; the archive opens under a newer app version by the M1.8 migration test; `Verified (rung
  A; the restore target is an emulator, named)`. *Gates:* M3.1.
- [ ] **M3.7 The persona-bound invite, as a decision table (plan decisions 9, 33).** *Probe:* the
  first draft's five paths overlapped and left gaps. One outcome per row:

  | Package signed? | Signer paired? | Signer's membership checkable? | Package fresh? | Outcome |
  |---|---|---|---|---|
  | no | — | — | — | refused with a reason. With the local setting "allow unsigned invitations" ON (off by default, on the model of Android's "install unknown apps"): a strong warning, then the person may proceed |
  | yes | yes (scan / typed / archive, shown) | yes | yes | offered: "Alice, whom you paired with on <date> by <how>, invites you to <group>, N members"; accepting proceeds to chain admission under the charter's add threshold |
  | yes | yes | no | yes | held; shown as from a paired person whose membership cannot be checked; accepting is an explicit choice |
  | yes | no | — | yes | held, shown as unvouched; accepting is an explicit trust decision, never a default |
  | yes | any | any | no (replayed or expired) | refused with a reason |

  The in-room scan is the second row with the room as the channel. An invite found through a
  published record is outside this plan (the identity plan). Whether the root itself signs
  invites, which keeps the root in routine use on a phone, is an open question for the identity
  plan; so are invite expiry and replay windows. *Success:* one test per row, an ENFORCEMENT
  matrix row and pin per refusal, both states of the unsigned setting covered; the screens and
  wording are a task in the UI plan and go through `DESIGN.md`. *Gates:* M3.1, M3.4.
- [ ] **M3.9 The ring on hardware (plan decision 27).** *Probe:* no first-draft task formed a
  device-Group on a device. One phone plus `croft-peer` on the laptop as one persona; then both
  phones as one persona plus `croft-peer`. `[device: android x2]`. A desktop chat app is later
  work this rung moves onto when it exists (roadmap note, not a task here). *Success:* sent on
  one appears on all; a client held back catches up from a sibling; `Verified (rung A; clients
  named: which phones, plus a headless laptop peer without a phone's background limits)`.
  *Gates:* M3.1, M3.5.
- [ ] **M3.6 Release** `croft-social-v0.2.0`. *Gates:* M3.3, M3.5, M3.7, M3.9.

**Out of scope here, named for the identity plan (plan decision 32).** Revoking one client
credential (a stolen phone); persona root compromise or rotation; invite expiry and replay
policy; whether the root signs invites.

**What we expect to learn or settle.** Whether bare-signature credentials can carry a descent
proof the hook validates, or the wire-freeze needs a credential type. Whether a QR can carry the
card at a usable ECC. The archive format, which becomes the one thing a user must keep.

**Questions this milestone is expected to raise.** The published record (did:webvh mapping the
atproto DID to the root) is outside this plan; the identity plan owes it and connect's E161
depends on it. How much of the trust reasoning a screen must show for a person to decide well.

**Exit.** Pairing by camera with descent proven, `Verified (rung A, two named phones)`; archive
round trip `Verified (rung A, emulator restore target named)`; the ring on hardware per M3.9;
`croft-social-v0.2.0` published.

### M4 — Phones in the real world

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** The base case on the registered devices under real absence, with Android's practical
limits measured and the protocol's expectations stated regardless of them.

**Grounding.**
- HAVE: Samsung SM-S947U1 (standing, no SIM) and Pixel 9 Pro (borrowed, the only cellular);
  re-sign-in step 0; never `adb install -r` over the released APK; claims and the device queue
  (`TESTBED.md:12-19, 39-52, 121-168`); real airplane mode "stays owed" (l.100-102). S2 runbook
  rungs 1–6 green; rung 6 proved force-stop + relaunch keeps the far device's history. Call
  runbook §17: the client is foreground-only by design, endpoint shut down on `onStop`
  (`MainViewModel.kt:315-333`); a backgrounded Pixel is honestly "NOT camped"; Pixel on LTE
  holepunched direct both ways within ~5 s, a stay-relayed case never observed (l.1029-1067); the
  relay flap asymmetry (Pixel reconnects, Samsung never; iroh's Android netwatch is a no-op); E128
  no tracing subscriber on Android. No `<service>` in any manifest; INTERNET only; no mDNS crate.
- PLANNED: foreground service + push-to-wake "a later phase" (`croft/TODO.md:25-31`); WorkManager
  refresh rejected for the session case (`plan-session-state.md:215-222`); foreground service out
  of that plan's scope ("stop and ask"). Nothing on Doze, battery exclusion, NSD, Bluetooth, hotspot.
- SPEC SAYS: §6.7:782-798 a backgrounded mobile OS forbids a live connection and only a push can
  wake; wake is a "conditional accommodation", P-none poll "always suffices"; no dial-home cadence
  number anywhere; §6.7's `Verified` on a backgrounded device presenting identical history is
  unearned (true-up l.277-278). §11.6 hours of absence are phase-1 "absent but seated". Part 1
  §2.4 bare node MUST.
- PRACTICALS VS PROTOCOL: `docs/PLATFORM-POSTURE.md:67-96` already names Doze, app-standby, OEM
  killers with per-OEM variance, FCM as the wake path, and leaves push as "an unresolved owner
  values question". The owner 2026-11-29: *"what if we say exclude this app from battery saving …
  what are the practical limits? We want to know both."* The protocol defines the hold schedule
  and the pull-on-connect floor; Android decides how often the client is awake to honour them; a
  desktop or a Linux phone may honour them fully. Nothing in the tree records App Standby buckets,
  `foregroundServiceType`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, or Wi-Fi Aware.

**Tasks.** Grounding note: the lifecycle the first draft cited (`MainViewModel.kt:315-333`) is
the calling app's; the social app has no lifecycle code and its endpoint closes only in
`onCleared`. All tasks `[device: android x2]` with the TESTBED claim and device-queue step.
- [ ] **M4.2 Rung ladder on two phones, one Wi-Fi.** *Probe:* B0; B+1 with the far phone
  force-stopped for an hour, then in real airplane mode for an hour, then powered off and
  restarted; the held message delivered on return via M2.1 and M1.13. *Success:* S2 runbook
  extended with rungs 8–10, each DEVICE-VERIFIED with date. *Gates:* M2.6.
- [ ] **M4.8 The hotspot rung (plan decision 29; the owner's base case).** *Probe:* one phone as
  access point, mobile data off: pair, exchange, leave, each go home, rejoin; messages written
  in between flow on reconnection. The same failure as an address change, already a T2 scenario.
  *Success:* a runbook rung DEVICE-VERIFIED; `Verified (rung A, two named phones, no internet)`.
  *Gates:* M4.2, MR.5.
- [ ] **M4.3 Android's limits, confirmed on the built app.** *Probe:* MR.1 and MR.6 measured the
  platform; this confirms the built app behaves as the wake model predicted under default,
  exemption granted, and a foreground service behind a setting (the user's choice). *Success:*
  the honest product string for each posture; `PLATFORM-POSTURE.md` updated; `Measured (rung A,
  two OEMs)`. §6.7 is not re-tagged from this table, which measures a different claim.
  *Gates:* MH.8, M2.6.
- [ ] **M4.4 The cellular leg, two declared legs (plan decision 20).** *Probe:* Pixel on LTE,
  Samsung on Wi-Fi. Leg 1: no helper (expected: no path; an interface address does not route
  across carrier NAT). Leg 2: our relay as a meeting point only, messages direct. Each leg is a
  helper row on the profile. n0's discovery service is not tested. `[device: android=pixel]`.
  *Success:* both measurements recorded; "no path to this persona" shown only when true;
  `Measured (rung A, one carrier)`. *Gates:* M4.2; leg 2 needs M5.1's ADR.
- [ ] **M4.5 The multi-day hold.** *Probe:* by date change with automatic time off, the Samsung
  holds for the Pixel across three simulated days in minutes, with a real power-off and restart
  to prove the queue survives a reboot. One real-time run confirms the fast variant, on dates
  the owner agrees (the Pixel is borrowed). *Success:* `Measured` for the real days; the year
  stays `Modeled`. *Gates:* M4.2.
- [ ] **M4.6 Seven on the desk.** *Probe:* two phones + five `croft-peer` processes; B+3
  formation by QR (phones) and persisted cards (peers); B+4 with the phones absent; B+5 with the
  laptop peers split by MH.4; B+6 fork shown on both screens with each phone's follow rule.
  *Success:* `Verified (rung A; two phones and five headless laptop peers, named as such)`.
  *Gates:* M4.2, M2.5, M3.7.
- [ ] **M4.7 Release** `croft-social-v0.3.0` with the posture setting.

**What we expect to learn or settle.** How long a held message waits on a phone with no helper
under each posture, by OEM. How often the no-helper cellular leg finds no path (expected:
always, until both phones share a network). What the honest product strings are.

**Questions this milestone is expected to raise.** Whether the spec should state a minimum
dial-home cadence (recommendation: no number; the profile declares, the client reports what it
achieved). Whether a foreground service is a helper (recommendation: no, it is the device's own
resource).

**Exit.** Rungs 8–10 and the hotspot rung green on both phones; the posture strings; both
cellular legs measured; the multi-day hold; seven on the desk; `croft-social-v0.3.0`.

### M5 — Helpers on, base case still passing

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** Relay, then meer, each declared and removable; a user may prefer them for everything;
the all-off run passes after each is added.

**Grounding.**
- HAVE: the relay live on production under enforce for calling (`relay.croft.ing:8443`,
  croft-stack); `call-transport-iroh` attaches to it; the social transport has relay disabled by
  construction. The meer is designed as a CISS custodian-queue mode (owner decision 2026-08-07),
  spiked at Rung A (`meer-queue/`), not implemented; CISS has no object DELETE, no `queue` kind, no
  GroupInfo channel (true-up l.1241). Retention settled 2026-11-29 (decision 27): erasure at the
  declared window is a MUST of the role; declared retention MUST, manifest release MAY; missed-mail
  reporting is a declared service level A–D; dial-home presence is binary.
- PLANNED: CISS plan `docs/plans/2026-08-24-1-plan-meer-custodian-queue.md` DRAFT; croft-stack
  "Mode 1 (relay + meer)" row (T-C-1); peer-served GroupInfo (DOSSIER Part 3.5) retires E105.
- SPEC SAYS: §6.6.2 as reshaped by decision 27; §6.5.2 relay as fabric; §6.8.3 adaptive selector
  — every cell's fallback is D-self with P-none; §11.9 store-and-forward vs swarm as a race.
- PRACTICALS VS PROTOCOL: the owner 2026-11-29: iroh's meeting point is "foundational to our
  tunneling and point to point … an intermediary, a helper, a more foundational one … be clear about
  when it's needed and when it's not, what does it give you." This milestone writes that sentence
  into the profile as a declared row per helper.

**Tasks.**
- [ ] **M5.1 Relay as a declared option in the social app.** *Probe:* an ADR first: the social
  transport guards by construction that "nothing in src/ may construct a relay-attaching
  endpoint" (`ports/transport-iroh/Cargo.toml:50-54`), and `RelayMode::Custom` reverses it. The
  camping pass needs an identity the social app cannot obtain today (no atproto identity); that
  is a named prerequisite. A setting; B0/B+1 across two networks, at T2 and then on phones.
  *Success:* helper-on variants pass BESIDE the helpers-off gate (MH.6), which stays green.
  *Gates:* M4.7; the ADR; the pass prerequisite.
- [ ] **M5.2 Meer as a declared option.** *Probe:* CISS `queue` kind with owner-declared retention
  (MUST) and manifest release (MAY); the selector offers to the meer when declared; dial-home
  pull; missed-mail service level declared and shown. A meer necessarily holds sealed bytes and
  inherits their limits (plan decision 15); the spec states them. Status on the author's screen
  is `held by <helper>`, never delivered. *Success:* B+8 at T2 and on the phones: one member
  uses the meer, others do not; a message held past the window is gone (storage checked);
  helpers-off gate green. *Gates:* M5.1; four unstarted items in CISS and croft-stack, named in
  the CISS plan, each a gate.
- [ ] **M5.3 Profile rows per helper.** For relay, meer, discovery: what it gives, when it is
  needed, what the no-helper floor is. *Gates:* M5.2.
- [ ] **M5.5 Push as a wake hint, measured (moved from the experiment set).** *Probe:* only if
  the owner wants the number: high-priority FCM into a dozing phone; latency and downgrade rate.
  A new dependency and a large-provider helper, so it is declared, content-free and removable.
  *Gates:* the owner's go-ahead.
- [ ] **M5.4 Release** `croft-social-v0.4.0`.

**What we expect to learn or settle.** Whether the selector can be declared without the user
reading a protocol. What the meer's service level A–D looks like on a screen.

**Questions this milestone is expected to raise.** Push-to-wake through a helper versus the
principle (`PLATFORM-POSTURE.md:86-96`); recommendation: a hint only, declared, never a carriage.

**Exit.** B+8 at T2 and `Verified (rung A, two phones plus headless laptop peers)`; every helper
has a helpers-off run that passes on every change; `croft-social-v0.4.0`. iOS: the owner said
"maybe our first stop after all this"; MR.8 states what iOS grants.

---

## What we cannot test, and the declared proxy for each (decision 5)

| Cannot | Proxy | Tag earned | Stays unearned |
|---|---|---|---|
| a year of retries | 365 simulated days under MR's wake model (T1, real seal); a multi-day hold by date change plus one real-time run (M4.5) | `Modeled` for the year; `Measured` for the real days | the year; Android over months |
| a fleet of phones | T2 at 7/14/21; two phones + five headless peers | `Verified (rung A, loopback)`; on devices, for the two phones named | any device count above two |
| a hostile internet | MH faults at the transport seam; real partition at the network level | `Verified (rung A, loopback; injected faults)` | real NAT shapes; faults are loss and separation, not topology |
| every carrier's NAT | the Pixel on one carrier, two legs (M4.4) | `Measured`, one carrier | every other carrier |
| every OEM's battery killer | One UI and Pixel stock: forced states, then real time (MR.1, MR.7, M4.3) | `Measured`, two OEMs | the rest; stated as a limit |
| real phones' on/off patterns | MR.3's 48 h overlap run; wake models in T1 | `Measured` for the run; `Modeled` beyond it | real people's patterns (owner: the test environment "will not mirror the real devices in real life on/off patterns") |
| real people's group dynamics | scripted personas; the owner's follow-rule examples as fixtures | `Modeled` | whether rules match intent |
| losing a phone | archive → emulator wipe → import; then the Samsung reinstall | `Verified (rung A, restore target named)` | an old archive vs a newer app (M1.8 covers versions, not years) |
| dormancy of 14–90 days | simulated time; proposed by a member's own clock, effected as a Group act | `Modeled` | nothing further |
| iOS | reading only (MR.8) | `Design` (rung C) | all behaviour; maybe the first stop after this plan |
| gossip at hundreds | out of scope; 21 is the ceiling | none | hot-N stays `Load-bearing, unearned` |

---

## Decision log (living)

| # | Date | Question | Decision | Recommendation given |
|---|---|---|---|---|
| 1 | 2026-11-29 | end goal | the scene above; base case always *possible*, never necessarily *first* ("the desire for [a helper] doesn't preclude the desire for the base case to be the base case always possible … keeps helpers as helpers") | as drafted, with the owner's correction |
| 2 | 2026-11-29 | milestones | M0–M5 as above; group folded in from M1 ("base + 5 more in a group for 7 total"); pairing after hostile network ("after's fine") | pairing after M2 |
| 3 | 2026-11-29 | ladder | B0…B+8 ("seems good so far") | nine rungs |
| 4 | 2026-11-29, confirmed 2026-12-21 | rungs → milestones, three tiers | First logged as decided although the ledger said "owner moved on … confirm at plan review". Reshaped by Pass 1 and CONFIRMED explicitly as the eight-milestone order in § Approach ("a", row 40) | — |
| 5 | 2026-11-29 | proxies | the table above ("That's fine") | — |
| 6 | 2026-11-29 | maintainability deliverables | ACCEPTED as the five items ("a"); items 1–4 in M1, item 5 from M4 | (a) |
| 7 | 2026-11-29, amended 2026-12-21 | release signing | ACCEPTED (a): the release keystore and its passwords live in **GitHub Actions secrets** (owner: "make sure you use github secret storage"), names recorded in `ops/RELEASING.md`, values never, one offline backup held by the owner. The first draft's "one key for the life of the app" had no owner words behind it and is removed. Supersession of the 2026-09-28 decision: row 18 | (a) |
| 8 | 2026-11-29 | T7 and retry | "a device … has to consider its own local time as authoritative for its own operations … every n I want to retry this thing, that doesn't violate the principle" → M0.2 | — |
| 9 | 2026-11-29, amended 2026-12-21 | Welcome carriage with no server | DECIDED at plan review: the ONE mechanism for now is the **persona-bound invite carried out of band** — signed by a persona the recipient has bound, carried by any channel, verified locally against the stored pairing record ("the trust is basically accepting the package but we can sign it and we have foreknowledge"). The first draft wrote "bound in person"; scan, typed and archive pairings all count (row 39). The five paths are replaced by M3.7's decision table (row 33). "The rest is mostly reasoning on how to surface decisions being made to the user and trust boundaries." | — |
| 10 | 2026-11-29 | gossip at 7 | "stick with what we got; add a 7 / 14 / 21 test case" → M2.5 | — |
| 11 | 2026-11-29 | cellular | measure both cases; store-and-forward means it delivers when it can connect, a level of service that is the user's choice; iroh's meeting point is a foundational helper to be declared | — |
| 12 | 2026-11-29 | iOS | "maybe our first stop after all this — platform-specific configuration and optimization" (the first draft dropped "maybe") | — |
| 13 | 2026-11-29, corrected 2026-12-21 | self-ring catch-up safety | researched: the rule is written in §6.6.5/§6.8.1; none of its tags is earned on any real stack; this plan is the first to earn them (M1.13). See row 22 | — |
| 14 | 2026-12-21 | review B1: a late record | "a and it seems we need to build out the mechanism, maybe we can accept late messages WITHIN the epoch window from standard transit and the history reconciliaation is a separate all encompasing mechanism for syncing history between two trusted clients" → accept a dataplane record below the high-water mark when the signature verifies and the slot is empty; governance keeps strict order (M1.9) | (a) |
| 15 | 2026-12-21 | review B2: what delivers a held message | "these deliveries … are eventually consistent, we can only deliver if both devices overlap for online and rechable, and fine, then we have to make the offline queuing and handling robust … I think it's b but it isn't necessarily one answer, it coudl be several techniques depending on the need" → reconciliation AND a re-sealed push; `Hold` holds the signed plaintext record, never sealed bytes; techniques selected by need (M1.3, M1.13, M1.14) | (d) defer; the owner chose (b) |
| 16 | 2026-12-21 | review B3: `delivered` | "what is considered "delivered" for someone shoudl be their self-device-ring choice w/ a default … default is an advertised "primary" device receives as delivered, then any self ring device maybe as an optin", then "a" → the recipient's ring decides; primary by default, any-device opt-in, first-joined when none named; own ring and helper custody get their own words; a group shows a count (M0.1, M1.15) | (a) |
| 17 | 2026-12-21 | B3 addendum | "we could idnetify that a non-primary device has acked receipt and indicate that and it's a status, just not a "delivered", and if the primary device comes up and pulls in teh message from teh other devcie in the ring, then it could ack to the sending device in some implict way as part of a reachable status like connecting" → a status of its own; implicit acknowledgement on the primary's next connection. Offered "in theory": a direction for M0.1, not a fixed design | — |
| 18 | 2026-12-21 | review B4: which key signs | "a is fine" → one new key in GitHub secret storage signs both apps; this plan's workflow signs the social app only; the calling app moves at v0.6.0 with a planned uninstall. SUPERSEDES the triage queue's 2026-09-28 "from CI with the key that signed v0.5.0", whose premise was wrong: that key is this laptop's debug keystore | (a), built as social-only |
| 19 | 2026-12-21 | release hygiene | reviewer-decided, stated to the owner, no objection: M0.5's checklist items 1–8 | — |
| 20 | 2026-12-21 | review M1: cellular | "b" → two declared legs, no helper and our relay as meeting point only; n0 discovery not tested (M4.4) | (b) |
| 21 | 2026-12-21 | review M2: whose clock measures the liveness window | "a" → each member counts by its own clock what it observed and may propose; the Group decides under its removal rules, never by timestamp. M0.2 carries the held T7 draft verbatim, gated on item 39 | (a) |
| 22 | 2026-12-21 | review M3: the self ring's tags | "a" → "the rule is written; none of its tags is earned on any real stack; this plan is the first to earn them"; P2:822 and P2:824 join the retag list | (a) |
| 23 | 2026-12-21 | review M4: evidence terms | "a" → A.9's own terms; every Success and Exit states tag, rung and stand-ins | (a) |
| 24 | 2026-12-21 | review M5: the group of seven's prerequisites | "a" → a structural-prerequisites group at the head of M1 (M1.9–M1.13, M1.16) | (a) |
| 25 | 2026-12-21 | review M6: finding the peer again | "a" → stable port plus local announcement; the no-helper floor stated plainly (M2.1) | (a) |
| 26 | 2026-12-21 | review M7: the rig | "Ideally I think we extend teh plan and build the test rig in a robust way as a first class citizen" → milestone MH; the 14/21 runs stay after the stall is diagnosed. The reviewer's message recommended two different options; the owner caught it | the owner's own |
| 27 | 2026-12-21 | review M8: the ring's extra device | "a is fine for now and let's look to do the desktop app as part of testing down teh line" → `croft-peer` now (M3.9); a desktop chat app later | (a) |
| 28 | 2026-12-21 | review M9: what the first phone run shows | "a is fine" → tracing once, early (MH.8); text status strings before M2.6 (M1.16) | (a) |
| 29 | 2026-12-21 | review M10: hotspot | "a" → a device rung (M4.8) and a T2 address-change event (M1.1) | (a) |
| 30 | 2026-12-21 | review M11: the 2026-09-08 pairing decisions | "a" → one card with a chat section (M3.2); a minimal local take-back before the first release (M2.7). Reviewer-decided, no objection: ordering cites the workspace Current focus; `Binding` renamed `PairingRecord`; M3.1 gates on the identity plan's draft | (a) |
| 31 | 2026-12-21 | review M12: rung by tier | "a" → every rung at T1 and T2 or a stated reason; M3 re-runs the library on signed credentials | (a) |
| 32 | 2026-12-21 | review M13: loss, abuse, limits | "a" → bounds and the restored-client limit are tasks here; revocation, rotation and invite expiry go to the identity plan by name; flooding and the retention duty are out of scope with reasons | (a) |
| 33 | 2026-12-21 | review M14: an unsigned invite | "I thikn it's a by deault w/ an ability to turn on b like enabling install via apk on android etc I think" → refused by default; a local setting, off by default, enables a warned override (M3.7) | (a); the owner added the setting |
| 34 | 2026-12-21 | review M15: keeping the base case exercised | "a" → the all-helpers-off library is a permanent CI gate (MH.6); an ADR before relay in the social transport | (a) |
| 35 | 2026-12-21 | review M16: follow rules | "a" → design work with its own owner walk (M0.3), not an application-pass item | (a) |
| 36 | 2026-12-21 | review M17: the rig's remaining additions | "a" → all six (MH.1, MH.2, seed replay in M1.1, MH.5, the clock lint in M1.2, three scenario events), and the MLS probe first (M1.10) | (a) |
| 37 | 2026-12-21 | real constraints before the queue | "I wonder if we should restack this list to do some experimentation and do some real testing"; "those experiments make sense, honestly I think we should add several more, let's see real behavior in action so we are building to real constraints"; then "ok to b" on the set → milestone MR with eight experiments; push measurement to M5.5; the multi-day hold after the queue (M4.5). Recorded by session 934af3 as ledger decision 14 | (b) |
| 38 | 2026-12-21 | time spans by clock | owner: "we should be able to mock even these time spans by local clock manipulatoin right?" → yes for what the client decides by its own clock; no for what the OS grants. Rule: a fast variant by clock or forced state, plus one real-time confirmation. Stated by the reviewer, not put as a question | — |
| 39 | 2026-12-21 | review M18 and the minors | "a makes sense to me, they are legit pairings all, even if they have additinal context" → scan, typed and archive pairings all count; provenance shown, never a gate. Minors: "agreed" to all eighteen, including M0.1/M0.4 through a walked proposals document and the owner's go-ahead for dates on M4.5. The reviewer again recommended two options in one message; recorded | (c); the owner chose (a) |
| 40 | 2026-12-21 | the milestone order | "a" → M0, MR, MH, M1, M2, M3, M4, M5, with MR and MH side by side | (a) |

## Open questions (living)

Each with the recommendation that lets work proceed; the decision, when taken, moves to the log.

1. **Background execution on Android** — answered by MR.1–MR.3 before the queue is shaped, then
   confirmed on the built app (M4.3). Recommendation: ship the posture as a user setting with
   honest strings, never promise "forever".
2. **`lapsed` visibility** — local record or chain fact. Recommendation: local.
3. **Hold schedule scope** — profile-wide or per conversation. Recommendation: profile declares
   range and default; payload class and owner setting pick within it.
4. **Discovery without local announcement** — Recommendation: persisted address + pull-on-connect
   are the floor; mDNS a realization (M2.1).
5. **Out-of-band Welcome** — DECIDED (rows 9, 33, 39); the screens are a task in the UI plan.
6. **Credential type at wire-freeze** — bare-signature with descent in identity bytes, or a typed
   credential. M3.1 decides from what the hook can validate; `lineage-sim`'s root-signed
   credential on openmls 0.8.1 is read first.
7. **Push-to-wake and the principle** — hint only, declared (M5.5), if measured at all.
8. **Minimum dial-home cadence** — recommendation: no number in the spec; declared and reported.
9. **A held message to a forked group** — offered to the author's followed lineage only.
10. **Default queue bounds** — depth, bytes, per-peer rate; put to the owner at M1.3 with MR's
    numbers.
11. **The primary that never connects to the author** — how its acknowledgement reaches the
    author (M0.1). Recommendation: relayed by a ring sibling, signed by the primary.
12. **Retention duty for absent members** — who serves history and commits, and for how long.
    Recommendation: any present member serves what it holds; the profile says so.
13. **Protection of reconciled records on the wire** between two clients (M1.13).
14. **Does a date change move Android's usage ranking or Samsung's sleeping-apps?** Unknown;
    MR.7 measures it before any fast variant relies on it.
15. **The UI/UX plan.** The review recommends a sibling plan in four slices (the status words'
    surface with M0.1; the first phone run's surface before M2.6; pairing and invites with M3;
    posture and helpers with M4/M5). Not yet written; M1.16 carries the minimum.

## Learnings and course changes (living)

Seeded from the grounding sweeps of 2026-11-29; the owner's framing: *"what changed course as we
identified academic versus functional realities."*

- **Academic → functional: cellular, corrected twice.** The first draft assumed direct delivery
  fails on cellular; the second read the call runbook as proving it works. What was measured is
  that holepunching works after meeting at our relay, on the calling transport. Holepunch needs a
  meeting point; the milestone measures both legs.
- **Functional → academic: the sender side is unwritten.** Building an outbox exposed that the
  spec's sender obligation is one `Verified` sentence on vanished evidence and that "dial-home acks"
  are named once and never defined. M0.1 is the protocol learning from the build.
- **Functional → academic: discovery.** The spec's direct mode leans on mDNS; the client has none
  and the swarm does not survive a restart. The protocol must state a floor that does not depend
  on a platform feature. The owner's response was to fix it, not accept it: recovery after restart
  is M2's first task and a required rung of the first release.
- **Academic → functional: the self ring was NOT already answered.** The first draft closed the
  question by reading `Verified` tags. The tags are unearned on any real stack (true-up l.279;
  EVIDENCE-MAP), and one is about a different claim. A tag is a pointer to evidence; reading the
  tag is not reading the evidence.
- **Functional: releases were never automated.** Three documents disagreed about how v0.5.0 was
  signed; the truth is "by hand, debug-signed". M0.5 exists because of this.
- **Functional: the fan-out flag and the §11.6 gap are the same gap.** Range reconciliation is
  named as the fix for settle past N≈8 and is the mechanism the spec says no experiment has
  exercised for no-meer catch-up. One protocol (M1.13) serves both, and the group of seven is where it
  gets measured.
- **Functional → academic (Pass 1): the client refuses what the spec says it must accept.** The
  fold's per-device strict order drops any late record, and the same rule would have refused
  what the reconciler exists to deliver. The owner's question ("doesn't the epoch re-key … mean
  MLS can't be the mechanism … that's why we have the history convergence range query") drew the
  layer line the first draft had collapsed: MLS for the current window, reconciliation for
  everything else, one acceptance rule under both.
- **Functional (Pass 1): a tier is not a tag.** The first draft mapped simulation, loopback and
  phones to `Modeled`, `Measured`, `Verified`. A.9 keys on real crypto or real transport. A
  simulated run with a stand-in seal would have read as proof and hidden the stale-seal problem.
- **Functional (Pass 1): the platform is a design input.** The wake budget was an M4 measurement
  behind an M1 design. It is now measured first, and the simulation's clock is driven by it.
- **Process (Pass 1): a plan's record of a decision can outrun the owner's words.** Six places;
  each is corrected above with the words restored. And a reviewer's recommendation must appear
  once: twice in the walk the option list and the paragraph under it disagreed, and the owner
  caught both.
- **Process (Pass 1): an owner decision can rest on a wrong fact.** "The key that signed v0.5.0"
  was decided believing CI signed it. The decision was put back to the owner with the fact
  corrected instead of being quietly worked around.

## Documentation impact

- **Part 1 / Part 2 / profile:** M0.1–M0.4 as true-up items applied in the application pass;
  §6.7 re-tagged from M4's evidence; §6.6.1 re-earned on croft's stack (decision 22); EVIDENCE-MAP
  rows for every `Measured`/`Verified` this plan produces, each pointing at a scenario and a RUN.
- **croft:** `TODO.md` rows for M1–M5 as they open; `WIRE-REGISTER.md` (hold table, blob v3, RBSR
  fingerprint); `ops/RELEASING.md` rewritten for CI releases of both apps; S2 runbook rungs 8–10;
  `docs/PLATFORM-POSTURE.md` dated measurements; `CHANGELOG.md` for `social` under
  `CroftC/.claude/CHANGELOGS.md` rules; ADR for `KeyCustody` and for the `Clock`/`Rng` ports.
- **CISS:** the meer plan picks up decision 27 (retention MUST, manifest release MAY, binary
  presence, service levels A–D).
- **CroftC `.claude`:** `TESTBED.md` device-queue tags from M4; `DEPLOYED.md` regenerated per
  release; the Current focus block when this plan is ACCEPTED.
- **discovery:** this plan; `alpha/experiments/EXPERIMENT-BACKLOG.md` rows for the 7/14/21 sweep
  and the Stage 3 scheduler if T1 grows one; the "identity flows from the persona" plan as a
  sibling owed by M3.
- **Added by Pass 1:** a proposals document for M0.1/M0.3/M0.4 beside the true-up; SPEC-DIVERGENCE
  rows for the fold's order rule until M1.9 lands; P2:822 and P2:824 in the retag list; the
  primary-device fact and whose-clock sentence as true-up lines; croft ADRs for the transport
  seam (MH.3) and relay in the social transport (M5.1); croft `HARNESS.md`; the ENFORCEMENT
  matrix's social section; `.claude/VERSIONING.md` and the `DEPLOYED.md` generator for a second
  artifact; the six "CI-signed" sentences; the triage queue's 2026-09-28 row marked superseded;
  a sibling UI/UX plan (open question 15).

## Review Log

- **Pass 0, 2026-11-29 (this draft).** Walked decisions 1–5 with the owner; seven read-only
  grounding sweeps; four corrections folded (cellular, restart + discovery, sender vocabulary,
  release path). Awaiting owner review of the whole, decision 6, and M0.5's signing choice.
- **Pass 1, 2026-11-29 → 2026-12-21 (independent review, walked and folded).** Session croftc-7e
  reviewed the draft as it stood at `438e0c6`, forming its own view before reading the Pass 0
  companion; six read-only sweeps, load-bearing citations re-opened by the reviewer. Report:
  `REVIEW-async-messaging-independent-2026-11-29.md` — 4 blockers, 18 majors, 16 minors, a
  grounding matrix, a harness verdict, thirteen owner questions. Walked with the owner one item
  per message (B1 on 2026-11-30; the rest on 2026-12-21 after a three-week pause); every answer
  verbatim in the worktree ledger and in rows 14–40 above. On 2026-12-21 the owner, in the plan
  author's resumed session, also directed a restack: real-constraints experiments before the
  queue (row 37). What changed: two new milestones (MR, MH); M1 rebuilt around the acceptance
  rule, the MLS probe, commit carriage, reconciliation as a new protocol, a queue holding signed
  plaintext, and a second delivery technique; the status vocabulary rebuilt around the
  recipient's ring; the release task rewritten as a checklist with refusals and the 2026-09-28
  signing decision superseded; evidence stated in A.9's terms with rung and stand-ins; every rung
  at T1 and T2; the helpers-off library a permanent gate. What the review said the plan gets
  right and must keep: the standing principle on every milestone, the scene, the ladder, the
  two-way contract, decision 6, the proxies table, and the living ledgers. Not done by this
  pass: the default queue bounds, the proposals document, the UI/UX sibling plan, the T7 wording
  (item 39), and the ACCEPTED flip, each a gate named above. Plan stays DRAFT.
