# Independent review — the async-messaging base-case plan (2026-11-29)

**Findings: 4 blockers / 18 majors / 16 minors.** Reviewed: `2026-11-29-plan-async-messaging-base-case.md`
(PLAN, DRAFT, discovery #74) at discovery `e0d4ec9`, croft `16127a6`. Reviewer: croftc-7e [7b13bc],
the session that took over `drystone-apply`; it did not author the plan. The plan stays DRAFT.

**Method.** The reviewer read the plan and the walk ledger and formed a view before opening the
authoring session's grounding companion. Six independent read-only sweeps then re-did the
triangulation, each told the files and the question and none of the reviewer's hypotheses: croft
core code (A), Android / release / devices (B), spec citations and evidence tags (C), the harness,
built and run (D), cross-plan collisions and house rules (E), UI/UX with outside research (F).
Their full reports and per-claim tables are worktree-local at
`CroftC/worktrees/drystone-apply/grounding/review-2/{A..F}-*.md`; this file carries every fact a
finding rests on, so it stands without them.

**Marks.** `[V]` the reviewer opened the cited lines and confirmed them. `[S]` reported by a sweep
with path:line, not re-opened by the reviewer. `[I]` inference, by the sweep or the reviewer.
Abbreviations: P2 = `beta/drystone-spec/part-2-certifiable-design.md`; TU = the true-up proposals
document; croft paths are relative to `croft/`.

**Severity.** Blocker: the plan would build the wrong thing or violate a standing constraint.
Major: a milestone cannot exit as written, or a decision rests on a misread of the owner or of
the evidence. Minor: wording, tag, ordering, missing cross-reference.

---

## Blockers

### B1. The client refuses a message that arrives late; the plan does not know

- **Where:** M1.3 (PLAN:328-336), M2.1 (PLAN:411-418), the whole of rung B+1.
- **Claim as written:** a held message is "delivered on the peer's return"; the outbox "keys on
  `(device, lamport)`" and that key "does not change shape" (PLAN:139-140).
- **Evidence:** the fold rejects any envelope whose lamport is not greater than the last one seen
  from that device — `if env.lamport <= last { return Err(FoldError::LamportViolation …) }`
  (`core/social-tree-core/src/update.rs:1422-1431`) `[V]`. The session logs the refusal and drops
  the envelope (`ffi/src/session.rs:837-850`) `[V]`. So Alice sends message 5 while Bob is away,
  then message 6 reaches Bob live; when message 5 is finally delivered, Bob's client refuses it
  for good. Separately, the lamport is one counter per device across all groups
  (`ports/store-redb/src/tables.rs:100-109`; `session.rs:92-95,163`) `[S]`, so within one group a
  member sees gaps that neither range reconciliation nor a `delivered` test over `(device, lamport)`
  can tell from loss.
- **Why a blocker:** store-and-forward is out-of-order delivery by definition. Built as written,
  the outbox delivers into a fold that discards what it delivers, and the spec already says
  history is order-tolerant (§11.9, P2:2354-2358), so croft is the side that is wrong.
- **Fix:** a new first task in M1, before M1.3: decide and RED-first the acceptance rule for
  dataplane messages (accept below the high-water mark when the signature verifies and the slot
  is empty; governance facts keep strict order), and decide whether the reconciliation key is
  `(group, device, lamport)` or a per-group sequence. Record the divergence in
  SPEC-DIVERGENCE-REGISTER until it lands.

### B2. Holding sealed bytes for a year does not survive MLS as croft runs it

- **Where:** M0.1 `held` = "sealed, in the owner's store" (PLAN:222-223); M1.3 `Hold` record =
  "sealed bytes" (PLAN:329-330); Problem Statement's reading of §6.6.1.
- **Evidence:**
  - croft's group config sets ciphersuite, resumption PSKs and the tree extension only
    (`ports/keylayer-openmls/src/lib.rs:50-56`) `[V]`; joins use `MlsGroupJoinConfig::default()`
    (`lib.rs:248`) `[V]`. The library defaults at the locked openmls 0.8.1 are reported as
    out-of-order tolerance 5, maximum forward distance 1000, past-epoch retention 0 `[S]`.
  - The spec makes periodic key-refreshing Updates a MUST below 250 members (P2:2140) `[V]`, with
    Croft's profile at 24 h `[S]`. P2:2160 says a long absence then costs one missed epoch per
    cadence tick and that serving the commit stream with no meer is "a mechanism no experiment has
    exercised" `[V]`.
  - Ordinary MLS commits have no carriage in croft: `invite` returns only the Welcome, the gossip
    frame has three kinds, and `open` rejects non-application messages (`session.rs:972`;
    `frame.rs:41-54`; `lib.rs:411-416`) `[S]`.
  - A replaced or restored client is a new leaf and cannot open anything sealed before it joined
    (P2:766; P2:2269) `[S]`.
  - The signed plaintext envelope is already durable and indexed by `(device, lamport)`
    (`session.rs:371`; `tables.rs:93-109`) `[S]`.
- **Why a blocker:** `Hold` would be designed around the one representation that goes stale.
  A year of daily offers of ciphertext sealed in epoch E, to a peer whose client has moved on,
  been restored, or received newer traffic first, is undeliverable; T1 would never show it if T1
  uses a stand-in seal (see H-2).
- **Fix:** a probe test before `Hold` is shaped (seal, advance the epoch and the ratchet, open
  late and out of order; record what opens). Then choose: the author's outbox holds the signed
  plaintext envelope and seals at offer time into the current epoch (recommended for the sender);
  a third party carrying for someone else necessarily holds sealed bytes and inherits the limits,
  which the spec must state. Add the commit-carriage and key-refresh question to M1 as its own
  task. Owner question Q2.

### B3. `delivered` as defined would tell the author something false

- **Where:** M0.1 (PLAN:224-226): `delivered` = "a sibling's or member's reconciliation reaching
  the `(device, lamport)` key, or a meer's accepted PUT".
- **Evidence:** a sibling is the author's own device, so a message to Bob reads delivered when
  only Alice's tablet has it. A meer's accepted PUT is custody, and owner decision 27 lets a meer
  erase at its window with binary presence only, so it can expire undelivered and unreported
  `[S]`. For seven members the definition has no quantifier (any member, the addressed member,
  all members), and the sender cannot observe reconciliations it is not party to `[S]`. It also
  contradicts the plan's own claim at PLAN:262-264 that `delivered` is carriage-agnostic, and
  owner decision 31 (no state presented without a live signal).
- **Why a blocker:** M1.3 builds the state machine, M1.7 the export, and every screen on this
  word.
- **Fix:** split the vocabulary. `delivered to <persona>` only on evidence from a client of that
  persona (its reconciliation with the author's client reaching the key, or a reply that
  references it); `on my other devices` for the ring; `held by <helper>` for custody, never
  called delivery; for a group, a per-member count ("3 of 6"), never a single flag. Owner
  question Q1.

### B4. M0.5 as written can leak the signing key and overrides a standing decision unmentioned

- **Where:** M0.5 (PLAN:249-258); Decision log row 7 (PLAN:711).
- **Evidence, secret handling:** `croft/.gitignore` does not cover `*.jks`, `*.keystore` or
  `keystore.properties` `[S]`. The task does not say where the keystore is generated, that it
  must never sit in a working tree, that no step may echo or upload it, or that the built APK's
  certificate digest is checked against a recorded value. The repo is public with no tag ruleset
  or protected environment, so anyone with push rights can run a signing job from a commit of
  their choosing `[S]`. CI cannot build an APK today (no NDK cross-compile of `libcroft_ffi.so`)
  `[S]`.
- **Evidence, the standing decision:** the triage queue records "DECIDED 2026-09-28: from CI with
  the key that signed v0.5.0 (that key stays the release key until the owner says otherwise)"
  (`alpha/plans/2026-09-14-plan-workspace-triage-queue.md:35`) `[V]`. That key is this laptop's
  Android debug keystore: the published asset is `croft-call-0.5.0-rc.2-debug.apk` and its
  certificate digest matches `~/.android/debug.keystore` `[S]`. "CI-signed v0.5.0" is written in
  six places, all wrong: `ops/JOURNAL.md:844`, `ops/RUNBOOK-two-device-call-test.md:950,980,1221`,
  `TODO.md:21`, `CroftC/.claude/CLAUDE.md:75` `[V]`. Decision 7 generates a new key without
  citing the decision it replaces.
- **Evidence, blast radius:** the workflow "builds and signs both `app` and `social` on a `v*`
  tag" (PLAN:253-254), so the dry-run tag publishes the unreleased calling build under a new
  signer ahead of the owner's v0.6.0 cut. A new signer forces an uninstall of the calling app on
  both phones `[I]`; per `TESTBED.md:48-52` that is a new endpoint id, a stale `self` record and
  an owner-assisted repair `[S]`. `deployed-versions.sh:29-33` takes the newest `^v[0-9]` tag, so
  `v0.0.0-rc.0` becomes croft's deployed row `[V]`. A `v*` trigger does not fire on
  `croft-social-v0.1.0` (PLAN:439), and `.claude/VERSIONING.md:48-56` lists croft as
  single-artifact with tag equal to manifest `[V]`.
- **Fix:** rewrite M0.5 as a checklist with refusals: keystore generated outside any repo;
  `.gitignore` rows land first; secrets set from stdin; a protected `release` environment and a
  tag ruleset; no artifact or log step touches the keystore; a certificate-digest gate; the
  social app only in this plan's workflow, on `croft-social-v*`, with VERSIONING, the DEPLOYED
  generator and CHANGELOGS updated for a second artifact; the dry run on a tag the generator
  ignores. The calling app's signer is a separate owner decision (Q3). Correct the six sentences.

---

## Majors

### M1. "Direct works on cellular" was measured through the relay
PLAN:153-156, M4.4 (PLAN:606-610), Learnings (PLAN:744-745), and the handoff's "do not re-assume
it fails". The runbook: "Both calls connected THROUGH THE RELAY first … and holepunched to direct"
(`ops/RUNBOOK-two-device-call-test.md:1060-1062`) `[V]`, on the calling transport. The social
transport is `presets::Minimal` + `RelayMode::Disabled` with no address lookup, by design
(`ports/transport-iroh/src/transport.rs:14-22,188-191`) `[V]`, and its dial card carries interface
`ip:port` only `[S]`. The owner already said this: direct "will sometimes fail without the iroh
meeting point, that's okay, we want to look at both cases" (ledger, answer 7). M4.4's first leg
tests whether a LAN address in a pairing code routes across carrier NAT (expected: no path) `[I]`;
its second leg turns on n0's discovery, a third-party service the crate excludes on purpose and
the plan never declares as a helper. **Fix:** restate the learning (holepunch needs a meeting
point; measured with ours); make M4.4 three declared legs — no helper, our relay as meeting point
only, n0 discovery — each named as a helper row on the profile.

### M2. M0.2 is not the held T7 draft, and a clock still decides standing
M0.2 (PLAN:231-236) against the draft at TU:134 `[V]`: "authoritative for its own operations"
replaces "a private input to the mechanics of exchange"; "MUST be few", "ordering" and the
fabric-lease sentence are dropped; "never asserted about another node" is added `[S]`. T7 exists
only at P2:1860 `[V]`, not in Part 1 §2.0.1 as M0.2 assumes `[S]`. Item 39 is still held, yet
M0.2 "Gates: none" and M0.1 gates on it. Separately the plan calls dormancy "local-clock
mechanics" (PLAN:695) and has a hold lapse at "the Group's liveness window" (PLAN:374-376), while
the spec makes cold a Group act on "a per-Group governance value" measured in days (P2:2158)
`[V]` and never says whose clock measures it `[S]`. **Fix:** M0.2 carries the held draft verbatim
plus the owner's sentence, gated on item 39; a new open question for whose clock measures the
liveness window (Q5).

### M3. "The self ring was already answered" rests on tags that are not earned
Decision 13 (PLAN:717), PLAN:99, 147-152, 753-755. §6.6.5's two `Verified` have no EVIDENCE-MAP
row and are recorded "unearned as tagged" (TU:279) `[V]`. §6.8.1's `Verified` at P2:822 repeats a
parenthetical that owner decision 22 retags, is not in T-6-8's list, and the map grades it
`Modeled` `[S]`. §6.6.1's `Verified` is about exactly-once dedup, not buffering and retry
(P2:724) `[V]`, and its run is a `HashSet` over tokio channels with a literal placeholder payload,
no MLS and no transport `[S]`. **Fix:** reword decision 13 and the learning to "the rule is
written; none of its tags is earned on any real stack; this plan is the first to earn them", and
add P2:822 and P2:824 to the application pass's retag list.

### M4. The tier-to-tag map is not the A.9 ladder, and several exits claim tags the rules do not grant
PLAN:110-112. A.9 keys `Verified` on "real crypto or real transport in a running reference
implementation" (`conventions-and-decisions.md:129`) `[V]`, not on device count; `Measured` is a
kind of evidence, not a rung `[S]`. No task names a fidelity rung (A/B/C) or a stand-in in its
verdict line, which `08-experiment-methodology.md` requires `[S]`. Exits that do not hold: M0
"release dry run `Verified`" (not a normative claim); M2 `Measured` for correctness claims; M3
`Verified` on an emulator (against the plan's own rule); M4 "§6.7 re-tagged" from a table that
measures a different claim; M2.3 "§6.6.5 re-earned" before a persona or device-Group exists
`[S]`. **Fix:** replace the map with A.9's own terms plus the rung per tier; every Success and
Exit line states `tag (rung, stand-ins)`.

### M5. The group of seven cannot be built from the listed tasks
No task covers: MLS commit carriage (B2); one MLS group per identity and one iroh endpoint per
group (`keylayer-openmls/src/lib.rs:64-71,596-599`; `ffi/src/link.rs:91-113`) `[S]`, where the
ladder needs a pair, a device-Group and a group of seven at once; the 4096-byte gossip ceiling
with no fetcher for larger records (`record.rs:13-27`) `[S]`; `neighbour_count` as a bare counter
with gossip's active view capped at 5, so at seven a neighbour is not the recipient and M1.4's
`offered` means less than it says `[S]`; the session hard-coding `Standing::Seated` and
`fork: None` (`ffi/src/session.rs:463,476`) `[V]`, so no fork ever reaches a screen; credential
re-registration assuming device equals principal `[S]`. No task wires the outbox through `ffi`
into `android/social` at all `[S]`. **Fix:** an explicit "structural prerequisites" task group at
the head of M1 and M2, each item RED-first.

### M6. Restart-and-recover (M2.1) fails as written
A persisted dial card is stale on restart: no bind address is set and iroh binds port 0
(`transport.rs:189-194`) `[S][I]`. Owner decision 15 already records out-of-band rendezvous as
"stale the moment addresses change" `[S]`. The task also puts mDNS "behind the same port", and
there is no transport port: "there is no transport port in social-tree-core … a deliberate
ADR-0003 deviation" (`ports/transport-iroh/Cargo.toml:5-8`) `[V]`. This is the rung the owner made
required for the first release. **Fix:** M2.1 specifies a stable port or re-announcement, says
what happens when the address changed (DHCP, hotspot), and names the floor honestly: with no
discovery and a changed address, the pair re-meets or a declared helper finds the peer.

### M7. The fault layer and the 14/21 sweep rest on things that are not there
M2.4 "a fault layer under `Transport`" (PLAN:430): no such seam (M6). An in-process layer sits
above gossip, which forwards before the application sees a frame, so it cannot make a real 4|3
partition and never fires `NeighborDown`/`NeighborUp`, the trigger M2.1's heal depends on `[S]`.
Partition is absent from M2.4's fault list although B+5 is in M2's Exit. Gossip dedups by content
hash for 90 s, so the duplicate fault must be injected on receive `[S]`. "A simulated week over
real sockets" (M2.3) has no mechanism on wall clocks. About twenty live endpoints on one host
stall swarm formation past 60 s, cause unproven (`ports/transport-iroh/src/testing.rs:5-26`) `[V]`;
M2.5's 14 and 21 processes sit on that. M2.3 is a new two-party wire protocol, not a port: the
discovery reconciler is one function holding both peers' data `[S]`. **Fix:** a transport seam
task; partition by per-peer socket filtering or separate network namespaces, stated; M2.3 scoped
as protocol design with its own probe; the endpoint stall diagnosed before M2.5.

### M8. The M3 exit names a device with no chat UI, and a ring no task forms
"The ring at three devices of one persona (two phones + the macOS shell) `Verified`"
(PLAN:556-557). `shell/apple` is calling-only; `apple/` and `web/` are empty `[S]`. The two
phones are two distinct personas in the scene, and one is borrowed. No M3 or M4 task forms a
device-Group on hardware. **Fix:** name the third client (`croft-peer`, or an emulator graded
honestly), add the ring task, or move the ring's device rung behind a desktop chat shell.

### M9. The first release shows a held message before any surface or log exists
M2.6 runs B+1 on two phones (PLAN:440-443). The held/offered/lapsed surface and tracing to logcat
are M4.1 (PLAN:593-595). Decision 6 says items 1–4 land in M1 (PLAN:164, 710), so the plan places
E128 three ways, and the workspace's standing order has E128 next for the relay flap
(`croft/TODO.md:48-52`) `[S]`. `make logcat` filters the calling app's tag and would show neither
`[S]`. **Fix:** E128 and the minimal state strings move to M2, before M2.6. See the UI/UX section.

### M10. The owner's hotspot base case has no task
The direction: "local Wi-Fi or even one phone acting as a hotspot". No runbook, TESTBED row or
plan task covers one phone as access point with no internet; `ops/JOURNAL.md:907-923` took an
earlier hotspot run off a plan `[S]`. **Fix:** a rung in M4.2, and a T2 analogue (address change
mid-conversation) since hotspot hand-off is the same failure as M6.

### M11. The plan jumps the owner-decided queue and rebuilds decided work
"Next, in order (owner-decided 2026-09-28)": session-state, then v0.6.0, then E128 and the flap.
The plan records no reorder; session-state is ACCEPTED with a worktree that is 0 commits ahead
`[V]`. M3.2/M3.3 build a chat-only pairing blob and scanner, where the one-stream plan records
"Decided (owner, 2026-09-08): one card, with either capability omittable" and makes its unbuilt
R7 "a gate on shipping the chat half" because a chat grant has no take-back
(`croft/plans/2026-09-08-plan-one-stream-calling-and-chat.md:154-177`) `[V]`. M3.4's `Binding`
("never folded", in `local.rs`) collides with E120's binding as a fold fact and ADR-0002's
connections module `[S]`. M3.1 redefines `PrincipalId` and executes true-up items 12, 13 and 42
before their plan ("identity flows from the persona") exists. **Fix:** Q4 on ordering; M3 cites
and either adopts or reopens the one-card and R7 decisions; `Binding` renamed or reconciled.

### M12. "Harness before phones" is the plan's reasoning and not its task list
PLAN:132-135. Rung by tier, from the tasks:

```
rung   T1 (M1)        T2 (M2)       T3 devices
B0     M1.1           M2.2          M2.6, M4.2
B+1    M1.3           M2.4          M2.6, M4.2, M4.5
B+2    M1.5           M2.3          M3 exit only, no task
B+3    M1.5 *         M2.4 *        M4.6       * without the invite, which arrives in M3.7
B+4    M1.5           M2.4          M4.6
B+5    M1.5           M2.4 (no partition primitive)   M4.6
B+6    M1.5           —             M4.6
B+7    M1.5           —             —
B+8    —              —             M5.2
```

B+6 goes from T1 to phones, B+7 never leaves T1, B+8 has no harness scenario, M3 has no scenario
at all, and nothing re-runs the library after M3.1 changes identity `[S]`. The ledger's decision
4 table had M5 at "T2+T3"; the plan dropped T2. **Fix:** every rung gets a T1 and a T2 task or a
stated reason; M3 re-runs the full library on signed credentials.

### M13. Where local authority meets loss and abuse, the plan is silent
Neither the spec nor the plan addresses: a stolen phone and revoking one client credential;
persona root compromise or rotation; un-binding a contact; expiry or replay of a signed invite;
a member flooding a small swarm; any bound on hold depth, store growth or per-peer rate; who is
obliged to retain history and commits for absent members and for how long (D-peer is opt-in per
member, P2:754) `[S]`. M3.5's success says "the ring converges" without saying the restored
device cannot read anything sealed before it joined. M1.6 measures outbox depth 10⁴ and sets no
limit. Each needs a task, an open question with a recommendation, or an explicit out-of-scope
line with its reason. **Recommendation:** local, owner-declared bounds (hold depth, bytes,
per-peer rate) join M1.3; revocation and rotation go to the identity plan by name; the archive's
"no old messages" limit is stated in M3.5 and on the screen.

### M14. M3.7's five paths are neither exclusive nor exhaustive
Path 1 is, in the plan's words, "a special case of path 2". Missing cases: a bound signer who is
not a member, or whose membership the newcomer cannot check; a binding made by `typed` or
`archive` provenance, where decision 9 says "bound in person" and M3.4 allows all three; a stale
or revoked binding (no revocation exists, M13); a replayed or expired invite. Signing invites
with the root keeps the root online on a phone for routine use, which the custody story in M3.5
does not weigh. The surfacing is prose inside a Probe, with no task, mock or string table.
**Fix:** restate as a decision table (signer bound? by what provenance? signer's membership
verifiable? package fresh?) with one outcome per row and an ENFORCEMENT matrix row per refusal;
the surfacing becomes a task in the UI plan.

### M15. Nothing keeps the base case exercised once helpers exist
M5's check is a re-run of M4.2 on phones (PLAN:661). There is no standing gate, and B+8 has no
T1/T2 scenario (M12), so after M5 the no-helper path is exercised only when someone picks up two
phones. Part 1 §2.4 says it "MUST stay exercised"; the spec defines no mechanism, and its floor
presence posture P-none is described as "polling a meer" (P2:776) `[S]`. M5.1's `RelayMode::Custom`
reverses a property the crate guards by construction ("nothing in src/ may construct a
relay-attaching endpoint", `ports/transport-iroh/Cargo.toml:50-54`) `[V]` without an ADR, and
needs a camping pass the social app cannot obtain (no atproto identity) `[S]`. M5.2 stands on four
unstarted items in CISS and croft-stack `[S]`. **Fix:** the all-helpers-off run of every rung is a
permanent CI gate from M1; M5 adds helper-on variants beside it, never instead.

### M16. Governance at seven: the plan's summary omits MUSTs and leans on a parked note
The follow-policy grammar M0.3 lifts is from a note whose design is parked; only the verb list is
defined and the match side is one example; `follow_canonical` is a hash where decision 33 says
"neither a hash" `[S]`. Decision 33 added one sentence, not a grammar (TU:114) `[V]`. The owner's
two example sentences are quoted in TU:114; the second has no source in the thinking note `[S]`.
The plan omits that bystanders default to both lineages and the subject MUST NOT receive "both"
(P2:1369) `[S]`, and Part 2 still tiebreaks mutual expulsion at P2:1056 against P2:1066 `[S]`.
The existing fork banner says the group "cannot accept governance until it is reconciled" and
blocks sending (`android/social/…/Rendering.kt:80-86`) `[V]`, which is the opposite of the plan's
model. Thresholds are exercised in M1/M2 before lineage exists. **Fix:** M0.3 is design work with
its own owner walk (Q6), not an application-pass item; M1.5's fork scenario asserts the bystander
and subject rules.

### M17. The harness as defined cannot support the confidence the exits claim
Detail in the harness section. In short: T1's seal is unspecified (real MLS or stand-in);
"bit-reproducible" is unreachable with real MLS; there is no invariant checker that runs under
every scenario; `chat-core` has no clock lint; the "nightly" has no trigger; "a year" is
exercised only as state-machine arithmetic.

### M18. Fidelity to the owner: six paraphrases go past the words
1. **Decision 4** (PLAN:708) is logged as decided; the ledger says "ACCEPTED (owner moved on to
   the open questions without objection; confirm at plan review)", and the review did not confirm
   it.
2. **Decision 7**, "one key for the life of the app", has no owner words behind it; the quote
   covers secret storage only.
3. **Path 5**, "never accepted": the owner's answer 4 included "or a decision to trust the invite
   however it arrives". The plan's refusal may be right (field practice supports it) but it is
   the plan's call, not the owner's.
4. **Decision 12** drops "maybe" from "maybe our first stop after all this".
5. **Decision 9** says "bound in person"; M3.4 admits typed and archive bindings.
6. **M0.5's premise**: the owner said "probably CI signed" about a release that was not; the
   plan corrected the fact and kept the instruction, without putting the correction to the owner.

Also, M0.1, M0.3 and M0.4 are new design routed into an application pass that the worktree's own
handoff bars from designing anything.

---

## Minors (batched)

1. Status header (PLAN:4-8) and Review Log Pass 0 say signing and Welcome carriage are awaited;
   rows 7 and 9 say decided. The cited grounding ledger is under gitignored `worktrees/`.
2. M1.6 sweeps N to 64; M1 Exit says 21; the proxies table says 21 is the ceiling.
3. "No declarative scenario file exists anywhere" (PLAN:313-314): `forage/scenarios/*.js` with
   `forage/conformance/run.js` is one `[V]`.
4. "The thesis harness … never built" (PLAN:69-72, 300-301): a seeded `Scenario` harness exists at
   `alpha/Proofs/lineage-groups/crates/lineage-sim/src/lib.rs:37-52` `[V]`; the same tree has a
   root-signed lineage credential on openmls 0.8.1, uncited, which bears on open question 6 `[S]`.
5. `T-6-1x` is unallocated; the series ends at T-6-15 `[V]`. T-C-1 is not one of the 46.
6. "Decision N" names two registries (the true-up's 1–46 and the plan's 1–13) with shared numbers.
7. No TODO pointer for this plan exists in any owning repo, `ROADMAP_TODO.md` or Current focus.
8. The ENFORCEMENT matrix covers calling only; the plan adds at least eight refusals `[S]`.
9. Porting the reconciler and reusing CISS's SimClock need SHARED-CODE / DECISIONS entries.
10. New dependencies (QR scanner, argon2, BIP39, mDNS, a logcat tracing layer) carry SUPPLY-CHAIN
    obligations only M3.3 mentions.
11. Device tasks: only M4.2 and M4.4 carry `[device:]` tags; none states the claim step. M4.5
    powers off the borrowed Pixel for three days. Re-sign-in step 0 does not apply to the social
    app until M5.1.
12. The plan's M4 grounding cites the calling app's lifecycle (`MainViewModel.kt:315-333`); the
    social app has no lifecycle code and its endpoint closes only in `onCleared` `[S]`.
13. The social manifest lacks `allowBackup="false"`; `ops/RELEASING.md:3` still says croft has no
    CI `[S]`.
14. The recorded cause of "a reinstall over the release wipes identity" (runbook §16) was a
    signer difference; the signers are the same, so the cause is unknown `[S]`. The release plan
    depends on in-place updates keeping data.
15. ADR-0005 is claimed by session-state in prose only; the true-up's outcome arithmetic is off
    by one `[S]`.
16. croft-chat's two real-gossip test binaries report `ok` with zero tests in a default run, a
    VERIFICATION false-green shape worth a note where the plan cites them `[S]`.

Passed on, outside this feature: ten croft `osv-scanner.toml` exceptions are reported to expire
on 2026-11-29 `[S]`.

---

## UI/UX and the two apps

**Have.** One dev screen (`android/social/…/SocialScreen.kt`), a strings file (`Rendering.kt`),
one message state — `[sending]`, from `pending` in `core/chat-core/src/project.rs:40` `[V]` — a
typed pairing panel, hex ids for people, a blocking fork banner, light theme only. A 16-line stub
PRD in discovery. The calling app has the sign-in pattern and state wording conventions. The
house rules exist and bind: DESIGN (sign-in is a pattern; "atmo provider"), MOCKS (the approved
frame is a capture of the engine, Current beside Proposed, a full path on disk), 44 px, the
accessibility doc, plain product nouns, betas off.

**Missing.** No UI plan for the messaging app anywhere; `croft/design` is empty; no chat mocks;
croft has no row in the MOCKS per-repo table `[S]`. Of 33 user-visible states and decisions the
plan implies, 11 have a task naming a surface, 5 are exposed by a task that names none, 12 have
no owner `[S]`. Unowned: delivered wording; peer last seen; hold schedule and window settings;
the follow-rule editor; a device joining the ring; catch-up progress; restart recovery; the
lapsed re-arm; binding provenance on a contact; the archive passphrase flow; helper settings and
service level; integrity check.

**Decisions the app makes for the user, and those it must ask.**

| Silent (must still be inspectable) | Must ask | Owed by |
|---|---|---|
| which path carries a message; when to retry | hold schedule and window | M1.3 → first shown M2.6 |
| sealing and re-sealing | re-arm or drop a lapsed message | M1.3 |
| which sibling to catch up from | adding a device to the ring | M3.1 |
| dedup; refusing a bad record (shown as a count, never silent) | binding a persona (the scan) | M3.3/M3.4 |
| — | accepting an invite from an unbound signer | M3.7 |
| — | which lineage to follow, or a standing rule | M1.5 core, M4.6 screen |
| — | battery posture; each helper on or off | M4.3; M5.1/M5.2 |
| — | exporting the archive; what it does not contain | M3.5 |

**What the field does, and what the principle permits** (sources in sweep F; several pages were
blocked and are marked there as search snippets only).

| Topic | Field practice | Under local authority |
|---|---|---|
| message state | ticks, with unsettled meanings (one tick is "at server" in three apps, "delivered" in another); one mesh app separates relayed / confirmed / gave up in words | words, not ticks; never "delivered" without evidence from the recipient's client; never "will retry forever" |
| verification | mutual QR scan and a request inbox for unknown senders are settled; graded warning marks are being withdrawn; key-change warnings are widely ignored | one held decision for an unbound signer; refuse unsigned; show provenance, not a grade |
| multi-device catch-up | no convention for sync progress or "last synced" in peer-to-peer apps | must be designed here |
| backup | a user-held secret, permanent loss stated plainly | same; say the archive restores authority, not old messages |
| Android background | retry floor of roughly 9–15 minutes, down to daily in standby; `dataSync` foreground services capped per day on Android 15; OEM variance large | measure (M4.3) and state the achieved schedule, not the declared one |

**Recommended.** A sibling plan in `croft/plans/`, in slices: **A**, the state inventory and the
core amendments the UI needs so it cannot lie (the B3 vocabulary, next-attempt time, last-contact
record, catch-up progress, join-pending) — owed with M0.1, before M1.3 fixes `Hold` and
`Delivered`. **B**, strings for held / offered / delivered / lapsed, the conversation screen, the
first mock, and E128 — owed before M2.6. **C**, pairing, binding, invites, archive — before M3.3.
**D**, posture, fork and follow rules, no-path, helpers — before M4.3/M4.6. The full plan is not
owed before M1 and cannot wait for M3.

---

## Grounding matrix

One row per load-bearing plan claim. The sweeps' full tables (A: croft citations; B: 50 rows;
C: every spec citation; D: 38 rows) are in `grounding/review-2/`.

| Claim | Where stated | What exists | Spec § and tag | Verdict |
|---|---|---|---|---|
| send is fire-and-forget; one state | PLAN:42-47 | `chat-core` project.rs:40 `[V]`; `Rendering.kt:63-70` `[V]` | §6.10.4, no ack, `Verified` | holds |
| empty-swarm send reports success | PLAN:46-47 | transport.rs wait_for_peer doc `[S]` | TU decision 21 | holds |
| `local.rs` is the outbox's home | PLAN:290-292 | "never folded and never sent" `[S]` | — | holds |
| outbox key `(device, lamport)` is stable | PLAN:139-140 | per-device counter across groups; fold rejects non-increasing `[V]` | §11.9 order-tolerant | **wrong** (B1) |
| held = sealed bytes | PLAN:222, 329 | openmls defaults, no commit carriage | §6.6.1 `Verified` for dedup only; P2:2140 MUST | **wrong** (B2) |
| core-purity bans clock reads in cores | PLAN:291-292 | lint in social-tree-core and call-core only; ci.yml:57,62 `[V]` | — | stale for chat-core |
| no scenario format / thesis harness unbuilt | PLAN:69-72, 313 | forage scenarios; lineage-sim `[V]` | — | wrong as worded |
| RBSR "port" from discovery | PLAN:423 | single-function model, test-only fingerprint `[S]` | §6.8.1 `Modeled` per map | understated |
| self-ring safety `Verified` | PLAN:99, 717 | no device-Group anywhere | §6.6.5, unearned as tagged (TU:279) `[V]` | **wrong** (M3) |
| swarm does not survive restart | PLAN:48-50 | S2 runbook `[S]` | §6.11.2 assumes mDNS | holds |
| persisted DialCard fixes it | PLAN:412 | port 0 on bind `[S][I]` | TU decision 15 | wrong as written (M6) |
| fault layer under `Transport` | PLAN:430 | no transport trait `[V]` | — | **wrong** (M7) |
| ~20 endpoints stall | not stated | testing.rs:5-26 `[V]` | — | omitted |
| no release workflow, no key | PLAN:66-68 | two workflows; 0 secrets `[S]` | — | holds |
| three documents disagree on v0.5.0 | PLAN:217-218 | six places `[V]`; debug-signed on this laptop `[S]` | — | understated |
| LTE holepunched direct | PLAN:153-156 | relayed first, calling transport `[V]` | — | **stale premise** (M1) |
| foreground-only, endpoint down on `onStop` | PLAN:571-573 | true of `app`; `social` has no lifecycle code `[S]` | §6.7 unearned | wrong app |
| PairingBlob v2 has no persona field | PLAN:467-469 | pairing.rs `[S]` | §4.5.1 | holds |
| macOS shell as third ring device | PLAN:556-557 | calling-only `[S]` | — | **wrong** (M8) |
| relay as a setting in social | PLAN:659-660 | guarded against by construction `[V]` | §6.5.2 | unstated reversal (M15) |
| meer designed, not deployed | PLAN:644-646 | CISS: no `queue` kind, no DELETE `[S]` | decision 27 | holds |
| dormancy is local-clock mechanics | PLAN:695 | no code | P2:2158 Group act `[V]` | **wrong** (M2) |
| follow grammar exists to lift | PLAN:199-201, 237 | parked note, verbs only `[S]` | §7.6.5 MAY, `Design` | overstated (M16) |
| T7 lives in Part 1 §2.0.1 | PLAN:235 | P2:1860 only `[V]` | — | wrong |

**Collisions and proposed ordering.** (1) Owner settles queue order and the calling app's signer
(Q3, Q4). (2) E128 lands once, early, serving both the flap run and this plan. (3) session-state
proceeds independently in the calling app; this plan stays out of `android/app` and the OAuth
states. (4) The identity plan is written before M3 starts. (5) One-stream R6/R7 are either
adopted by M3 or reopened with the owner. (6) M5 waits on the CISS meer plan and a decision on
how a social-only persona gets a camping pass.

---

## The testing harness — will it give the confidence we need?

**What was run (sweep D, rustup toolchain 1.97.1, offline).** drystone-convergence 46/46 twice;
croft-chat default features 101/101; croft `chat-core` 21/21; croft `transport-iroh` 41/41 with
loopback gossip 6/6 on three runs. Not run: croft-chat's real-gossip feature, the kill-and-restart
script and the fan-out measurement, which did not build offline; croft's full workspace run, the
condition under which the 60 s stall occurs. None of what ran is the proposed harness.

**Reuse / extend / new.** T1: new, in croft; reuses ideas (drystone-convergence's function
carriage, CISS SimClock, forage's scenario-plus-conformance pattern, lineage-sim), stated for some
and assumed for others. T2: new headless peer and orchestrator; the 2026-07 scripts are reusable
as shape only (different iroh minor). T3: the existing runbooks and device queue, extended.
iroh-gossip's own seeded simulated-time simulator is uncited prior art.

**Functionality by name.**

| # | Capability | Today | Plan task |
|---|---|---|---|
| 1 | scenario-controlled clock (T1) | absent in croft | M1.2 |
| 2 | seeded RNG, seed in every failure | partial elsewhere | M1.2, but no "seed as re-run handle" |
| 3 | faults at the transport seam | kill -9 only | M2.4, around iroh not through it; no partition |
| 4 | one scenario format across tiers | forage has the pattern | M1.1; no T1↔T2 comparison task |
| 5 | "a year" in simulated time | absent | M1.3, T1 only, arithmetic over a function carriage |
| 6 | seven-peer orchestrator, per-peer logs | absent | none (implied by M2.5) |
| 7 | device log capture (E128) | absent | M4.1, after two releases |
| 8 | diagnostics export | absent | M1.7 |
| 9 | CI regression gate | `make gate` runs tests only | M1 Exit says "in the gate"; T2 in CI unstated; "nightly" has no trigger |
| 10 | global invariant checker under every scenario | absent | none |
| 11 | interleaving exploration | specified, unbuilt | optional |
| 12 | hostile-peer events (tamper, flood, equivocate) | tamper tests in discovery | M2.3 tamper only |
| 13 | real MLS at T1 | — | unspecified |

**Variety × scale.** Variety exists only at N ≤ 7; scale (14, 21, 64; 10⁵ messages; outbox 10⁴;
365 days) only at T1 with no scenario list. No scenario for: clock skew between peers, mixed
app versions, non-daily schedules, payload classes other than the default, flapping absence,
flood or equivocation, send rate, address change. The owner's "a year of daily retries" is
exercised at T1 only, and if T1's seal is a stand-in it does not exercise the thing most likely
to break (B2).

**What a green tier would wrongly prove.**

| Exit | Tier | False belief if green but wrong |
|---|---|---|
| M1 | T1 | that held mail is deliverable after a year, when the carriage is a function and the seal may be a stand-in; that the clock ban holds, when `chat-core` is unlinted |
| M2 | T2 | that partition-and-heal works, when the fault layer never separated gossip; that the new dedup caught duplicates gossip already swallowed |
| M2.6 | T3 | that restart recovery works, when both phones kept their DHCP lease for the hour |
| M3 | T3 | `Verified` from an emulator; a ring that no task formed |
| M4 | T3 | that §6.7 is earned by a posture table measuring a different claim |
| M5 | T3 | that the base case still holds, from one manual re-run |

**Verdict.** The harness as defined can tell the owner that the outbox state machine is
internally consistent and that small groups converge over loopback gossip. It cannot yet tell
them that a held message is readable when it arrives, that a partition heals, that restart
recovery survives an address change, or that the base case keeps working after helpers land.
Smallest additions that close the gap:

1. T1 seals with real openmls; reproducibility is asserted at the logical layer and says so.
2. A global invariant checker (every held message ends delivered or lapsed, never both, never
   neither; no duplicate delivery; ring convergence; fold determinism) under every scenario.
3. The seed printed as a one-line re-run command in every failure.
4. A transport seam, with partition as a first-class fault that reaches gossip.
5. A T1-versus-T2 comparison of the same scenario's end state.
6. The clock lint extended to `chat-core`.
7. The all-helpers-off library as a permanent CI gate; a real `schedule:` for the scale sweep.
8. E128 before the first device run.
9. Address change, clock skew and mixed versions as scenario events.
10. Every verdict line carries tag, rung and stand-ins.
11. The MLS probe of B2 as the first test written.

---

## What the plan gets right that the owner should not let a later edit undo

- The standing principle as the first line of every milestone, and helpers as declared,
  removable rows on the profile.
- N as a harness parameter from M1, so the group and the self ring are not deferred.
- The harness as M1's deliverable; scenarios that double as repro cases; a phone bug becoming a
  fixture.
- Inverted-invariant checks in Success lines (M1.1, M1.5): a test that cannot fail is not
  accepted.
- `offered` is not terminal, and swarm-empty is a state the shell must show.
- The proxies table: what cannot be tested is named, with what stays unearned.
- Restart-and-recover as a required rung of the first release.
- The three living sections (Decision log, Open questions, Learnings), and recommendations
  attached to every open question.
- The two-way contract: the build teaches the spec, and the spec defines what a platform may not
  be able to do.
- Refusing unsigned invites and holding unbound ones as an explicit decision; field practice
  supports both.
- Correcting itself in the open (cellular, signing), which is how this review found the next
  layer of the same two corrections.

---

## Questions only the owner can answer

Each carries the recommendation that lets work proceed without an answer.

1. **What may the app call "delivered"?** Recommendation: only evidence from a client of the
   recipient persona; the ring and a helper's custody get their own words; groups show a count.
2. **What does the sender hold while a message waits: the sealed bytes, or its own signed message
   to be sealed when offered?** Recommendation: the sender holds its own signed message and seals
   at offer time, after a one-test probe; a third party carrying for others holds sealed bytes,
   with the limits stated in the spec.
3. **Release key.** The 2026-09-28 decision ("the key that signed v0.5.0") names this laptop's
   debug key. Recommendation: a new release key for the social app only, now; the calling app's
   signer decided separately at the v0.6.0 cut, knowing a change forces a reinstall and a new
   identity on both phones.
4. **Queue order.** Does this plan go ahead of session-state, v0.6.0 and the flap, run beside
   them, or wait? Recommendation: beside; M0 and M1 touch neither the calling app nor a device,
   and E128 is pulled forward once for both.
5. **Whose clock measures a Group's liveness window (the days after which an absent member goes
   cold)?** Recommendation: each member's own clock decides only what that member proposes; cold
   takes effect only as a Group act through the charter, so no clock decides standing.
6. **Follow rules.** Is the rule grammar designed now (M0.3) from a parked note, or does the first
   version ship three fixed choices (follow a named person, follow both, ask me)?
   Recommendation: three fixed choices now; the grammar when a real rule fails to fit.
7. **Hotspot.** Is one phone as access point, no internet, a required rung of the first release or
   of M4? Recommendation: M4, with address change as a T2 scenario from M2.
8. **Loss and abuse.** Are stolen-device revocation and root rotation in this plan or the identity
   plan? Recommendation: the identity plan, named here as out of scope with the reason; local
   bounds on hold depth, store size and per-peer rate join M1.3.
9. **The M3 ring's third device.** A desktop chat shell, a headless peer, or an emulator?
   Recommendation: the headless peer for `Measured`, and the device-verified ring waits for a
   second phone of one persona or a desktop shell.
10. **Decision 4 (rungs onto milestones and tiers)** was recorded as accepted because the walk
    moved on. Confirm or amend. Recommendation: confirm with M12's corrections.
11. **An unsigned invite.** The plan says never accepted; the owner's words allowed "a decision to
    trust the invite however it arrives". Recommendation: keep the refusal for unsigned packages;
    the explicit trust decision applies to signed invites from an unbound persona.
12. **One-stream's decisions** (one card with optional chat and calling sections; no chat grant
    until it can be revoked). Do they bind M3? Recommendation: yes to one card; reopen the
    revocation gate, since a pairing in this plan binds a persona and is not a bearer grant.
