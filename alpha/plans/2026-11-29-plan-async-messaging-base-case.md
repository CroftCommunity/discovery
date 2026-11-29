# Async messaging on the Drystone stack — the base case, its ring, and its group of seven

date: 2026-11-29 (walked with the owner the same day; seven grounding sweeps over the workspace)
**Status: DRAFT for owner review.** Nothing below is started. Decisions 1–6 were taken in the
walk and are recorded verbatim in § Decision log; review items 2–4 (signing, Welcome carriage,
merge) are being walked. The grounding behind every milestone is in the worktree ledger
(`CroftC/worktrees/drystone-apply/ROADMAP-DECISIONS.md` and `grounding/*.md`) until this plan
lands, then in this file's citations only.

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
  were specified and never built. croft has per-crate pins, N=2 loopback tests, no fault
  injection, no multi-process harness, no `Clock` port, no diagnostics export.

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
| B+2 | self ring: 2–3 clients of one persona; sent on one appears on all; a week-off client catches up from a sibling by range reconciliation, verifying never trusting | spec `Verified` (§6.6.5, §6.8.1); construction `Modeled` in discovery; absent in croft |
| B+3 | the group of seven forms from the social graph: a persona-bound invite (signed by a member the newcomer has already bound) carried out of band, verified against the stored binding, then chain admission | admission chain + MLS ops exist; Welcome rides gossip; `Vouch` is a fact type, not an admission input |
| B+4 | partial presence: 3 of 7 online; absent members catch up from whoever holds | 2-node D-peer measured; §11.6:2160 names the gap |
| B+5 | partition and heal, 4 and 3 | no >2-node partition test anywhere |
| B+6 | governance conflict: mutual expulsion → fork not verdict → local follow policy; the governance harness | CONTESTED detected and projected with tests; fork projection and follow policy absent |
| B+7 | departure vs ban, dormancy → cold, re-entry with a peer serving GroupInfo | kind discriminant exists; liveness/dormancy code absent; peer serving planned, not started |
| B+8 | helpers used by some members, not all; base case still passes with all off | relay live for calling; meer designed, not deployed |

