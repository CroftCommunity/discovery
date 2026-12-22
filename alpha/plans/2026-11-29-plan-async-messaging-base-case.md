# Async messaging on the Drystone stack — the base case, its ring, and its group of seven

date: 2026-11-29 (walked with the owner the same day; seven grounding sweeps over the workspace)
**Status: ACCEPTED by the owner 2026-12-22 (decision row 66, the owner's words verbatim), with a
walk-through of the plan with the owner begun the same day; anything that walk changes is recorded
as rows after 66. Until 2026-12-22 this read DRAFT (revised 2026-12-21, independent review folded; index check of
the family done 2026-12-21, and the owner's walk answers of the same day applied; reconciled
with the children after their third pass, 2026-12-22, § Review Log).**
Nothing below is started. This file is the family's
INDEX: by the owner's choice of 2026-12-21 it is checked for agreement with its children and is
not run through the phase-plan flow's three passes; the other eleven plans of the family are (the
nine children of the split, and the people plan and the persona-identity plan written the same
day; twelve plans with this one). By the owner's answer of 2026-12-21 (row 56: "12") looking may
start and building waits: every plan of the family waits on this file's ACCEPTED (M0.6) except the
real-constraints plan's witnessed run (MR.0) and its measurements that use today's app and need no
probe app. Base when the answers were applied: croft `origin/main` `a5a154f`, discovery
`origin/main` `1c3be6b`; pull requests croft 39 and discovery 89 are open and carry this work.
The independent review (`REVIEW-async-messaging-independent-2026-11-29.md`, beside this
file) was walked with the owner item by item on 2026-11-30 and 2026-12-21; every answer is
verbatim in the worktree ledger (`CroftC/worktrees/drystone-apply/ROADMAP-DECISIONS.md` § Independent
review walk) and summarised in § Decision log rows 14–40; the flow and walk answers of 2026-12-21
are rows 52–63, and the owner's answers of 2026-12-22 on branch protection and on merging are
rows 64 and 65. The review's `PLAN:nnn` line citations
refer to this file as it stood at `438e0c6`. Grounding sweeps are in the worktree
(`grounding/*.md`, `grounding/review-2/A–H`) until this plan lands, then in this file's citations
only. "Plan decision N" below means this file's § Decision log; "true-up decision N" means the
46 owner decisions of the true-up document. The two lists share numbers and are never the same list.
"Proposals decision P-n" means an entry of the new proposals document the spec-proposals plan
writes (M0.1, M0.3, M0.4), numbered P-1 onward so that no third list starts at 1.

**Executes:** the owner's direction of 2026-11-29 (recorded in
`beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` § Owner decisions,
"Direction, 2026-11-29"): return to the kernel — two clients, then a client in a client group,
with local authority and no central component, before any helper.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
*Gloss (2026-12-22, row 69): the sentence is the owner's and stands as written. "It" is central
processing, a helper's capability, and never central authority: a helper with access "holds no
authority by virtue of that access" (Part 1 l.693-695), and an operator "holds no authority over
any persona" (Part 1 l.710-711).*
**Bound by:** `beta/impl/delivery-layer/08-experiment-methodology.md` (fidelity rungs; a bare
CONFIRMED is inadmissible); `beta/drystone-spec/conventions-and-decisions.md` A.9 (evidence
ladder); `CroftC/.claude/VERIFICATION.md` (four false-green shapes); `CroftC/.claude/PATTERN.md`
(a rule with no check decays into prose).
**This file is the parent of a family of plans** (§ The family of plans). It holds the scene, the
principle, the ladder, the order, the decisions, the open questions and the learnings; the tasks
are in the child plans, in `discovery/` for spec work and `croft/plans/` for everything built.
**Companion ledgers kept while this executes:** § Decision log, § Open questions, § Learnings
and course changes — the owner's instruction: *"let's not lose those decisions as we go through …
what did we learn throughout this process, what changed course as we identified academic versus
functional realities."*

---

## Problem Statement

The Drystone spec says the no-helper path is first-class: a meer is optional (Part 2 §5.4:316),
two clients on one network with no internet are "not a degraded mode" (§6.5.1:694-698), and
"Alice, or any node on the path, buffers the sealed bytes and retries when Bob returns"
(§6.6.1:722-724, tagged `Verified`). Part 1 §2.4 makes participation on a bare node a
MUST (l.478) and says the no-helper path "MUST stay exercised and real" (l.495). Part 2 names
what that path consists of: every cell's no-helper fallback "is always **D-self with P-none**,
direct carriage, participant durability, and recipient-polls presence" (P2:842). A measured
number can change a default or a profile row; it cannot remove the path without a spec proposal.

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

