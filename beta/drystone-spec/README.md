# Drystone: an open peer-to-peer protocol for local-first state synchronization

**Version:** 0.1.0 (beta maturity, draft / defensive-publication track)

**Status:** beta; Part 2 revised through 2026-08-25 (E133/E136); the A-series admission interface and the
implementation profile landed 2026-08-19. Open where the spec says so: the completeness-ahead beam, the
`[gates-release]` encodings, the BLAKE3 re-proof (Appendix B). The 2026-10 implementation true-up
(`proposed-changes-2026-10-implementation-trueup.md`) was applied to both Parts and the companions on
2026-12-22; `CHANGELOG.md` and the two per-part changelogs carry the entries. (The full p10/p11 corpus the
consolidation came from is frozen at `../../alpha/seeds/p10-p11-corpus/`.)

**License (text):** CC0 1.0 Universal (Public Domain Dedication).

**License (reference implementation):** AGPL-3.0-or-later + DCO (C13, 2026-07-09).

---

## What this is

Drystone is the protocol. This specification defines it in **two parts**, and nothing above it (no
application layer, no product surface):

```
  ┌─ Part 1 - REASONING UNDERPINNINGS ───────────────────────────┐
  │   The "why." Named design principles, each stating a          │
  │   commitment, its grounded reasoning, and the consequence     │
  │   the mechanics MUST satisfy. A reviewer reads this to         │
  │   understand why the wire looks the way it does.              │
  │                                                               │
  │   P-Local-Truth · P-Knowable-Truth · P-Peer-Equality ·        │
  │   P-Durable-Enablement - and the razor they share.            │
  ├─ Part 2 - THE CERTIFIABLE DESIGN ────────────────────────────┤
  │   The "what." Normative mechanics: data model, identity,      │
  │   rights and capabilities, transport, synchronization and     │
  │   governance-conflict resolution, security, interoperability. │
  │   This is the half an implementation is built and validated   │
  │   against; two independent implementations following it MUST  │
  │   interoperate.                                               │
  └───────────────────────────────────────────────────────────────┘
```

- **Part 1**: `part-1-reasoning-underpinnings.md`
- **Part 2**: `part-2-certifiable-design.md` (transport + MLS folded in; identity model at §5.2, open
  items and the `[gates-release]` encodings at Appendix B, external-fact confirmations at Appendix C,
  term definitions at Appendix D)
- **Conventions + decisions**: `conventions-and-decisions.md` (the synthesis conventions and the
  cross-session design decisions; includes the vocabulary discipline)
- **Large-group scaling (Part 2 §11)**: the section-length treatment of large-group scaling, dormancy,
  and re-entry, folded into `part-2-certifiable-design.md` as **§11** (cost-scales-on-the-live-set, scaled
  post-compromise security, the hot/cold split, the two-part re-entry credential, the governance chain and
  lineage-scoped bans, delivery under scale, the encryption posture at §11.9.1 (two forces, the two limits that remain at scale, and
  the exploratory public-regime variant, `Synthesis`), the
  optional public-projection cache at §11.9.2 and the experimental public-by-default regime above ~7k at
  §11.9.3, tiered performance with a buildable experiment matrix at §11.10.1, the empirical basis at
  §11.13, and the research obligation at §11.14). It builds on Part 2 §7 (Synchronization and
  governance-conflict resolution), §5, and §6. It was filed at document-pass-9 as a standalone companion
  titled "§7", then folded to §11 at document-pass-10 to resolve the collision with the existing §7; the
  byte-identical original is frozen at `../../alpha/seeds/large-group-scaling-batch11/eleven.zip`. (Former
  open thread T37, now resolved.)
- **Research prompt**: `research-prompt-operational-rates.md` (the companion Part 2 §11.14 points to: the
  standing research task to quantify the three per-group operational rates from ancillary evidence, with
  its source-tiering and anti-fabrication guardrails). Its research *output* (the centered-platform survey)
  is distilled into `../fenced/`; the raw report is preserved as a transcript.
