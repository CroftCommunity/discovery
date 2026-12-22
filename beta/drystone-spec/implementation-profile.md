# Drystone implementation profile: the dial sheet, with Croft as the reference profile

`Status: template authored 2026-08-19 (E111). The door, issuance, and finality dials are settled by`
`the S23–S26 + C2–C4 gate (green 2026-08-17, graduated into canonical Part 2 on 2026-08-19); the`
`sizing dials are gated on the §11.11 measurements and carry provisional values marked as such; the`
`wire pins are gated on the [gates-release] register. The Croft column is the reference profile —`
`the worked example a new implementer copies.`

`Trued up 2026-12-22 (application pass of proposed-changes-2026-10-implementation-trueup.md, items`
`T-C-1, T-4-1, T-4-3, T-4-4, T-6-4, T-6-5, T-6-13, T-6-14, T-6-15, T-8-2, T-9-1, T-10-1, T-10-2):`
`§3 now sets each Croft declaration beside what Croft runs, as read from the code on 2026-10-28,`
`and §2.6, §2.7, §3.1, §3.2 and §3.3 are new. A figure on this sheet is what one implementation`
`declares, never a protocol constant.`

## 1. What this sheet is, and how it works

The destination this artifact serves, in the owner's words (recorded at
`alpha/ROADMAP_TODO.md`, row E111): *"take Drystone spec 1 and 2 plus a pre-populated set of
implementation choices and hand it to someone who doesn't know shit about any of this, and they
can build a compliant thing."*

The mechanism is a **conformance profile**: one artifact enumerating every choice the
specification deliberately leaves open, such that a filled-in sheet **is** an implementation's
compliance declaration. The spec stays choice-free at the requirement layer (Part 2 §9, §10 state
the bars); all choices live here. A candidate implementation copies this sheet, fills in its own
column, and the filled sheet plus the Part 2 §9 conformance vectors *is* its claim — "we know
where we stand."