Work backwards from one scene and forwards through eight milestones, each exiting with named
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
| B+5 | partition and heal, 4 and 3 (the heal is the spec's re-plant, §7.6.2, P2:1301) | no >2-node partition test anywhere |
| B+6 | governance conflict: mutual expulsion → fork not verdict → local follow policy; the governance harness (the fork is the same re-plant at another arity, §7.6.2, P2:1301) | CONTESTED detected and projected with tests; fork projection and follow policy absent |
| B+7 | departure vs ban, dormancy → cold, re-entry with a peer serving GroupInfo | kind discriminant exists; liveness/dormancy code absent; peer serving planned, not started. Split 2026-12-21 (row 59): departure against ban is M1's; dormancy and re-entry are later work with no task yet |
| B+8 | helpers used by some members, not all; base case still passes with all off | relay live for calling; meer designed, not deployed |

The rung B+7 is carried in two halves (row 59, the owner's answer to ledger item P1-5). The
departure-against-ban half stays in M1. Dormancy, the move to cold, and re-entry with a peer
serving state move out of M1 to later work; their tasks are written when that work is scheduled
and none is invented here, so no milestone below claims them and nothing in the family depends
on them.

**Three spec requirements the ladder has no rung for, and who carries each (spec alignment
pass, 2026-12-22).** No rung is added and none is renumbered. Each is named with the child plan
that carries it; the task is stated by that plan.

1. A view is never shown as current on silence. A view that is not caught up, or has heard no
   beacon inside its freshness horizon, "**MUST** surface as "behind" or "unverified." Silence
   **MUST NOT** be rendered as currency" (P2:1180). The word is spec-proposals M0.1's; the
   state is the delivery-engine plan's, shown with its M1.16 strings; the invariant is a row of
   the test-rig plan's owed table.
2. A member is caught up and corroborated before it signs a Group decision. "To originate or
   co-sign an add, remove, or policy-change, a participant **MUST** be (a) caught up and (b)
   corroborated-fresh" (P2:1184). It bears on rungs B+3 to B+6 and is the delivery-engine
   plan's to carry.
3. A role left vacant with nobody able to fill it, the second of the spec's two escalation
   shapes: "**Under-determination: too few valid claims.**" (P2:1293, §7.6.1). Rung B+6
   exercises the first shape only (too many claims). The second is the delivery-engine plan's
   to carry beside B+6.

M0.7 row 7 confirms a task id stands beside each of the three before the family closes.

**What this work leaves out, and where each is tracked (owner, 2026-12-22, row 67).** Eight
things a person might expect are not in hand when the family is done. Each has a backlog row
in `alpha/ROADMAP_TODO.md` with the trigger for picking it up: a dormant member returning
(E163); an iPhone client (E164); a desktop client (E165); one app with calling folded in
(E166); push as a wake hint (E167); more than one mobile carrier (E168); what the product does
about two idle phones (E169); and an atproto account linked to a persona as a built feature
(E120, filed 2026-08-20; designed by the persona-identity plan, built by no plan of this
family). When the family closes, M0.7 confirms each row still says what was left. Two more were
found by the spec alignment pass of 2026-12-22 (row 69). No group formed by this family's code
issues the re-entry token the spec mints at the add and has the member keep ("the member holds
it in their own store", P2:2227; the profile declares issuance "at-join", l.124); row E163 says
so. And the
spec's conformance vectors other than the fold vectors are run by no task of the family; row
E170 names who runs them and when. Two more follow from the owner's answers of the same day: a
storage helper's per-group queue is not offered (row 74; E171), and the chat relay admits
anyone until real authentication is tied in (row 73; E172).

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
`Modeled` is a reasoning-complete model not backed by real crypto; `Measured` is one of A.9's
status flags in its own right, "an empirical or benchmark measurement" (P2:27). The fidelity
rungs A, B and C are a separate scale, from the methodology note, and a line states both. A
result got at loopback reads `Modeled`, as the spec grades its own (P2:824, P2:1301). It may
read "`Verified` at loopback grade" only where real cryptography runs over a real connection
with nothing stood in (P2:1920), and the line then names the relay and real-NAT path as still
owed (P2:1678). A reading of a vendor's documentation is never tagged `Design`, which in A.9
means "a design decision the part commits to" (P2:31): it is tagged as anchored to its source,
or `[confirm]`. Every Success and Exit line below states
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
| 1 | M0 words and decisions | status words and the primary-device rule as a walked proposals document; T7 as settled on 2026-12-22 (row 68), written into the true-up's item 39; the follow-rules design walk; the release workflow for the social app |
| 2 | MR real constraints | eight experiments on the phones, no outbox code |
| 3 | MH the test rig | transport seam, wake-model clock, real MLS at T1, the invariant checker with the invariants checkable today (row 61), real partition, seed replay, the all-helpers-off gate, tracing, the endpoint stall diagnosed |
| 4 | M1 the delivery core | late-accept rule, MLS probe, commit carriage, several groups per identity, the robust queue with declared bounds, client-to-client reconciliation, the push of the one sealed envelope (sealed late, then never again, row 72; this cell said "the re-sealed push" until 2026-12-22), acknowledgements and status strings; each task that builds code an invariant checks adds that invariant and its must-catch fixture in the same task (row 61). Exit: rungs B0 to B+6 and the departure-against-ban half of B+7 (row 59) |
| 5 | M2 real copies and first phones | stable port and local announcement, restart and address-change recovery, local take-back, the first two-phone absence run, first release |
| 6 | M3 identity and pairing | gated on the walked draft of the "identity flows from the persona" plan (family row 12, written 2026-12-21, design only; row 58); the one card; the invite decision table; the ring on hardware |
| 7 | M4 phones in the real world | the cellular leg that needs no helper, the hotspot rung, seven on the desk, time checks by clock with one confirmation each |
| 8 | M5 helpers | ADR for relay in the social transport; the cellular leg with our relay (helpers M5.1f; fallback carriage for chat since row 73, where this cell said "as meeting point only"), beside the relay work of M5.1 (row 60); helper-on variants beside the helpers-off gate |

MR and MH do not depend on each other and run side by side (phones and laptop); MR's wake numbers
feed the rig's wake model (test-rig M1.2c, the part that takes the measured numbers in; it does
not gate MH's exit) when they exist. Three places where this order
did not close were put to the owner and are answered (2026-12-21): what may start before ACCEPTED
(open question 16, row 56: looking may start, building waits); the rig's exit against M1 (17,
row 61: MH exits with the invariants checkable today, and M1 gates on MH's exit so defined); and
M4.4's second cellular leg against M5.1 (19, row 60: the leg moves into M5, M4.4 keeps the leg
that needs no relay, and M4.7 no longer waits on M5). With those answers the order is acyclic:
M0, then MR beside MH, then M1, M2, M3, M4, M5, and no milestone depends on the dormancy and
re-entry work that left M1. Every rung runs at T1 and T2 before a phone sees it, or the
task states why not (plan decision 31). The group of seven runs in T1 from MH on and on the real
client once M1's structural prerequisites land (plan decision 24).

**Until M3 a threshold counts devices, and that is a declared non-conformance (spec alignment
pass, 2026-12-22).** The spec counts people: "Governance thresholds **MUST** count distinct
personae by lineage, never clients" (Part 1 l.384-386), and thresholds "count **one persona per
rooting key pair** and never clients or devices" (P2:186). Before M3 a principal is a device
(§ Problem Statement), so the code cannot tell that two devices are one person, and the true-up
already records croft as "non-conformant on §4.5 until the lineage work lands" (true-up owner
decision 12, TU:93). M1 and M2 run in that state. Two rules follow, each checked by reading the
scenario library and the Exit lines: no M1 or M2 scenario puts two devices of one person into
one threshold; and no tag earned before M3 cites §4.5, §5.7 or the admission clause of §6.6.5.
The profile row that declares it is spec-proposals M0.4's.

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
  forms, trusted because every member is you (by default: the spec calls even this edge "a
  dial, not a fixed truth", Part 1 l.435). Deferring the group would have hidden the §11.6:2160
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
  measures the leg with no helper; the leg with our relay as meeting point only is measured in M5,
  beside the relay code it needs (row 60); n0's discovery service is not tested. Since row 73
  (2026-12-22) that second leg's relay also carries the chat when no direct path forms, behind
  a stub admission on a listener of its own.
- **Why several delivery techniques, not one (plan decision 15).** The owner: *"I think it's b but
  it isn't necessarily one answer, it could be several techniques depending on the need."*
  Reconciliation is the complete mechanism between two trusted clients; a re-sealed push fits a
  short wake window; both feed one acceptance rule and one set of status words. Since row 72
  (2026-12-22) the push is of one envelope, sealed late and never sealed again, so the spec's
  floor (P2:724, P2:676, P2:736) holds as written; there are still two techniques.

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

Carriers, by task id (index check, 2026-12-21; parts named by the reconcile of 2026-12-22): item
1 and item 2's command are delivery-engine M1.7a, and the harness's run of the replay on every
scenario is delivery-engine M1.7c; item 3's fixture stores and the queue table's register entry
are delivery-engine M1.8, and the pairing blob v3's register entry is identity-and-pairing M3.2a,
which names it in its changes and write-set; item 4 is test-rig MH.8; item 5's round trip is
delivery-engine M1.7b (the export format is M1.7a's and the importer is M1.7b's, living in the
harness crate), beside the scenario export and import of test-rig M1.1d. Two parts have no
carrier and are open question 20: item 2's "a command a user can run from the app" (no
social-app task draws it; social-app open question 10 holds the hand-off), and the step that
turns a phone's diagnostics export into a T1 scenario, with the M4 task that would make a phone
bug a fixture (test-rig open question 3).

---

## The family of plans (split 2026-12-21)

The owner, 2026-12-21: *"it seems to me like this is a family of plans potentially at this point
and we could refactor how the plans are laid out and linked."* The milestone tasks that were in
this file moved, text unchanged, to the plans below; task ids (M0.1 … M5.5, MR.n, MH.n) are
unchanged, so every reference in the Decision log, the Open questions and the review still
resolves. This file keeps what is common to all of them.

Since the split, each child went through the phase-plan flow's first pass (2026-12-21). No id was
renamed. Tasks whose write-set exceeded three files were split into lettered parts under the same
id (M1.3a, M0.5a … M0.5i, and so on), and these ids are new: MR.Pa–MR.Pf (the probe app, its
runbook and the table script, and since the second pass the shared library's road to the probe
and the filtered-extract rule of row 62) and MR.9 (close-out) in real constraints; M4.3a (the foreground
service and battery-exemption mechanism that M4.3 measures) and MC (close-out) in the delivery
engine; M3.10, M5.6, A6 and C7 (close-outs) in identity, helpers, the social app and the social
graph; each plan also carries its own discovery tasks, numbered D1 onward per plan, so a
discovery task is always cited with its plan's name ("test-rig D3"). Three plans number theirs
otherwise: the people plan PP-D1 to PP-D4, the persona-identity plan IF.D1 to IF.D3, and the
connections plan P0.1 to P0.8.

Two plans were added on 2026-12-21 by the owner's walk answers, each with its own first pass, so
the family is twelve plans. The people plan (row 11 below; tasks PP.1a, PP.1b, PP.2a, PP.2b, PP.3,
PP.4) is the home of the social graph for messaging (row 57; ledger item P1-2). The
persona-identity plan (row 12 below; tasks IF.1 to IF.8, discovery tasks IF.D1 to IF.D3) is the
design the identity work builds from (row 58; ledger item P1-3), design only.

All eleven children have been through the flow's three passes (2026-12-21, evening; ledger
§ "State: ALL THREE PASSES DONE"). Every one stays DRAFT, or PARKED, until M0.6. The State
column below gives each child's verdict from its third pass, as the ledger and the child's own
Status line state it on 2026-12-22. No task id was renamed by the passes; more tasks were split
into lettered parts under the same id, and a State cell names a range of parts only where a
sentence of this file cites one of them.

| # | Plan | Repo | File | Serves | State |
|---|---|---|---|---|---|
| 1 | Parent (this file) | discovery | `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` | all | DRAFT |
| 2 | Spec proposals | discovery | `alpha/plans/2026-12-21-plan-messaging-spec-proposals.md` | M0.1–M0.4 | DRAFT; three passes done 2026-12-21; spec alignment applied 2026-12-22. **M0.2 done 2026-12-22** (the settled clock rule is in the true-up, with owner decisions 47 and 48); M0.1, M0.3 and M0.4 not started |
| 3 | Real constraints | croft | `plans/2026-12-21-plan-real-constraints.md` | MR | DRAFT; three passes done 2026-12-21. Ready: looking may start now (MR.0 and the measurements that need no probe app, row 56); the probe parts MR.Pa to MR.Pf wait on ACCEPTED. No BLOCKING question (its two were answered by rows 56 and 62) |
| 4 | Test rig | croft | `plans/2026-12-21-plan-test-rig.md` | MH, and M1.1, M1.2, M2.2 (the scenario runner, the clock and RNG ports, `croft-peer`) | DRAFT; three passes done 2026-12-21. Ready after ACCEPTED; no BLOCKING question. Parts cited here: M1.1a to M1.1e (M1.1d the export and import), M1.2a to M1.2c (M1.2a the ports, their ADR and the lint; M1.2c takes in MR's numbers), MH.8a to MH.8c (MH.8b the social app's call) |
| 5 | Delivery engine | croft | `plans/2026-12-21-plan-delivery-engine.md` | M1, M2, M4, except M1.1, M1.2 and M2.2 | DRAFT; three passes done 2026-12-21. Ready after ACCEPTED and the test rig's exit; no BLOCKING question. Parts cited here: M1.7a to M1.7c, M1.13a to M1.13d, M2.1a to M2.1d, M2.6a to M2.6c (M2.6c is the real tag), M2.7a to M2.7d, M4.3a and M4.3b |
| 6 | The social app | croft | `plans/2026-12-21-plan-social-app.md` | every milestone with a screen | DRAFT, walked 2026-12-21 (decisions 45–51); three passes done 2026-12-21. Ready to begin at its D1, D2 and A0 after ACCEPTED; no BLOCKING question |
| 7 | Connections (the calling-side rule) | croft | `plans/2026-10-07-plan-connections-core.md` | atproto follows between DIDs and mute, the rule the calling side reads; not the home of the messaging graph (row 57) | PARKED 2026-10-27 and stays parked; three passes done 2026-12-21. Not ready: its questions 8 and 9 are BLOCKING, and matter only if the owner revives it. It meets the people plan when a persona and an atproto account are linked, at which point its rule is read by, or folds into, the people plan |
| 8 | Identity and pairing | croft | `plans/2026-12-21-plan-identity-and-pairing.md` | M3 | DRAFT; three passes done 2026-12-21. Ready to start its discovery tasks and M3.7e only, after ACCEPTED; eleven parts are named not ready in its own Review Log; no BLOCKING question. Parts cited here: M3.2a to M3.2c (M3.2a carries the pairing blob's register row), M3.3a to M3.3c |
| 9 | Release path | croft | `plans/2026-12-21-plan-release-path.md` | M0.5 and every release | DRAFT; three passes done 2026-12-21. Ready after ACCEPTED; no BLOCKING question (its question on waiting was answered by row 56) |
| 10 | Helpers | croft | `plans/2026-12-21-plan-helpers.md` | M5, including the cellular leg with our relay as meeting point (row 60; its M5.1f) | DRAFT; three passes done 2026-12-21. Not ready as a whole: its question 9 is BLOCKING for M5.2c, and every task waits on ACCEPTED, on M4.7 and on its own discovery tasks |
| 11 | People | croft | `plans/2026-12-21-plan-people.md` | the home of your graph: who you have paired with, how a person is added and removed, what the connection grants; M2 (the simple people list) and M3 (the full people view); PP.1 to PP.4 | DRAFT, new 2026-12-21 (row 57); three passes done 2026-12-21. Ready in part: PP.1a and PP.1b wait only on their named gates; PP.2 is blocked on its question 9 (BLOCKING); PP.3 cannot be executed until its questions 1 and 2 are answered |
| 12 | Identity flows from the persona | discovery | `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md` | the gate on M3 (identity-and-pairing M3.1 waits on its walked draft); the ring questions of M1; IF.1 to IF.8, IF.D1 to IF.D3 | DRAFT, new 2026-12-21, design only (row 58); three passes done 2026-12-21. Ready after ACCEPTED; every owner question is walked inside its own tasks and none is BLOCKING |

In every child, each milestone carries: the principle; goal; grounding (HAVE / PLANNED / SPEC SAYS /
PRACTICALS VS PROTOCOL, cited); tasks as `- [ ]` with **Probe / Success / Disposition / Gates**;
what we expect to learn or settle; questions it is expected to raise; exit evidence. Since the
first pass each task also carries the phase-plan fields (call chain, wiring test, depends on,
write-set, risks, two-tier done-when, validation), and each child has its own Verified
Assumptions, Documentation Impact, Delivery shape, Open Questions, Review Log and Next pass.

**Work outside the twelve plans that the family leans on.** The *application pass* applies walked
spec decisions to Part 1, Part 2 and the profile. It is not a task of any plan here: it is the
next queue step of the `drystone-apply` feature (worktree `CroftC/worktrees/drystone-apply`,
its `FEATURE.md`), it designs nothing, and it reads the true-up document. The spec-proposals plan
hands it accepted wording through a pointer line in the true-up; the delivery engine waits on it
where a task says "M0.1 walked and applied" and for the retag list (P2:822, P2:824). The
`DeviceId` rename is not the application pass's: true-up item 10 files it as croft work, and it
has no owner yet (identity-and-pairing open question 2).

Order and dependencies are the table in § Approach. Each child names what it waits on in its
header. A decision is recorded once, here, and cited by row from the children.

**Tasks that stay with the parent.**
- [x] **M0.6 This plan ACCEPTED** by the owner (2026-12-22, row 66). *Gates:* owner review of this revision.
  *Depends on:* the family through the phase-plan flow (the owner's direction of 2026-12-21,
  rows 52 to 55). It does not wait on a social-graph widening walk: the people plan replaced
  that walk (open question 21, ANSWERED, row 57) and goes through the flow like the others. What
  may start before it is settled (open question 16, ANSWERED, row 56): the real-constraints
  plan's witnessed run and its measurements that need no probe app, and nothing else.
  *Done when:* the owner says ACCEPTED in their own words,
  recorded verbatim in the ledger; the Status line here and the State cells above say so; the
  CroftC Current focus block is updated by PR.
- [ ] **M0.7 Tracking and registers.** *Probe:* a TODO pointer to this plan in croft and
  discovery; SHARED-CODE / DECISIONS entries before any reuse (the discovery reconciler's ideas,
  CISS's SimClock); SUPPLY-CHAIN obligations named per new dependency (QR scanner, argon2, BIP39,
  local discovery, the logcat tracing layer); the ENFORCEMENT matrix gains a social section,
  since this plan adds refusals (invite rows, unsigned-invite setting, bounds, take-back, release
  refusals) and the matrix covers calling only. Every device task below carries a `[device:]`
  tag and states the TESTBED claim and device-queue step. *Gates:* M0.6.
  *Since the split (index check, 2026-12-21), M0.7 is a checklist over the children, and each row
  is written by the task that makes it true:*
  1. The TODO pointers, and the triage queue's 2026-09-28 signing row
     (`alpha/plans/2026-09-14-plan-workspace-triage-queue.md`) marked superseded by decision 18.
     Both are discovery or tracking edits and are done here; the release-path plan names the
     second as outside its write-set.
  2. SHARED-CODE and DECISIONS rows are written by the task that copies or reuses the code: the
     reconciler's ideas by delivery-engine M1.13a (a register row and a TODO if it ports the
     reconciler). CISS's SimClock is read by test-rig M1.2a's ADR and nothing is copied, so that
     part owes no SHARED-CODE row and opens one pointer line in the workspace's DECISIONS
     instead. M0.7 only confirms the rows exist before those tasks close.
  3. SUPPLY-CHAIN obligations are named in the task that adds the dependency (identity D3 and D6
     for the QR, argon2 and BIP39 libraries; delivery M2.1b, decided by its D9, for local
     discovery; test-rig MH.8a, by its D6, for the tracing layer, which that plan reads as
     adding no new crate).
  4. The ENFORCEMENT matrix's social section: delivery-engine D10 is answered (its third pass):
     chat gets a matrix of its own, croft `docs/ENFORCEMENT-SCENARIOS-social.md`, with its own
     walker, and identity-and-pairing D7 reads that finding and does not decide it again. The
     rows are written by the tasks that add each refusal (delivery-engine M1.9 and M2.7b among them).
  5. "Every device task below" now means every device task in the children. Checked 2026-12-21:
     the real-constraints plan tags each task; the delivery-engine, identity and test-rig plans
     tag some; the helpers and release-path plans tag none, and delivery M2.7d, helpers M5.1e and
     M5.2d, and social-app A2–A5 run on phones without a tag. Each child's second pass adds them.
     Carried from the real-constraints vetting the same day: `.claude/bin/device_queue.py` skips
     a tag that follows a backtick, so in the children every tag is written bare, never inside a
     code span (this file's own mention above is a description of the syntax, not a tag, and
     stays quoted). The counts in this row are as read before that change; M0.7 reads the
     children again when it runs. Read again 2026-12-22, after the third pass, counting tags
     written bare: delivery engine 8, helpers 7, social app 7, identity and pairing 4, test rig
     2, real constraints 14; release path, people and connections none. No tag in a code span is
     left in the delivery-engine, helpers, identity, social-app or test-rig plans.
  6. What the family leaves out (row 67): at the family's close, read backlog rows E120 and
     E163 to E169 and confirm each still says what was left and when to pick it up; amend a
     row whose trigger has moved. E170 (the conformance vectors, row 69), E171 (per-group
     queues, row 74) and E172 (authentication on the chat relay, row 73) are read with them.
  7. The three spec requirements the ladder has no rung for (§ Approach, under the ladder): a
     child task id stands beside each, or a backlog row does, read from the children at the
     time.
  *Depends on:* M0.6. *Done when:* rows 1–7 are each either done or cited from the child task
  that carries them, checked by reading the children at the time, not from this list.

---

## What we cannot test, and the declared proxy for each (decision 5)

| Cannot | Proxy | Tag earned | Stays unearned |
|---|---|---|---|
| a year of retries | 365 simulated days under MR's wake model (T1, real seal); a multi-day hold by date change plus one real-time run (M4.5) | `Modeled` for the year; `Measured` for the real days | the year; Android over months |
| a fleet of phones | T2 at 7/14/21; two phones + five headless peers | `Verified` at loopback grade (rung A; real MLS over real iroh on one host, nothing stood in; P2:1920); on devices, for the two phones named | any device count above two; the relay and real-NAT path (P2:1678) |
| a hostile internet | MH faults at the transport seam; real partition at the network level | `Modeled` where a fault is injected at the seam (rung A libraries, loopback; the spec grades its own such runs so, P2:824, P2:1301); `Verified` at loopback grade for the network-level partition between real peers, where nothing is stood in | real NAT shapes; faults are loss and separation, not topology |
| every carrier's NAT | the Pixel on one carrier, two legs: no helper in M4.4, our relay (meeting point and, since row 73, fallback carriage) in M5 as the helpers plan's M5.1f (row 60) | `Measured`, one carrier | every other carrier |
| every OEM's battery killer | One UI and Pixel stock: forced states, then real time (MR.1, MR.7, M4.3) | `Measured`, two OEMs | the rest; stated as a limit |
| real phones' on/off patterns | MR.3's 48 h overlap run; wake models in T1 | `Measured` for the run; `Modeled` beyond it | real people's patterns (owner: the test environment "will not mirror the real devices in real life on/off patterns") |
| real people's group dynamics | scripted personas; the owner's follow-rule examples as fixtures | `Modeled` | whether rules match intent |
| losing a phone | archive → emulator wipe → import; then the Samsung reinstall | `Verified (rung A, restore target named)` | an old archive vs a newer app (M1.8 covers versions, not years) |
| dormancy of 14–90 days | simulated time; proposed from the key-update rounds a member's own device did not see the other process, never from silence alone (P2:2189; row 71), effected as a Group act of the departure kind. Later work since row 59: no task of the family builds it yet | `Modeled`, when built | nothing further |
| iOS | reading only (MR.8) | none earned: a reading anchored to Apple's documentation, `[confirm]`, rung C. Not `Design`, which is a decision the spec commits to (P2:31) | all behaviour; maybe the first stop after this plan |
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
| 6 | 2026-11-29 | maintainability deliverables | ACCEPTED as the five items ("a"); items 1–3 in M1, item 4 in MH (moved there with row 28; this cell said "1–4 in M1" until the index check of 2026-12-21), item 5 from M4 | (a) |
| 7 | 2026-11-29, amended 2026-12-21 | release signing | ACCEPTED (a): the release keystore and its passwords live in **GitHub Actions secrets** (owner: "make sure you use github secret storage"), names recorded in `ops/RELEASING.md`, values never, one offline backup held by the owner. The first draft's "one key for the life of the app" had no owner words behind it and is removed. Supersession of the 2026-09-28 decision: row 18 | (a) |
| 8 | 2026-11-29 | T7 and retry | "a device … has to consider its own local time as authoritative for its own operations … every n I want to retry this thing, that doesn't violate the principle" → M0.2. *Since 2026-12-22 (row 68): the clock rule is settled; this answer is its within-a-node half.* | — |
| 9 | 2026-11-29, amended 2026-12-21 | Welcome carriage with no server | DECIDED at plan review: the ONE mechanism for now is the **persona-bound invite carried out of band** — signed by a persona the recipient has bound, carried by any channel, verified locally against the stored pairing record ("the trust is basically accepting the package but we can sign it and we have foreknowledge"). The first draft wrote "bound in person"; scan, typed and archive pairings all count (row 39). The five paths are replaced by M3.7's decision table (row 33). "The rest is mostly reasoning on how to surface decisions being made to the user and trust boundaries." | — |
| 10 | 2026-11-29 | gossip at 7 | "stick with what we got; add a 7 / 14 / 21 test case" → M2.5 | — |
| 11 | 2026-11-29 | cellular | measure both cases; store-and-forward means it delivers when it can connect, a level of service that is the user's choice; iroh's meeting point is a foundational helper to be declared. *Superseded in part 2026-12-22 (row 73): the relay is not a meeting point only; it is fallback carriage for chat when a direct path will not form. The owner's words above stand as said on the day.* | — |
| 12 | 2026-11-29 | iOS | "maybe our first stop after all this — platform-specific configuration and optimization" (the first draft dropped "maybe") | — |
| 13 | 2026-11-29, corrected 2026-12-21 | self-ring catch-up safety | researched: the rule is written in §6.6.5/§6.8.1; none of its tags is earned on any real stack; this plan is the first to earn them (M1.13). See row 22 | — |
| 14 | 2026-12-21 | review B1: a late record | "a and it seems we need to build out the mechanism, maybe we can accept late messages WITHIN the epoch window from standard transit and the history reconciliaation is a separate all encompasing mechanism for syncing history between two trusted clients" → accept a dataplane record below the high-water mark when the signature verifies and the slot is empty (M1.9). *Amended 2026-12-22 (row 69): this cell ended "governance keeps strict order (M1.9)". That clause was the reviewing agent's addition, not the owner's words, and is removed. In its place, from the spec: an order-required fact (a governance fact, or a commit) that arrives before its predecessor is held as a named gap and applied when the predecessor arrives, never refused for lateness (P2:1060, P2:2366, P2:2368, P2:2631). And "the slot is empty" does not mean first arrival wins: two different records for one position from one author are both kept, each under its own content address, and the sender is shown to have said two things (the content plane "converges by set union", P2:1593).* | (a) |
| 15 | 2026-12-21 | review B2: what delivers a held message | "these deliveries … are eventually consistent, we can only deliver if both devices overlap for online and rechable, and fine, then we have to make the offline queuing and handling robust … I think it's b but it isn't necessarily one answer, it coudl be several techniques depending on the need" → reconciliation AND a re-sealed push; `Hold` holds the signed plaintext record, never sealed bytes; techniques selected by need (M1.3, M1.13, M1.14). *Superseded 2026-12-22 (row 72) in its reading, not in the owner's words: there is no re-sealed push. A message is sealed once, at the first moment it goes out to anyone, and that one sealed envelope is what is held and retried. Before that moment what is held is the signed record. Reconciliation stands as the second technique.* | (d) defer; the owner chose (b) |
| 16 | 2026-12-21 | review B3: `delivered` | "what is considered "delivered" for someone shoudl be their self-device-ring choice w/ a default … default is an advertised "primary" device receives as delivered, then any self ring device maybe as an optin", then "a" → the recipient's ring decides; primary by default, any-device opt-in, first-joined when none named; own ring and helper custody get their own words; a group shows a count (M0.1, M1.15). *Gloss 2026-12-22 (row 69), for this row and row 17: "primary" is a presentation and acknowledgement convention and carries no authority; the ring "adds no leaf-to-leaf hierarchy" (P2:764). What `delivered to <persona>` reads under each of the three fan-out models of true-up owner decision 23 (TU:104) is a table of M0.1.* | (a) |
| 17 | 2026-12-21 | B3 addendum | "we could idnetify that a non-primary device has acked receipt and indicate that and it's a status, just not a "delivered", and if the primary device comes up and pulls in teh message from teh other devcie in the ring, then it could ack to the sending device in some implict way as part of a reachable status like connecting" → a status of its own; implicit acknowledgement on the primary's next connection. Offered "in theory": a direction for M0.1, not a fixed design | — |
| 18 | 2026-12-21 | review B4: which key signs | "a is fine" → one new key in GitHub secret storage signs both apps; this plan's workflow signs the social app only; the calling app moves at v0.6.0 with a planned uninstall. SUPERSEDES the triage queue's 2026-09-28 "from CI with the key that signed v0.5.0", whose premise was wrong: that key is this laptop's debug keystore | (a), built as social-only |
| 19 | 2026-12-21 | release hygiene | reviewer-decided, stated to the owner, no objection: M0.5's checklist items 1–8 | — |
| 20 | 2026-12-21 | review M1: cellular | "b" → two declared legs, no helper and our relay as meeting point only; n0 discovery not tested (M4.4). *Superseded in part 2026-12-22 (row 73): the second leg's relay is fallback carriage for chat, not a meeting point only. The two declared legs stand.* | (b) |
| 21 | 2026-12-21 | review M2: whose clock measures the liveness window | "a" → each member counts by its own clock what it observed and may propose; the Group decides under its removal rules, never by timestamp. M0.2 carries the held T7 draft verbatim, gated on item 39. *Amended 2026-12-22 (rows 68 and 71): the clock rule is settled, and M0.2 writes the settled wording, not a held draft. What a member counts is the key-update rounds its own device did not see the other member process, never how long since they last wrote (P2:2189); the removal it may propose is the departure kind, standing intact, with no ban ceiling (profile l.64). The spec already says whose measurement it is: liveness is tracked "locally" (P2:1180) and "measured locally as a private input only" (P2:1646).* | (a) |
| 22 | 2026-12-21 | review M3: the self ring's tags | "a" → "the rule is written; none of its tags is earned on any real stack; this plan is the first to earn them"; P2:822 and P2:824 join the retag list. *Gloss 2026-12-22 (row 69): before M3 a principal is a device, so M1.13 earns no tag that cites §4.5, §5.7 or the admission clause of §6.6.5 (§ Approach, "Until M3").* | (a) |
| 23 | 2026-12-21 | review M4: evidence terms | "a" → A.9's own terms; every Success and Exit states tag, rung and stand-ins. *Gloss 2026-12-22 (row 69): in A.9's own usage a loopback result reads `Modeled`, and "`Verified` at loopback grade" only where real cryptography runs over a real connection with nothing stood in (P2:1920; compare P2:824, P2:1301); `Measured` is one of A.9's flags, and the rungs are the methodology note's scale.* | (a) |
| 24 | 2026-12-21 | review M5: the group of seven's prerequisites | "a" → a structural-prerequisites group at the head of M1 (M1.9–M1.13, M1.16). As the delivery-engine plan now orders it, the first five are the structural prerequisites and M1.16, the status strings of row 28, comes later in M1 and before M2.6 | (a) |
| 25 | 2026-12-21 | review M6: finding the peer again | "a" → stable port plus local announcement; the no-helper floor stated plainly (M2.1) | (a) |
| 26 | 2026-12-21 | review M7: the rig | "Ideally I think we extend teh plan and build the test rig in a robust way as a first class citizen" → milestone MH; the 14/21 runs stay after the stall is diagnosed. The reviewer's message recommended two different options; the owner caught it | the owner's own |
| 27 | 2026-12-21 | review M8: the ring's extra device | "a is fine for now and let's look to do the desktop app as part of testing down teh line" → `croft-peer` now (M3.9); a desktop chat app later | (a) |
| 28 | 2026-12-21 | review M9: what the first phone run shows | "a is fine" → tracing once, early (MH.8); text status strings before M2.6 (M1.16) | (a) |
| 29 | 2026-12-21 | review M10: hotspot | "a" → a device rung (M4.8) and a T2 address-change event (M1.1) | (a) |
| 30 | 2026-12-21 | review M11: the 2026-09-08 pairing decisions | "a" → one card with a chat section (M3.2); a minimal local take-back before the first release (M2.7). Reviewer-decided, no objection: ordering cites the workspace Current focus; `Binding` renamed `PairingRecord`; M3.1 gates on the identity plan's draft ("the identity plan" in this row and in row 32 is the "identity flows from the persona" plan, never the family's identity-and-pairing plan; it was unwritten when this gloss was made and was written on 2026-12-21 as family row 12, row 58; open question 18). *Gloss 2026-12-22 (row 69): the take-back drops a removed person's messages only in a two-person chat. In a group still shared with them, their messages are recorded as normal and not shown, which is a mute (P2:1349), and this phone stops offering them history (P2:754), so every member's record of the group stays the same. Whether the person is told, what waiting messages read, and whether it can be undone stay the owner's.* | (a) |
| 31 | 2026-12-21 | review M12: rung by tier | "a" → every rung at T1 and T2 or a stated reason; M3 re-runs the library on signed credentials | (a) |
| 32 | 2026-12-21 | review M13: loss, abuse, limits | "a" → bounds and the restored-client limit are tasks here; revocation, rotation and invite expiry go to the identity plan by name; flooding and the retention duty are out of scope with reasons. *Gloss 2026-12-22 (row 69): the spec leaves no clock rule for the identity plan to write. An invitation is single-use (P2:1802) and lapses only as "a never-active leaf, expired by the ordinary liveness-window machinery", "never wall-clock" (P2:1813); a wall-clock lifetime is a disqualifier (P2:1827). And the restored-client limit is that live-plane keys are not restored: reading one's own earlier history is intended by the spec (P2:276, P2:1227, P2:2271) and is not built in this family.* | (a) |
| 33 | 2026-12-21 | review M14: an unsigned invite | "I thikn it's a by deault w/ an ability to turn on b like enabling install via apk on android etc I think" → refused by default; a local setting, off by default, enables a warned override (M3.7) | (a); the owner added the setting |
| 34 | 2026-12-21 | review M15: keeping the base case exercised | "a" → the all-helpers-off library is a permanent CI gate (MH.6); an ADR before relay in the social transport | (a) |
| 35 | 2026-12-21 | review M16: follow rules | "a" → design work with its own owner walk (M0.3), not an application-pass item. *Gloss 2026-12-22 (row 69): what is walked is the follow rules and their examples. Most of the fork screen is fixed by the spec already (`CONTESTED` is "Visible by default, not a dial", P2:1066; both parties and "no presumed wrongdoer", P2:1289; a prompt states the disagreement factually, P2:1371; no "both" for the subject, P2:1369), and ordinary sending is not paused by a fork (P2:1080, P2:1150).* | (a) |
| 36 | 2026-12-21 | review M17: the rig's remaining additions | "a" → all six (MH.1, MH.2, seed replay in M1.1, MH.5, the clock lint in M1.2, three scenario events), and the MLS probe first (M1.10) | (a) |
| 37 | 2026-12-21 | real constraints before the queue | "I wonder if we should restack this list to do some experimentation and do some real testing"; "those experiments make sense, honestly I think we should add several more, let's see real behavior in action so we are building to real constraints"; then "ok to b" on the set → milestone MR with eight experiments; push measurement to M5.5; the multi-day hold after the queue (M4.5). Recorded by session 934af3 as ledger decision 14 | (b) |
| 38 | 2026-12-21 | time spans by clock | owner: "we should be able to mock even these time spans by local clock manipulatoin right?" → yes for what the client decides by its own clock; no for what the OS grants. Rule: a fast variant by clock or forced state, plus one real-time confirmation. Stated by the reviewer, not put as a question | — |
| 39 | 2026-12-21 | review M18 and the minors | "a makes sense to me, they are legit pairings all, even if they have additinal context" → scan, typed and archive pairings all count; provenance shown, never a gate. *Gloss 2026-12-22 (row 69): the spec's rule agrees: a trust signal "**MUST** be graded, **MUST** be indexed by purpose" and is never "an automatic grant" (Part 1 l.172-173), so no mark may read as the system having verified a person.* Minors: "agreed" to all eighteen, including M0.1/M0.4 through a walked proposals document and the owner's go-ahead for dates on M4.5. The reviewer again recommended two options in one message; recorded | (c); the owner chose (a) |
| 40 | 2026-12-21 | the milestone order | "a" → M0, MR, MH, M1, M2, M3, M4, M5, with MR and MH side by side | (a) |
| 41 | 2026-12-21 | seeing what works today | The owner had not personally seen the current app send and receive. "b" → an owner-witnessed baseline run sits with the phone experiments (MR.0) and gates nothing | (a) now; the owner chose (b) |
| 42 | 2026-12-21 | an open messenger as the base | "I think arcane chat is maybe our best bet on adopting as a starting place for app design on android in terms of flow and usability …", then, after the fork was measured as feasible (about 137 engine calls): "can we just use lessons from their app to start our own from scrach and put in onlyl what we need for each milestone but lean on their UI/UX thinking?" → our own Android shell on the existing core, built per milestone, informed by ArcaneChat / Delta Chat and Briar; read for approach, never copy; no fork | a trial of the fork first; the owner chose our own app |
| 43 | 2026-12-21 | the social graph | "when yo uare signing to exchange w/ a person you are really adding them to your own social graph, we want that view as well" → the people view is a first-class surface; the parked connections plan is its home, to be revived and widened in an owner walk. Superseded in its second half by row 57: the home is the people plan and the connections plan stays parked (the reviewer had told the owner the connections plan was the family's social-graph plan; it holds only atproto follows between DIDs plus mute) | — |
| 44 | 2026-12-21 | the family of plans | "a" → this file becomes the parent; the milestone tasks move unchanged to child plans in the repositories that own the work; new material only in the social-app and social-graph plans, each walked before it is accepted | (a) |
| 45 | 2026-12-21 | social app: replace the module or start beside it | "a" → rebuilt in place in `android/social`, keeping the module, its app identity and its tests; every screen new | (a) |
| 46 | 2026-12-21 | social app: one app in the end, or two | "a" → designed as the eventual single Croft app, rooted on people and conversations with room for a call action; no calling work in the app plan; the calling app retires at the one-stream plan's R5 | (a) |
| 47 | 2026-12-21 | social app: name | "a" → "Croft" ("(dev)" on development builds), beside "Croft Call" until calling folds in | (a) |
| 48 | 2026-12-21 | social app: look | "d" → Croft's existing visual language (tectonic palette, contrast and copy rules) carried to Android; layout and flow informed by ArcaneChat | (d) |
| 49 | 2026-12-21 | social app: studying the borrowed flows | "b and sure to installed on test device but then I think still a will need to ahppen in smaller scopes as we go through and learn for each milestone" → all seven flows studied up front; ArcaneChat installed on a test device for it; each milestone re-studies its own flows in a smaller scope | (a); the owner chose (b) plus per-milestone re-study |
| 50 | 2026-12-21 | social app: who plans the people view | "a" → the social-graph plan owns the facts and rules; the app plan owns the screen and its wording. "The social-graph plan" is the people plan since row 57 | (a) |
| 51 | 2026-12-21 | social app: surfaces per milestone | "a" → the eight-row table in the app plan, with a simple people list (paired people, each with "remove") arriving in M2 and growing into the full people view in M3. The facts under both are the people plan's (PP.1 for the list, PP.2 for the view; row 57) | (a) |
| 52 | 2026-12-21 | the phased plan flow over the family | Asked whether to merge croft 38 and discovery 88, the owner answered a different question: "first, this is a big plan, I want to run the entire thing, all parts through our phased plan flow again after all these changes" → every plan of the family goes through the phase-plan flow, each plan a single file; ids are kept, missing sections and fields are added, nothing is renamed | — |
| 53 | 2026-12-21 | flow item 1: the two open pull requests | "a, fine let's merge and then review" → croft 38 and discovery 88 merged once green (croft `a5a154f`, discovery `1c3be6b`), so the passes start from a main that carries every decision | (a) |
| 54 | 2026-12-21 | flow item 2: order and depth of the passes | "a but we should compact first" → all plans, all three passes, now; where a far plan's wiring test or write-set cannot be read from real code it is an open question or a discovery task, never a placeholder | (b) plus Pass 3 for the four plans that start first; the owner chose (a) |
| 55 | 2026-12-21 | flow items 3 and 4: who runs each pass, and how this file goes through | Item 3: "4" → Pass 1 by the authoring session, recorded in each plan as not a fresh context; Passes 2 and 3 by fresh agents, every claim re-checked before it is written into a plan. Item 4: "5" → this file is the index: one cross-plan agreement check in place of the three passes, and its Review Log says so | (4); (5) |
| 56 | 2026-12-21 | ledger P1-1: what may start before this plan is ACCEPTED | "12" → looking may start, building waits. The owner-witnessed baseline (MR.0) and the real-constraints measurements that use today's app and need no probe app may start before ACCEPTED. The probe app and every measurement that needs it, all spec-proposal drafting, and every other plan wait on M0.6 | (12) |
| 57 | 2026-12-21 | ledger P1-2: where "the people in your graph" lives | "I think 5 and that includes 4 potentially?" → a new people plan (croft `plans/2026-12-21-plan-people.md`, family row 11; PP.1a, PP.1b, PP.2a, PP.2b, PP.3, PP.4) is the home of the graph, written so that it can take in what option 4 described: a pairing is the first kind of connection, and an atproto follow can become a second kind in the same graph later, when the connections plan's rule is read by, or folds into, the people plan. The connections plan is not un-parked now; it stays the calling-side rule. The reviewer answered the owner's question with yes. Amends rows 43, 50 and 51. | (5) |
| 58 | 2026-12-21 | ledger P1-3: the unwritten "identity flows from the persona" plan | "8" → written now as its own plan, design only, in discovery `alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md` (family row 12; IF.1 to IF.8, IF.D1 to IF.D3); it goes through the passes; identity-and-pairing M3.1 stays gated on its walked draft. Decided by agent, stated to the owner: ledger items P1-4 (how a second device joins a persona) and P1-7 (the ring of one's own devices, used by M1 before M3.1 defines it) move into that plan's own walk as its questions 4 and 12, and stay open there | (8) |
| 59 | 2026-12-21 | ledger P1-5: M1's exit claims rung B+7, which no task builds | `Accept all as recommended"` (the owner's one answer to the last four walk items, put together in a table with the recommendation for each; the closing mark is in the owner's message) → the rung is split. Departure against ban stays in M1; dormancy and re-entry with a peer serving state move out of M1 to later work, with tasks written when scheduled. M1's exit claims B0 to B+6 plus the departure-against-ban half of B+7 | split the rung (the walk's option 12) |
| 60 | 2026-12-21 | ledger P1-6: M4.4's second cellular leg needs relay code that M5.1 builds | `Accept all as recommended"` (as row 59) → that leg moves into M5, beside the relay work. M4.4 keeps the leg that needs no relay; M4.7 no longer waits on M5. Amends where the legs of row 20 are measured; the two declared legs stand | move the leg to M5 |
| 61 | 2026-12-21 | ledger P1-8: the rig's exit against M1 | `Accept all as recommended"` (as row 59) → the test rig finishes with the invariants checkable today; each M1 task that builds code an invariant checks adds that invariant and its must-catch fixture in the same task. M1 gates on MH's exit so defined | as decided |
| 62 | 2026-12-21 | ledger P1-9: what may be published from the owner's personal Pixel in the public repository | `Accept all as recommended"` (as row 59) → only a filtered extract (the probe app's own rows and whole-device totals), with times relative to the start of the run; never the raw battery dump. Decided by agent, stated in the ledger: the same rule for the Samsung's dumps. Carried by the real-constraints plan; no other plan of the family reads phone data into the repository | as decided |
| 63 | 2026-12-21 | carried items from the second-pass vetting (decided by agent, stated to the owner for override) | device tags are written bare, never in a code span; every release task uses the dry-run tag form `croft-social-dry-v<versionName>-rc.<N>`; "MR's results file" is the Measured tables in croft `docs/PLATFORM-POSTURE.md`; the primary-device question lives in the persona-identity plan; helpers M5.3's wiring check is one that reads the profile; the new proposals document's entries are cited "proposals decision P-n" | — |
| 64 | 2026-12-22 | the family-wide question: croft `main` has no branch protection and no rulesets, so a red check stops no merge. Turn protection on, or reword every "cannot merge" promise (asked 2026-12-21; ledger options 9, 10, 11) | "sure, I'm fine w/ turning on branch protection, but it's just us for now so it's not a huge deal" → reading: protection is ON for croft `main` for the code checks `gate`, `core-purity` and `ports-and-ffi`; the security scans and the macOS job stay advisory; the repository's admin can override. In the children, for those three checks only, a red run is a required check that blocks the merge. Answers test-rig open question 8, release-path Q3, delivery-engine open question 18 and helpers open question 12 | (11): on for the main gate only, security scans advisory |
| 65 | 2026-12-22 | merging the pull requests this work opens | "great, let's assume any PR we put up is the for the purpose of being merged" → reading: a pull request this work opens is merged once its checks are green, without asking each time | — |
| 66 | 2026-12-22 | M0.6: this plan ACCEPTED | "ok, let's accept parent plan, BUT I want to go through it together still and start with what we plan to have in hand at the end of the current plans" → ACCEPTED. The children's wait on M0.6 is met; each still waits on its own stated gates. The owner asked in the same message for a walk-through of the plan (what is in hand at the end; each section, what part it is and what testing it gets; whether the test corpus is robust enough to keep maintenance sane; where manual testing is needed; outcomes and features in plain language). The walk is held with the owner section by section and its changes are rows after this one. |
| 67 | 2026-12-22 | the walk, part 1: are the things not in hand at the end tracked for the next iteration | "and of the \"will not have thigns\" are those in a todo for our next iteration?" then, to the offer to file the untracked ones in the backlog with a trigger each: "yes do that" → seven backlog rows filed (E163 to E169) beside the existing E120; the Approach names all eight; M0.7 confirms them at close. |
| 68 | 2026-12-22 | the clock rule (true-up item 39, T7), held open since the true-up walk | The owner's guidance: "ok, I thikn teh real guidance is, not require agreement on a wall clock where it can only be an assertion between nodes for authority bearing decisions.  meaning, we can't have node 2 require the delta or drift or duration on some external clock element bc that's anathama to our decentralized-authority needs". Then, to the wording drafted from it: "yes, did you read part 1 and 2 of the current drystone protocol spec?  we should do a pass over those and our current plans to ensure they align, bc this is straigth from that reference" → SETTLED, with this wording: "Not require nodes to agree on a wall clock, or one node to bound another's clock (its difference, its drift, or a duration measured on it), for any decision that bears on Group standing, ordering, or the validity of a fact: between nodes a time is only an assertion (Part 1 §2.0.1). A node MAY use its own clock as a private input to the mechanics of exchange (leases, timeouts, freshness windows, retry); such uses MUST be few, declared on the profile, and able to affect only whether and when a node is heard, never the authority or validity of what it says. The fabric plane MAY compare clocks across helpers for reachability leases, never for a Group act." Spec-proposals M0.2 writes it into the true-up. The same answer directed the pass that checked the plans against Part 1 and Part 2 (rows 69 to 71). Amends rows 8 and 21 | accept the draft; the owner gave the first sentence |
| 69 | 2026-12-22 | the spec alignment items (AL-1 to AL-59 and the minor rows; worktree file `ALIGNMENT-ITEMS.md`): where an item only asks the plans to be consistent with the spec, is there anything to decide | "for these where I'm nto sure what there is even to decide, you are basically just asking if we should be consistent, the answer is yes, can we look at the remaining 56 from this perspctive and reduce/combine?" → reading: every item that only asks a plan to follow the spec is applied without a walk, and each plan's Review Log lists what changed under "Spec alignment pass — 2026-12-22". Applied by the same rule on the reviewer's judgment, told to the owner, who may override: AL-6 (two different records for one position are both kept and the equivocation shown); AL-7 (the retry window is a Group value; a device may stop earlier only for its own battery); AL-8 (a fact that arrives early is held, never refused); AL-22 (a fresh key package for each showing of the card); AL-37 (removing a person you still share a group with hides them and stops serving them; its three sub-questions stay open); AL-45 (the no-custodian-offer rule is the helpers plan's own, not true-up decision 27's); AL-52 (the spec's own labels for a loopback result); AL-53 (the fold vectors are run in this iteration; the other categories are backlog row E170); AL-58 (the one-line gloss under the standing principle). Not settled by the rule, and put to the owner the same day as four decisions: AL-5 (row 72), AL-44 (row 73), AL-42 with AL-43 (row 74), and which reading of "DID" stands, AL-32 (row 75) | apply the consistency items; walk the rest |
| 70 | 2026-12-22 | AL-1: is the expiry of a relay pass, and of a call grant, a reachability lease (where a clock is allowed) or an authority (where it is not) | The owner first: "I guess my understanding was is we're minting the token for it and that has like an in-service from from the admin server and the admin service also, you know, basically it's it is referencing a clock, but I think it's its own clock in both cases, right?" Then, to the reading put back: "I agree" → both are reachability leases. The minted relay pass: the admit service mints it and the relay checks it, on one deployment's clocks, and the phone only counts the pass's remaining life on its own clock. The call grant in the published record: its date is the issuer's assertion, read by the helper acting for her. Each gets its own profile row (spec-proposals M0.4); neither is ever evidence of standing in a Group | (a) a reachability lease |
| 71 | 2026-12-22 | AL-2: a quiet member. What is counted before a removal may be proposed, and what kind of removal it is | "y" → reading: no objection, the correction is applied as written. The count is the key-update rounds each device itself did not see the other member process, never how long since they last wrote: "Migration to cold **MUST** be triggered by liveness (epoch-processing) and **MUST NOT** be triggered by activity (message-authoring) alone" (P2:2189). The removal is the departure kind, standing intact, with no ban ceiling (profile l.64). Amends row 21; carried by spec-proposals M0.2 | the correction, unless the owner objects |
| 72 | 2026-12-22 | AL-5: a waiting message. Held as signed plaintext and sealed again on each push (the reading of row 15), or held as sealed bytes (the spec, P2:724) | Neither as written. After a talk-through of three cases the owner: "yes seal late then never again seems like a good starting rule to work from, there may be exceptinso but I agree from this dicussion it's where we shoudl start and work backwards from on outcome" → the rule: a message stays unsealed, as the signed record, only until the first moment it actually goes out to anyone. It is sealed then, at the sender's current epoch, after the sender has caught up with the peer it is connected to, and that one sealed envelope is what is held and retried from then on. It is never sealed again. Exceptions, if found, are worked backwards from the outcome and recorded. The three cases: (A) the recipient is behind: the held envelope opens after the recipient replays the missed commits in order, so the reconnecting phone hands over missed commits before messages (with no helper this is new ground: the spec calls it "a mechanism no experiment has exercised", P2:2160); (B) the sender is behind: nothing was sealed yet, so it seals after catching up and no stale envelope exists; (C) the recipient is ahead of the envelope's epoch: accepted inside a kept-key window (openmls `max_past_epochs`, which croft does not set today; it becomes a declared profile value, and it is key retention, a forward-secrecy cost that must be "explicit and tunable", P2:1720); beyond the window the message arrives by history reconciliation. A partial send is the same rule: one peer received the envelope and another did not, and the same envelope is held for the other. The spec's floor holds as written (sealed bytes buffered and retried, P2:724; wrapped "once, at origin", P2:676; byte-identical copies, P2:736). No spec-change proposal and no divergence row for a re-sealed push. Supersedes the "re-sealed push" reading of row 15; delivery-engine M1.3 and M1.14 keep their ids and change shape | keep the 2026-12-21 decision and name the departure; the owner chose a third rule |
| 73 | 2026-12-22 | AL-44: our relay for chat. A meeting point only (rows 11 and 20), or fallback carriage when a direct path will not form (the spec, P2:702; T3 at P2:1856) | "I think it's 2 but we stub it for now and allow any folks for chat and integrating the authN part comes after" → the relay is fallback carriage for chat, as the spec says. For now admission for chat is a stub that lets anyone through; tying it to real authentication is later work (backlog row E172). Guard: the stub is not made by lowering admission on the production calling relay (`relay.croft.ing:8443` stays "enforce"). It is a separate open listener or instance with a byte budget, and standing it up is its own owner-authorized deploy step. Supersedes "meeting point only" in rows 11 and 20; carried by the helpers plan | (a) meeting point only, declared as a limit; the owner chose (b) with a stub |
| 74 | 2026-12-22 | AL-42 with AL-43: what a storage helper (the spec's meer) is offered for in this iteration | "3" → three things. (1) The outer seal (P2:672-682: the mechanism, the epoch rule and the wrap-once rule) is a named task of the helpers plan that must pass before any storage helper is switched on for a group. (2) The helpers plan's M5.2 is scoped to the personal inbox; per-group queues are not offered in this iteration (backlog row E171). (3) No group is chartered carrier-visible. The profile rows: sealing ON where a group's scope includes a non-member storage helper; OFF by the spec's own condition "where every carrier is a member" (P2:678) | (b) or (c) for AL-42 and (a) for AL-43, the owner's call |
| 75 | 2026-12-22 | AL-32: which reading of "DID" stands: the DID is the identity (P2:510), or the DID is the locator and the root is the identity (true-up owner decision 13) | "root key is the identity, DID is an address" → true-up owner decision 13 (TU:94) stands. The older sentence at P2:510 ("the DID") is to be corrected to the persona's root; spec-proposals carries that as one more true-up entry, and no plan edits the spec file. Plans state it plainly wherever they ask | none given; the two records were shown side by side |
| 76 | 2026-12-22 | AL-7, reopened: how long an unsent message keeps being retried. The group's setting (applied under row 69 on the reviewer's judgment) or the sender's own | "14, it's a local device option based on several factors" → the sender's own device setting, as the scene in § Approach already says ("retrying on a schedule its owner declares for as long as its owner declares"). The reviewer over-applied "Loss-tolerance is a Group dial" (P2:714): that line is about a Group accepting that a message may be lost so long as the loss is visible; how long one device spends retrying is that device's own business, set from several local factors, and when it stops the line reads `lapsed`, which is visible, and the record can still arrive by reconciliation. No group hold-window value exists or is needed. Reverses the AL-7 part of row 69 | (a) the sender's own setting |
| 77 | 2026-12-22 | a standing rule on the spec and its reference implementations, given unprompted during the alignment work | "please keep in mind, the drystone protocol is going to allow for a wider set of settings and parameters than our reference implementations, so even if we start w/ 7 days local queued, it's the mechanism and patterns that are important, another reference impl could choose 60 or per device type or who knows, that's the reason we want both they exist for different purposes and are reinforcing but the protocol spec should not be read as just an announcement of some speciic params our reference implementation has, nor is any ref impl going to be the final word on the spec" → reading: spec text states the mechanism, the invariant and the kinds or range of setting; a figure this family chooses (a hold window, a kept-key window, a cadence, a relay byte budget) is a row on the implementation profile, "this implementation declares", never spec text. A different figure in Croft is a departure only where it breaks a MUST, and Croft's behaviour is not evidence of what the spec means | none; the owner's guidance |
| 78 | 2026-12-22 | a record, not an owner decision: what the family's line citations of the spec refer to once the application pass has edited Parts 1 and 2 | (no owner words; recorded by the session) → every `P1:n` and `P2:n` citation in this plan and its children, and every "l.n" of Part 2 in the true-up, is a line of the spec as it stood at discovery commit `8075f46`, before the application pass of 2026-12-22 (which moved lines: Part 2 went from 3,170 to about 3,200). To open a citation, read that commit's file, or find the quoted words in the current one. A task that cites the spec after this date cites the current file and says so | none |

## Open questions (living)

Each with the recommendation that lets work proceed; the decision, when taken, moves to the log.

1. **Background execution on Android** — answered by MR.1–MR.3 before the queue is shaped, then
   confirmed on the built app (M4.3). Recommendation: ship the posture as a user setting with
   honest strings, never promise "forever".
2. **`lapsed` visibility** — local record or chain fact. Recommendation: local. ANSWERED by
   the settled clock rule (2026-12-22, row 68): a local record, or a value the author asserts in
   the payload, and never a chain fact, because "between nodes a time is only an assertion". It
   means the author's phone stopped actively retrying; it never means the message left the
   history, since "the protocol must never allow *invisible* loss" (P2:714).
3. **Hold schedule scope** — profile-wide or per conversation. Recommendation: profile declares
   range and default; payload class and owner setting pick within it. Decided 2026-12-22
   (row 76): how long an undelivered message keeps being retried is the sending device's own
   setting, from several local factors; it is not a Group value. What stays open is where the
   range and the default are declared.
4. **Discovery without local announcement** — Recommendation: persisted address + pull-on-connect
   are the floor; mDNS a realization (M2.1).
5. **Out-of-band Welcome** — DECIDED (rows 9, 33, 39); the screens are the social-app plan's A4.
6. **Credential type at wire-freeze** — bare-signature with descent in identity bytes, or a typed
   credential. M3.1 decides from what openmls lets an application refuse (identity-and-pairing
   D1; croft has no credential-validation hook today, credentials are read at three call sites
   that check length only); `lineage-sim`'s root-signed credential on openmls 0.8.1 is read first.
7. **Push-to-wake and the principle** — hint only, declared (M5.5), if measured at all.
8. **Minimum dial-home cadence** — recommendation: no number in the spec; declared and reported.
   The true-up already fixes the form (owner decision 27, its third call, TU:108): the hold
   duration is "declared and readable".
9. **A held message to a forked group** — offered to the author's followed lineage only.
   The spec bounds this (read 2026-12-22): a fork "carries the full shared history up to the
   point of departure onto every side" (P2:1333), so a message written before the split belongs
   to every resulting side; the recommendation above can hold only for a message written after
   it. The delivery-engine plan carries the question.
10. **Default queue bounds** — depth, bytes, per-peer rate; put to the owner at M1.3 with MR's
    numbers.
11. **The primary that never connects to the author** — how its acknowledgement reaches the
    author (M0.1). Recommendation: relayed by a ring sibling, signed by the primary.
12. **Retention duty for absent members** — who serves history and commits, and for how long.
    Recommendation: any present member serves what it holds; the profile says so. Mostly
    ANSWERED by the spec (2026-12-22, row 69). Serving history to others is no duty: "acting as
    a sync peer is a service a member opts into, not a duty the Group imposes. The **Group**
    sets whether D-peer is allowed at all" (P2:754). For how long: "retention ≥ the liveness
    window, a per-Group governance value and never a service constant" (P2:2158). Left for the
    owner: whether it defaults on for Croft's small groups (the spec suggests on for "small
    high-trust Groups"), and the margin above the window, which the profile sets later by
    measurement (profile l.85).
13. **Protection of reconciled records on the wire** between two clients (M1.13). Bounded
    since row 72 (2026-12-22): a pushed message travels as its one sealed envelope; this
    question is now only about records exchanged by reconciliation.
14. **Does a date change move Android's usage ranking or Samsung's sleeping-apps?** Unknown;
    MR.7 measures it before any fast variant relies on it.
15. **The UI/UX plan.** ANSWERED 2026-12-21: it is the social-app plan (family row 6), walked
    with the owner (decisions 45–51). Who writes which part of `android/social` when a sibling
    task (M1.16, M2.7c, M3.1d, M3.3a, M3.3b, M4.3a, MH.8b among them; the whole list is the
    social-app plan's "Contested surface" paragraph) also touches it is stated in each plan: the
    social-app plan owns layout, wording and composables; the sibling task owns the engine call,
    the FFI surface and the journey test; where both touch one Kotlin file, the sibling's wiring
    lands first and the social-app task follows.

Raised by the children's first pass and the index check (2026-12-21). Questions 16 to 19 and 21
were the owner's and were walked the same day (ledger items P1-1 to P1-9, § The Pass 1 walk);
each is marked below with the answer and the row that records it. Two halves of that walk stay
open and are re-pointed, not answered: how a second device joins a persona, and the ring before
M3.1, both now questions of the persona-identity plan.

16. **What may start before this plan is ACCEPTED (M0.6).** ANSWERED 2026-12-21 (row 56; ledger
    P1-1), the owner: "12" → looking may start, building waits. Only the real-constraints plan's
    witnessed run (MR.0) and its measurements that use today's app and need no probe app may
    start; every other plan and task of the family waits on M0.6, and each child's header says
    so. As it stood before the answer: The children disagree: release path,
    test rig, social app and identity say they wait; real constraints says its work waits on
    nothing and tags the question BLOCKING; spec proposals omits the gate and tags it BLOCKING;
    the delivery engine's header omits it while its tasks depend on it. (Ledger P1-1.)
17. **The rig's exit against M1.** ANSWERED 2026-12-21 (row 61; ledger P1-8), the owner:
    `Accept all as recommended"` → MH exits with the invariants checkable today; each M1 task
    that builds code an invariant checks adds that invariant and its must-catch fixture in the
    same task; M1 gates on MH's exit so defined. As it stood: The test rig's exit requires every invariant to have a
    scenario that must catch it; three of the five invariants are about things only M1 builds
    (held, delivered, lapsed); M1 gates on the rig's exit. As written neither can finish first.
    (Ledger P1-8; test-rig open question 2.)
18. **The "identity flows from the persona" plan.** ANSWERED 2026-12-21 (row 58; ledger P1-3),
    the owner: "8" → it is written as its own plan, design only (family row 12), and M3.1 stays
    gated on its walked draft. As it stood: M3.1 is gated on its draft (rows 30, 32; the
    order table). It was not written and was not one of the ten; true-up item 42 calls it a
    discovery plan. Either the identity-and-pairing plan is its client half and the gate goes, or
    it is written first. (Ledger P1-3; identity-and-pairing open question 1.)
19. **M4.4's second cellular leg needs M5.1's relay code, and M5 follows M4.** ANSWERED
    2026-12-21 (row 60; ledger P1-6), the owner: `Accept all as recommended"` → the leg moves
    into M5 beside M5.1; M4.4 keeps the leg that needs no relay; M4.7 no longer waits on M5. As
    it stood: M4.7 depends on M4.4; helpers waits on M4.7. Move the leg to M5, or pull M5.1
    forward. The related items:
    - M1's exit claimed B+7 with no task building dormancy or re-entry (P1-5). ANSWERED
      2026-12-21 (row 59), the same owner answer → the rung is split; M1 exits at B+6 plus the
      departure-against-ban half of B+7; dormancy and re-entry are later work.
    - The ring of one's own devices is used by M1.15 and M1.5 and first defined by M3.1 (P1-7).
      OPEN, re-pointed: it is question 12 of the persona-identity plan (IF.4 is walked first).
      Narrowed 2026-12-22 (row 69): what the ring is, is the spec's already, "an **ordinary
      first-order Group**" whose admission is lineage-restricted by default (P2:764, P2:768).
      What stays open there is the build order.
    - How a second device joins a persona (P1-4). OPEN, re-pointed: it is question 4 of the
      persona-identity plan; identity-and-pairing's question on it points there.
20. **Decision 6's two uncarried parts** (OPEN; not an item of the owner's walk; ADVISORY here,
    re-pointed to the plans named in the recommendation, which add the task and fix the format
    when M1.7 lands) — the integrity check as something a user runs from the
    app, and the file format that lets a phone's diagnostics export become a T1 scenario (with
    the M4 task that does it). Recommendation: the app command is a social-app task added when
    M1.7 lands; the format is fixed by delivery-engine M1.7b and test-rig M1.1d together.
    As the children read after their third pass (2026-12-22): the app command is held as
    social-app open question 10, with no task until delivery-engine M1.7a lands; the export's
    format is M1.7a's and its re-import into a store is M1.7b's; what is still uncarried is the
    step that turns an export into a scenario, which is test-rig open question 3 (a rig task
    after M1.7, or a delivery-engine task at M4).
21. **The social-graph widening.** ANSWERED 2026-12-21 (row 57; ledger P1-2), the owner: "I
    think 5 and that includes 4 potentially?" → the people plan (family row 11) is the home of
    the graph and is written so that a follow can become a second kind of connection later; the
    connections plan stays parked as the calling-side rule; M0.6 does not wait on a widening
    walk. The social app's people list and people view are scheduled on PP.1 and PP.2. As it
    stood: The family said the connections plan owns who is in your
    graph, how a person is added and removed, and what each relationship grants (rows 43, 50,
    51). That plan holds atproto follows between DIDs and mute; pairing and removal by persona
    key are identity M3.4 and delivery M2.7. The social app's people list (M2) and people view
    (M3) are scheduled on it. (Ledger P1-2; connections open question 6.) Whether M0.6 waits on
    this walk is part of the same question.
22. **Follow rules and the fork screen have no builder.** OPEN, PHASE-GATED, not an item of the
    owner's walk; re-pointed: it is carried as the delivery-engine plan's and the social-app
    plan's own open questions on the M0.3 walk, and closes there. M0.3 walks the rules; no task in the
    delivery engine builds the rule and none in the social app draws the screen, and M4.6 needs
    both. PHASE-GATED before M4.6: after the M0.3 walk the delivery engine gains the rule task
    and the social app the screen task. No task is invented before the walk. Narrowed
    2026-12-22 (row 69): the screen's content is mostly the spec's (row 35's gloss); the walk
    is of the follow rules and their examples. Until a screen exists, `CONTESTED` being
    visible (P2:1066) is a spec requirement a release does not meet, and each release note
    says so.
23. **Parent items the index check found with no carrier, each handed to a child.** The ADR for
    the `Clock`/`Rng` ports to test-rig M1.2a; a T3 runner task or question to the test-rig
    plan; the missing scenario-event executors to the delivery-engine tasks that introduce the
    events; the pairing blob v3's `WIRE-REGISTER.md` entry to identity-and-pairing M3.2. ADVISORY
    here; confirmed from the children at the second pass. Read from the children 2026-12-22: the
    ADR is carried by test-rig M1.2a; the T3 runner is test-rig open question 7 (ADVISORY, no
    task until its D8 says how a scenario drives a phone); each missing executor is built by the
    task that first needs it, the delivery-engine plan owning those its own tasks introduce; the
    register entry is in identity-and-pairing M3.2a's write-set.
24. **What the owner still owes, child by child** (added 2026-12-22, after every child's third
    pass; counts are the questions each child lists as open on that day, most of them the
    owner's, and questions already answered are not counted). A BLOCKING question is one line
    each; every other question waits for the task it names and is walked there.
    - Spec proposals: 12 open (11 PHASE-GATED, 1 ADVISORY); none BLOCKING.
    - Real constraints: 5 open (3 PHASE-GATED, 2 ADVISORY); none BLOCKING.
    - Test rig: 7 open (4 PHASE-GATED, 3 ADVISORY); none BLOCKING. Its question 8 was the
      branch-protection question, answered by row 64.
    - Delivery engine: 12 open (8 PHASE-GATED, 4 ADVISORY); none BLOCKING. Its question 18 was
      the branch-protection question, answered by row 64.
    - The social app: 9 open (6 PHASE-GATED, 3 ADVISORY); none BLOCKING.
    - Connections: 9 open (1, 3, 4, 5, 7, 8, 9, 10 and 11), and they matter only if the owner
      revives the plan. BLOCKING, question 8 (before its C2a): where the rule that matches a
      grant lives, given that accepted ADR-0002 says the calling core consumes the right to call
      and never computes it: amend the ADR, or put the rule in another crate. BLOCKING, question 9 (before its C3c): what counts as
      rehearsing a change to the admit service before production, when there is no staging
      admit service.
    - Identity and pairing: 15 open (14 PHASE-GATED, 1 ADVISORY); none BLOCKING. Several are
      walked in the persona-identity plan and point there.
    - Release path: 5 open (Q1, Q2 and Q6 PHASE-GATED; Q4 and Q7 ADVISORY); none BLOCKING. Its
      Q3 was the branch-protection question, answered by row 64.
    - Helpers: 9 open (7 PHASE-GATED, 1 ADVISORY, 1 BLOCKING). BLOCKING, question 9 (for M5.2c
      only; it does not hold M5.1): what the author's screen says once a helper's holding window
      closes with the message still undelivered.
    - People: 9 open (5 PHASE-GATED, 3 ADVISORY, 1 BLOCKING). BLOCKING, question 9 (for PP.2a
      and PP.2b, and the release note of identity-and-pairing M3.6; it does not hold PP.1): when
      a phone updates from the first release to the second, do the people already paired stay
      listed, get cleared, or stay listed and marked "pair again".
    - Identity flows from the persona: 21 open (questions 1 to 22 less question 19, settled),
      each walked inside the task it belongs to; none BLOCKING.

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

- **Part 1 / Part 2 / profile:** M0.1, M0.3 and M0.4 as entries of the new proposals document
  (`beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md`, the name
  the spec-proposals plan gives it), each cited "proposals decision P-n" as that plan now cites
  them; M0.2 as the true-up's own item 39, edited in place (the wording is settled, row 68). Both are applied in the application
  pass (work of the `drystone-apply` feature, outside the twelve plans; § The family of plans);
  §6.7 is NOT re-tagged from M4's evidence (corrected by the index check: M4.3 measures what two
  OEMs grant a backgrounded app, a different claim from §6.7's `Verified` on a backgrounded
  device presenting identical history, which stays unearned per true-up l.277-278; no decision
  row promises the retag); §6.6.1 re-earned on croft's stack (decision 22; by the spec's own mechanism, sealed bytes held and retried, since row 72); EVIDENCE-MAP
  rows for every `Measured`/`Verified` this plan produces, each pointing at a scenario and a RUN.
- **Since rows 72 to 75 (2026-12-22):** no proposal and no divergence row for a re-sealed push;
  one more true-up entry, written by spec-proposals, correcting P2:510's "the DID" to the
  persona's root; profile rows for sealing, the kept-key window and the chat relay's stub
  admission (spec-proposals M0.4); backlog rows E170 to E172.
- **croft:** `TODO.md` rows for M1–M5 as they open; `WIRE-REGISTER.md` (hold table, blob v3, RBSR
  fingerprint); `ops/RELEASING.md` rewritten for CI releases of both apps; S2 runbook rungs 8–10;
  `docs/PLATFORM-POSTURE.md` dated measurements (its Measured tables are the citable home of MR's results; a sibling that said "MR's results file" means these); `CHANGELOG.md` for `social` under
  `CroftC/.claude/CHANGELOGS.md` rules; ADR for `KeyCustody` and for the `Clock`/`Rng` ports
  (the second to test-rig M1.2a). No plan of the family names an ADR number: `0005` belongs to
  the accepted session-state plan, and each ADR here takes the next free number when written.
- **CISS:** the meer plan picks up true-up owner decision 27 (not this file's row 27; retention MUST, manifest release MAY, binary
  presence, service levels A–D).
- **CroftC `.claude`:** `TESTBED.md` device-queue tags from M4; `DEPLOYED.md` regenerated per
  release; the Current focus block when this plan is ACCEPTED.
- **discovery:** this plan; `alpha/experiments/EXPERIMENT-BACKLOG.md` rows for the 7/14/21 sweep
  and the Stage 3 scheduler if T1 grows one; the "identity flows from the persona" plan, written
  2026-12-21 (family row 12), whose walked draft M3 waits on.
- **Added by Pass 1:** a proposals document for M0.1/M0.3/M0.4 beside the true-up; SPEC-DIVERGENCE
  rows for the fold's order rule until M1.9 lands; P2:822 and P2:824 in the retag list; the
  primary-device fact and whose-clock sentence as true-up lines; croft ADRs for the transport
  seam (MH.3) and relay in the social transport (M5.1); croft `HARNESS.md`; the ENFORCEMENT
  matrix's social section; `.claude/VERSIONING.md` and the `DEPLOYED.md` generator for a second
  artifact; the six "CI-signed" sentences; the triage queue's 2026-09-28 row marked superseded
  (M0.7 row 1); a sibling UI/UX plan (open question 15, answered: the social-app plan).

## Review Log

The four entries below labelled "Authoring note" were written by the sessions that authored and
reviewed this file, under their own labels "Pass 0" to "Pass 3". They are not passes of the
phase-plan flow, and "Pass 1" elsewhere in this file (Learnings, Documentation impact, rows 4
and 37) means authoring note 1.

- **Authoring note 0 (was "Pass 0"), 2026-11-29 (this draft).** Walked decisions 1–5 with the owner; seven read-only
  grounding sweeps; four corrections folded (cellular, restart + discovery, sender vocabulary,
  release path). Awaiting owner review of the whole, decision 6, and M0.5's signing choice.
- **Authoring note 1 (was "Pass 1"), 2026-11-29 → 2026-12-21 (independent review, walked and folded).** Session croftc-7e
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
- **Authoring note 2 (was "Pass 2"), 2026-12-21 (the family split).** After the walk the owner raised three things: they
  had not seen today's send and receive themselves; pairing is adding a person to one's social
  graph and the client should show it, perhaps starting from an open messenger; and the work is
  a family of plans. A web survey of candidate bases and a direct measurement of ArcaneChat's
  Android source (worktree notes `grounding/review-2/I`, `J`) preceded decisions 41–44. This
  file was cut down to the parent; milestone text moved unchanged to nine child plans, eight of
  them new files and one the existing parked connections plan, untouched. Two things are new
  material and not yet walked: the social-app plan, and the widening of the connections plan.
  One reviewer error surfaced and was corrected to the owner: under M8 the owner was told a
  command-line chat client already exists; it does not, and task M2.2 builds it. Nothing is
  started. All plans stay DRAFT.
- **Authoring note 3 (was "Pass 3"), 2026-12-21 (the social-app plan walked).** Six items, one per message, all answered;
  decisions 45–51. The app is rebuilt in place in the existing module, named "Croft", designed
  as the eventual single app, in Croft's existing visual language, with its flows studied from
  ArcaneChat, Delta Chat and Briar and never copied, and a simple people list in the first
  release. Still owed before ACCEPTED can mean the whole family: the walk that widens the
  social-graph plan.

### Index check: cross-plan agreement — 2026-12-21

This file is treated as the family's index (the owner's choice, flow item 4 in the worktree
ledger: "5"). It was NOT run through the phase-plan flow's three passes; the nine children are.
In their place it got one cross-plan agreement check by a fresh read-only agent, after the
children's first pass (croft `4ee2edf`, discovery `cd6e9a2`; report kept in the worktree at
`grounding/review-2/K-cross-plan-agreement-check.md`), and every finding that names this file was
re-opened against both sides by the session before anything here changed. That session wrote
this file, so the re-check is not a fresh context.

**Found, by grade (28 findings across the family):** 5 BLOCKER (four dependency cycles: social
app A4 with identity M3; social app A5 with helpers and M4.7; M4.4 leg 2 with M5.1 and M4.7; the
rig's exit with M1; and "the identity plan" meaning two things with M3.1's gate unmeetable),
16 REVISE, 7 NOTE. Nine findings also listed what was consistent: all 70 task ids owned once;
release tags v0.1.0 to v0.4.0; crate, binary and tier names; decision rows 45–51 against the
social-app plan.

**Changed here (finding numbers are the report's):**
- 5: the order table, rows 30 and 32 and open question 18 now name the unwritten "identity
  flows from the persona" plan and say it is not the family's identity-and-pairing plan.
- 3, 4, 6: stated accurately under the order table and as open questions 16, 17, 19. Not
  resolved: they are the owner's (ledger P1-1, P1-8, P1-6).
- 10: Documentation impact no longer says §6.7 is re-tagged from M4's evidence. Both passages
  and the decision rows were read; no row promises it, and the delivery-engine plan is right
  that M4.3 measures a different claim.
- 13: row 6 corrected to "items 1–3 in M1, item 4 in MH" (the section body already said MH);
  carriers named per item under decision 6; the two uncarried parts are open question 20; the
  pairing blob v3's register entry is handed to identity-and-pairing M3.2.
- 14: the application pass is named in § The family of plans as work of the `drystone-apply`
  feature outside the ten plans.
- 17 (the part naming this file): the triage queue's supersession note is M0.7 row 1.
- 18: the family table's Serves cells (test rig owns M1.1, M1.2, M2.2); the ids the children
  added; "eight milestones"; open questions 5 and 15 (the social-app plan exists); M0.7
  rewritten as a checklist over the children, with the device-tag state as counted today and
  the ENFORCEMENT section's decision pointed at delivery D10 and identity D7; M0.6 given
  Depends on and Done when; the children's BLOCKING questions listed as open questions 16–21.
- 21: the uncarried items handed to children by task id (open question 23).
- 22: "decision 27" in Documentation impact is the true-up's, now said so.
- 23: row 24 glossed with the order the delivery-engine plan uses for M1.16.
- 27: the family table's social-graph row says the plan had its first pass today. The sentence
  in authoring note 2 ("untouched") is history, true when written, and is left.
- Also: the four older log entries relabelled so they cannot be read as phase-plan passes
  (under that flow's compatibility rule an entry labelled "Pass 2" would count as a gap
  analysis this file never had); open question 6 no longer cites a validation hook that does
  not exist; "MH's wake model" corrected to test-rig M1.1 and M1.2b. (True when written; the
  part that takes the numbers in was added later as M1.2c, and § Approach says so since the
  reconcile of 2026-12-22.)

**Left for the owner:** open questions 16–19 and 21 (ledger P1-1 to P1-8). **Left for the
children's own re-check, not this file's to fix:** findings 1, 2, 7, 8, 9, 11, 12, 15, 16, 19,
20, 24–26, 28 and the rest of 17.

**Confirmed:** every "plan decision N" citation in the children matches its row apart from the
three wrong-list citations of finding 22; rows 45–51 match the social-app plan's decisions 4–10.

**Refuted:** none of the findings naming this file. One is narrowed: finding 13's "item 5: no
task" is half right, since the round trip has carriers (delivery-engine M1.7b, test-rig M1.1d)
and only the format between them and the phone-bug step lack one.

### Index check: walk answers applied — 2026-12-21

Applied by a fresh agent with no part in writing this file, from the worktree ledger's sections
"The Pass 1 walk: answers", "The Pass 1 walk: the last four items", "Pass 2, carried items for
other plans" and the two DRAFTED notes (people plan; persona-identity plan). This file is still
the index and still not run through the three passes. Base: croft `origin/main` `a5a154f`,
discovery `origin/main` `1c3be6b` (both read with `git rev-parse` at the time); pull requests
croft 39 and discovery 89 open and carrying this work. The eleven other plans were being edited
by their own agents at the same time, so what this entry says of them is what the ledger directs,
not what was read back from them.

**Found:**
- Open questions 16, 17, 18, 19 and 21 had owner answers in the ledger and still read as open
  here; the order table and the paragraph under it still called three of them unsettled.
- The family table had ten rows; two plans written the same day (people, persona-identity) were
  absent, and row 7 still named the parked connections plan as the home of the social graph.
- Rows 30, 43, 50 and 51 and the order table's M3 row described a state the answers changed
  (the persona plan "not written"; the connections plan as the graph's home).
- The ladder's B+7, the order table's M1, M4 and M5 rows, the cellular paragraph in Reasoning
  and two proxy rows disagreed with the answers to P1-5 and P1-6.
- Documentation impact said "as true-up items" where the spec-proposals plan cites "proposals
  decision P-n", and "the ten plans" appeared in three live places.
- The flow answers of 2026-12-21 (the phased flow, merge first, depth, who runs each pass, this
  file as the index) were in the ledger and in no Decision log row.

**Changed:**
- Decision log: rows 52 to 63 added, each with the owner's words as the ledger records them.
  52 to 55 are the flow answers; 56 is P1-1 ("12"); 57 is P1-2; 58 is P1-3 ("8"), with P1-4 and P1-7 moved by
  agent decision to the persona-identity plan's questions 4 and 12; 59 to 62 are
  P1-5, P1-6, P1-8 and P1-9, all four on the owner's single answer; 63 is the carried items,
  decided by agent. Rows 30, 43, 50 and 51 gained dated glosses; no earlier row's decision cell
  was rewritten.
- Header: the family is twelve plans; what may start before ACCEPTED; the base commits and the
  two open pull requests; "proposals decision P-n" named as a third list.
- Ladder and order table: B+7 split, with dormancy and re-entry recorded as later work and no
  task invented; M1's contents and exit; MH's invariants; M3's gate naming the written plan;
  M4 with one cellular leg and M5 with the other. The paragraph under the table states the three
  answers and that the order is now acyclic.
- Family section: rows 11 and 12 added, row 7 reworded as the calling-side rule, row 10's Serves
  cell, "twelve plans", M0.6's Depends on, and the bare-tag rule under M0.7 row 5.
- Open questions 16, 17, 18, 19 and 21 marked ANSWERED with date, quote and row, the earlier
  text kept after "As it stood". The P1-4 and P1-7 halves of 19 are re-pointed to the
  persona-identity plan and stay open. 20 and 22 were not in the walk: they stay open and are
  re-pointed to the plans that carry them.
- Documentation impact: "proposals decision P-n" for M0.1, M0.3 and M0.4 with M0.2 left as
  true-up item 39; the persona plan as written; the Measured tables as the home of MR's results.
- Reasoning and the proxies table: where each cellular leg is measured; dormancy as later work.

**Confirmed:**
- Gap analysis re-run on the parts the answers changed. Dependencies between milestones: M4.7
  no longer waits on anything in M5, MH's exit no longer waits on M1's code, and M3.1's gate
  names a plan that exists; no cycle remains among the three the index check listed here. The
  two cycles between the social app and its siblings were broken earlier by lettered parts and
  are not touched by these answers.
- Nothing in this file depends on the moved work: no milestone row, proxy or task here claims
  dormancy or re-entry after the change (the proxy row says "when built").
- This file's two tasks, M0.6 and M0.7, write no code; write-sets are unchanged.
- The spec-proposals plan was read for the citation form: its entries are numbered P-1 onward,
  M0.2 edits the true-up in place, and it names this file's line as this file's to align.
- `.claude/bin/device_queue.py` was read: a tag that follows a backtick is skipped, so this
  file's one quoted mention of the tag syntax is not read as a tag.

**Not done here, by design:** the helpers plan's id for the moved cellular leg is not cited,
because that plan was assigning it while this entry was written; the order table and row 60 say
"beside M5.1". The index check is to be re-run across all twelve plans once the remaining passes
are on them (ledger, state at 16:44), and that run confirms the children against rows 56 to 63.

### Index check: cross-plan reconcile — 2026-12-22

Run by a fresh agent with no part in writing this file, after all eleven children had their
third pass. It edited this file only. This file is still the index and still not run through the
three passes. Sources: the worktree ledger's bullets "From <plan> vetting, for other plans" and
"From <plan> Pass 3", its sections "Pass 2, carried items for other plans" and "State: ALL THREE
PASSES DONE"; the Pass 3 Review Log entry of each child; each child's Status line and Open
Questions as they read on 2026-12-22. Other agents were reconciling the children at the same
time, so what is said of a child is what was read at that moment.

**Found (items that name this file):**
- Test-rig vetting: two places said the wake numbers feed test-rig M1.2b where M1.2c is meant,
  and the family row for that plan lacked its new parts.
- Identity-and-pairing vetting: the sentence under decision 6 said M3.2 "does not yet name" the
  pairing blob's register entry; M3.2a names it now.
- People vetting: this file had no line for people question 9 (BLOCKING for PP.2).
- Spec-proposals vetting: "as true-up items" in Documentation impact. Already agrees: the walk
  answers entry changed it to "proposals decision P-n".
- Test-rig Pass 3: a count of scenario events here, "if it has one", should read thirteen. This
  file has no total; row 36's "three scenario events" is the owner's answer about three
  additions and is left.
- People Pass 3: the family row exists and only its State cell was owed. The cell now carries
  the third-pass verdict; PP.4 still updates it at close-out.
- By grep of every sibling task id cited here: all exist under the id cited. Citations that
  named a whole task where one part now does the thing: M1.7 (the command is M1.7a, the
  harness's run M1.7c), M1.13 (the register row is M1.13a's), M2.1 (the dependency is M2.1b's),
  MH.8 (the dependency is MH.8a's), M3.2 (the register row is M3.2a's), M3.3 (the parts that
  write the app are M3.3a and M3.3b). "MR.Pa–MR.Pd" was short by two: MR.Pe and MR.Pf exist.
  "D1 onward per plan" does not hold for three plans.
- M0.7 rows 2 and 4 described choices as open that the children have since made: test-rig M1.2a
  copies nothing from CISS's SimClock; delivery-engine D10 is answered (a social matrix of its
  own).
- The owner's two answers of 2026-12-22 were in no Decision log row, and the family table's
  State cells still read as before the passes.

**Changed:**
- § Approach: the wake numbers feed test-rig M1.2c; the order table's M5 row names helpers
  M5.1f. The older log line that says M1.2b is glossed, not rewritten.
- Decision 6's carriers paragraph: M1.7a, M1.7c, M3.2a, and what is still uncarried, with the
  two children's question numbers.
- § The family of plans: MR.Pa to MR.Pf; the three plans whose discovery tasks are numbered
  otherwise; a paragraph on the third pass; every child's State cell gains its verdict, and a
  range of lettered parts only where a sentence here cites one (test rig, delivery engine,
  identity and pairing, real constraints).
- M0.7 rows 2, 3, 4 and 5: the carrying parts by id; D10's answer; the device-tag counts read
  again.
- Decision log: rows 64 (branch protection) and 65 (merging), each with the owner's words and
  the reading. The header cites them.
- Open questions: 15 names M3.3a and M3.3b and points at the social-app plan's full list; 20 and
  23 say where each item sits in the children now; 24 is new, one line per child with its count
  of open questions and each BLOCKING one in a sentence.
- Status line: still DRAFT; says the reconcile was done.

**Confirmed:**
- Quality gates re-checked on the changed lines. Dependencies are still acyclic: no edit adds or
  moves a dependency; M1.2c is stated as not gating MH's exit, as the test-rig plan states it,
  so MR beside MH still holds. Write-sets: this file's two tasks, M0.6 and M0.7, write no code
  and their write-sets are unchanged, so nothing exceeds three files. Nothing here depends on
  moved work: dormancy and re-entry are still claimed by no milestone, proxy or task.
- No task id was renamed or removed here; no owner answer or "Decided already" item was reworded.
  Rows 1 to 63 are as they were.
- Branch protection: this file had no open question asking whether to turn it on and no
  sentence saying a red check stops nothing, so only row 64 was needed.

**Not applied, and why:**
- The step that turns a phone's diagnostics export into a scenario still has no task (test-rig
  open question 3). Choosing its plan is a design choice; it stays in open question 20.
- The T3 runner still has no task (test-rig open question 7); it stays in open question 23.
- Where rung B+7's later half is completed (the delivery-engine plan says this file's ladder
  and order table say where): by row 59 no task is invented, so the ladder says "later work"
  and names no milestone. The two texts agree as far as the owner's answer allows.

**For the main session:** the children's branch-protection questions (test-rig 8, release-path
Q3, delivery-engine 18, helpers 12) are counted as answered in open question 24 on the strength
of row 64; their own files were not yet marked when read. The real-constraints plan still shows
six device tags inside code spans; each read as a description of the syntax, not a tag, and is
that plan's to judge.