**The harness (decision 4).** One scenario format, three tiers, the same invariants:
T1 in-process with simulated clock and seeded RNG (scale lives here); T2 multi-process on one host
over real iroh gossip loopback with fault injection (the 2026-07 testbed's shape, rebuilt on
croft's stack); T3 the registered devices plus laptop peers. A T1 result never rises above
`Modeled`; T2 earns `Measured` on loopback; only named devices earn `Verified`, for the count on
the desk.

**The milestones (decision 2, with the group folded in from M1).** M0 name the thing; M1 two cores,
one process, no network; M2 real sockets, hostile network, first release; M3 pairing that asserts
a persona; M4 two phones, no relay; M5 helpers on, base case still passing.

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
- **Why harness before phones.** Every rung is proven in T1, then T2, before a phone sees it, so a
  device failure always has a fixture to drop into. `design-philosophy.md:448-458`: harnesses are
  part of the first walking skeleton's definition of done, never retrofitted. The thesis said the
  same and it was not done; this plan makes the harness M1's deliverable, not a later one.
- **Why pairing after the hostile network (M3 after M2).** M1 and M2 run on throwaway keys and
  harden delivery before identity changes. The counter-argument (identity shapes addressing) was
  put to the owner: *"after's fine."* The risk is a rewrite of outbox addressing when the persona
  root arrives; the mitigation is that the outbox keys on `(device, lamport)` and the MLS leaf,
  which do not change shape when a root signs the credential.
- **Why a release every milestone from M2.** The owner asked for it. A release forces the signing,
  versioning and changelog questions early, and installing from the release page rather than a
  cable is the honest form of "two phones running the published build".
- **Why "local authority" is a line in every milestone, not a section.** The owner repeated it
  unprompted: *"again, all with local authority and REQUIRING no central authority or processing
  BUT being able to leverage it when desired."* It is the test every task answers, not a feature.
- **Why the self ring's catch-up is a fold, not a design.** Researched 2026-11-29 at the owner's
  request: §6.6.5 already states the two invariants (trust a record only on its own signature and
  fold, never the sibling's word; reconcile history only, never governance) and tags them
  `Verified`; the reconciler is chosen and `Modeled` (`beta/impl/drystone-design/rbsr-construction.md`;
  EVIDENCE-MAP rows 67–68). What is missing is the production fold into croft and the
  `[gates-release]` wire fingerprint.
- **Why cellular is measured, not assumed.** The plan's first draft said the direct path fails on
  cellular. The call runbook (§17:1029-1067) measured the Pixel on LTE holepunching direct to Wi-Fi
  both ways within ~5 s, and a stay-relayed or no-path case has never been observed. M4 measures
  when direct fails; it does not presume it.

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
4. **Tracing that reaches logcat (E128).** `tracing-subscriber` writing to `__android_log_write`
   (call runbook l.1192-1197); the tracing pins already fix what is DEBUG and what is WARN.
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
- [ ] **M0.1 Delivery-state vocabulary into Part 2.** *Probe:* draft a §6.6.1 subsection naming the
  sender-side states and what evidence moves a message between them: `held` (sealed, in the
  owner's store, on a declared schedule), `offered` (handed to a carriage with ≥1 live neighbour,
  decision 21 state 2), `delivered` (evidence named per carriage: a sibling's or member's
  reconciliation reaching the `(device, lamport)` key, or a meer's accepted PUT; never gossip's
  silence), `lapsed` (the declared hold window passed; the author is told). Define the **hold
  window** and **hold schedule** as owner-declared, per payload class (§6.8.4), using the local
  clock as T7 permits. Do not reuse "horizon". *Success:* the owner accepts the names; every state
  has a named observable; `[gates-release]` on nothing here (this is semantics, not bytes).
  *Disposition:* promote to the application pass as T-6-1x. *Gates:* decision 39 (T7) worded, below.
- [ ] **M0.2 T7 reworded.** *Probe:* apply the owner's 2026-11-29 answer to the held draft: a node's
  own clock is authoritative for its own operations and is never asserted about another node;
  retry schedules, leases and timeouts are local mechanics that affect only whether and when a node
  is heard, never authority or validity; such uses are declared on the profile. *Success:* one
  paragraph in Part 1 §2.0.1 and the T7 line in Part 2; the hold schedule (M0.1) cites it.
  *Disposition:* promote. *Gates:* none.
- [ ] **M0.3 Follow policy into Part 2.** *Probe:* lift the match→verb grammar from
  `the-shape-of-disagreement.md:113-131` into §7.6.5 as the normative shape of a local follow
  policy (what a rule may match on, what verbs exist, that the protocol never evaluates it), with
  the owner's examples ("Alice is my wife, any split I go with her"; "drop any group left without
  my connections") as compliant examples per decision 34's style. *Success:* §7.6.5 moves from a
  MAY aside to a defined local-policy surface; the three examples parse under the grammar.
  *Disposition:* promote. *Gates:* decision 33.
- [ ] **M0.4 The profile tells the truth about two apps.** *Probe:* split the croft reference column
  into calling (Mode 1, relay live, no meer) and social (Mode 2-like: direct, no relay, no meer,
  pairing-blob discovery, no mDNS), add the fan-out-model row (decision 23) and the hold-schedule
  row. *Success:* no row claims something the tree does not run (true-up l.1267 mismatch closed).
  *Disposition:* promote. *Gates:* none.
- [ ] **M0.5 Release preconditions.** *Probe:* the owner said "probably CI signed"; the tree has no
  release workflow and no key. DECIDED (a), 2026-11-29: a release keystore generated once, stored with its passwords in
  GitHub Actions secrets (owner: "make sure you use github secret storage"; names recorded in
  `ops/RELEASING.md`, values never, one offline backup held by the owner because secrets cannot
  be read back), a `release.yml` that builds and
  signs both `app` and `social` on a `v*` tag, uploads APKs to the GitHub release. Reconcile
  RELEASING / JOURNAL / RUNBOOK on how v0.5.0 was actually signed. Give `social` buildTypes,
  versioning under the three clocks, and a `CHANGELOG.md`. *Success:* a `v0.0.0-rc.0` dry run of
  the workflow produces signed APKs attached to a pre-release, installed on the Samsung from the
  release page. *Disposition:* promote. *Gates:* none (decided).
- [ ] **M0.6 This plan ACCEPTED**, with decision 6 walked and the harness scenario format
  (M1.1) chosen in principle. *Gates:* owner review.

**What we expect to learn or settle.** Whether the sender-side vocabulary can be stated without
any carriage-specific ack (the claim is yes: `delivered` is defined by the recipient's
reconciliation reaching the key, which is carriage-agnostic). Whether follow policy can be
normative in shape while never evaluated by the protocol. Who signs releases and where the key
lives.

**Questions this milestone is expected to raise.** Does a `lapsed` message leave a fact in the
chain (visible to the group) or only a local record (visible to the author)? Recommendation:
local only; the chain carries governance, not delivery bookkeeping. Does the hold schedule belong
on the profile (deployment-wide) or per conversation? Recommendation: profile declares the
allowed range and default, the conversation's payload class and the owner's setting pick within
it.

**Exit.** Spec diffs drafted as true-up items and applied in the application pass (`Design`); the
release dry run `Verified` on the Samsung; plan status ACCEPTED.

### M1 — Two cores, one process, no network

*Local authority throughout; no central authority or processing required; leverageable when desired.*

**Goal.** The outbox and its rules as pure core logic, the harness born with it, N a parameter
from day one, diagnostics and integrity replay shipped here.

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

**Tasks.**
- [ ] **M1.1 Scenario format and the T1 runner.** *Probe:* no declarative scenario file exists
  anywhere in the workspace (every scenario is a Rust test fn). Choose: a Rust-typed scenario
  (builder + `#[test]`), with a TOML/JSON export for the T2/T3 runners and the diagnostics import,
  so the same scenario value drives all three tiers. Scenario = peers (N, personas, clients per
  persona), schedule of events (send, go-absent, return, partition, heal, kill, expel, leave),
  faults (drop/delay/reorder/duplicate as functions, per `experiment-suite.md:11-23`), clock
  (simulated, seeded), invariants (per-seat observable assertions, `behavior-scale-methodology.md:
  113-139`). Report: per scenario / per assertion pass / fail / tolerated, agent-readable.
  *Success:* B0 as the first scenario runs bit-reproducibly twice (the thesis gate) and fails
  when its invariant is inverted (VERIFICATION shape 3). *Disposition:* promote to `croft/harness/`
  (or `croft/core/scenario-core` + runner). *Gates:* M0.6.
- [ ] **M1.2 `Clock` and `Rng` as ports.** *Probe:* add `trait Clock { now_local() }` and a seeded
  RNG port alongside `LamportSource` in `social-tree-core/src/ports/mod.rs`; cores take them as
  parameters, never read them. *Success:* `core-purity` stays green; T1 drives a year in seconds.
  *Disposition:* promote. *Gates:* none.
- [ ] **M1.3 The outbox in chat-core and store-redb.** *Probe:* RED-first on M0.1's states:
  `Intent::SendMessage` yields `held`, a `Hold` record in `local.rs` (sealed bytes, `(device,
  lamport)`, payload class, hold schedule, hold window, attempts); `Effect::Offer` replaces
  `Effect::Send`; `Intent::Offered{neighbours}` / `Intent::Delivered{evidence}` / tick move state;
  `lapsed` surfaces to the author (never silent, Part 1 §2.2). Payload class decides retention
  (self-destruct is never held past its own rule). *Success:* B+1 at N=2 in T1: a message held
  across 365 simulated days of daily offers, delivered on the peer's return, or lapsed on the
  window with the author told; mutation audit on the state machine. *Disposition:* promote.
  *Gates:* M1.1, M1.2, M0.1.
- [ ] **M1.4 The three-state send surfaced.** *Probe:* `neighbour_count` from the transport becomes
  an input to `Offer`; swarm-empty is a state the shell must show (decision 21; true-up l.1237
  check). *Success:* a scenario with zero neighbours never reaches `offered`. *Disposition:*
  promote. *Gates:* M1.3.
- [ ] **M1.5 Self ring and group in T1 (B+2 … B+7 on simulated carriage).** *Probe:* the T1
  carriage is a function (`deliver`, `reconcile_from`) as in `drystone-convergence/simulation.rs`;
  N=3 one persona (ring), N=7 distinct personae; the reconciler is a whole-set stand-in here,
  registered as such (SPEC-DIVERGENCE-REGISTER kind `declared-stand-in`), replaced in M2 by the
  RBSR fold. Governance: mutual expulsion → CONTESTED → fork projected as two lineages → each
  seat's follow policy (M0.3 grammar) picks one; departure vs ban; dormancy past a per-Group
  window → cold; re-entry. *Success:* every rung has at least one scenario passing and one
  inverted-invariant failing; the fork scenario ends with John in exactly the lineage his rule
  names (owner's example). *Disposition:* promote. *Gates:* M1.1–M1.3.
- [ ] **M1.6 Scale sweep in T1.** *Probe:* N ∈ {2, 3, 7, 14, 21, 64}; messages 10⁵; outbox depth
  10⁴; 365 days; record fold time, store size, reconcile rounds. *Success:* a table in the plan's
  Review Log, no assertion failures, `Modeled`. *Disposition:* promote the sweep as a nightly, not
  a gate. *Gates:* M1.5.
- [ ] **M1.7 Diagnostics export and integrity replay** (decision 6 items 1, 2). *Probe:* an FFI
  and `croft-arc`-style command that dumps store + outbox + projections + versions; `rebuild`
  exposed as `verify_integrity` returning byte-equality of derived state. *Success:* the export of
  any T1 scenario re-imports as a scenario and replays to the same projections. *Disposition:*
  promote. *Gates:* M1.3.
- [ ] **M1.8 Format versioning** (decision 6 item 3). *Probe:* the `Hold` table and its wire layout
  enter `WIRE-REGISTER.md` with a version byte; a fixture store from this milestone is committed
  and opened by every later version's test. *Success:* the migration test exists before the
  second version does. *Disposition:* promote. *Gates:* M1.3.

**What we expect to learn or settle.** Whether the sender's states compose with payload classes
without a special case per class. What "delivered" costs to detect in the ring (a reconciliation
that reaches the key is the only honest evidence; the T1 sweep says how often that happens and
how late). How the fork projection and follow policy interact with the outbox: a held message to
a group that forked is offered to which lineage? (Recommendation: to the lineage the author's own
policy follows; the other lineage never learns of it, which §7.6.8's both-is-permanent allows.)

**Questions this milestone is expected to raise.** Does a hold schedule need a maximum the
profile enforces, or is "a year, daily" simply allowed? Should `lapsed` be re-armable by the
author (hold again) and does that make a new `(device, lamport)` or reuse the old? What does the
dormancy window mean for a *sender* holding mail for a member who has gone cold (recommendation:
the hold lapses at the Group's liveness window, so cold and lapsed coincide, mirroring the
retention rule of decision 27)?

**Exit.** B0–B+7 in T1 at N up to 21, `Modeled`; the scale table; export/replay round trip;
`make gate` green with the harness in it; mutation audit on the outbox state machine with
survivors triaged. No release (nothing installable changed).

### M2 — Real sockets, hostile network, first release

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
- [ ] **M2.1 Recovery after restart: persisted peer addresses and sync-on-connect** (owner 2026-11-29:
  "can we fix that instead?" — yes; this is M2's first task). *Probe:* persist the paired `DialCard`
  in `local.rs`; on start, redial; on `NeighborUp`, run the reconciliation (M2.3) instead of a
  whole-log re-broadcast. mDNS (`iroh-mdns-address-lookup`, §6.9.2) as a declared option behind
  the same port, measured separately. *Success:* kill -9 both peers, restart, B0 resumes without
  re-pairing; the held message from B+1 is delivered after the peer's restart. *Disposition:*
  promote. *Gates:* M1.3; M2.3 for the diff-only pull (until it lands, a whole-set pull stands in,
  registered as such).
- [ ] **M2.2 A headless chat peer.** *Probe:* a `bin/croft-peer` on the `Link` + `ChatSession`
  surfaces (not `croft-arc`), driven by the M1.1 scenario export: start, pair from a code or a
  persisted address, offer, report states as JSON lines. *Success:* two peers run B0 over
  loopback with `RelayMode::Disabled`, `Measured`. *Disposition:* promote. *Gates:* M1.1.
- [ ] **M2.3 The RBSR fold.** *Probe:* port the Negentropy-style one-dimensional reconciler over
  `(device, lamport)` from the discovery experiment into a croft port; pin the wire fingerprint
  (`[gates-release]`, Appendix B); the T1 stand-in from M1.5 is retired from the register.
  *Success:* B+2 ring catch-up after a simulated week over real sockets ships only the divergence
  in O(log n) rounds (the construction's own assertion), `Measured`; M2.1's stand-in pull retired; a tampered record from a
  sibling is rejected (§6.6.5 invariant re-earned on croft's stack, decision 22's re-earn).
  *Disposition:* promote. *Gates:* M1.5.
- [ ] **M2.4 Fault injection.** *Probe:* a fault layer under `Transport` (drop p, delay d, reorder,
  duplicate, kill+restart), scenario-driven; dedup on the outermost sealed bytes before MLS
  (decision 26). *Success:* B0–B+5 pass under each fault alone and combined at N=2 and 7; the
  duplicate fault is caught by the new dedup, not by gossip's. *Disposition:* promote. *Gates:* M2.2.
- [ ] **M2.5 The 7 / 14 / 21 sweep** (owner: "just to see what we see"). *Probe:* star and mesh
  bootstrap; measure `live_sent`, resync bytes, time to head convergence, time to full settle, with
  M2.3 in place. *Success:* a table against FANOUT-M1's; the N≈8 flag either closed by the fold or
  re-filed with the new shape. *Disposition:* record; nothing gates on it. *Gates:* M2.3.
- [ ] **M2.6 First release.** *Probe:* `social` built and signed by M0.5's workflow as
  `croft-social-v0.1.0`; `[Unreleased]` entries written on the branch; `DEPLOYED.md` regenerated.
  *Success:* both phones install from the release page and run B0, B+1 (one phone off for an
  hour) AND restart-and-recover (both apps force-stopped, relaunched, no re-pairing, the held
  message delivered) on one Wi-Fi — the restart rung is required, not optional. *Disposition:*
  promote. *Gates:* M0.5, M2.1.

**What we expect to learn or settle.** Whether range reconciliation closes the N≈8 settle gap
(the fan-out diagnosis says it should). Whether persisted addresses alone are enough for two
phones on one Wi-Fi after a restart, or mDNS is needed in practice (DHCP churn). The real cost of
dedup before MLS.

**Questions this milestone is expected to raise.** What the spec should say about discovery when
mDNS is unavailable (recommendation: §6.9.2 lists mDNS as one realization; persisted addresses
plus pull-on-connect is the floor every profile MUST have). Whether a hold that was `offered` to a
swarm of one neighbour that then died counts as offered (recommendation: yes, and it stays held
until `delivered`; `offered` is not terminal).

**Exit.** B0–B+5 at N=7 over real sockets under faults, `Measured`; the 7/14/21 table; RBSR
fingerprint pinned; `croft-social-v0.1.0` published and installed from the release page.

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
  `DeviceId` = client key (true-up item 10's rename). *Success:* `loopback_e2e` joins a device-Group
  under lineage-restricted admission and rejects a non-descendant, on croft's stack (re-earning
  §6.6.5's `Verified`). *Disposition:* promote. *Gates:* M0 application pass for the DeviceId
  rename.
- [ ] **M3.2 PairingBlob v3 with the assertion.** *Probe:* add root public key + root signature over
  (client key, dial card) to the blob; version 3; refuse v2 loudly; QR capacity measured (base32,
  alphanumeric mode, version/ECC chosen). *Success:* pins for round trip, corruption, downgrade;
  the blob fits one QR at the chosen ECC. *Disposition:* promote. *Gates:* M3.1.
- [ ] **M3.3 QR display and camera scan on Android.** *Probe:* add the scanner dependency
  (SUPPLY-CHAIN rules: lockfile, licence, advisory read) and `CAMERA` permission to `social`;
  show-and-scan both ways; a JVM journey test with the code carried by the test. *Success:* two
  fresh installs pair by camera on the two phones. *Disposition:* promote. *Gates:* M3.2.
- [ ] **M3.4 The binding as a human act, stored.** *Probe:* a `Binding` record in `local.rs`: whose
  root, which client, when (local clock, T7-permitted), how (scan / typed / archive); shown on the
  contact; never folded. *Success:* the binding survives restart and is in the diagnostics export.
  *Disposition:* promote. *Gates:* M3.2.
- [ ] **M3.5 The protected archive (item 42, HIGH).** *Probe:* `KeyCustody` port designed around
  export/import: root + signed identity mappings + bindings, sealed under a passphrase with a
  memory-hard KDF (argon2id), portable file; BIP39 as an optional alternative encoding of the
  root only. *Success:* export on the Samsung, wipe an emulator, import, the device-Group re-admits
  the restored client and the ring converges; the archive opened under a newer app version by the
  M1.8 migration test. *Disposition:* promote. *Gates:* M3.1.
- [ ] **M3.6 Release** `croft-social-v0.2.0`. *Gates:* M3.3, M3.5, M3.7.
- [ ] **M3.7 The persona-bound invite (decision 9).** *Probe:* five discrete paths, two of them
  mechanisms: **Path 1** same scan, in person — the invite rides the pairing QR (a special case of
  path 2 with the room as the channel). **Path 2** persona-bound invite out of band — a member whose
  persona the newcomer has bound signs an invite package (group id, Welcome or key-package
  exchange, inviter root signature) with her root; it travels by any channel (message, file, code);
  the newcomer's client verifies the signature against its stored `Binding` for that persona and
  only then proceeds to chain admission under the charter's add threshold. **Path 3** invite from a
  persona the recipient has NOT bound — not a mechanism: held, shown as unvouched, accepting is an
  explicit trust decision never a default. **Path 4** invite discovered through a published record —
  outside this plan (the identity plan). **Path 5** an unsigned package, however it arrived — never
  accepted. Then the surfacing: what the recipient's screen says ("Alice, whom you bound on
  <date> by scan, invites you to <group>, N members"), what accepting grants and to whom, what the
  inviter learns on accept or decline, how the binding's provenance (scan / typed / archive) shows.
  *Success:* paths 1 and 2 pass on the phones; path 3 and 5 packages are refused or held with the
  stated reason (ENFORCEMENT matrix rows + pins); a JVM journey test per path. *Disposition:*
  promote; the surfacing wording goes through `DESIGN.md`. *Gates:* M3.1, M3.4.

**What we expect to learn or settle.** Whether bare-signature credentials can carry a descent
proof the hook validates, or the wire-freeze needs a credential type. Whether a QR can carry the
v3 blob at a usable ECC. The archive format, which becomes the one thing a user must keep.

**Questions this milestone is expected to raise.** The published record (did:webvh mapping the
atproto DID to the root) is outside this plan; the plan "identity flows from the persona" owes it
and connect's E161 depends on it. Group invitation is settled as the persona-bound invite (M3.7); what this
milestone will raise is the surfacing: how much of the trust reasoning the screen must show for a
user to decide well without reading a protocol.

**Exit.** Pairing by camera with descent proven, `Verified` on both phones; archive round trip
`Verified` on emulator and the Samsung; the ring at three devices of one persona (two phones +
the macOS shell) `Verified`; `croft-social-v0.2.0` published.

### M4 — Two phones, no relay reachable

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

**Tasks.**
- [ ] **M4.1 Tracing to logcat (E128)** and the social app's state surface for `held / offered /
  swarm empty / lapsed`. *Success:* every refusal and every state change visible in `make logcat`.
  *Gates:* M1.4.
- [ ] **M4.2 Rung ladder on two phones, one Wi-Fi.** *Probe:* B0; B+1 with the far phone force-
  stopped for an hour, then in real airplane mode for an hour, then powered off overnight; the
  held message delivered on return via persisted address + pull-on-connect. `[device: android x2]`.
  *Success:* S2 runbook extended with rungs 8–10, each DEVICE-VERIFIED with date. *Gates:* M2.6.
- [ ] **M4.3 Android's limits, measured both ways.** *Probe:* with the app backgrounded (not
  killed): default; battery-optimization exclusion granted; a foreground service with a
  notification (behind a setting, the user's choice). Measure on Samsung One UI and Pixel stock:
  how long the endpoint survives, whether an offer fires on schedule at 15 min / 1 h / 6 h, Doze
  entry. *Success:* a table in the Review Log; the honest product string for each posture;
  `PLATFORM-POSTURE.md` updated with dated measurements. *Gates:* M4.1.
- [ ] **M4.4 The cellular leg, measured not assumed.** *Probe:* Pixel on LTE, Samsung on Wi-Fi,
  relay disabled: does a direct path form, how long, does it hold; then with iroh's n0 discovery on
  but no relay; record the first observed no-path case if any. `[device: android=pixel]`.
  *Success:* the measurement recorded; the app's "no path to this persona" string shown only when
  it is true. *Gates:* M4.2.
- [ ] **M4.5 Soak.** *Probe:* the Samsung holds a message for a powered-off Pixel for 3 days; daily
  offers logged; delivery on return. *Success:* `Measured` for the days; the year stays `Modeled`.
  *Gates:* M4.2.
- [ ] **M4.6 Seven on the desk.** *Probe:* two phones + five `croft-peer` processes on the laptop;
  B+3 formation by QR (phones) and persisted cards (peers); B+4 with the phones absent; B+5 with
  the laptop peers partitioned by the fault layer; B+6 fork shown on both screens with each phone's
  follow rule. *Success:* the group rungs `Verified` at two devices, `Measured` for the rest.
  *Gates:* M4.2, M2.5.
- [ ] **M4.7 Release** `croft-social-v0.3.0` with the M4.3 posture setting.

**What we expect to learn or settle.** How long a held message can wait on a phone with no
helper under each posture, by OEM. Whether direct delivery across one carrier's NAT is the common
case (the prior measurement says yes). What the honest product strings are.

**Questions this milestone is expected to raise.** Whether the spec should state a *minimum*
dial-home cadence a client MUST attempt when awake (recommendation: no number; the profile
declares the schedule, the client reports what it achieved, and §6.7's tag becomes `Measured` with
this plan's table as evidence). Whether a foreground service is a helper (recommendation: no, it is
the device's own resource; the principle is about other parties' authority, not battery).

**Exit.** Rungs 8–10 green on both phones; the OEM table; the cellular measurement; the 3-day
soak; seven on the desk; `croft-social-v0.3.0`; §6.7 re-tagged from the evidence.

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
- [ ] **M5.1 Relay as a declared option in the social app.** *Probe:* a setting; `RelayMode::Custom`
  to the production relay under the camping pass; B0/B+1 across two networks. *Success:* the
  all-off run (M4.2) still passes with the setting off. *Gates:* M4.7.
- [ ] **M5.2 Meer as a declared option.** *Probe:* CISS `queue` kind with owner-declared retention
  (MUST) and manifest release (MAY); the social app's selector offers to the meer when declared;
  dial-home pull; missed-mail service level declared on the meer and shown. *Success:* B+8: one
  member uses the meer, others do not; a message held by the meer past the window is gone (storage
  checked, not just serving); the all-off run passes. *Gates:* M5.1; the CISS plan.
- [ ] **M5.3 Profile rows per helper.** *Probe:* for relay, meer, discovery: what it gives, when it
  is needed, what the no-helper floor is. *Success:* the croft social column truthful with helpers
  on and off. *Gates:* M5.2.
- [ ] **M5.4 Release** `croft-social-v0.4.0`.

**What we expect to learn or settle.** Whether the selector can be declared without the user
reading a protocol. What the meer's service level A–D looks like on a screen.

**Questions this milestone is expected to raise.** Push-to-wake through a helper (FCM) versus the
principle — the owner values question `PLATFORM-POSTURE.md:86-96` leaves open; recommendation:
push as a hint only, declared, never a carriage.

**Exit.** B+8 `Verified` on the phones with the laptop peers; every helper has a declared-off run
that passes; `croft-social-v0.4.0`. iOS is the first stop after this plan (owner, 2026-11-29).

---

## What we cannot test, and the declared proxy for each (decision 5)

| Cannot | Proxy | Tag earned | Stays unearned |
|---|---|---|---|
| a year of retries | 365 simulated days (T1); 3-day soak on the Samsung (M4.5) | `Modeled`; `Measured` for the days | the year; Android over months |
| a fleet of phones | T2 at 7/14/21; T3 two phones + five peers | `Measured`; `Verified` at two | any device count above two |
| a hostile internet | T2 fault layer | `Measured` | real NAT shapes; faults are loss, not topology |
| every carrier's NAT | the Pixel on one carrier (M4.4) | `Measured`, one carrier | every other carrier |
| every OEM's battery killer | One UI and Pixel stock, with and without exclusion (M4.3) | `Measured`, two OEMs | the rest; stated as a limit |
| real people's group dynamics | scripted personas; the owner's follow-rule examples as fixtures | `Modeled` | whether rules match intent |
| losing a phone | archive → emulator wipe → import; then the Samsung reinstall | `Verified` emulator and Samsung | an old archive vs a newer app (M1.8 covers versions, not years) |
| dormancy of 14–90 days | simulated time (local-clock mechanics) | `Modeled` | nothing further |
| iOS | none | none | all; first stop after this plan |
| gossip at hundreds | out of scope; 21 is the ceiling | none | hot-N stays `Load-bearing, unearned` |

---

## Decision log (living)

| # | Date | Question | Decision | Recommendation given |
|---|---|---|---|---|
| 1 | 2026-11-29 | end goal | the scene above; base case always *possible*, never necessarily *first* ("the desire for [a helper] doesn't preclude the desire for the base case to be the base case always possible … keeps helpers as helpers") | as drafted, with the owner's correction |
| 2 | 2026-11-29 | milestones | M0–M5 as above; group folded in from M1 ("base + 5 more in a group for 7 total"); pairing after hostile network ("after's fine") | pairing after M2 |
| 3 | 2026-11-29 | ladder | B0…B+8 ("seems good so far") | nine rungs |
| 4 | 2026-11-29 | rungs → milestones, three tiers | as the table in § Approach | — |
| 5 | 2026-11-29 | proxies | the table above ("That's fine") | — |
| 6 | 2026-11-29 | maintainability deliverables | ACCEPTED as the five items ("a"); items 1–4 in M1, item 5 from M4 | (a) |
| 7 | 2026-11-29 | release signing | ACCEPTED (a) at plan review: CI-signed; the release keystore and its passwords live in **GitHub Actions secrets** (owner: "make sure you use github secret storage"), backed up once to a place only the owner holds; secret names recorded in `ops/RELEASING.md`, values never; one key for the life of the app (a key change forces every user to reinstall and lose identity) | (a) |
| 8 | 2026-11-29 | T7 and retry | "a device … has to consider its own local time as authoritative for its own operations … every n I want to retry this thing, that doesn't violate the principle" → M0.2 | — |
| 9 | 2026-11-29 | Welcome carriage with no server | DECIDED at plan review: the ONE mechanism for now is the **persona-bound invite carried out of band** — signed by a persona the recipient has bound in person, carried by any channel, verified locally against the stored binding ("the trust is basically accepting the package but we can sign it and we have foreknowledge"). The in-room scan is this mechanism with the room as the channel. Five discrete paths recorded in M3.7; paths 3–5 are not mechanisms. "The rest is mostly reasoning on how to surface decisions being made to the user and trust boundaries." | paths 1–2 only |
| 10 | 2026-11-29 | gossip at 7 | "stick with what we got; add a 7 / 14 / 21 test case" → M2.5 | — |
| 11 | 2026-11-29 | cellular | measure both cases; store-and-forward means it delivers when it can connect, a level of service that is the user's choice; iroh's meeting point is a foundational helper to be declared | — |
| 12 | 2026-11-29 | iOS | "our first stop after all this" | — |
| 13 | 2026-11-29 | self-ring catch-up safety | researched: already `Verified` in §6.6.5/§6.8.1; what is missing is the croft fold (M2.3) | — |

## Open questions (living)

Each with the recommendation that lets work proceed; the decision, when taken, moves to the log.

1. **Background execution on Android** — how long a held message can wait with no helper. M4.3
   measures; recommendation: ship the posture as a user setting with honest strings, never promise
   "forever".
2. **`lapsed` visibility** — local record or chain fact. Recommendation: local.
3. **Hold schedule scope** — profile-wide or per conversation. Recommendation: profile declares
   range and default; payload class and owner setting pick within it.
4. **Discovery without mDNS** — what the spec's Mode 2 says when a platform has no mDNS.
   Recommendation: persisted addresses + pull-on-connect are the floor; mDNS a realization.
5. **Out-of-band Welcome** — DECIDED (decision 9): persona-bound invite over any channel; what
   remains open is the surfacing (M3.7's second half).
6. **Credential type at wire-freeze** — bare-signature with descent in identity bytes, or a typed
   credential. M3.1 decides from what the hook can validate.
7. **Push-to-wake and the principle** — hint only, declared (M5).
8. **Minimum dial-home cadence** — recommendation: no number in the spec; declared and reported.
9. **A held message to a forked group** — offered to the author's followed lineage only.

## Learnings and course changes (living)

Seeded from the grounding sweeps of 2026-11-29; the owner's framing: *"what changed course as we
identified academic versus functional realities."*

- **Academic → functional: cellular.** The plan assumed direct delivery fails on cellular. The
  call runbook had measured it succeeding. The milestone now measures when it fails.
- **Functional → academic: the sender side is unwritten.** Building an outbox exposed that the
  spec's sender obligation is one `Verified` sentence on vanished evidence and that "dial-home acks"
  are named once and never defined. M0.1 is the protocol learning from the build.
- **Functional → academic: discovery.** The spec's direct mode leans on mDNS; the client has none
  and the swarm does not survive a restart. The protocol must state a floor that does not depend
  on a platform feature. The owner's response was to fix it, not accept it: recovery after restart
  is M2's first task and a required rung of the first release.
- **Academic → functional: the self ring was already answered.** The owner asked for research; the
  invariants were in the spec and `Verified`; the gap was a fold, not a design. A question that
  looked open was closed by reading.
- **Functional: releases were never automated.** Three documents disagreed about how v0.5.0 was
  signed; the truth is "by hand, debug-signed". M0.5 exists because of this.
- **Functional: the fan-out flag and the §11.6 gap are the same gap.** Range reconciliation is
  named as the fix for settle past N≈8 and is the mechanism the spec says no experiment has
  exercised for no-meer catch-up. One fold (M2.3) serves both, and the group of seven is where it
  gets measured.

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

## Review Log

- **Pass 0, 2026-11-29 (this draft).** Walked decisions 1–5 with the owner; seven read-only
  grounding sweeps; four corrections folded (cellular, restart + discovery, sender vocabulary,
  release path). Awaiting owner review of the whole, decision 6, and M0.5's signing choice.