- **Implementation profile**: `implementation-profile.md` (the conformance dial sheet Part 2 §9 points to:
  every choice the spec deliberately leaves open — doors, issuance, token lifetime, serve posture, regime
  and sealing attributes, sizing values, wire pins — such that a filled-in sheet *is* an implementation's
  compliance declaration; Croft's settled defaults are the reference profile. Engine: the
  attribute-conditioned MUST, E96/§6.4. Sizing cells gated on §11.11; wire pins on `[gates-release]`.)
- **Changelogs**: `CHANGELOG.md` (filing-side revision log, document-pass-0..10 and the dated landings
  since, newest first) plus
  `part-1-changelog.md` and `part-2-changelog.md` (the consolidation's detailed per-part content-pass logs)

**Superseded companions** are moved to **`superseded/`** and kept as provenance, marked superseded and
treated as raw transcripts would be (do not read as current). Their content is folded into the consolidated
spec: `persona-definition.md` → §5.2 + Appendix D; `open-items.md` → Appendix B + `open-threads.md`;
`bounded-contexts-and-vocabulary.md` → `conventions-and-decisions.md`; `review-handoff.md` (predates the
persona migration); the two SVGs (Part 2 no longer references them by figure number). See
`superseded/README.md`.

Each Part 2 section names the Part 1 principle(s) it `Realizes`, so the two halves are traceable
against each other: every mechanic should cash out a principle, and every principle should bind a
mechanic. A principle that binds no mechanic does not belong in Part 1; a mechanic that realizes no
principle is unexplained.

This document is **not** the narrative of how Drystone was designed and proved; that account is theme
`04` of the Croft project's discovery synthesis, which reads as a story of the design process. The spec
is the vendor-neutral artifact you build against; `04` is one project's account of why it believes the
protocol works.

**Drystone is the protocol; Croft is an ecosystem built on it.** They must not be conflated. Drystone is
intended to carry more than one ecosystem; Croft is the first, comprising (at least) a Croft-branded
application, and a Drystone-compliant cooperative hosting operator that participates as an ordinary
`principal` / `Group Role Set`. The protocol text is CC0 and names no ecosystem in its normative content. (Stewardship
of the protocol's IP and marks is intended to sit with an independent foundation, candidate name *Noria*,
pending clearance, a project decision not settled by this spec.)

## Notice of defensive publication and open implementation

This document is intended as a public, timestamped disclosure of the Drystone protocol and its
mechanisms, published deliberately as prior art. The author intends the protocol designs, methods,
message formats, and synchronization mechanisms described herein to be freely available for anyone to
implement, use, and build upon, without restriction and without royalty. The text is released under
CC0 1.0 Universal; the author waives copyright in it, makes no patent claim over the mechanisms
disclosed, and asserts no patent rights against any implementer. Nothing here grants rights under any
third party's patent; implementers are responsible for their own due diligence.

> **Sequencing (do not mint a DOI off this draft).** The defensive disclosure becomes *enabling*, and
> therefore protective as prior art, only once a skilled implementer can build the synchronization layer
> from the text alone. The §4.3 / §7.3.1 byte encodings are not yet field-by-field, and the `[gates-release]`
> encodings in Part 2 Appendix B are open. Mint the v0.1 archival DOI off the first version where those
> are closed, not off this one. (Spec-text license `CC0 1.0`; reference-code license `AGPL-3.0-or-later + DCO`, C13.)

## How to read the normative text

- Normative keywords **MUST / MUST NOT / SHOULD / SHOULD NOT / MAY** are to be read as in BCP 14
  (RFC 2119 / RFC 8174) when in all capitals.
- **Status flags** travel with each carried claim, one per claim, on a single ladder: `Verified`
  (demonstrated against real crypto or real transport), `Verified-RFC` (checked against a normative
  primary), `Modeled` (a reference model exists, not yet backed by real crypto), `Measured` (an
  empirical or benchmark measurement), `Established` (an inherited primitive or literature result),
  `Design` (specified, not yet proven), `Synthesis` (assembled across several sources),
  `Load-bearing, unearned` (leaned on, not yet earned), `[gates-release]` (a byte-level encoding that
  must be pinned before two implementations can interoperate; these gate a publication-final release),
  and `[confirm]` (rests on an external fact not yet independently verified). The single ladder both
  Parts defer to is `conventions-and-decisions.md` A.9; the legacy words `green-real` / `green-model` /
  `ENABLING` are alpha-tier only (B.6) and never appear in a live Part 1 or Part 2 sentence.
- **External facts.** For atproto and iOS facts, the source of truth is the FACTCHECK SoT; cite it, do
  not re-verify. For iroh, Part 2 §6 verifies the transport-plane claims against the iroh primaries
  directly and scopes its remaining `[confirm]` flags to the separately-versioned crates (the gossip
  crate and the address-lookup crates). This README carries no version numbers: the versions an
  implementation pins are declared on its profile sheet (`implementation-profile.md`), and a version
  named there is that implementation's, never the protocol's. Several comparative claims about other
  protocols (Matrix State Resolution, Willow, Meadowcap, Keyhive) are load-bearing for the design
  rationale and carry `[confirm]` until verified against their primary sources.

## Terminology (defined once, used consistently)

The vocabulary of record is `conventions-and-decisions.md` Part A (A.1 to A.8) and Part 2 Appendix D (the
term lattice and its invariants). The rows below are the one-line form of A.1 to A.8, so a newcomer meets
the nouns here; where a row and its source differ, the source governs. Every other term (right, capability,
client and device, Group Role Set, governance fact, meer, fork) is defined in Part 2 Appendix D.

| term | meaning | source |
|---|---|---|
| **group** / **Group** | Lowercase **group** is the social sense: a body of people who communicate and govern together. Capital-G **Group** is that same collective once it is a principal in the system: a bounded entitlement-and-governance unit that holds assets, is granted to, and forks with its history intact. | A.1 |
| **role** / **Group Role** | Lowercase **role** is the genus: delegated authority as a category, the thing a right is contrasted with. A **Group Role** is a concrete grant inside a Group (admit or remove, moderate, act for the Group, issue capabilities), granted by member consent, scoped, attenuating, and revocable. | A.2 |
| **scope** | The exposure envelope of a Group's messaging, wider than the Group: the reach of routing and metadata across the delivery fabric. A relay or a meer sits in the scope and not in the Group. Governance and entitlement facts attach to the Group; exposure and routing-reach facts attach to the scope. | A.3 |
| **principal** | The broad frame: a permission-holding entity identified by one key-lineage. Inside a Group's governance it is a role-holding entity. A meer is a principal in the broad sense and holds no Group Role, right, or weight in any Group. | A.4 |
| **the two revocation planes** | **Group-governance revocation** acts inside a Group on a Group Role or on membership, through the k-of-n threshold, and is global to the Group. **Node-local withdrawal of use** is one persona ceasing to rely on a non-Group helper; it needs no threshold and does not remove the helper from the scope. | A.5 |
| **persona** | The human layer's manifestation in the system: a principal by virtue of one root key pair, from which its devices' and clients' membership keys descend by signed credential, counted one per root key pair. Whether a persona is a distinct human is a Group's judgment, never a protocol fact. | A.6 |
| **coinages** | **Delivery Fabric** (the blind routing overlay that moves sealed messages); the **C- / D- / P-** plane prefixes (Carriage, Durability, Presence); **gap-aware history convergence** (detect a nameable gap, fill it from a self-verifying source); and the fixed **node-role cast** (relay, swarm node, meer, durable history store, push notifier, read/search helper), each holding a capability or offering a resource and no standing. | A.7 |
| **peer** | A relation, never a principal: the symmetric standing between two endpoints on the transport plane. The entity that decides, holds rights and weight, and is escalated to is a persona. | A.8 |

## Provenance of this synthesis

Part 1 is the reasoning layer the design rests on. Part 2 is matured from the proven protocol mechanics
and the governance/peer-model drafts. Verification flags travel inline; the full source-to-section
trace lives in the prior-stage rollup ledger, per the maturity discipline, not in this document.