### Spec alignment pass — 2026-12-22

Applied by a fresh agent from the worktree file `ALIGNMENT-ITEMS.md` (items AL-1 to AL-59 and
its minor rows), under the owner's instruction recorded as row 69, and from the owner's four
answers of the same day (rows 72 to 75). Every spec line cited below was opened and its words
confirmed before it was written here. No task id was renamed; the Status line is unchanged.
This file is still the index and was not run through the three passes.

- AL-1: row 70 added (the relay pass and the call grant are both reachability leases).
- AL-2: row 71 added; row 21 amended; the dormancy row of the proxies table says what is counted.
- AL-3: row 68 added (the clock rule settled, the wording verbatim); rows 8 and 21 glossed;
  the order table's M0 row; open question 2 answered; Documentation impact.
- AL-5 (row 72, the owner's "seal late, then never again"): row 15 marked superseded in its
  reading; the order table's M1 row; the delivery-techniques paragraph of Reasoning; open
  question 13 bounded; Documentation impact.
- AL-6: row 14 (two records for one position are both kept).
- AL-7: open question 3 narrowed (the retry window is a Group value). *Reversed the same day by the owner, row 76: it is the sending device's own setting.*
- AL-8: row 14. The clause "governance keeps strict order" is removed and the row says it was
  the reviewing agent's addition.
- AL-9: open question 2 (a lapsed message never leaves the history).
- AL-10: open question 12 mostly answered by P2:754 and P2:2158.
- AL-15, AL-13: row 35 glossed; open question 22 narrowed.
- AL-17 and minor row 3: row 39 glossed with Part 1 l.172-173.
- AL-18, AL-59: a paragraph under the ladder names three spec requirements with no rung and
  the child that carries each; rungs B+5 and B+6 cite §7.6.2; M0.7 gains row 7.
- AL-19: rows 16 and 17 glossed (primary carries no authority).
- AL-23, AL-27: row 32 glossed.
- AL-26: § Approach, "What this work leaves out" (no at-join token; backlog row E163).
- AL-31 and minor row 2: Reasoning, the self ring "by default"; open question 19's ring bullet.
- AL-32 (row 75): the root key is the identity and a DID is an address.
- AL-35: a paragraph after the order table; row 22 glossed.
- AL-37: row 30 glossed.
- AL-42 with AL-43 (row 74): per-person inboxes only; the outer seal first; backlog row E171.
- AL-44 (row 73): rows 11 and 20 marked superseded in part; the order table's M5 row; the
  cellular paragraph of Reasoning; the proxies table; backlog row E172.
- AL-50 and minor row 1: Problem Statement (Part 1 l.478 and l.495; P2:842).
- AL-52: the evidence paragraph; two rows of the proxies table; row 23 glossed.
- AL-53: § Approach names backlog row E170 for the vectors other than the fold vectors.
- AL-54: the evidence paragraph (`Measured` is an A.9 flag); the iOS row of the proxies table.
- AL-58: the gloss under the standing principle.
- Minor row 4: open question 8 cites TU:108.
- Beyond the list: open question 9 (a held message to a forked group) gained P2:1333, because
  its recommendation was the same question AL-11 answers for the delivery-engine plan.

Not applied, and why:
- AL-3 names the Authoring note 1 line "Not done by this pass: ... the T7 wording (item 39)".
  It is a dated record, true when written, and is left.
- AL-7 against § Approach, the scene: "retrying on a schedule its owner declares for as long
  as its owner declares" is the owner's accepted sentence (row 1) and is not edited. It now
  reads beside open question 3, where the window is a Group value. The two are shown to the
  owner in spec-proposals M0.1's walk. *Resolved the same day (row 76): the owner's sentence
  stands and the Group value is withdrawn.*
- AL-45, AL-22: no line of this file states either rule; recorded in row 69 only.

Awaiting the owner: none of the five the brief first held; each is rows 72 to 75. Still the
owner's from this pass: the three sub-questions of AL-37 (row 30's gloss), and whether history
serving defaults on for Croft's small groups (open question 12).