13. **M0.1, M0.3, M0.4 are new spec design.** Do they ride the application pass, or get their own
    proposals and walk? Recommendation: their own short proposals document, walked, then applied
    with the pass.

## Review Log

- **Pass 1, 2026-11-29.** Independent review written; not yet walked. Six sweeps; the reviewer
  re-opened the citations marked `[V]`.
- **Walked, 2026-11-30 and 2026-12-21.** The owner walked all four blockers, all eighteen majors,
  the minors (batched), the real-constraints experiment set, and the revised milestone order,
  one item per message. Every answer is verbatim in the worktree ledger
  (`CroftC/worktrees/drystone-apply/ROADMAP-DECISIONS.md` § Independent review walk) and in the
  plan's Decision log rows 14–40. Where the owner chose differently from this report's fix, the
  plan follows the owner: B2 (both techniques, not sender-holds-plaintext alone), B3 (the
  recipient's ring decides, with a primary-device default), M1 (two cellular legs, not three),
  M7 (the rig as its own first-class milestone, 14/21 kept), M11 (the revocation gate kept, as a
  local take-back, not reopened as Q12 recommended), M14 (a default-off setting for unsigned
  invites), M16 (a design walk, not Q6's three fixed choices), M18 (all pairing provenances
  count). Two reviewer errors are recorded in the ledger: twice an option list and the
  paragraph under it recommended different options, and the owner caught both. This report is
  left as written; its `PLAN:nnn` citations refer to the plan at `438e0c6`. The folded plan is
  the same commit series as this note. Plan stays DRAFT.