**The engine is the attribute-conditioned MUST** (adopted as Drystone normative style with E96;
Part 2 §6.4: *"prefer the attribute-conditioned MUST over SHOULD wherever a legitimate deviation
exists."*). Wherever a legitimate deviation from a default exists, the deviation is a **declared
attribute** on this sheet (visible, consented, checkable), never a SHOULD-licensed silent
exception. Consequences, in both directions: downstream spec text states properties flatly
per-attribute instead of hedging, and a reader of a filled sheet can assume every property the
declared attributes imply. SHOULD remains only for engineering advice with no conformance
content.

**Three scopes of dial**, marked on every row, because they are declared by different parties:

- **[wire]** — implementation-wide pins two implementations must share to interoperate. Declared
  once per implementation; several are `[gates-release]` (unpinned until the wire-freeze).
- **[deployment]** — operator-level choices (infrastructure present, service posture). Declared
  per deployment.
- **[charter]** — per-group governed attributes, set at genesis or under the group's own rules
  (R7), visible in the charter. The sheet records the implementation's *defaults* for these; a
  group's charter can move any of them within the spec's stated range.

**What a dial is not.** Where Part 2 states a MUST unconditionally, it does not appear here as a
choice — the sheet lists it only where a reader might mistake it for one (marked **not a dial**).
The exemplar: the merge-side finality gate is mandatory; only the serve side is dialable
(Part 2 §11.7, "The gates, layered").

## 2. The dial sheet (the template)

Each row: the dial, its scope, the options with their spec home, the spec-stated default, and
status. An implementation's declaration column is filled per §3's worked example.

### 2.1 Admission and re-entry (settled by the green gate)

| Dial | Scope | Options (spec home) | Spec default | Status |
|---|---|---|---|---|
| Serving door | [charter] | **A** open (standing check alone, or fully open) · **B** token (tree only against token + standing at head, after serve-time challenge) · **C** invite (no serving; universal invite machinery) — Part 2 §11.7 | **B** (canonical; the default membered group) | doors `Measured` (S22, S24, S25); door A's standing-check serve end-to-end untested (E112) |
| Issuance timing | [charter] + [deployment] | **at-join** (token minted at the Add-commit, held by the member from day one; no infrastructure) · **at-need-with-deposit** (requires a meer + identity-keyed mailbox) — Part 2 §11.7 | **at-join** (canonical) | at-join `Measured` (S24 models it throughout); at-need `Design`, gated on the store's third-party-deposit capability |
| Token lifetime | [charter] | **non-expiring** (standing-checked at head on every redemption) · **N-generation lapse** (lapses after N governance generations of dormancy; re-vouch to renew; never wall-clock) — Part 2 §11.7 | **non-expiring** (canonical) | non-expiring `Measured` (S24); the lapse variant `Design`, untested (E112 residual) |
| Serve posture | [charter] | **liberal-serve** (serve at the door's own check; worst bad-serve outcome is roster disclosure + refused-commit load) · **strict-serve** (tree-serving under the §7.3.8 gate; closes the stale-serve hole at the cost of stalling good-standing returners at a stale peer) — Part 2 §11.7 | **liberal-serve / strict-merge** (the default posture) | both arms `Measured` (S25 arms 3–4) |
| Merge finality | — | **not a dial.** Merging a `NewMemberCommit` is irreversible and sits under the §7.3.8 finality gate: corroborate-fresh or stall, fail closed — Part 2 §11.7 | mandatory | `Measured` (S25 arm 2, with HeadAck as freshness source, `Modeled` C3) |
| Resolution threshold | [charter] | any value ≥ 1, dialed by governed RuleChange; **no protocol floor** — a below-2 setting is a declared attribute (consented-to danger); a contested subject signs but never counts — Part 2 §7.3.2 | **2** ("no one-signature verdicts") | `Measured` (E117 P1/P4 pins; owner decisions 2026-08-21/25) |
| Readmission threshold | [charter] | any value ≥ 1 — gates the readmission DECISION that clears a ban's standing ceiling (distinct from the add dial: inviting strangers ≠ undoing a ban) — Part 2 §11.8 | **1** (easy group, easy mercy — permissive like the invite dial; "two to un-ban" is one dial away) | `Design` (dial); ceiling + fact-vs-decision asymmetry `Measured` (E117 P4) |
| Token issue/revoke weights | — | **not a dial.** Issue like adding (add threshold), revoke like removing (remove threshold); revocation naming no issuance refused loudly — Part 2 §11.7 | mandatory pairing | weights `Design`; refusal `Measured` (E117 P4); owner decision 2026-08-25 |
| Exit voice | [persona] | **silent** (author nothing; liveness machinery carries the roster consequence, standing intact) · **voiced** (self-authored departure fact, quorum-exempt, zero group authority, optional leaver-chosen metadata) — Part 2 §7.6.4 | leaver's sole choice, per exit | kind distinction + exit floor `Measured` (E117 P4); metadata extension `Design` |
| Admission fact | — | **not a dial.** Every admission deposits its admission fact; a merge that would not emit it is refused — Part 2 §10.2.2 (A8), §11.7 | mandatory | `Measured` (S24, C4) |
| Invite-lapse window | [charter] | committed-but-unredeemed invites are never-active leaves, expired by the ordinary liveness machinery; a charter wanting faster lapse applies a **shorter window to never-active leaves** — Part 2 §11.7 | ordinary liveness window | `Design`, unification untested (E112 residual) |
| Enactment (who fires the enforcing commit) | [charter] | the decision/enactment split (§7.3.6): designated actor, or **self-service** (the returner fires its own external commit), with the idempotent fallback if the designated actor is absent — Part 2 §7.3.6, §11.7 | self-service for returns | `Design` (per Part 2 §7.3.6, §7.6.7); the self-service path `Measured` (S14, S22) |

### 2.2 Regime and sealing (attribute-conditioned declarations)

| Dial | Scope | Options (spec home) | Spec default | Status |
|---|---|---|---|---|
| Confidentiality regime | [charter], **genesis-immutable** | **confidential** (content sealed; the §11.10 tiers price it at size) · **public** (§11.9.3: MLS as attestation, content on the public surface — experimental, gated on §11.11 item 7) — Part 2 §8, §11.9.3 | confidential | regime-at-genesis `Design` (Part 2 §8); no silent crossing — a regime change is a governed **successor-Group re-plant** (E109 bridge, §11.9.3/§11.10) |
| Sealing (the outer seal) | [charter] attribute with spec-stated default | **ON** for any confidentiality-regime group whose scope includes non-member carriers; **OFF** where every carrier is a member (Mode 2) or for public-regime groups with explicit public governance — Part 2 §6.4 | ON (per the condition) | mechanism `Measured` (S7/S17); attribute form `Design`, owner-ratified 2026-08-17 (E96). When in effect, the epoch rule and wrap-once rule are MUST |
| `carrier-visible` | [charter] declared deviation | a confidential-on-fabric group wanting conversation-attributable envelopes charters itself **carrier-visible** — consented, enumerated, subject-readable — Part 2 §6.4 | not declared | `Design` (E96); the deviation pattern this sheet exists for |
| Refusal verbosity (Group) | [charter] / [deployment] | **loud** (signed, corroborated rejection into Group immune memory) · **silent** (reject, no signal) · **blackhole** (tarpit) — Part 2 §8; applies at the door-B serve refusal (§11.7) | none stated; serious auto-response SHOULD require k-observer corroboration | `Design` (Part 2 §8) |
| Deployment mode | [deployment] | **Mode 1** relay + meer (internet-scale) · **Mode 2** direct P2P on a local network — Part 2 §6.11 | Mode 1 for internet deployments | `Verified` at the transport layer (§6) |

### 2.3 Sizing (gated on the §11.11 measurements — declare provisionally, revise on M1/M2)

| Dial | Scope | Options (spec home) | Spec default | Status |
|---|---|---|---|---|
| Liveness window | [charter] | the §11.6 band schedule (modest/aggressive per size band), or the recommended **dynamic policy**: drive the window from live hot-N against a target ceiling — Part 2 §11.6 | dynamic | policy `Design` (owner-ratified state model); the correct *values* are gated on §11.11 M1/M2. The §11.6 durations are a recommended schedule that a profile declares, read on each node's own clock, not protocol constants (true-up owner decision 39) |
| Hot-N comfort ceiling | [deployment] target feeding the dynamic window | provisional **~1500** (tolerable ~2500) — Part 2 §11.6 | ~1500 | `Load-bearing, unearned` — set by §11.10.1 Experiment A; do not treat as an SLA |
| Retention | [charter] governance value for a group queue; the recipient's own value for a personal inbox | **retention ≥ the liveness window** — a per-Group governance value, never a service constant — Part 2 §11.6. Where a meer holds the queue, the window is declared by the queue's owner at enrolment and enforced by the meer with no owner online: a conforming meer MUST erase at the declared window and MAY erase earlier when the owner's manifest releases an entry; the hold duration MUST be readable by the client; whether a returning member is told what aged out is the meer's **declared service level** (count and range · digests · recipient-sealed digests · nothing) — Part 2 §6.6.2 | ≥ window | the floor is the rule (`Design`); the right margin above the floor is gated on M2 (backfill vs gap); the meer clauses are true-up owner decision 27 (T-6-13), settled 2026-11-29 |
| PCS posture | [charter] policy | **strict** below hot-N 250 (forced periodic Update) · **opportunistic** at and above (heals on ban/organic) — Part 2 §11.5, §11.10 | 250 threshold; 24 h strict cadence (the §11.10.1 fixed policy) | threshold placement `Design`, grounded in the RFC complexity results; cost discontinuity to be made visible at the 250 sweep point (Experiment A/C) |

### 2.4 Wire pins ([wire] — the interoperability layer)

| Pin | Current reference | Status |
|---|---|---|
| Signature | Ed25519 (RFC 8032) — Part 2 §10.4 | pinned by the spec (bar: key-as-identity, no silent downgrade) |
| Hash | **BLAKE3** committed; §4's `Verified` status currently stands on SHA-256; the re-base + conformance re-run land together at the wire-freeze — Part 2 §10.4 | `[gates-release]` |
| MLS ciphersuite + credential type | reference stack: openmls 0.8.1, bare-signature credential (the §11.10.1 baseline); final pin at wire-freeze — Part 2 §10.2, §11.10.1 | to pin; record per run until then (sz/state figures depend on it) |
| Domain-separation tag namespace | vendor-neutral `drystone-*` replaces the historical brand; the rename is signed-over and re-opens the §4 proofs, so it rides the same wire-freeze — Part 2 §1.3. Until then an implementation that still mints tags in a brand namespace registers each one on minting, so the rename is one enumerated pass (Appendix B) | `[gates-release]` (Appendix B) |
| Canonical fact encoding | the requirement is determinism: one valid byte sequence per fact on every node. The reference realization is dag-cbor; a profile declares the encoding it carries until the pin — Part 2 §4.6, §10.4 | `[gates-release]` |
| Envelope author fields | which of the three author roles of Part 2 §4.5.1 (the client, the device hosting it, the principal) the envelope carries — Part 2 §4.5.1 | a `[wire]` pin, declared per profile |
| The byte-encoding register | the consolidated `[gates-release]` list: canonical governance-fact encoding (§7.3.1), content-id pre-image (§4.2), frontier-commitment + acceptance-record (§7.5.1), closure rule (§7.5.2), checkpoint/now encodings (§7.3.3, §7.3.7), envelope layout (§6.8.5), B1 record, RBSR fingerprint (§6.8.1), and the §11.11 set: re-entry token (PSK id + issuance fact), admission fact, HeadAck, governance-position pointer, ban-ceiling event — Part 2 Appendix B, §11.11 | `[gates-release]`, all unpinned |

**The honest interop statement a filled sheet must carry:** until the `[gates-release]` register
is pinned, no implementation can claim wire interoperability — a profile declares *which pin-set
version it implements* once one exists, and until then a conformance claim is scoped to the
Part 2 §9 vectors (the §4/§5/§6 proven layer) plus this sheet's declared attributes.

### 2.5 Temperament and posture (product-defaulted; every setting safe)

Per Part 2 §7.6.9 the protocol provides a safe range and the **product** defaults these by group
archetype; they appear here so the enumeration is complete, not because an implementation must
fix them globally.

| Dial | Scope | Options (spec home) | Spec default |
|---|---|---|---|
| Conflict response | [charter] | **hold-on-conflict** (flag, suspend enactment, resolve) · **auto-fork** — Part 2 §7.6.9 | hold-on-conflict for high-cohesion archetypes |
| Fork posture | [charter] | **merge-as-routine** · **fork-as-durable** (heal capability always present) — Part 2 §7.6.9 | posture, not policy — product-defaulted |
| Horizon cadence N | [charter] | contradiction re-evaluation boundary: every epoch commit + every N facts — Part 2 §7.6.9 | temperament dial; safe at every setting |

### 2.6 Fabric and helper declarations (added by the 2026-10 true-up)

These rows declare what the helpers of a deployment do. None of them is standing in any Group: a
helper's gate, lease or record can refuse only reachability, never a Group act.

| Dial | Scope | Options (spec home) | Spec default | Status |
|---|---|---|---|---|
| Fabric admission | [deployment] | **open** · **gated**: a relay MAY gate attachment on a fabric capability bound to the attaching `EndpointId`; a gated relay remains a bypassable helper and grants nothing in any Group — Part 2 §6.5.2, §6.1.1; distinct from Group admission (§10.2.2, Appendix D) | none stated; the gate is optional | true-up owner decisions 16 and 17 (T-6-2, T-6-3) |
| Reachability leases | [deployment] | one row per lease. A lease is a node's own clock used as a private input to the mechanics of exchange; the row says who issues it, whose clock reads it, and what its lapse refuses. The fabric plane MAY compare clocks across helpers for a reachability lease, never for a Group act — Part 2 §10.3 (T7) | a profile with no lease declares none | T7 as settled 2026-12-22 (true-up owner decision 39); the lifetime bound of a persona-issued capability is such a lease (A11a, owner decision 41) |
| Local-clock uses | [wire] / [deployment] | T7 permits a node to use its own clock as a private input to the mechanics of exchange (leases, timeouts, freshness windows, retry) and requires such uses to be few, **declared on the profile**, and able to affect only whether and when a node is heard, never the authority or validity of what it says. Each use is one declared row — Part 2 §10.3 (T7) | none; an undeclared use is a non-conformance | true-up owner decision 39 |
| Relay retained record | [deployment] | **endpoint-only** (a retained entry names one endpoint, never the pair) · **pair-visible** (declared) — Part 2 §6.4 (what a relay can see) | none stated in the body; the row is the deployment's declaration | true-up owner decision 18 (T-6-4, option (b)): a profile row only, §6.4 body unchanged |
| Relay metering | [deployment] | the two mechanisms of §6.5.2: a **flat, identity-blind throughput ceiling** · a **per-sponsorship budget** that drops visibly when exhausted. A ceiling that varied by identity would sell reachability, a resource, as standing — Part 2 §6.5.2 | SHOULD meter and isolate per tenant; MUST degrade visibly | true-up owner decision 19 (T-6-5, option (b)) |
| Refusal verbosity (fabric) | [deployment] | how a gated helper answers a refused attach: **loud** (a refusal with words, every case enumerated) · **silent** — Part 2 §6.5.2 (degrade visibly), §8 | none stated | true-up owner decision 37 (T-8-2) |
| Published record | [wire] + [deployment] | the record a persona publishes about itself (Part 2 §6.9.3): the record types and their version clock, the host realization (§10.3), and the reader's fail-closed rule (a malformed record is not an absent one). Published records are not Drystone facts (§4.6) | none; a second implementation must match the declared types to resolve a persona of this one | true-up owner decision 38 (T-9-1) |
| History store realization | [deployment] | the §6.8.5 requirement, served through §6.8.1, by one or more of: the **G-hist mirror group** (`Design`/`Synthesis`) · the **PDS-repo store** (`Modeled`) · the **CISS consumer** (`Design`) — Part 2 §6.8.5 | none stated | true-up owner decision 29 (T-6-15) |

### 2.7 Version pins (declared per implementation)

The specification names mechanisms and, at most, a reference realization; it pins no library
version. An implementation lists here the versions it builds against, so a reader can tell what
a `Verified` or `Measured` result of that implementation ran on. The spec README carries no
version numbers for this reason (true-up owner decision 6, T-R-5).

## 3. The Croft reference profile (the worked example)

Croft's declarations, one per dial above. Where a value is provisional or awaiting a product
pass, the cell says so — a profile that hid that would be the silent exception this sheet
forbids. The fourth column is the same rule applied to the build: it says what Croft runs, as
read from the code, the relay configuration and the lockfiles on 2026-10-28 (true-up §6.1,
T-C-1). **match** means the build does what the row declares; **partial**, **not implemented**
and **could not check** mean what they say; a declaration that is ahead of the build stays a
declaration and is marked.

| Dial | Croft declares | Basis | What Croft runs (read 2026-10-28) |
|---|---|---|---|
| Serving door | **B — token** | the canonical default membered group (§11.7); gate-measured | **partial**: the merge-side cross-check only (`social-tree-core/src/admission.rs:125-133,173-212`); no serve-side door in the core. The transport door is enforced at the relay, which is fabric admission (§3.1), not this dial |
| Issuance timing | **at-join** | canonical; no meer dependency for return rights | **could not check**: `TokenIssuance` facts are folded (`admission.rs:215-236`); the minting site is not visible from the core |
| Token lifetime | **non-expiring**, standing-checked at head | canonical; the lapse variant stays off until tested (E112) | **match**: no expiry field in the Group token path |
| Serve posture | **liberal-serve / strict-merge** | the default layered posture (§11.7); worst bad-serve outcome is roster disclosure, never admission | **partial**: strict-merge is built (`StandingExcluded` / `StandingContested` / stall, fail closed); the serve side is absent |
| Resolution threshold | **2** | the spec default ("no one-signature verdicts"), §7.3.2 | **match**: `charter.rs:35` `resolution_threshold: 2` |
| Readmission threshold | **1** | the spec default (easy group, easy mercy), §11.8 | **match**: `charter.rs:38` `readmission_threshold: 1`; wire v4 |
| Exit voice | **leaver's choice**, per exit | §7.6.4 | **match**: `RemovalKind::Departure` against the quorum ceiling (`update.rs:185-195`) |
| Invite-lapse window | **ordinary liveness window** (no faster lapse) | the unification default; revisit if invite abuse appears | not read by the true-up |
| Enactment for returns | **self-service** (returner fires its own external commit) | the cost-on-returner setting (§11.7); measured path | not read by the true-up |
| Confidentiality regime | **confidential** at genesis for all Croft groups | Croft is a private messenger; the public regime (§11.9.3) is experimental and not offered | **match**: MLS AEAD is the only content protection |
| Sealing | **ON declared, not yet wired (E96)** (Mode-1 deployment: non-member carriers exist) | the spec condition selects ON | **not implemented in the client**: the outer seal exists only in the spike (`meer-queue/src/outer_seal.rs`, `tests/s17_nested_sealing.rs`); the epoch rule and the wrap-once rule are therefore not yet in force in the client. A croft gap (true-up §5) |
| `carrier-visible` | **not declared** | no Croft group meters its own fabric; the deviation is unneeded | **match**: nothing found |
| Refusal verbosity (Group) | **loud**, `Design`, unbuilt *(provisional — final by the Croft presentation pass, E116)* | §8's corroboration SHOULD honored; verbosity interacts with the presentation obligations | **not implemented**: the Group-level signed, corroborated rejection does not exist |
| Deployment mode | **Mode 1: relay live; meer designed, not deployed** | internet-scale deployment; the meer is a mode of Croft's storage server (the CISS custodian queue), `Design`; its two-target shape (a group queue and a personal inbox, both blind) is `Measured` in the spike at loopback | relay live at `relay.croft.ing`; **no meer** deployed or implemented (CISS has no custodian or queue code) |
| Liveness window | **dynamic policy**, hot-N target ceiling **~1500** *(provisional — `Load-bearing, unearned`)* | §11.6 recommended policy; ceiling set properly by Experiment A. The window and the ceiling are this profile's declared figures, not protocol constants | **not implemented**: no liveness, hot-N or dormancy code |
| Retention | **≥ the liveness window**, declared per queue at enrolment, and the meer MUST erase at the window; margin set on M2. **Window figure and service level: not yet declared** (no meer is deployed; both are declared when the CISS custodian queue is) | the §11.6 floor; §6.6.2 for the meer's duty; the backfill measurement prices the margin | **not implemented**: nothing in the core; CISS has no object DELETE and no retention |
| PCS posture | **strict < 250 (24 h cadence) / opportunistic ≥ 250** | the §11.10.1 fixed policy, unchanged | **not implemented**: no PCS cadence code |
| Signature | **Ed25519** | spec pin | **match**; two `ed25519-dalek` majors are co-resident in croft's lockfile (§3.2) |
| Hash | **BLAKE3 in production code** (`social-tree-core`); the §9 fold vectors have not been re-run against it — the §4 `Verified` still stands on the SHA-256 Proofs corpus; the signing slice is run (`conformance_signing.rs`) | the honest split the spec itself states (§4.1, §10.4) | BLAKE3 throughout `social-tree-core` (`model.rs:365`); the fold vectors not re-run; CISS's address of record is SHA-256 |
| Ciphersuite / credential | **openmls 0.8.1 reference stack, bare-signature credential**; recorded per run, pinned at wire-freeze | §11.10.1 baseline | **match**: `=0.8.1`, `BasicCredential`, `MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519` |
| Tag namespace | **`drystone-*` on rename**; historical brand tags stand in the proven wire constants until the re-proof, and new brand tags are still minted, each registered in croft's `WIRE-REGISTER.md` | §1.3; Appendix B | **match**: `croft/s2/gossip-topic/v1`, `croft/s2/pairing-blob/v1`, `croft/head-ack/v1` and ALPN `croft-call/0` were minted after the spec text; the register-on-mint rule is a croft follow-on |
| Canonical fact encoding | **a fixed-layout big-endian envelope** (`social-tree-core/WIRE-REGISTER.md` v2), a conforming realization until the `[gates-release]` pin; **migrates to dag-cbor at the wire-freeze** | §4.6 (the MUST is determinism; dag-cbor is the reference realization) | `model.rs:323-357` `canonical_bytes`; no cbor crate in croft's lockfile. dag-cbor is in the history-store spike and the CISS manifests |
| Envelope author fields | **`(signer-key-as-client, principal)`**; layout `social-tree-core/WIRE-REGISTER.md` v2 | §4.5.1: the spec keeps three roles; this profile carries two and derives nothing per device | `wire.rs:14-16`: `author_device(32) + author_principal(32)` + lamport. The build's `DeviceId` is the signing key, which is the spec's **client**; the rename is filed against croft |
| Wire pins | **none pinned** — no wire-interop claim; conformance claim scoped to the §9 vectors + this sheet | the honest interop statement (§2.4) | **match**: `WIRE-REGISTER.md` reads "experiment-grade, awaiting freeze". Of the §9 vectors only the signing slice has been run by the client (see Hash) |
| Conflict response | **hold-on-conflict** | Croft's archetypes are high-cohesion; product defaults per §7.6.9 | **match**: `CONTESTED` blocks admission and enactment |
| Fork posture | **merge-as-routine** presented; capability per spec | product default | **could not check**: `project/horizon.rs` exists; the defaults are unchecked |
| Horizon cadence N | **product-defaulted per archetype**; not implementation-fixed | §7.6.9 temperament dial | **could not check** (as above) |

### 3.1 Croft's fabric and helper declarations

One row per §2.6 dial. Every figure here is Croft's own and is read from Croft's deployment; none
is a protocol constant.

| Dial | Croft declares | Basis and what runs |
|---|---|---|
| Fabric admission | **gated**: the relay runs `admission = "enforce"` on `relay.croft.ing:8443` | live since 2026-08-30. The pass is bound to the attaching `EndpointId` (`croft-relay-admit/src/token.rs:186-201`, three gates); the client camps at attach, re-presents its pass across reconnects and re-mints on refusal. The relay stays bypassable: a direct dial works, and the social port runs with the relay disabled |
| Reachability lease: the minted relay pass | **a signed pass (JWT, EdDSA) minted by Croft's admit helper and checked by Croft's relay**: `iat` and `exp` are stamped on the admit helper's clock and checked on the relay's clock with 30 s leeway; mint TTL 900 s, camping-pass TTL 43,200 s | two helpers of one deployment comparing their clocks, on the fabric plane, which T7 permits for a reachability lease. Its lapse refuses attachment only; the client re-mints. It is not evidence of standing in any Group (true-up owner decisions 39 and 41; `token.rs:188-194`) |
| Reachability lease: the call grant in the published record | **an `expires` constraint (an RFC 3339 instant) in the issuer's `ing.croft.call.grant` / `ing.croft.call.policy` records** | the date is the issuer's assertion about the issuer's own grant, read by the helper acting for that issuer against the helper's own clock. Its lapse refuses a call's reachability only. Revocation is the issuer deleting or rotating that grant. It is not evidence of standing in any Group (true-up owner decisions 39 and 41; `caps.rs:339-345`) |
| Local-clock uses | **local-clock uses: to be listed by the messaging spec-proposals plan, task M0.4** | placeholder. T7's accepted text requires each use of a node's own clock to be declared on this sheet; the two leases above are declared, and the full list (which of the node's own clocks each use reads, and what it can affect) is written by that plan task. No figure is given here until then |
| Relay retained record | **endpoint-only**: one endpoint per entry, never the pair | croft-stack ADR-0006; `croft-relay-bin/src/main.rs:18-21,270-273,435-436` |
| Relay metering | **flat**: an identity-blind throughput ceiling (1 MB/s, 4 MB burst), and a per-sponsorship byte budget (an introduction is sponsored at `BudgetBytes(262144)`) that warns and drops visibly when exhausted. Both mechanisms of §6.5.2 run | croft-stack ADR-0007 ("throughput is managed, never sold"); `config.rs:100-110`; `main.rs:437-450`; pins `budget_drop.rs`, `admission_open.rs` |
| Refusal verbosity (fabric) | **loud, live** | every fabric refusal is enumerated and worded (`croft-stack/docs/ENFORCEMENT-SCENARIOS.md`); a WARN per refusal |
| Published record | **contract v2**; three record types, `ing.croft.iroh.endpoint`, `ing.croft.call.grant` and `ing.croft.call.policy`, each with its own version clock; host realization: the persona's ATProto PDS; the reader fails closed (a malformed record is not "not listed") | `connect/docs/contract.md`; the lexicons are written and **unpublished** (connect #10, E161), so a second implementation cannot yet resolve them from the namespace |
| History store realization | **none deployed** | explored: the PDS-repo store (the HIST lane spike, live against a real PDS) and the CISS consumer (planned, not built). No G-hist mirror group experiment has run |

### 3.2 Croft's version pins (read from the lockfiles, 2026-10-28)

| Component | Pin | Where |
|---|---|---|
| iroh (client) | 1.1.0 | croft `Cargo.lock` |
| iroh-relay (relay) | 1.0.3, exact | croft-stack `relay/source/Cargo.lock`; CISS is also on 1.0.3. The client and the relay interoperate in production across the minor |
| iroh-gossip | 0.101.0 | croft and croft-stack |
| openmls | 0.8.1, exact | croft `ports/keylayer-openmls/Cargo.toml` |
| redb | 2.6.3 (croft) · 4.1.0 (croft-stack, CISS) | the local store; storage is free under Part 2 §4.6, so this is listed for the split only |
| ed25519-dalek | 2.2.0, with 3.0.0 transitive | croft `Cargo.lock` |
| blake3 | 1.8.7 | croft `Cargo.lock` |
| jsonwebtoken | 11.1.0 | croft-stack (the fabric pass) |
| k256 / p256 | 0.14 (relay) · 0.13 (croft) | — |
| rustls | 0.23.45 | croft and croft-stack |
| Running | relay and admit 0.2.1, under `admission = "enforce"` | `CroftC/.claude/DEPLOYED.md`, which is the declared register, not a probe of the host |

### 3.3 Croft's realization figures (the numbers behind Part 2 §10.2 and §10.3's realization notes)

Part 2 records what the reference build learned as mechanisms and keeps the figures off its pages
(true-up owner decision 40, T-10-2, under the owner's rule of 2026-12-22 that a figure which is
Croft's own is declared here). Each row is what Croft runs or measured, as the true-up read it on
2026-10-28; none is a protocol constant, and the lease lifetimes, the metering figures and the
library versions are in §3.1 and §3.2 and are not repeated.

| Part 2 note | Croft's figure | Where |
|---|---|---|
| §10.3, the broadcast size ceiling | the gossip broadcast ceiling is **4096 bytes**; a record that fits rides inline in the frame, and a larger one is named in the frame and fetched elsewhere (the Inline / Elsewhere record form) | croft `transport-iroh/src/record.rs:11-27` |
| §10.3, a dial never lowers admission (R0) | measured: a tokenless re-attach under `enforce` was refused about 20 times and the phone was unreachable for four minutes | croft `call-core/src/dial.rs:146-168`; croft runbook §15.3 (measured), §16 (device-verified) |
| §10.3, a residual: the relay flap | at rest, one phone re-makes its relay connection every 1 to 8 minutes and the other never does; the cause is unnamed (E128 first) | croft runbook §17 |
| §10.3, version skew | the client runs iroh 1.1.0 against an iroh-relay 1.0.3 in production | §3.2 |
| §10.2, the reference library | openmls, pinned `=0.8.1` | §3.2 |
| §10.5, the local store | redb 2.6.3 in croft, 4.1.0 in CISS | §3.2 |

## 4. What this sheet does not settle (named, so the sheet cannot overclaim)

- **The sizing dials' final values** — gated on §11.11 M1 (per-commit and fan-out at hot-N
  500/1000/2000 on representative hardware) and M2 (backfill vs gap). The §11.10.1 matrix is the
  procedure; every provisional figure above is an envelope value, not an SLA
  (`[gates-release]` for any figure that becomes one).
- **The wire pins** — the `[gates-release]` register (§2.4). The sheet carries the list; pinning
  is the wire-freeze work.
- **Door A's standing-check serve, the token-lapse variant, the invite-lifecycle unification,
  post-ban ledger hygiene** — E112 residuals; the affected dials say so in their rows.
- **The public regime's dials** — §11.9.3 is experimental, gated on §11.11 item 7
  (non-member-verifiable attestation); a profile declaring the public regime is declaring an
  experiment.
- **The list of local-clock uses** — T7 requires each one declared (§2.6); §3.1 declares the two
  reachability leases and carries a placeholder for the rest, to be listed by the messaging
  spec-proposals plan, task M0.4.
- **The device fan-out model** — Part 2 §6.6.5 enumerates the models and says a profile declares
  which it uses (true-up owner decision 23); this sheet has no row for it yet, and the same plan
  task writes it.

## 5. Rider: the Croft presentation obligations (product layer, flagged E116)

Carried on this sheet per E112 so they are not lost; they are **product** work, not protocol
dials. The obligations, with their spec homes:

1. **The factual fork statement** — a fork announcement carries a factual, non-editorial
   statement of cause in the dataplane (Part 2 §7.6.6); Croft's UI must render it as such.
2. **The exposure disclosure** — the §11.8 stale-admission exposure window (everything sent
   between admission and re-exclusion) and the §7.6.12 two-phase revocation interval must be
   disclosed to the group where they occur, not smoothed over.
3. **The three response registers reachable** — mute, governance, fork (Part 2 §7.6.5) must all
   be reachable in the product, with the lightest register the path of least resistance; A7
   stands — no per-member prompt at the admission gate.
4. **Returner-side "admission voided" legibility** — when a stale admission's span is closed
   forward (§11.7 comparator placement, §11.8 re-fire), the returner sees a legible
   "admission voided" state per E108's `CONTESTED`-pattern rendering, not a silent failure.

5. **The call-ending vocabulary** — the endings a call shows are "you ended the call" and "call
   ended: closed by peer: hangup (code 0)", and both sides stay camped after either (true-up §3,
   E129; croft runbook §16; out of Part 2).
6. **The backgrounded-callee limit** — a backgrounded phone is "not callable, and the caller only
   learns it after 20 s". Part 2 §6.7.2 already says wake is an accommodation; this line is the
   floor's user-visible consequence (true-up §3; croft `TODO.md`).

Items 1 to 4 graduate to the Croft product backlog as row **E116** in `alpha/ROADMAP_TODO.md`.
