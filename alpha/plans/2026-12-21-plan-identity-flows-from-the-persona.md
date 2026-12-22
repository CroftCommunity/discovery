# Identity flows from the persona — the design the identity work builds from

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21, the owner's Pass 1 walk
answers applied the same day, Pass 2 done 2026-12-21, and Pass 3 done 2026-12-21: confirmed
ready, with every owner question PHASE-GATED or ADVISORY and none BLOCKING. Spec alignment pass
applied 2026-12-22 (§ Review Log). Next is execution
(§ Next pass), which waited on the parent ACCEPTED (given 2026-12-22, parent decision 66). Nothing below is started. The messaging family is
twelve plans (the parent, nine children, the people plan and this one); this one was written on
2026-12-21 at the owner's direction (ledger item P1-3, answered "8": write the design plan the
spec true-up named, as its own plan, now). It is DESIGN ONLY: its tasks produce sections of one design note, each walked with
the owner. It writes no code and edits no spec text.
**Parent:** `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing
principle, the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions. Read it first.
**Serves:** the gate on parent milestone M3 (the identity-and-pairing plan's M3.1 waits on this
plan's walked draft); the ring questions of M1 (delivery-engine M1.15a and M1.5a); the people
plan's later second kind of connection (croft `plans/2026-12-21-plan-people.md`, deferred at its
PP.4); spec-proposals M0.1's primary-device fact. The primary-device question of the family
lives here (question 13), and the identity-and-pairing plan points at it.
**Waits on:** the parent plan ACCEPTED (M0.6). ANSWERED 2026-12-21 by the owner, ledger item
P1-1, verbatim: "12" (the option read: looking may start, building waits). Only the witnessed
run and the reading tasks of the real-constraints plan (phone measurements that need no probe
app) may start earlier; a design walk is not among them, so every task here, Phase 0 included,
waits.
**Standing principle (first line of every milestone):** all with local authority, REQUIRING no
central authority or processing, BUT able to leverage it when desired.
**Evidence:** this plan earns no A.9 tag. Its output is `Design` in the spec's A.9 terms until a
consuming plan builds and runs it. **Paths:** relative to this repository (discovery) unless they
start `croft:`, which is the croft repository; `TU:` is
`beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`; `P2:` is
`beta/drystone-spec/part-2-certifiable-design.md`. Sibling plans are cited by plan name and task
id, never by line. "true-up owner decision N" is an item of `TU` § Owner decisions; "plan
decision N" is a row of the parent's log; the two lists share numbers and mean different things.

## Problem Statement

The owner set a direction for identity on 2026-10-29 and 2026-11-06 and asked for it to be worked
out away from the spec: *"we need to do more work here but I don't want to pollute the spec at
this point"* (`TU:93`). The true-up named the place for that work, "a discovery plan 'identity
flows from the persona'" (`TU:123`), and said true-up owner decisions 12 and 13 "hang off this
plan". The plan was never written.

Three things follow from its absence.

1. The third milestone cannot start. The identity-and-pairing plan's first task (the persona
   root and the signed client credential) is gated on this plan's draft, and that plan carries
   seventeen open questions, of which eight (its 2 to 7, 9 and 11) are design questions with no
   design behind them: how a second device joins a persona, which key signs an invitation, what
   makes an invitation stale, what the credential type is if a bare one cannot carry the proof,
   who owns the card's format, whether a release may add devices with no way to revoke one, who
   carries the rename of `DeviceId`, and whether the restore run or the ring run comes first. A
   ninth, its question 12 (which device of a ring is the primary one), is recorded there as
   living here. Two more that its second pass added are sent here by that plan: its question 13
   (what a restore gives back inside a group; question 22 here) and its question 14 (which key
   signs the card's chat section; a cell of IF.3's table, asked with question 8).
2. Work before the third milestone is deciding identity by accident. The delivery-engine plan
   needs "a persona's own devices" (the ring) and a primary device in the first milestone, and
   the spec-proposals plan proposes a signed primary-device statement, while who signs anything
   for a persona is exactly the undecided thread.
3. The design reaches past messaging and has no single home. The mapping of an atproto account
   to the persona root is what will later let the people plan treat a follow and a pairing as
   two connections to one person, and what calling needs to relate a caller's account to a
   persona. Today croft's session is opened with one 32-byte signing key, and principal and
   device are the same bytes (`croft:ffi/src/session.rs:123-126, 137-138`). A second plan already
   owns part of this ground: phase S3 of croft `plans/2026-08-25-1-plan-product-shell-adoption.md`
   (not started) designs and builds the binding between an atproto account and a persona, and
   the code comment at `session.rs:126` names it. Who owns which half is question 21.

The name also caused confusion: several plans wrote "the identity plan" and meant the
identity-and-pairing plan. This file is the plan true-up item 42 named. The identity-and-pairing
plan is its first consumer.

## Approach

One design note, `alpha/thinking/identity-flows-from-the-persona.md`, written section by section.
Each section states what the owner has already decided, with the quote; then lays out each open
design question in plain English with the facts, the options and their consequences, and the
sibling task that waits on it. The owner is walked through the questions one per message; each
answer is quoted in the committed note and gets a row in the parent's Decision log. A section is
DRAFT until its walk ends, then WALKED. Each answer has an id (`IF-a.n`) and its own state. A
consuming task may build from an ANSWERED answer it cites by id, once the pull request that
carries the quote is merged; it does not wait for the rest of the section (§ Delivery shape).

The plan designs nothing the owner has not decided. What the record already decides is stated as
decided, with the quote and its source, and is not asked again. Where two earlier decisions
appear to pull apart, the plan shows both and asks only which stands; it does not reconcile
them.

Six design tasks: the root (IF.1); devices joining and leaving (IF.2); which key signs what
(IF.3); the ring and the primary device, and what the first milestone may use before signed
credentials exist (IF.4); external identities such as an atproto account (IF.5); and where each
answer is recorded, in the spec or outside it (IF.6). The answers are carried into the
consuming plans after each walk (IF.7a, IF.7b, IF.7c) and the plan closes (IF.8).

**Walk order: IF.4, then IF.1, IF.2, IF.3, IF.5, IF.6.** The ids keep their subject order; the
walk does not. IF.4 is walked first because it is the one section the first milestone needs, and
because the owner's walk items P1-4 (how a second device joins a persona) and P1-7 (the ring is
used by M1 and first defined in M3) were moved into this plan by the main session (ledger,
2026-12-21: "P1-4 and P1-7 move into the persona-identity plan's walk (its questions 4 and 12;
IF.4 walked first)"; decided by agent, stated to the owner, for override). P1-7 is question 12
and is the first question walked. P1-4 is question 4 and is walked in IF.2, after the root's job
is settled in IF.1.

## Reasoning

**Why its own plan.** The owner chose this on 2026-12-21 (ledger P1-3) from three options.
Folding the design into the identity-and-pairing plan (option 7) keeps one plan and one walk,
but puts a design that four plans read inside one of its consumers, in the croft repository,
though true-up item 42 calls it a discovery plan. Leaving the gate until the third milestone
approaches (option 9) costs nothing now and lets the first two milestones settle the ring and
the primary device without it. Option 8, a separate design-only plan now, matches what the
true-up named and gives the design one readable home that calling and the people plan can cite.
The owner's answer, verbatim: "8".

**Why the people plan is a consumer and not a part.** By the owner's answer to ledger item P1-2
("I think 5 and that includes 4 potentially?"), the people plan (croft
`plans/2026-12-21-plan-people.md`; tasks PP.1a, PP.1b, PP.2a, PP.2b, PP.3, PP.4) is the home of
the social graph for messaging, and the connections plan stays PARKED as the calling-side rule.
A pairing is the graph's first kind of connection; an atproto follow can become a second kind
later, and that step needs the account-to-root mapping this plan's IF.5 designs. So IF.5 feeds
the people plan and the connections plan, and owns neither's rules.

**Why design only.** Every build task already exists in a sibling (identity-and-pairing M3.1 to
M3.9; delivery-engine M1.15, M1.5, M2.7; people PP.1a, PP.1b, PP.2a, PP.2b, PP.3). What is missing is the decisions
those tasks assume. A second set of build tasks here would own the same code twice.

**Why a design note and not spec text.** True-up owner decision 13 says "§5.2 unchanged.
Direction recorded outside the spec (item 42's plan)" (`TU:94`). The spec already states the
shape this design must fit: the principal key is its own certificate authority for its clients
(`P2:194`, §4.5.1), a persona is one key-lineage (`P2:250, 252`, §5.2), a persona's devices form
a device-Group that is lineage-restricted by default (`P2:764, 768`, §6.6.5; "by default" is load-bearing, Part 1 l.435 calls even this edge "a dial, not a fixed truth"), and recovery restores parent-key
material and rotates the lineage forward to a fresh device key (`P2:1164`, §7.3.9, mechanism
pending). Whether any walked
answer should later become spec text is itself a question for the owner (IF.6), asked per
answer, not assumed.

**Why the note lives in `alpha/thinking/`.** That directory is the repository's exploratory tier
and already holds the three notes this design continues (`alpha/thinking/multi-device.md`,
`cross-platform-identity-provenance.md`, `plc-identity-resilience.md`). The site build
discovers every markdown file under it (`site/build.py:237-248`) and gates what it finds there
(V26; § Delivery shape, Gates), which `alpha/plans/` does not get. Decided by agent; see Open
Questions.

**Alternatives rejected.** (a) Answering the sibling plans' questions in place, one plan at a
time: rejected because three of them are the same question seen from different tasks (who
signs; whether the root leaves the device that made it), and separate walks would produce
answers that disagree. (b) Writing the design as a croft ADR set: rejected for now because an
ADR records a decision already made, and these are not made; IF.6 asks which answers become
ADRs. (c) Running the library probes first and designing after: kept as Phase 0 for the facts
that bound the options, not as a substitute for the walk. Each probe is ordered before the
question that needs it (IF.D2's three parts; IF.3's wait on the build half of
identity-and-pairing D1).

**Assumptions.** The walked design will be consumed before any wire format freezes (the project
is pre-1.0 and croft's plans carry no migration of a pre-M3 identity, identity-and-pairing agent
decision 2). The owner's earlier decisions stand unless the owner changes one in the walk; a
changed decision is recorded as superseding, with both quotes.

## Verified Assumptions

Checked 2026-12-21 by reading the files at discovery worktree HEAD `549411d` (origin/main
`1c3be6b`) and croft worktree HEAD `b62c14c` (origin/main `a5a154f`). Rows V5, V19, V21 and V22
and every sibling task id cited in this file were re-read the same day when the walk answers
were applied, at discovery worktree HEAD `926a0d2` and croft worktree HEAD `9053ca0` (both
origin/main unchanged; pull requests croft 39 and discovery 89 open and carrying this work).
Pass 2's vetting re-read V1 to V4, V6 to V12, V14 and V17 to V20, corrected V8 to V11, V14, V18
and V19, and added V23 to V31 (V5, V13, V15, V16, V21 and V22 stand as Pass 1 and the lens C
reviewer read them), the same day, at discovery
worktree HEAD `2e7dbea` and croft worktree HEAD `5f4a25a` (origin/main still `1c3be6b` and
`a5a154f`). Parent rows are cited by row number, not by line, because the parent's lines move
with every walk. Pass 3 re-read, the same day, at discovery worktree HEAD `0b2478b` and croft
worktree HEAD `4dd0435` (origin/main still `1c3be6b` and `a5a154f`): every quote of § Decided
already and of the three pairs against its source file; V5, V14, V19, V20, V22 and V27 by the
command or lines each names; and V28 to V30, which are now cited by task id and question
number because the sibling plans' lines moved while this pass ran (their own third passes were
being written). It added V32 to V36. Anything not listed is unverified.

| # | Fact | Evidence |
|---|---|---|
| V1 | The owner's framing of the root and the client assertion, ending "I don't want to pollute the spec at this point" | `TU:93` (true-up owner decision 12), quoted in § Decided already, item 1 |
| V2 | The root is a user-generated keypair and the one backup; the root signs each client credential; signing chosen over derivation; the atproto DID maps to the root through a did:webvh document; "DID = locator, root = standing"; §5.2 unchanged; direction recorded outside the spec | `TU:94` (decision 13) |
| V3 | Persona-issued capabilities: one issuer, one key; revocation is the issuer deleting or rotating its own grant | `TU:122` (decision 41, A11a) |
| V4 | The archive is the floor for disaster recovery, carries the root and the signed identity mappings; this plan is named; decisions 12 and 13 hang off it | `TU:123` (decision 42) |
| V5 | The rename of `DeviceId` to the spec's "client" is filed as a croft TODO | `TU:91` (decision 10). No TODO row carries it: `grep -n 'DeviceId' croft:TODO.md` returns 0 lines (run at croft worktree HEAD `9053ca0`), as the identity-and-pairing plan's open question 2 records |
| V6 | The true-up lists this plan under new work for discovery | `TU:138` |
| V7 | The published record is the owner's noun for what one persona publishes about itself | `TU:119` (decision 38) |
| V8 | The spec: the principal key is its own certificate authority for its clients; adding a client is a deliberate act the principal attests | `P2:194` (§4.5.1, second paragraph; the heading is `:190`) |
| V9 | The spec: persona, client, device defined; quorums count personae resolved by lineage, never clients | `P2:252, 260, 262` (§5.2; the heading is `:246`) |
| V10 | The spec: a persona's devices form an ordinary Group whose admission requires proof of descent from the rooting key | `P2:764, 768` (§6.6.5; the heading is `:760`) |
| V11 | The spec: losing one device is ordinary two-phase expulsion; losing all with a backup restores parent-key material and rotates the lineage forward "to a fresh device key", which "extends the lineage"; mechanism deferred | `P2:1164` (§7.3.9; the heading is `:1156`) |
| V12 | An earlier decision (2026-06-16): live path uses independent device keys bound logically; an optional seed is reserved purely as a lose-all-devices backup | `alpha/thinking/multi-device.md:165-170` |
| V13 | croft today: the leaf credential's identity bytes are the 32-byte `PrincipalId`; ciphersuite Ed25519 | `croft:ports/keylayer-openmls/src/identity.rs:1-6, 14` |
| V14 | croft today: the session is opened with one 32-byte signing key; principal and device are the same bytes, called "an S0 simplification and not the end state; S3's DID↔persona binding is what separates them". Where an install's key is created and kept is not shown by these lines and is not claimed here | `croft:ffi/src/session.rs:123-126, 127-138` |
| V15 | croft today: `PrincipalId` and `DeviceId` are each defined twice | `croft:core/social-tree-core/src/model.rs:62, 74` and `croft:core/social-tree-core/src/ports/mod.rs:20, 24` |
| V16 | croft's key-layer ADR names the custody seam and does not design it | `croft:docs/adr/0003-keylayer-port.md:110` |
| V17 | The DID to persona-key binding is a filed roadmap item: "a recorded human act … never a lookup" | `alpha/ROADMAP_TODO.md:252` (E120) |
| V18 | Parent decisions that bear on identity: the recipient's ring decides delivered, primary by default (16); a non-primary acknowledgement is its own status (17); `croft-peer` is the ring's extra device (27); M3.1 gates on this plan's draft (30); revocation, rotation and invite expiry go to this plan by name (32); an unsigned invite is refused by default with a warned setting (33); scan, typed and archive pairings all count (39) | parent `alpha/plans/2026-11-29-plan-async-messaging-base-case.md`, Decision log rows 16, 17, 27, 30, 32, 33, 39, each found by `grep -n '^\| <row> \|'`. Row 17 ends "Offered "in theory": a direction for M0.1, not a fixed design" |
| V19 | The parent, at discovery worktree HEAD `2e7dbea`, names this plan: family row 12, the order table's M3 row ("written 2026-12-21, design only; row 58"), Decision log row 58, open question 18 marked ANSWERED, and one gloss inside row 30 that says "the identity plan" in rows 30 and 32 is this plan. Its open question 19 still carries two bullets marked "OPEN, re-pointed", at questions 12 and 4 here | parent, `grep -c 'persona-identity\|identity flows'` returns 15 |
| V20 | The site build discovers every markdown file under `alpha/thinking/` and has no entry for `alpha/plans/` | `site/build.py:237-248`; `grep -n 'alpha/plans' site/build.py` returns nothing |
| V21 | No file of this name existed before this plan was drafted and the id prefix `IF.` was unused | At drafting (HEAD `549411d`): `git cat-file -e HEAD:alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md` exited 128, and `grep -rnE '\bIF\.[0-9]'` over `alpha/plans`, croft `plans`, croft `TODO.md` and `alpha/ROADMAP_TODO.md` returned 0 lines. At HEAD `926a0d2` the same `cat-file` exits 0: the file is this plan, committed as `6ee6724` |
| V22 | No design note of the planned name exists | `ls alpha/thinking \| grep -c identity-flows` returns 0 (44 files in the directory); the same at HEAD `926a0d2` |
| V23 | Decisions of 2026-07-09 on loss and recovery (labelled A2 and A12). The register says of its entries "The user walked the open gates and made these calls"; the wording is the register's, not the owner's verbatim words. Three cases: a lost device with others remaining is the two-phase ban of the lost client; all devices lost with a backup is recover, rotate the lineage forward, rejoin as the same principal; no backup is a social vouch of a new lineage. Also: the meer is always blind; recovery is a separate custodial role; the A10 rotation key folds into that custody; a recovery group and a ladder of recovery paths | `beta/DECISIONS.md:34-36, 41-72` (read in full, 186 lines); the Section 2 row for A2 (`:142`); two-phase revocation `:97-111`; carried into the spec at `P2:1162-1176` |
| V24 | Decisions A9 and A10 of 2026-07-09: a stable logical address plus a portable, self-held offline proof of prior identity, "buildable on the did:webvh SCID + pre-rotation chain + the `alsoKnownAs` ladder"; rotation-key custody pluggable with a safe default. The reasoning home has the link asserted from both ends | `beta/DECISIONS.md:76-82, 134-135`; `beta/cairn/cross-platform-identity-provenance.md:129-132, 233-251` (280 lines; the alpha note of the same name is 269 lines and does not record A9 and A10 as decided) |
| V25 | The 2026-06-20 note draws the root as a did:webvh identity itself ("ROOT = did:webvh", "Root: did:webvh on a domain you operate"), with key lineage as attestation, not derivation | `alpha/thinking/cross-platform-identity-provenance.md:48, 67, 94-103` |
| V26 | The site build gates a note under `alpha/thinking/`. Each such file is loaded as an `exploratory` page with fallbacks Part 2 then Part 1 (`site/build.py:289-294`). A bare section sign followed by a number is resolved against the note's own headings, then Part 2, then Part 1 (`site/resolver.py:255-273`); one that resolves nowhere fails the build unless its `(doc_id, ref)` pair is in `COMPANION_ALLOWLIST`, and a listed pair that stops firing fails it too (`site/build.py:91, 644-645, 672-686`). A mermaid block that does not render fails the build (`:636-640`). Section signs inside code spans are skipped (`site/resolver.py:358, 387-392`). The doubled-word gate covers Part 1 and Part 2 only (`site/build.py:77, 701-703`). The job `build + broken-ref gate` runs on pull requests to main (`.github/workflows/pages.yml:18-22, 34`). Part 2 has a heading 10.1 (`P2:1700`), so a bare numeric reference meant for another note links to Part 2 without failing | files as cited, read 2026-12-21; `python3 site/build.py --check` exists (`site/build.py:13, 743`). Pass 3 tried it and could not run it: `import markdown` fails under each `python3` on this machine (the one on PATH, `/opt/homebrew/bin/python3`, `/usr/bin/python3`), there is no virtual environment under `site/` or the repository root, and `site/node_modules` is absent; nothing was installed. Its one dependency is `markdown==3.8.1` (`site/requirements.txt`; the docstring at `site/build.py:16` still says 3.7). The rules above were confirmed by reading instead: a reference is the section sign followed by a digit (`site/resolver.py:214`, `:358`), so a sign followed by a word is never matched; a numbered heading of the note itself is registered and is tried before Part 2 (`site/resolver.py:133-170, 255-272`); the form `Part 2 §N` names the document outright (`site/resolver.py:18, 230`). Observed in output: not observed |
| V27 | A second plan owns the account-to-persona binding. croft `plans/2026-08-25-1-plan-product-shell-adoption.md`: passes complete, S3 not started (`:3-5`); phase S3, "the E120 binding fact: DID ↔ persona as a recorded human act", is "Design first, ADR before code", and its write-set is an ADR, the fact type in `core/social-tree-core`, the wire register and `docs/proposals/connect-contract-v3-group-grants.md` (`:804-830`); the owner decided there on 2026-08-26 that the ADR decides the fact shape and that the proposal lives in croft (`:840-852`). connect expects that proposal (connect `TODO.md:40-45`, read in the shared checkout, read-only). `croft:docs/adr/` holds 0001 to 0004 and 0004 is the call-transport port, so the ADR number S3's write-set names is taken; `croft:docs/proposals/` does not exist | files as cited; `ls croft:docs/adr croft:docs/proposals` |
| V28 | The identity-and-pairing plan, as it read during Pass 3 (after its own second pass): sixteen open questions (seventeen since its own third pass, which added its question 17, a rule for the archive's passphrase, that plan's own to walk; re-read 2026-12-22); "Questions 2 to 7, 9 and 11 below are the same questions as ones the persona-identity plan now asks"; its question 12 points at questions 12 and 13 here; its question 13 (what a restore gives back inside a group) says the design of its option (b) "belongs to the persona-identity plan's IF.2" and that "no question there asks this one yet"; its question 14 (which key signs the card's chat section) says "No numbered question there asks it by name. Walked there."; its question 15 names question 3 here as one of its options; its out-of-scope paragraph names four items with this plan's question numbers (5, 6, 9, 8) and says a build task an answer calls for "is added to this plan by its IF.7a, with full fields"; its Documentation Impact says of the design note "its IF.1 creates it"; M3.1a depends on IF.1 WALKED and on its open question 3 only if the D1 build finds a bound | croft `plans/2026-12-21-plan-identity-and-pairing.md`, § Open Questions (items 1 to 16), the paragraph headed "Out of scope here", § Documentation Impact, and M3.1a's Depends-on; cited by heading because another session was editing the file during this read |
| V29 | Sibling questions that name questions here as their home. People open questions 7 (question 6 here) and 8 (question 15 here) are ADVISORY there, and its 6 waits on questions 14, 16 and 17 here; that plan, which has passed its third pass, records "Decided by agent (Pass 2): no PP task waits on the persona-identity plan's questions 6, 15 or 17, or on IF.5", for the owner's override, and says the answers "arrive as later edits (IF.7a)". The social-app plan cites question 4 here in its open question 8 (the second-device screen has no builder until that question is answered); its open question 9 asks whether any milestone gains a first-run screen and does not cite question 3 here; its A0 study lists onboarding as flow 2. Helpers open question 1 asks how a social-app user is admitted by the enforcing relay, names the persona root, and says this plan "asks nothing about relay admission" | croft `plans/2026-12-21-plan-people.md` (header "Does not wait on the persona-identity plan", open questions 6 to 8, the agent decision quoted) at HEAD `4dd0435`; `plans/2026-12-21-plan-social-app.md` open questions 8 and 9; `plans/2026-12-21-plan-helpers.md` open question 1 |
| V30 | What the sibling probes are, as they read during Pass 3. Identity-and-pairing D1: its first question is "Answered, by citation": "identity bytes can carry the proof under openmls 0.8.1" (the June proof, V32); what is left is a scratch-crate build with four results (the byte length and whether openmls bounds it; a refusal at each site that seats a credential; which bytes the root's signature covers so that both the MLS leaf key and the device key are bound, "or two shapes that both work, stated as a question for the persona-identity plan's IF.3 table"; the same against openmls 0.10.0-rc.3). That plan's agent decision 22 runs the build "once the parent is ACCEPTED, without waiting for the delivery engine", before this plan's IF.3 walk. Its D5 reads AndroidX and Android Keystore documentation, asks how "to wrap a software Ed25519 key with a hardware-backed key that cannot leave the phone", and since its second pass also asks whether the root's bytes cross the FFI into Kotlin under each medium and what the loader can tell apart when a wrapped root cannot be opened; it does not ask whether a hardware-backed key can be exported. Delivery-engine D8 reads the credential resolver path "and the applied M0.1 text"; the primary-device part of M0.1 waits on question 13 here | croft `plans/2026-12-21-plan-identity-and-pairing.md`, Phase 0 (D1, D5) and agent decisions 14 and 22; `plans/2026-12-21-plan-delivery-engine.md`, D8; `alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`, open question 10 |
| V31 | The first-joined fallback of parent row 16 "was the reviewer's addition inside option (a), accepted with it" | ledger `ROADMAP-DECISIONS.md:310-323` |
| V32 | A root-signed lineage claim rode on an openmls 0.8.1 leaf on 2026-06-16. "A `LineageClaim { lineage_id, device_did, lineage_sig }` rides on the leaf, is read off another member's leaf, and verifies against the lineage root's public key from signed data alone. A claim naming a lineage it was not signed by is rejected." The check is the application's: "MLS treats the identity bytes as opaque". Not established there: whether a second member's client accepts a custom credential type through add and commit validation; a byte length; any bound; openmls 0.10. In openmls 0.8.1 the credential's content is a `VLBytes` field with no bound declared at the type; a bound applied elsewhere is not shown by those lines | `alpha/Proofs/lineage-groups/T1_LINEAGE_CREDENTIAL_FINDINGS.md` (64 lines, read in full; the "Result: GO" and "Honesty boundary" sections); `~/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/openmls-0.8.1/src/credentials/mod.rs:219-222, 232-245` |
| V33 | croft's types can already say "this device acts for that principal", and nothing uses them to put two devices under one principal. The port is `CredentialResolver::resolve(device, principal)`; its one implementation, `RegistryCredentialResolver`, is an in-memory map from a device to a set of principals, filled by `register(device, principal)`; the fold checks the pair (`author_device`, `author_principal`) of every envelope against it. Every `register` call in the session passes the same 32 bytes for both, except the one at ingest, which registers whatever pair the incoming envelope claims before the fold checks it. The registry is rebuilt at open and is not stored. So the type that carries the fact exists; what is missing is a source for the pairing other than the envelope's own claim | `croft:core/social-tree-core/src/ports/mod.rs:100-102`; `croft:core/social-tree-core/src/ports/ed25519.rs:96-140`; `croft:ports/store-redb/src/fold_derived.rs:285-290`; `croft:ffi/src/session.rs:137-144, 384-396, 716-728, 922-932` |
| V34 | What the spec's two-phase revocation section fixes, and what it does not. Fixed: phase 1, "The moment a ban fact crosses the governance threshold and folds, every honest client MUST auto-filter the revoked party"; phase 2, the revoked party loses new content "only when the enforcing commit rolls the epoch to a fresh key it does not hold"; a group "MAY at any time force an immediate epoch roll"; between the phases the party "can still decrypt new content in that window", which "UX and governance MUST state explicitly"; a client "MUST NOT present phase 1 as cryptographic exclusion". All tagged `Design`. The section is written for a ban fact in a Group. It does not say which key authors the ban of a persona's own lost client, nor whether one act covers every Group the client is in | `P2:1507-1513` (§7.6.12, three paragraphs, read in full) |
| V35 | The 2026-07-09 recovery experiments plan, read in full (670 lines). It is a plan of proofs, none run. It repeats the register's calls (V23) and adds, as "confirmed 2026-07-09 with the maintainer": for a lost device, the two-phase ban is reused, "reuse that mechanism, do not build a second one"; the Case 2 backup target "is pluggable" (a QR or printed sheet, a file export, a blind encrypted vault on the person's PDS), under three invariants (the store holds ciphertext only and never a decryptor; a target an attacker can copy must resist offline guessing; the backup is portable). It records one lean as "the user's stated instinct": recovery shares default to the person's own devices first, a social recovery group only on opt-in. Every other choice in it is headed "Proposal (for review)" and marked "the maintainer's call to accept or adjust"; those are proposals, not decisions. It has no case for a root that is stolen and not lost; its must-reject list covers a recovery fired "while the holder is in fact fine" and an impostor vouch | `alpha/plans/2026-07-09-proof-experiments-a11-and-recovery.md:233-274, 276-311, 345-366, 445-451, 487-536`; the spec carries the targets and invariants at `P2:1164, 1172` |
| V36 | Three more owner answers on record that bear on questions here and decide none of them. Parent row 8, on clocks: "a device … has to consider its own local time as authoritative for its own operations … every n I want to retry this thing, that doesn't violate the principle"; the spec's clock rule itself is "held open for discussion" (`TU:120`), and the lifetime of a persona-issued capability "waits on T7" (`TU:122`). Parent row 39: the eighteen minors were "agreed", "including M0.1/M0.4 through a walked proposals document". Parent row 46: the social app is "designed as the eventual single Croft app", and the calling app retires when the one-stream plan lands calling in it | parent Decision log rows 8, 39 and 46 (`grep -n '^\| <row> \|'`); `TU:120, 122`. Stale since 2026-12-22: the owner settled the clock rule that day (parent decision 68); `TU:120` and `TU:122` read held only until spec-proposals M0.2 writes the settled wording |

Not verified, and carried as discovery tasks: where a key can rest on Android and whether it
can be exported from there; what the did:webvh method requires; what connect's contract says
about a persona; the full text of the two identity notes beyond the lines cited in V23 to V25;
the byte length of a root-signed credential and whether anything bounds it (the build half of
identity-and-pairing D1). None is assumed below.

## Decided already (stated, not reopened)

Each is the owner's decision. Where the owner's words are on record they are quoted; where the
record holds only a register's, the true-up's or a reviewer's wording, the item says so. The
design note opens with this list and with the pairs shown side by side after it. Items 9 to 12
were added by Pass 2: they were decided on 2026-07-09 and an earlier draft of this plan asked
them again as open questions. Item 13 was added by Pass 3 from the same day's record, which
Pass 2 had not read in full. Items 14 and 15 were added by the spec alignment pass of
2026-12-22: item 14 from the spec and the true-up, item 15 from the owner's answer of that day.

1. **Identity starts with a self-signed persona root.** *"the directory binding to me seems like
   a consequence of the broader client to persona assertion, and is rooted in a persona have root
   keypair that signs the client and can be derived, in our design thinking in current croft I
   think we've under represented that and had keys in a few contexts but haven't put enough focus
   on establishing initial self signed identity, you assert you are you, then others make the
   utility decision about whether it is true, then clients can prove they are descended from that
   persona root key pair … we need to do more work here but I don't want to pollute the spec at
   this point."* (`TU:93`)
2. **The root signs each client credential; signing, not derivation.** *"signing is the better
   version, the point really is to have the one persona one vote be the backstop"* (`TU:94`).
   The same item records: the root is a user-generated keypair and the one backup; the atproto
   DID maps to the root through a did:webvh document; DID is the locator, the root is standing.
3. **The archive is the floor.** *"at a bare minimum we need a way to export … a protected
   archive that can be stored away and reimported. That's the baseline for disaster recovery …
   if that doesn't exist it needs to go high up on the list."* It carries the root and the signed
   identity mappings (`TU:123`).
4. **External identities map to the root; trust is attested by other personas.** *"identity at
   the core flows from the persona and that identity is effectively self-signed and then attested
   at the comfort level of other personas … we sort of got away from that in the experimentation
   phases and now we really need to pull it back together."* (`TU:123`)
5. **A persona's capability is revoked by its issuer.** Persona-issued: one issuer, one key;
   revocation is the issuer deleting or rotating its own grant (`TU:122`). Those are the
   true-up's words for the split the owner made; the owner's own words on that line are
   *"isn't this two things, capabilities for a group principal and capabilities for a
   persona?"*
6. **Delivered is the recipient's ring's choice, primary by default.** *"what is considered
   "delivered" for someone shoudl be their self-device-ring choice w/ a default … default is an
   advertised "primary" device receives as delivered, then any self ring device maybe as an
   optin"* (plan decision 16). First-joined when none is named: that fallback is not the
   owner's sentence; it "was the reviewer's addition inside option (a), accepted with it" when
   the owner answered "a" (ledger, review B3; V31).
7. **An unsigned invitation is refused by default, with a setting.** *"I thikn it's a by deault
   w/ an ability to turn on b like enabling install via apk on android etc I think"* (plan
   decision 33).
8. **Every pairing counts, with its provenance shown.** *"they are legit pairings all, even if
   they have additinal context"* (plan decision 39).
9. **A lost device, while others remain, is not recovery: the lost client is revoked** (the
   register's word is "ban"; the spec's is "revoked", and in Part 2 a ban covers a whole
   lineage, `P2:2022`, so this file says revoked outside quotations). Decided
   2026-07-09, labelled A2 and A12, in the register's wording (V23): "Case 1 (lose a device,
   others remain) = *not recovery* — the two-phase BAN of the lost client."
   (`beta/DECISIONS.md:49`). The spec carries it: the lost client "is revoked by ordinary
   two-phase expulsion (an immediate local ignore on the folded ban, then cryptographic
   exclusion at the epoch roll), and the persona continues through its remaining clients"
   (`P2:1164`). Two-phase revocation is a decision of the same day (`beta/DECISIONS.md:97-111`),
   and the recovery plan of that day records, as confirmed with the owner, that the lost-device
   case uses it and nothing new: "reuse that mechanism, do not build a second one"
   (`alpha/plans/2026-07-09-proof-experiments-a11-and-recovery.md:237-240`; V35).
   No later decision speaks against it. Question 5 does not ask it again.
10. **Losing everything with no backup is settled socially, and may mean a new persona.** The
    same entry (`beta/DECISIONS.md:53-55`; the register's bold removed): "Case 3 (parent key
    gone, no backup) = irreducibly social: a group quorum vouches a new lineage is persona X;
    feasibility is tiered by social closeness (close groups can, large/anonymous cannot → new
    persona)." The mechanism was sent to the recovery-anchor prototype. Question 6 does not ask
    it again.
11. **A helper that stores and forwards never holds usable keys, and recovery is a separate
    role.** The same entry (`beta/DECISIONS.md:41-44`; bold removed): "The meer is always blind
    (invariant, never holds usable keys). Recovery is a separate custodial role that holds the
    needed key material accessed only under defined conditions (conditional/break-glass, not
    standing read)." It bounds where an archive may rest (question 2) and is not asked again.
12. **Custody of the atproto rotation key is pluggable.** Decided 2026-07-09, labelled A10
    (`beta/DECISIONS.md:80-82`; bold removed): "Pluggable rotation-key custody with a safe
    default; PDS-held-as-default is an acceptable governance decision; self-controlled is the
    available sovereignty option; both persist long-term." The A2 entry adds: "The A10 rotation
    key folds into this custody" (`:46-47`). Question 14 does not ask it again. Whether the
    archive of item 3 carries that key is not said by `TU:123` and is a fact for IF.D1 to find.
    What the earlier record does say: the recovery group's key "unlocks the Case-2 backup, and
    with it the `did:plc` rotation key and the MLS re-provision material" (`P2:1168`).
13. **Where a backup may be kept is the person's choice among kinds, under three rules.** The
    same entry of 2026-07-09 (`beta/DECISIONS.md:51-53`; bold removed): "the backup lives in a
    pluggable target — QR/printed-sheet (air-gapped), a file export, or the PDS
    encrypted-blob-vault (the provider-recovery analog, blind: ciphertext-only) — unlocked by
    passphrase and/or quorum." The spec carries the three rules for whichever target holds it:
    the store holds ciphertext only and never something that can decrypt it; a target an
    attacker can copy must resist offline guessing; the backup must be portable (`P2:1172`,
    `Design`; V35). This is about where the sealed backup is kept. It does not say where the
    root rests on a phone between uses, which is question 2, and question 2 does not ask where
    a backup may be kept.
14. **A persona needs no outside account.** "Participation **MUST** be possible on a bare
    node" (Part 1 l.478); a persona is "a principal by virtue of its key pair" (`P2:252`); and
    the true-up's record of the owner's direction is that "the persona is its own self-signed
    root, not the ATProto identity; external identities are mapped to it by signed records"
    (`TU:123`). Those are the spec's and the true-up's words. Question 17 is closed by them
    and is not walked.
15. **The root key is the identity; a DID is an address.** The owner, 2026-12-22: *"root key
    is the identity, DID is an address"* (parent decision 75). True-up owner decision 13
    stands ("DID = locator, root = standing", `TU:94`). The older sentence at `P2:510`, which
    calls the identity "the DID", is to be corrected to the persona's root; the spec-proposals
    plan's M0.2 writes that as a true-up entry, and this plan edits no spec text. Point a of
    question 14 is closed by it.

**Shown side by side, not reconciled.** Three pairs of decisions on record may be one design or
two. The plan does not choose a reading. Each is put to the owner, in the question named, as
"which stands, or are these one thing", and nothing else about it is asked.

- **Pair 1 (question 1).** 2026-06-16: logical binding for the live path, "with an optional HD
  seed (b) reserved *purely* as a lose-all-devices backup" (`alpha/thinking/multi-device.md:165-170`).
  The same decision names two things: a root key that signs in the live path ("Each child
  carries a lineage-proving credential **signed by the lineage root key**", `:176-178`) and a
  seed that is "backup-only — held offline, never used in live ops" (`:180-182`).
  Beside it, 2026-10-29 and 2026-11-06: "the persona root is a user-generated keypair and the
  one backup; **the root signs each client credential**" (`TU:94`). The two agree on signing
  over derivation. Whether the root of the later decision is the signing root key of the
  earlier one, its backup-only seed, or both in one key, and so whether it is in daily use, is
  question 1.
- **Pair 2 (question 6, part a).** 2026-07-09: "Case 2 (lose all devices, backup exists) =
  recover the backup → rotate the lineage forward → rejoin as the same principal", with the
  reason given as "recovery is *rotate the lineage forward*, not reconstruct an old key — which
  is why Case 2/3 never re-materialize the "one key = the whole person" single point of
  compromise" (`beta/DECISIONS.md:50-51, 58-60`; bold removed). The spec words it as restoring
  "the backed-up parent-key material" and rotating "forward to a fresh device key"
  (`P2:1164`). Beside it, the later record: the root is "the one backup" (`TU:94`) and "the
  archive carries the root and the signed identity mappings" (`TU:123`).
- **Pair 3 (question 14).** 2026-06-20 and 2026-07-09: the root is drawn as a did:webvh identity
  itself ("ROOT = did:webvh", "Root: did:webvh on a domain you operate",
  `alpha/thinking/cross-platform-identity-provenance.md:48, 67`), and decision A9 gives it a
  "Stable logical URI (mutable content, committed-resolvable), plus a portable, self-held
  offline proof-of-prior-identity" that is "buildable on the did:webvh SCID + pre-rotation chain + the `alsoKnownAs` ladder"
  (`beta/DECISIONS.md:76-79`; bold removed), with the link asserted from both ends: "a verifier
  confirms the claim is asserted from both ends before trusting it"
  (`beta/cairn/cross-platform-identity-provenance.md:129-132`). Beside it, the later record:
  "the ATProto DID maps to the root through a did:webvh document; DID = locator, root =
  standing" (`TU:94`), and "the persona is its own self-signed root, not the ATProto identity;
  external identities are mapped to it by signed records" (`TU:123`). A third record reads the
  other way, and no pass of this plan had put it beside them: "Identity is **flat, permanent,
  cryptographic**, the DID and the rights-floor beneath it" (`P2:510`). The owner ruled on
  2026-12-22 (item 15): the root key is the identity and a DID is an address. So point a of
  question 14 is no longer asked; point b (asserted from both ends, or by the root's record
  alone) still is.

## Documentation Impact

Reverse search run 2026-12-21: `identity flows from the persona` — 4 lines in the parent, 5 in the
identity-and-pairing plan, 2 in the spec-proposals plan, 3 in `TU` (among them `:123`, `:138`), 0 in croft
outside `plans/` (`grep -c` per file). `the identity plan` — used for this plan in the parent's rows 30 and 32.
Those counts are Pass 1's. Pass 2 added two searches: `product-shell` and `E137` in this file
(0 lines before this pass, though that plan's phase S3 owns part of IF.5's ground, V27); and
`IF-` followed by a digit, the answer-id form, over the eight croft plans of the family, the
connections plan and the spec-proposals plan (0 lines in each, so every check below that greps
for an answer id can fail today). Pass 3 re-ran the answer-id search at discovery HEAD
`0b2478b` and croft HEAD `4dd0435`, over ten files (the nine consumer files IF.7 names and the
parent): `grep -c 'IF-[0-9]'` returns 0 in each. `alpha/README.md` draws a partial tree of
`alpha/thinking/` (16 of its 44 notes); no entry is owed there for a new note, and none is
added.

- `alpha/thinking/identity-flows-from-the-persona.md` — NEW. Created by IF.4, which is walked
  first; one section added by each of IF.4, IF.1a, IF.2, IF.3, IF.5a and IF.6.
- `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (parent) — already names this plan
  (V19); nothing is owed there before the walk. Each walk adds Decision log rows, by the task
  that walks. The two bullets of its open question 19 marked "OPEN, re-pointed" are closed by
  the task that answers them: IF.4 (question 12) and IF.2 (question 4).
- `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` — `TU:123` and `TU:138`
  name this plan as future work. A pointer line is added by IF.8 (close-out) only, and only if
  the owner's IF.6 answer allows a note there; the true-up is otherwise not edited by this plan.
- `alpha/ROADMAP_TODO.md` row E120 — gains a pointer to section 5, by IF.5b. The row's own
  "Retire by" names the product-shell plan's binding-fact design; what the pointer says about
  that depends on question 21.
- croft `plans/2026-12-21-plan-identity-and-pairing.md`, `plans/2026-12-21-plan-delivery-engine.md`,
  `plans/2026-12-21-plan-people.md` — open questions closed and gates re-pointed, by IF.7a. The
  pointers from those plans to this file (which question here is which question there) were
  made by the main session's apply step of 2026-12-21, and are not IF.7's work.
- `alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`, croft
  `plans/2026-10-07-plan-connections-core.md`, croft `TODO.md` — by IF.7b.
- croft `plans/2026-12-21-plan-social-app.md` (pointers for questions 3 and 15, which it does
  not cite today, V29), `plans/2026-12-21-plan-helpers.md` (its open question 1, from IF.3's
  capability row), `plans/2026-08-25-1-plan-product-shell-adoption.md` (phase S3, only as the
  owner's answer to question 21 directs) — by IF.7c.
- connect `TODO.md` (the pointer note that expects a croft S3 proposal) — NOT edited by this
  plan. The product-shell plan records the owner's decision that no commit of that work lands in
  connect and that the owner carries the proposal there (V27). If question 21's answer changes
  what connect should expect, IF.5a says so to the owner in the walk and files nothing in
  connect.
- `alpha/thinking/multi-device.md` — a one-line pointer at the 2026-06-16 decision to section 1
  of the design note, by IF.1b, so the older decision is read with the newer one.
- No file is renamed or removed.

## Delivery shape

- **Repository and branch.** discovery, in the worktree of whichever feature runs the walk; the
  drafting of this plan is on `claude/drystone-apply` (pull request 89). The walk itself gets its
  own worktree, `worktrees/persona-identity/discovery`, branch `claude/persona-identity`.
- **Pull requests.** One per walked section (IF.4, IF.1a, IF.2, IF.3, IF.5a, IF.6), each
  carrying the note's section, the parent's new rows and this plan's Execution Log line; merge
  commits; push and open without asking, merge once checks are green (parent decision 65, owner 2026-12-22). A section never merges half-walked
  except marked DRAFT with a state per question (OPEN, ANSWERED, DEFERRED). IF.7 runs once per
  merged section, or per answered question when a walk pauses: one croft pull request for the
  IF.7a and IF.7c files that the run touches, and one croft and one discovery pull request for
  IF.7b's. IF.1b and IF.5b are one small discovery pull request each. An Execution Log line for
  a croft-only run is written in this plan's next discovery pull request.
- **What a consumer waits on.** An answer, not a section. A consuming task may build when the
  answer it cites by id (`IF-a.n`) is ANSWERED in the note on discovery's main. A sibling gate
  that reads "IF.4 walked (its question 12)" is met by that question's answer; a gate that
  names a whole section is met when every question of the section is ANSWERED or DEFERRED by
  the owner (or, for question 10 alone, NOT ASKED on the D1 build's result). Decided by agent (agent decision 10).
- **Gates.** discovery's CI: `build + broken-ref gate`, `test + clippy` per experiment,
  `security`. The site build does not read `alpha/plans/`, so its green says nothing about this
  file. It does gate the design note (V26), and the job runs on every pull request to main:
  1. A bare section sign followed by a number is resolved against the note's own headings,
     then Part 2, then Part 1. One that resolves nowhere fails the build. One meant for another
     note (for example the 10.1 of `multi-device.md`) links to Part 2's heading of that number
     and does not fail, which is worse.
  2. A mermaid block that does not render fails the build.
  3. Section signs inside code spans are skipped, and a section sign followed by a word is not
     a reference.
  So the note writes a Part 1 or Part 2 section as a bare sign and number only when it means
  the spec, and writes every other section reference in words or in a code span. One more
  rule follows from rule 1: the note's own six section headings are numbered 1 to 6 and it has
  no heading with a dotted number, so a bare sign with a whole number 1 to 6 would link to the
  note itself. A whole chapter of the spec is therefore written `Part 2 §N` or `Part 1 §N`,
  the form that names the document (V26), and a dotted reference such as the spec's 7.3.9
  stays bare. No entry is
  added to `COMPANION_ALLOWLIST` for the note. Each section's task runs
  `python3 site/build.py --check` before opening its pull request (read-only; it writes
  nothing); the pull request's `build + broken-ref gate` job is the run that binds. The local
  run needs `markdown==3.8.1` (`site/requirements.txt`), and the pinned mermaid tool under
  `site/node_modules` if the note carries a diagram; neither is on this machine today (V26).
  The task installs them as `site/README.md:109-110` says (`pip install -r
  site/requirements.txt`, in a virtual environment outside the repository; `npm ci --prefix
  site` only if there is a diagram), or, if it cannot, says so in the pull request's
  description in those words and does not claim a local run; it never reports the check as
  passed without its output. The gate
  does not check the note's content: the checks that bind that are the hand-run wiring checks
  in each task, and the consuming plans' own gates on an answer.
- **The owner's words.** The walk ledger beside the worktree's `FEATURE.md` is working state and
  is untracked. Every answer is quoted in the committed note; that is the record.
- **Calendar.** Each section needs the owner's time for a walk. Nothing else.
- **Rollback.** A merged answer is never reverted and its quote is never edited: the committed
  note is the only tracked copy of the owner's words (the ledger is untracked, and IF.8 removes
  the walk's worktree). An answer is changed by a new walked item that supersedes the old one by
  id, with both quotes kept. A pull request not yet merged may be closed.
- **When an answer is superseded, or a probe result arrives late.** One rule for every section:
  the superseding item is added to the note with its own id; IF.7 is re-run for every consumer
  the old answer's question names in its "gates" line (found by `grep -n '<old id>'` over the
  consumer files); a consumer that has already built from the old answer gets a row naming
  both ids, written by that IF.7 run. For a croft consumer the row goes in croft `TODO.md`,
  and it is written by the IF.7b part of the run, whose write-set already holds that file, so
  IF.7a and IF.7c stay at three files each. For the one discovery consumer (the
  spec-proposals plan) the row is a line in that plan's own open questions, which IF.7b
  already writes. If a superseding answer
  would change a locked row (a parent decision, or a true-up owner decision), that is said to
  the owner in the same walk, as IF.4's Risks already require for parent decision 40. A probe
  result that arrives after its question was answered is handled the same way: the answer
  returns to OPEN in the note, with the result cited, until the owner answers again.
- **Devices.** None. No task here touches a phone.

## Concurrency Map

All phases sequential, in the walk order IF.4, IF.1, IF.2, IF.3, IF.5, IF.6: each adds a section
to the same design note, and from IF.1 on each later section's options depend on the earlier
answers (who holds the root bounds how a device joins, which bounds who can sign). IF.4 goes
first because it needs only Phase 0's facts, and leaves one cell, who signs the primary-device
statement, for IF.3 to fill. The lettered parts follow their walks: IF.1b after IF.1a, IF.5b
after IF.5a, and each IF.7 run after the section it carries. Question 10 alone waits on a probe
outside this plan (the build half of identity-and-pairing D1); the rest of IF.3 does not.

## Phases

A task here is the skill's "phase". Tasks produce document sections, not code, so each has a
wiring check in place of a wiring test: a command or read that fails if the section is not
connected to what consumes it.

### Phase 0: Discovery

Each probe is ordered before the question that needs it. Where a fact cannot be had by the time
its question is walked, the task below says which question waits and which is put with both
branches stated.

- [ ] **IF.D1: What has already been decided about identity, and does any pair disagree?**
  - **Probe:** read in full, and build one table (decision, date, whose wording, quote, source
    line, what it fixes):
    1. `TU` § Owner decisions; the parent's Decision log; the ledger's walks.
    2. `beta/DECISIONS.md`: the 2026-07-09 walkthrough (A2, A12, A9, A10, the two-phase
       revocation entry) and both sections. An earlier draft of this plan did not read it.
    3. `P2` §7.3.9 and §7.6.12, where the register says the 2026-07-09 decisions are carried,
       and `alpha/plans/2026-07-09-proof-experiments-a11-and-recovery.md`, which it names for
       the recovery designs.
    4. `alpha/thinking/multi-device.md` §10; `alpha/thinking/cross-platform-identity-provenance.md`
       and its promoted copy `beta/cairn/cross-platform-identity-provenance.md` (the two differ,
       V24); `alpha/thinking/plc-identity-resilience.md`; `alpha/ROADMAP_TODO.md` rows E12, E64
       and E120.
    5. croft's 2026-09-08 pairing decisions (cited by parent row 30); croft
       `docs/adr/0003-keylayer-port.md`; phase S3 of croft
       `plans/2026-08-25-1-plan-product-shell-adoption.md` and the owner's answers recorded
       there (V27).
  - **Success criteria:** the table in the design note's opening section; § Decided already and
    the three pairs shown side by side above match it row for row or are corrected; every pair
    in tension is listed as a "which stands" question in the task it belongs to; no decision
    the table finds is left in § Open Questions as an open question. A decision found here that
    this file still asks is a defect of this file, fixed before the walk it belongs to.
  - **Check that can fail:** every quote in the table is found, word for word (line breaks
    and bold markers aside), in the file and at the lines its row cites; a quote not found
    fails the task, and so does a row with no quote that is not labelled as a paraphrase.
    Pass 3 ran this check on this file's own quotes: 55 of 56 strings were found in their
    sources, and the one miss was a paraphrase written inside quotation marks in V28, now
    reworded. The table is checked the same way before IF.4 opens its pull request.
  - **Read already, with results above (Pass 3, 2026-12-21):** item 2 in full (V23); of
    item 3, `P2` §7.3.9, §7.6.12 and the recovery experiments plan in full (V11, V34, V35);
    the 2026-06-16 decision of item 4 (`alpha/thinking/multi-device.md:165-200`). Those reads
    moved one decision into § Decided already (item 13), added the reuse rule to item 9 and
    the second half of the 2026-06-16 decision to pair 1, and found no further decision that
    § Open Questions still asks. They are not repeated; their rows go into the table as they
    stand.
  - **Still to read at execution:** item 1; the rest of item 4 (both copies of the identity
    note and `plc-identity-resilience.md` beyond the lines V24 and V25 cite, and rows E12 and
    E64); item 5. Questions 2, 6 part b and 17 are the ones a decision in those files would
    most plausibly touch (where a root rests; a stolen root; a persona with no external
    identity), so each is re-checked against the finished table before its walk.
  - **Disposition:** keep-as-fixture (it becomes the note's first section).
- [ ] **IF.D2: What do the libraries and the platform allow?** Three facts bound the options of
  IF.1, IF.3 and IF.4, and each is a probe a sibling plan already defines (V30). This task runs
  the part of each that a read can give, before the question that needs it.
  - **Probe, in three parts:**
    - **(a) Before IF.3 (questions 8 and 10): the read half of identity-and-pairing D1.** The
      openmls 0.8.1 sources that plan names: where an application can refuse a credential, and
      whether the library bounds the length of a credential's identity bytes. **Read in Pass 3,
      result in V32:** the June proof (which that plan's second pass named, and this plan had
      not read) already answers "identity bytes can carry the proof" with yes on openmls
      0.8.1, checked by the application and not by the library; the credential's content is a
      variable-length byte field with no bound declared at the type. Where croft reads or skips
      a credential today was read by that plan's own second pass and is recorded there (its
      Verified Assumptions, cited from its D1); it is cited from there and not read again.
      What a read cannot give, and this task does not run: the byte length of a real
      root-signed credential and whether anything else bounds it; a refusal at each site that
      seats a credential; which bytes the root's signature covers; and the same on openmls
      0.10. Those are the four results of D1's scratch-crate build; see IF.3, Depends on.
      Left for execution in this part: a re-read of V32's two sources for drift, and nothing
      else unless the D1 build has changed its list.
    - **(b) Before IF.1 (question 2): identity-and-pairing D5, in that plan's words.** Read the
      AndroidX `security-crypto` and Android Keystore documentation: whether
      `EncryptedSharedPreferences` is still supported, and the supported way to wrap a software
      Ed25519 key with a hardware-backed key that cannot leave the phone. Since that plan's
      second pass D5 also asks whether the root's bytes cross the FFI into Kotlin under each
      medium, and what the loader can tell apart when a wrapped root cannot be opened; this
      task answers the first from the documentation and from `croft:ffi/src/session.rs`, and
      records the second as "not answerable by reading" if the documentation does not say.
      D5 does not ask
      whether a hardware-backed key can itself be exported. Question 2's hardware option needs
      that, so this task adds one question to the same read, as this plan's addition: can key
      material held in the Android Keystore be exported, and from which Android version can the
      Keystore hold an Ed25519 key. Reading the platform's published documentation is D5's
      probe as written and is allowed here (agent decision 12); nothing is run on a phone.
      The official documentation is an accepted source of truth under the global rules for
      external interfaces; each fact is recorded with the page's address and the date read,
      and a fact the page does not state is recorded as not stated, never inferred. Not read
      in Pass 3: it is a read of the web, left to execution.
    - **(c) Before IF.4 (question 12): the code half of delivery-engine D8.** The credential
      resolver path that plan names (`croft:ports/store-redb/src/fold_derived.rs:285-290`) and
      `croft:ffi/src/session.rs:127-138`: whether today's types can say "these clients are one
      persona", and the type named. **Read in Pass 3, result in V33:** yes for the type, no
      for a source. The port `CredentialResolver` and its registry already check a (device,
      principal) pair on every envelope and can hold several devices under one principal; no
      call puts two different values in the pair except the one that registers whatever an
      incoming envelope claims. So the check of the fact has a type today. Whether a ring
      before signed credentials needs a new stored fact that says which devices are one
      persona is what question 12 asks, and this result is its first fact. At execution this
      part re-reads the four cited places for drift and does nothing else. D8 also reads "the applied M0.1 text". The primary-device
      part of M0.1 waits on question 13, which is walked in IF.4, which waits on this task, so
      that half is recorded as "waits on IF.4" and is not read here.
  - **Success criteria:** each part answered with evidence (source lines, or the documentation
    page and its date), or recorded as "not answerable by reading" with what would answer it
    and which question then waits. For parts (b) and (c) an unanswered fact does not block the
    walk: the question is put to the owner with both branches stated. For the D1 build, IF.3's
    rule applies.
  - **Disposition:** throwaway. The sibling plans cite the result as "persona-identity IF.D2"
    and do not repeat the read.
- [ ] **IF.D3: What do did:webvh and the published record require, and what does the other
  owner of this ground already say?**
  - **Probe:** read `alpha/thinking/cross-platform-identity-provenance.md` and
    `beta/cairn/cross-platform-identity-provenance.md` (decisions A9 and A10 as their reasoning
    home states them), `alpha/thinking/plc-identity-resilience.md`, `TU:119` (the published
    record), rows E12, E64 and E120, phase S3 of croft
    `plans/2026-08-25-1-plan-product-shell-adoption.md`, connect's `TODO.md` pointer note and
    the connect repository's contract and lexicon files for anything naming a persona or a
    root, and croft `plans/2026-09-28-plan-session-state.md` (which has no line naming a
    persona, a root or E120 today: `grep -c -i 'persona\|E120\|root key'` returns 0). Web
    sources are read only if the owner asks; the notes' own citations are listed.
  - **Success criteria:** a short list of what a mapping record must contain to be checkable,
    what is volatile (the notes mark native atproto did:webvh support as volatile), what
    connect already commits to, and what S3 already fixes about the binding fact. Marked as
    read from notes, not from the method's specification.
  - **Disposition:** keep-as-fixture (it becomes the facts paragraph of IF.5a's section).

### Design tasks

Common fields, stated once. **Call chain** for every design task: the owner's walk → an answer
with an id, quoted in the design note's section → a parent Decision log row → the consuming
sibling task's gate, which cites the answer id. **Validation tier:** narrow for the document
itself; the design is validated only when a consuming plan builds and runs it, and this plan
claims no more. **Done when**, for each: (behavioural) a reader of the consuming task can find
the decision it depends on, in the owner's words, without this conversation; (verification) the
task's wiring check below returns what it says, and the pull request's `build + broken-ref
gate` job is green. **A task's box** is ticked when its own pull request is merged; the half of
the connection that lives in a consumer's file is IF.7's check, not the walking task's.
**Site check**, for every task that writes under `alpha/thinking/`: the rules of § Delivery
shape, Gates, and `python3 site/build.py --check` before the pull request.

Added by Pass 3, common to every design task and to IF.7 and IF.8:

- **Check first, then write.** There is no code here, so the test-first rule falls on the
  wiring check. Each task runs its wiring check before it writes anything and records what it
  returned, then writes, then runs it again. A check that already passes before the writing
  proves nothing: the task stops and rewrites the check, and says so in the Execution Log.
  What each check returns today is recorded in the task (Pass 3 ran each one on 2026-12-21).
  A grep over the design note returns no count while the note is missing: it exits 2 with
  "No such file or directory". That is a failure, not a zero.
- **The lines the checks read.** So that a grep means what it says, the note is written to
  one small format. Its six section headings are `## 1.` to `## 6.` in subject order (the
  walk order differs, so section 4 is written first). The line under each heading is
  `Status: DRAFT` or `Status: WALKED`. Each question has one entry that opens with a line of
  the form `Question <n> | <answer id or none> | <OPEN, ANSWERED or DEFERRED>`, followed by the
  owner's words in quotation marks and the date. One entry may read `NOT ASKED` in place of a
  state: question 10, and only when the D1 build says yes (IF.3). A question closed by the
  record and not walked (question 17, § Decided already item 14) has the entry line
  `Question 17 | none | CITED`, followed by the citations in place of an owner's quote; it
  has no answer id and is not counted by any check that counts ANSWERED entries (agent
  decision 23). An answer id is written only on an ANSWERED
  entry, in § 6's table, and where a later entry cites it. Decided by agent (agent decision
  19).
- **Counting ids.** Where a check counts answer ids it counts distinct ids, with
  `grep -oE 'IF-<a>\.[0-9]+' <note> | sort -u | wc -l`, never matching lines: one id cited on
  three lines is one answer.
- **A status word is not an answer.** No check is met by a section that says WALKED over
  entries with no words in them. Each walking task therefore ends with a read-through by
  set, not by count: the answer ids in the walk ledger for that section and the ANSWERED ids
  in the note's section are the same set, and each entry's quoted words are the ledger's,
  character for character. A difference in either direction fails the task.
- **The record, in place of logging.** A document has no log lines. What lets a later reader
  find which task went wrong is three records written in the same pull request as the
  section: the section's `Status:` line and its per-question lines; the parent's new row
  numbers; and one Execution Log line in this plan naming the task, the answer ids, the pull
  request and, once merged, the merge commit. An IF.7 run's line names the ids it carried and
  the files it touched. A task with no Execution Log line has not run.
- **Checkpoints.** Three, each a point where the next task does not start until the check is
  read: (1) after Phase 0, IF.D1's table is compared with § Decided already and § Open
  Questions, and any decision this file still asks is fixed here first (the skill's Phase 0
  decision point; the owner sees the table as the opening of IF.4's walk); (2) after each
  section merges, its IF.7 run and that run's grep per id; (3) before IF.6, the set of
  ANSWERED ids in sections 1 to 5.
- **Mutation testing: none.** No task here writes logic. The nearest thing is a check that
  could pass on the wrong file; each check below names the file and what it returns today.

- [ ] **IF.1 The root: what it is for, and where it rests.**
  **Goal:** settle the root's job day to day, so every later section knows who holds it.
  - **IF.1a The walk.**
    **Changes:** add section 1 to the design note that IF.4 created; walk questions 1 to 3 of
    § Open Questions. Question 1 is put as pair 1 of § Decided already: which stands.
    **Wiring check:** the count of distinct ids matching `IF-1\.[0-9]+` in
    `alpha/thinking/identity-flows-from-the-persona.md` equals the number of questions 1 to 3
    whose entry reads ANSWERED (3 when all are; a DEFERRED one is named in the pull request
    with the plan it was deferred to), each of questions 1, 2 and 3 has an entry line, and the
    line under `## 1.` reads `Status: WALKED`. What it shows if the work is missing or wrong:
    no file, exit 2; a section with a status and no answers, a count of 0 against three
    entries. Today (Pass 3): exit 2, the note does not exist.
    **Depends on:** IF.4 (the note exists; walk order); IF.D1; IF.D2 part (b).
    **Write-set:** `alpha/thinking/identity-flows-from-the-persona.md`; the parent plan (rows);
    this plan (Execution Log).
    **Risks:** an answer that the root rests in hardware and an earlier answer that the root is
    the exportable backup cannot both hold if IF.D2 finds hardware keys do not export; the walk
    shows that fact before asking.
  - **IF.1b The pointer in the older note.**
    **Changes:** one line at the 2026-06-16 decision in `alpha/thinking/multi-device.md`,
    pointing at section 1 of the design note by file path, so the older decision is read with
    the answer to question 1.
    **Call chain:** a reader of `multi-device.md` → the pointer line → section 1.
    **Wiring check:** `grep -c 'identity-flows-from-the-persona' alpha/thinking/multi-device.md`
    is 1 (0 today, run in Pass 3), and `grep -n` shows that line inside the block headed
    "10.1 The key-hierarchy fork" (the heading is `:165` today), not elsewhere in the file.
    **Depends on:** IF.1a merged.
    **Write-set:** `alpha/thinking/multi-device.md`.
    **Risks:** a numeric section sign in the pointer would be resolved by the site build
    against that note's headings and then Part 2 (V26); the pointer names the file and writes
    the section in words.
    **Done when:** (behavioural) a reader of the 2026-06-16 decision is sent to the newer
    answer; (verification) the grep above, and the `build + broken-ref gate` job green.
    **Validation tier:** narrow.
- [ ] **IF.2 Devices: how one joins a persona, leaves it, and is lost.**
  **Goal:** settle adding a second device, removing one, a stolen one, and a restored one, on
  top of what is already decided (§ Decided already, items 9 and 10).
  **Changes:** section 2; walk questions 4 to 7, then question 22 (what a restore gives back
  inside a group, sent here by the identity-and-pairing plan's open question 13; it is put
  after question 6 because its facts are question 4's and question 6's answers). Question 4
  is the owner's walk item P1-4,
  moved here by the main session (ledger, 2026-12-21). Question 6 part a is put as pair 2:
  which stands. When question 4 is answered, the parent's open question 19 bullet for P1-4 is
  marked answered with the answer id. Section 2 ends with a small table headed "Items other
  plans sent here": one row per item below, with the question that covers it, its state and
  its answer id. The table is what makes the check below a plain grep.
  Added by the spec alignment pass (2026-12-22). The section states how each answer sits
  against the spec's eight admission rules, A1 to A8 (`P2:1802-1809`), which no task of this
  plan cited: in particular A2 ("a member's right to return must not depend on an active
  member paying for it", `P2:1803`) for questions 4 and 22, and A8 ("**Deposit an admission
  fact** on the governance chain for every admission", `P2:1809`) for any path by which a
  device or a restored client gets into a group. The check: `grep -c 'P2:180[2-9]'` over
  section 2 of the note is at least 2, and the rows of the table for questions 4 and 22 each
  name the A-rule their answer rests on or departs from.
  **Wiring check:** that table carries each of these strings as a row label, on a row that
  also carries a state word, so that
  `grep -cE '<string>.*(OPEN|ANSWERED|DEFERRED)'` over the note is at least 1 for each:
  `revoking one client credential`, `root compromise or rotation`,
  `invite expiry and replay`, `whether the root signs invites` (the four items the
  identity-and-pairing plan lists as out of scope and as questions 5, 6, 9 and 8 here, V28;
  the last two are answered in section 3, and their rows here say OPEN with "section 3"
  until then), and `identity-and-pairing question 4`, `identity-and-pairing question 9`,
  `identity-and-pairing question 11` and `identity-and-pairing question 13`. Also: the count
  of distinct ids matching `IF-2\.[0-9]+` equals the number of questions 4 to 7 and 22 that
  read ANSWERED, and no row of the table reads ANSWERED without an id. What it shows if the
  work is wrong: a section that answers question 4 and never says what became of a stolen
  phone's credential has no row for the first string, and the grep returns 0. Today (Pass 3):
  exit 2 for each, the note does not exist.
  **Depends on:** IF.1a (who holds the root bounds every option here).
  **Write-set:** the design note; the parent plan; this plan.
  **Risks:** pair 2 may be one design or two, and a walk that assumes either reading decides it
  for the owner; the section quotes both and asks which stands before any option is put.
- [ ] **IF.3 Which key signs what.**
  **Goal:** one table: each signed thing, the key that signs it, how a reader checks it, how it
  ends.
  **Changes:** section 3; walk questions 8 to 11; fill the cell section 4 left open (who signs
  the primary-device statement), asked as part of question 8's walk and quoted in both
  sections. The client credential row is already decided (the root, § Decided already item 2).
  The table has a row for a persona-issued capability (the call grant and the camping pass of
  `TU:122`): its issuer is decided (item 5); which of the persona's keys that is, is asked with
  question 8. How a social-app user is admitted by the enforcing relay stays the helpers
  plan's open question 1; this section gives it the fact it says it needs and no more.
  Two rows carry more than a signer. The row "the card's chat section" is the
  identity-and-pairing plan's open question 14, which that plan sends here and which gates
  its M3.2b; it is asked in question 8's walk as its own message. The row "client credential"
  also records which keys the root's signature binds (the MLS leaf key and the device key are
  different keys in croft today, as that plan's Verified Assumptions record): the entry is
  the third result of the D1 build, cited. If that build reports "two shapes that both work",
  the choice is put in this walk after question 8, with the build's result as its facts.
  Added by the spec alignment pass (2026-12-22). The invitation row cites the spec's
  admission rules: A1, "a **key-bound, single-use invitation artifact**" (`P2:1802`), realized
  as an MLS KeyPackage and Welcome (`P2:1833`), and the governance fact the add emits, "who
  invited, who committed, at what position" (`P2:2227`). The client credential row's "binds"
  cell also states the cost the spec names for a client being its own member: other members
  can tell which of a persona's devices sent a message (client-level metadata exposure,
  `P2:1759`). The check: the invitation row contains `P2:1802` and the client credential row
  contains `P2:1759`.
  **Wiring check:** the table has a row for each of: client credential, invitation, the card's
  chat section, the primary-device statement, an identity mapping, a pairing record, a
  persona-issued capability: seven rows, compared as a set of labels, so a missing row and an
  extra unnamed one both fail. Each "signed by" cell names a key and cites an answer id or an
  item of § Decided already; an empty cell, or one that reads "open" or "to be decided", fails
  the check, and the section stays `Status: DRAFT`. The client credential row's "binds" cell
  cites the D1 build's result or reads "waits on the D1 build", which also keeps the section
  DRAFT. The count of distinct ids matching `IF-3\.[0-9]+` equals the number of ANSWERED
  entries among questions 8 to 11 and the three extra cells of question 8. What it shows if
  the work is wrong: a table that fills six signers and leaves the primary-device statement
  for later fails on that cell, and section 4's open cell is then still open. Today (Pass 3):
  exit 2, the note does not exist.
  **Depends on:** IF.1a, IF.2, IF.4 (the open cell); IF.D2 part (a). **For question 10 only:**
  a recorded result of the build half of identity-and-pairing D1, which that plan runs under
  its agent decisions 14 and 22 (22: once the parent is ACCEPTED, without waiting for the
  delivery engine, and before this walk). Question 10 is not put until that result is
  recorded. Questions 8, 9
  and 11 are walked without it; section 3 stays DRAFT with question 10 OPEN, and consumers of
  8, 9 and 11 build from those answers' ids. If the build says yes, question 10 is closed as
  "not asked", with the result cited; its entry then reads `NOT ASKED`, a fourth state used
  for this question alone, so the section can reach WALKED. This cannot deadlock: the
  build waits on the parent ACCEPTED only, as this plan does, and on nothing of this plan.
  **Write-set:** the design note; the parent plan; this plan.
  **Risks:** a signer chosen for convenience keeps the root in daily use on a phone; each option
  states how often the root is touched. The D1 build is another plan's task; if it has not run
  when IF.3 starts, that is said in the walk's opening line, not worked around.
- [ ] **IF.4 The ring and the primary device, and what the first milestone may use.**
  **Goal:** say what "a persona's own devices" is before signed credentials exist, so the
  delivery engine's first milestone does not wait on the third or invent its own answer.
  **Walked first** (ledger, 2026-12-21; question 19). Question 12 is the owner's walk item P1-7.
  **Changes:** create the design note with IF.D1's table, § Decided already and the three pairs,
  and section 4; walk questions 12 and 13. Who signs the primary-device statement is not asked
  here: section 4 records that cell as "open, IF.3", and IF.3 fills it. When question 12 is
  answered, the parent's open question 19 bullet for P1-7 is marked answered with the answer
  id.
  **Wiring check:** three parts, because this task also creates the note. (1) The opening
  table: IF.D1's quote check passes on it (every quote found at the lines its row cites), and
  the note's list of decided items has the same item numbers as § Decided already here, 1 to
  15 today (13 until the spec alignment pass of 2026-12-22), compared as a set. (2) The three pairs are each present with both records quoted:
  `grep -c '^- \*\*Pair [123]'` over the note is 3. (3) The count of distinct ids matching
  `IF-4\.[0-9]+` equals the number of questions 12 and 13 that read ANSWERED (2 when both
  are), the line under `## 4.` reads `Status: WALKED`, and the cell for who signs the
  primary-device statement reads "open, IF.3" on a line of section 4. What it shows if the
  work is wrong: a note created with section 4 and no opening table fails part 1 with no rows
  to check; an answer recorded without its id fails part 3. Today (Pass 3): exit 2 for every
  part, the note does not exist. That delivery-engine open question 3 and spec-proposals open
  question 10 cite the answer ids is IF.7's check.
  **Depends on:** IF.D1 (the note's opening table), IF.D2 part (c); parent ACCEPTED. It does not
  depend on IF.3: the dependence the first draft carried is replaced by the open cell above.
  **Write-set:** `alpha/thinking/identity-flows-from-the-persona.md` (new); the parent plan
  (rows); this plan.
  **Risks:** the ring is asked about before the root's job is settled. Two of question 12's
  three options lean on later sections, and the question says so in each option. An answer in
  IF.1 to IF.3 that changes what section 4 says is handled by the supersession rule of
  § Delivery shape. If question 12's answer is that the ring waits for the third milestone,
  that changes the milestone order of parent decision 40 and is put to the owner as such in
  the same walk. A walk that stops between questions 12 and 13 leaves section 4 DRAFT with
  question 12 ANSWERED; delivery-engine M1.15a's gate is met by that answer (§ Delivery shape,
  What a consumer waits on).
- [ ] **IF.5 External identities: an atproto account and the root.**
  **Goal:** settle what a mapping is, where it lives, and what another persona does with it,
  within whatever share of this ground the owner gives this plan in question 21.
  - **IF.5a The walk.**
    **Changes:** section 5; walk question 21 first, then questions 14 to 16 as its answer
    leaves them. Question 17 is closed by the record (§ Decided already item 14): its entry is
    written `CITED` and it is shown in the walk as a fact. Question 14 is put as what is left
    of pair 3: point a is decided (item 15, the root key is the identity), point b is asked.
    **Wiring check:** question 21's entry is the first entry of section 5 and reads ANSWERED
    before any of questions 14 to 17 does (its line comes first, and its id is the lowest
    `IF-5.` id); the count of distinct ids matching `IF-5\.[0-9]+` equals the number of
    questions 21 and 14 to 16 that read ANSWERED, and question 17's entry reads `CITED`; a question that question 21's answer moved
    to the product-shell plan reads DEFERRED and names phase S3. What it shows if the work is
    wrong: a section that answers question 14 while question 21 is OPEN fails on the order,
    which is the case IF.5's first risk describes. Today (Pass 3): exit 2, the note does not
    exist. The bare string "IF.5" already appears in the
    people plan and the connections plan and proves nothing; that those plans cite the answer
    ids is IF.7's check.
    **Depends on:** IF.D3, IF.3 (who signs a mapping).
    **Write-set:** the design note; the parent plan; this plan.
    **Risks:** (1) phase S3 of the product-shell plan already owns designing and building the
    binding fact (V27); until question 21 is answered this section drafts nothing that S3's
    text assigns to S3's ADR, and it restates no rule of S3. (2) The accepted session-state
    plan (croft `plans/2026-09-28-plan-session-state.md`) owns the atproto sign-in session for
    calling; this section must not restate or contradict it. Both are read before the section
    is drafted (IF.D3).
  - **IF.5b The pointer on E120.**
    **Changes:** row E120 of `alpha/ROADMAP_TODO.md` gains a pointer to section 5. Whether the
    row's "Retire by" still names the product-shell plan's design is written as question 21's
    answer says, with the answer id.
    **Call chain:** a reader of E120 → the pointer → section 5.
    **Wiring check:** `grep -c 'identity-flows-from-the-persona' alpha/ROADMAP_TODO.md` is at
    least 1 (0 today, run in Pass 3), the line it finds is row E120 (`:252` today; `grep -n`
    shows it begins `| E120 |`), and that line carries question 21's answer id.
    **Depends on:** IF.5a merged, question 21 ANSWERED.
    **Write-set:** `alpha/ROADMAP_TODO.md`.
    **Risks:** rewriting a roadmap row's ownership without the owner's answer; the edit quotes
    the answer id and changes nothing the answer does not cover.
    **Done when:** (behavioural) a reader of E120 finds both plans and which owns what;
    (verification) the grep above.
    **Validation tier:** narrow.
- [ ] **IF.6 What is recorded where.**
  **Goal:** for every walked answer, one of four homes: a spec proposal (through the
  spec-proposals plan's document), a croft ADR (next free number at write time; `docs/adr/`
  holds 0001 to 0004 today), a profile row, or direction that stays outside the spec in the
  design note. The profile row was added by the spec alignment pass (2026-12-22): "a
  legitimate deviation is a declared attribute on the sheet, never a silent exception"
  (`P2:1688`), and the answers to questions 9 (the invite-lapse window), 10 (the credential)
  and 22 (the serving door and enactment for returns) each set or confirm a row the sheet
  already has. A profile-row answer is handed to the spec-proposals plan's M0.4, which lists
  it.
  **Changes:** section 6, a table of answer against home; walk question 18 once, then any
  answer whose home is not obvious from it.
  **Wiring check:** every ANSWERED id in sections 1 to 5 has exactly one row in the table,
  compared as sets and not as counts, since two wrong ids would still count right. The first
  list is the distinct ids above section 6's heading:
  `awk '/^## 6\./{exit} {print}' <note> | grep -oE 'IF-[1-5]\.[0-9]+' | sort -u`. The second is
  the first cell of each row of section 6's table:
  `awk '/^## 6\./{f=1} f' <note> | grep -oE '^\| IF-[1-5]\.[0-9]+' | grep -oE 'IF-[1-5]\.[0-9]+' | sort`.
  `diff` of the two is empty, the second has no repeated line (`uniq -d` prints nothing), and
  each row's home cell is one of four: `spec proposal`, `croft ADR`, `profile row`, `design note`;
  and the rows for the answers to questions 9, 10 and 22, where those are ANSWERED, read
  `profile row` or say in the row why not. What
  it shows if the work is wrong: an answer with no home appears on one side of the `diff`;
  an answer given two homes is printed by `uniq -d`. Today (Pass 3): exit 2, the note does
  not exist.
  **Depends on:** IF.1a, IF.2, IF.3, IF.4, IF.5a.
  **Write-set:** the design note; the parent plan; this plan.
  **Risks:** drift into the spec by default. The standing answer is the owner's "I don't want to
  pollute the spec at this point" (`TU:93`); a spec home needs a new answer saying so.
- [ ] **IF.7 Carry the answers into the plans that consume them.** Run once per merged
  section, or per answered question when a walk pauses; never once at the end. A run touches
  only the files whose questions were answered. Common to the three parts:
  **Call chain:** an ANSWERED id in the note on main → the consumer's open question, marked
  answered with the id and the quote → the consumer task's gate, which cites the id.
  **Wiring check (per run, cannot pass empty):** for each answer id the run carries, and each
  consumer file that the answered question's "gates" line names,
  `grep -c '<answer id>' <consumer file>` is at least 1 (0 in every consumer today: Pass 3 ran
  `grep -c 'IF-[0-9]'` over the nine consumer files and the parent, 0 in each); and no
  question so closed still carries a BLOCKING or PHASE-GATED tag. The run's pull request names
  the ids it carried. The run starts by writing down the pairs it owes (answer id, consumer
  file), read from the "gates" and "informs" lines of the answered questions, and runs the
  grep for each pair before editing, expecting 0; the same list is run again after. A pair
  that already returns 1 before the edit means the id was written ahead of its answer, which
  is the risk below, and the run stops there. The quote written into a consumer is compared
  with the note's, character for character.
  **What IF.7 does not do:** write a build task into a sibling. Where an answer calls for a
  new build task, IF.7 files a stub in that plan's open questions (the answer id, what is
  owed, which task it would gate), and that plan's own session writes the task with its full
  fields and runs the gap-analysis step and Pass 3 on it. This plan repeats and moves no
  sibling's build task (agent decision 3).
  **Risks:** a consumer edited before its answer is merged builds on a draft; each run cites
  the merged commit of the note.
  - **IF.7a (croft):** identity-and-pairing (open questions 2 to 7, 9 and 11, the pointer
    in its question 12, its question 13 from question 22 here, its question 14 from the
    card's-chat-section cell of IF.3, and a pointer in its question 15 to question 3's
    answer; the M3.1 gate cites the answer ids it needs), delivery-engine (open
    question 3; M1.15a and M1.5a), people (its open questions 6, 7 and 8, and the second-kind
    item PP.4 defers; a stub in its open questions where the answer to question 6 or 15 here
    would add to a person's row, since by that plan's agent decision no PP task waits on this
    plan and its tasks are its own to change).
    **Write-set:** those three plan files. **Depends on:** the answer merged.
  - **IF.7b (croft and discovery):** croft `plans/2026-10-07-plan-connections-core.md` (open
    question 7), croft `TODO.md` (the `DeviceId` rename row, if question 7 here gives it an
    owner; and any row the supersession rule calls for),
    `alpha/plans/2026-12-21-plan-messaging-spec-proposals.md` (open question 10).
    **Write-set:** those three files. **Depends on:** IF.3, IF.4, IF.5a as each applies.
  - **IF.7c (croft):** `plans/2026-12-21-plan-social-app.md` (a pointer for question 3 at its
    A0 onboarding flow and for question 15 at A4; question 4 is cited there already),
    `plans/2026-12-21-plan-helpers.md` (open question 1 cites the answer for the capability
    row of IF.3), `plans/2026-08-25-1-plan-product-shell-adoption.md` (phase S3: its gate or
    its scope, exactly as the answer to question 21 says and no further).
    **Write-set:** those three plan files. **Depends on:** IF.1a (question 3), IF.3, IF.5a
    (questions 15 and 21) as each applies.
- [ ] **IF.8 Close-out.** Outcome summary: each section's state and the count of answers; what
  was deferred and to which plan; every question of § Open Questions with a final state; the
  parent's State cell for this plan updated; the pointer line in the true-up if IF.6 allows
  it; worktree `worktrees/persona-identity` removed, after confirming every answer in the
  ledger is quoted in the committed note; Discoveries, each answering "which pass should have
  caught this?".
  **Wiring check:** the outcome summary has one line for each of questions 1 to 22, each with
  a final state (the set of numbers is compared, not the count), and no line reads OPEN; the
  set of answer ids in the ledger equals the set in the note on discovery's main, read from
  the merged commit and not from the worktree, before the worktree is removed;
  `git -C <discovery> worktree list` no longer shows `persona-identity`. Removing the worktree
  discards the untracked ledger, so `git status --porcelain` is read in it first and anything
  it prints is accounted for. Today: the summary does not exist.
  **Write-set:** this plan; the parent plan; the true-up (only if allowed).
  **Depends on:** IF.1 to IF.7.

**Exit.** The design note has six WALKED sections; every design question of the
identity-and-pairing plan (its 2 to 7, 9 and 11, the pointer in its 12, and its 13 and 14),
delivery-engine
open question 3, spec-proposals open question 10, connections open question 7, people open
questions 6, 7 and 8, and the two social-app pointers is answered in the owner's words, cited
by answer id in the consumer, or explicitly deferred by the owner to a named plan; question 21
is answered and both plans say who owns the binding; the identity-and-pairing plan's M3.1 gate
cites answers that exist. Not a normative claim; `Design` in A.9 terms.

## Open Questions

All are the owner's, and are the content of this plan: each is walked in the task named, one per
message. Tags: BLOCKING (before any task starts), PHASE-GATED (before the named task ends;
"gates" names the sibling task that waits), ADVISORY. None is recommended on here; the
recommendation is made in the walk, once Phase 0's facts exist. A question never asks what
§ Decided already states; where a question touches one of the three pairs shown side by side,
it asks only which stands. Question numbers are stable: sibling plans cite them.

**IF.1, the root**

1. **Is the root a key used every day, or a secret taken out only for rare acts?** Put as pair 1
   of § Decided already: which stands, or are they one thing. Facts: it
   signs each client credential (decided). If it also signs invitations or mappings it is in
   use daily. The 2026-06-16 decision kept a seed "purely as a lose-all-devices backup". Options:
   rare-use only (credentials and mappings; everything daily is signed by a client), or
   daily-use. A fact from the spec, shown in the walk (read 2026-12-22): it gives the root the
   certifying job only. "an assertion is **authored and signed per client** ... The
   client-to-principal binding is a credential, not key-sharing" (`P2:192`), and "the
   principal signs each client's credential" (`P2:194`). Which of pair 1's readings stands is
   still the owner's. PHASE-GATED (IF.1); gates identity-and-pairing M3.1a and M3.1d.
2. **Where does the root rest on a phone?** Facts: IF.D2 part (b) says whether a hardware-backed
   key can leave the hardware; the root is "the one backup", so it must be exportable to the
   archive. Decided already and not asked: a store-and-forward helper never holds usable keys
   (item 11); where the sealed backup may be kept, and the three rules on it (item 13).
   Options: in app storage under a device-bound wrapping key; in hardware if exportable; shown
   once as words and not stored at all between uses. Bounds from the spec, shown as facts and
   deciding none of the options: the recovery ladder's rungs, among them "reassemble from k of
   the persona's own nodes" (`P2:1166`), and that a backup store "**MUST** hold ciphertext
   only and never a decryptor" (`P2:1172`). PHASE-GATED (IF.1); gates
   identity-and-pairing M3.1d and M3.5a.
3. **What does a person see and do at first run?** A persona is made silently, or the person is
   told they are making an identity and asked to back it up before or after. A bound from the
   spec, shown as a fact: the person's own passphrase as a second factor is what the recovery
   ladder leans on against collusion (`P2:1170`), so a first run that never asks for one
   forecloses that rung. PHASE-GATED (IF.1);
   gates identity-and-pairing M3.1d and the social-app plan's onboarding flow (flow 2 of its
   A0 study; that plan points at this question since its 2026-12-22 reconcile, and IF.7c carries
   the answer). Two
   sibling questions touch this one and are not the same question: the social-app plan's open
   question 9 asks whether any milestone gains a first-run screen at all, and the
   identity-and-pairing plan's open question 15 (what happens to a persona already on the
   phone when an archive is restored) lists, as one of its options, that first run offers
   "restore" before any root is made. Each is walked in its own plan; whichever is answered first
   is shown as a fact in the other two walks.

**IF.2, devices**

4. **How does a second device join a persona?** This is the owner's walk item P1-4, moved here
   by the main session so it is asked with its grounding (ledger, 2026-12-21: "walk item P1-4
   (how a second device joins a persona) moves into that plan's own design walk"). It is the
   same question as identity-and-pairing open question 4, which points here; it stays open
   until IF.2's walk. Facts: nothing today gives a second phone, or
   `croft-peer`, a credential under the first phone's root. On record and common to both
   options below: each device has its own key and carries a credential the root signs (the
   2026-06-16 decision, pair 1; `P2:194`). Neither record says where the root key is when the
   second device is added. Options: the root is copied to each
   device through the archive; or the root stays where it was made and signs a credential for
   each new device in an add-a-device exchange (the spec's "scanning a code, that the principal
   then attests", `P2:194`). Consequence: the first makes every device able to mint devices and
   a stolen phone a stolen persona; the second makes the first device special and its loss a
   restore. Facts from the spec, added 2026-12-22 and shown beside the options. The spec's way
   to add a device is the second: "Adding a device or a client is the deliberate, high-trust
   act, for example scanning a code, that the principal then attests" (`P2:194`), and the
   joining device "must prove cryptographic descent from the persona's rooting key"
   (`P2:768`). The backup is for when every device is lost; beside the copy option stands the
   spec's sentence that recovery "never re-materializes the whole authority as a single
   stealable point" (`P2:1164`). A third shape exists and was not listed: the root is split
   and can be put together "from k of the persona's own nodes" (`P2:1166`). What is left for
   the owner is where the root rests between attestations (on one device, on each, or split
   among them) and whether that third shape is wanted. PHASE-GATED (IF.2); gates identity-and-pairing M3.1c, M3.5b and M3.9, and whether
   M3.9's first rung moves ahead of M3.5d (that plan's open question 11).
5. **Is a release allowed to add devices before a lost one can be revoked, and how does the
   revocation reach everywhere the lost client stands?** (Until 2026-12-22 this said "banned"
   and "the ban"; see item 9.) Decided already and not asked: a lost device,
   while others remain, is the two-phase expulsion of the lost client and is not recovery (item 9).
   Facts: parent decision 32 sent revocation here as work to design; the 2026-09-08 rule says
   not to offer what cannot be taken back, or to say plainly that it cannot. Two things remain.
   Part a, the release: ship added devices with no way to ban one and say so on the screen and
   in the release note, or hold the ring out of the release until the ban is built (this is
   identity-and-pairing open question 9). Part b, the design the decision leaves: for a client
   whose credential the root signed, which of the persona's keys authors the ban, and whether
   it is one act for the persona or one in each Group; asked after question 1. Facts, read in
   Pass 3 (V34, V35): the lost-device case reuses the two-phase ban and builds no second
   mechanism (item 9); the spec's section on it is written for a ban fact that "crosses the
   governance threshold and folds" in a Group, and neither it nor the 2026-07-09 record names
   the author of the ban of a persona's own client or says whether one act covers every
   Group. So part b is open and is not a "which stands" question. Narrowed by the spec
   alignment pass (2026-12-22): the mechanism is the spec's and only its wording for a single
   client is missing. Removal authority acts "*inside* a Group" (`P2:308`), so it is one act
   in each Group, under that Group's own removal rule; the threshold is "counted by distinct
   persona (by lineage), never by client: the default is 1-of-any" (`P2:428`), so by default
   the persona's remaining client suffices; and the persona is untouched, since a ban, unlike
   this, is lineage-wide ("Bans are lineage-scoped and cover all of a lineage's clients",
   `P2:2022`) and "a self-authored *ban* is malformed" (`P2:1327`). The spec has no removal
   kind scoped to one client; that gap is filed with the spec-proposals plan's document and
   is not decided here. Part a stays the owner's, with two of the spec's sentences beside it:
   any default delegation "**MUST** be revocable" (Part 1 l.479), and the device ring keeps
   "the ongoing ability to cut *future* convergence" (`P2:768`). PHASE-GATED (IF.2); gates
   identity-and-pairing M3.6 (its open question 9) and delivery-engine M2.7's coverage of an
   added device.
6. **When everything is lost, or the root is stolen: which recorded decision stands, and what
   is still undecided?** Decided already and not asked: with no backup the path is social, a
   quorum vouching a new lineage, or a new persona (item 10). Three parts remain.
   Part a, all devices lost and an archive exists: pair 2 of § Decided already. The two records
   may be one design (the archive is the "kept artifact" rung of the spec's ladder, which is to
   "retrieve a stashed full-entropy value", `P2:1166`, and "forward" means a fresh client key
   under the restored root) or two (the earlier
   principle bars any one stored thing that is the whole persona: recovery "never
   re-materializes the whole authority as a single stealable point", `P2:1164`, and at the
   social rungs the unlocking key "MUST NOT be held whole by any single party", `P2:1168`).
   Each reading is given with the spec's own words for it, and neither is preferred here. The owner is asked only
   which stands. An earlier draft offered "rotate to a new root that the old one vouches for"
   and cited the spec for it; the spec does not say that (`P2:1164` rotates to "a fresh device
   key" and "extends the lineage"), so no option here is attributed to the spec beyond its own
   words.
   Part b, the root is stolen, not lost: neither record covers a root in someone else's hands.
   Checked in Pass 3 against the 2026-07-09 recovery plan and the spec's recovery section
   (V35): the nearest things on record are a recovery fired "while the holder is in fact
   fine" and an impostor vouch, both about a recovery group being misused, not about a copied
   root. Open; the options are stated in the walk, after IF.D1's table.
   Part c, what the people who paired with the persona see after any of these (people open
   question 7 names this question as its home).
   Facts from the spec for all three parts, added 2026-12-22: a persona is rooted in "exactly
   one root key pair at a time" (`P2:2906`), so a new root key is a new lineage; whether it is
   the same person is "not a lookup but an adjudication" (`P2:264`), a human judgment; and
   the only bridge the spec gives to a fresh lineage is other people vouching for it
   (`P2:1164-1166`). For part c, what may be shown meanwhile is bounded by true-up owner
   decision 31 (`TU:112`): no identity state that has not been confirmed against a live
   signal. Part a's choice stays open.
   PHASE-GATED (IF.2); gates identity-and-pairing M3.5d. It informs, and does not gate, what
   a person's row shows after their root changes: the people plan's open question 7 names
   this question as its home and is ADVISORY there, and that plan has decided that no PP task
   waits on it (V29); the answer is carried by IF.7a.
7. **Who carries the rename of `DeviceId` to "client"?** True-up owner decision 10 files it as
   croft work; no plan or TODO carries it; it is 156 occurrences in 19 files by the
   identity-and-pairing plan's count. Options: one mechanical pull request before M3.1c; or the
   design and the code keep `DeviceId` until the wire-freeze. The rename itself is decided
   (`TU:91`); what is asked is only who carries it and when. PHASE-GATED (IF.2); gates
   identity-and-pairing M3.1c (its open question 2).
22. **What does a restore give back inside a group?** Added by Pass 3, and numbered last
    because question numbers are stable. It is the identity-and-pairing plan's open question
    13, which that plan's second pass raised and sent here: it says the design of one of its
    options "belongs to the persona-identity plan's IF.2" and that "no question there asks this
    one yet". Facts, as that plan records them: a restored client is a new member of each
    group and can open nothing sealed before it rejoined (parent decision 32); to be in a
    group again, someone already in it must add the new client, which needs the new client's
    key package to reach that person; no task in the family builds that; the archive holds the
    root, the mappings and the pairing records, and a pairing record holds no address.
    Corrected by the spec alignment pass (2026-12-22); the three sentences above are that
    plan's, and two of them say more than the spec does.
    First, "can open nothing sealed before it rejoined" is true of the live message keys only.
    The spec intends the same person to read their own earlier history by another road: a
    member has "the history of a Group you are a member of, for the period of your membership"
    (`P2:276`); old content returns out of band, "never re-injecting into the live MLS stream"
    (`P2:1227`); and the spec keeps "a re-grantable archival key so a returner can read the
    dormancy gap" (`P2:2271`). That road is not built in this family. The screen and the
    release note say that this version does not bring earlier messages back, not that it
    cannot be done.
    Second, "someone already in it must add the new client" is not a fact of the design. The
    spec makes return the member's own right: "a member's right to return must not depend on
    an active member paying for it" (A2, `P2:1803`); "a device binding would break the
    legitimate new-device return" (`P2:2219`). Croft's profile declares the self-service door:
    "**B — token**", "**at-join**", and "**self-service** (returner fires its own external
    commit)" (profile l.123-128). What is true today is narrower: no code of this family
    issues the token that door needs.
    So option (a) below is, in the spec's terms, declaring door C on the profile, the invite
    door, which "surrenders self-service" (`P2:2241`); it is put to the owner in those words.
    One more thing is asked in the same walk, as its own message: does the archive carry the
    two things a restored device needs to let itself back in, the re-entry token ("the member
    holds it in their own store", `P2:2227`) and "the MLS re-provision material" (`P2:1168`)?
    The true-up says only that the archive "carries the root and the signed identity mappings"
    (`TU:123`).
    Options, as that plan states them: (a) the second release restores the persona and the
    people only, each group is entered again by a fresh invitation from a member, and the
    screen and the release note say so; (b) getting back into groups is part of that release
    and its design is done here, in section 2. Under (b) the design questions it raises are
    added to IF.2's walk as new numbered questions, and the gap-analysis step and the quality
    gates are run on the added part before they are walked. It is asked once, here, after
    question 6, and the answer is carried to that plan's question 13 by IF.7a (agent decision
    18). PHASE-GATED (IF.2); gates identity-and-pairing M3.4a, M3.5b, M3.5d and M3.6.

**IF.3, signing**

8. **Which key signs an invitation?** The root (a reader needs only the root's public key; the
   root is in daily use) or a client credential (a reader checks descent; the root stays out of
   daily use). Largely answered by the spec (read 2026-12-22), and the walk opens with it as a
   fact: each device signs what it says with its own key, "an assertion is **authored and
   signed per client**" (`P2:192`); a reader accepts that the device speaks for the persona
   because "the principal signs each client's credential" (`P2:194`; true-up owner decision
   13, `TU:94`); and the add emits "the invitation's governance fact (who invited, who
   committed, at what position)" (`P2:2227`). So an invitation is signed by a client. What is
   left for the owner on this cell is whether an invitation also carries an extra root
   signature beyond what the spec requires. Two more cells of IF.3's table are asked in the same walk, each as its own
   message: who signs the primary-device statement (the cell IF.4 leaves open; spec-proposals
   open question 10), and which of the persona's keys issues a persona-issued capability (the
   issuer is decided, item 5; helpers open question 1 waits on the fact). A third cell, added
   in Pass 3: which key signs the card's chat section (identity-and-pairing open question 14,
   which that plan sends here). Its fact, from that plan: the card carries addresses, so a
   root signature needs the root each time a code is shown, and under one answer to question 4
   a second phone would not hold the root.
   PHASE-GATED (IF.3); gates identity-and-pairing M3.7a (its open question 7) and, through the
   third cell, M3.2b (its open question 14).
9. **What makes an invitation stale?** ANSWERED BY CITATION, 2026-12-22, apart from one dial
   the owner confirms. An invitation works once and never goes stale by a clock. It is "a
   **key-bound, single-use invitation artifact**" (A1, `P2:1802`). "**Invite lifecycle unifies
   with liveness rather than adding an expiry system**: a committed-but-unredeemed invite is a
   never-active leaf, expired by the ordinary liveness-window machinery", and "any lapse is
   denominated in epochs or governance generations, never wall-clock" (`P2:1813`). A design
   that "Denominates any admission-relevant lifetime in **wall-clock time**" is disqualified
   (`P2:1827`). The clock rule this question called held was settled by the owner the same day
   (parent decision 68): between nodes a time is only an assertion, so a reader's phone never
   judges an invitation by a date the inviter stamped. The options this question offered
   until then, "a time limit by the inviter's own clock" and "a count", are struck; offering
   either would be a departure from the spec, routed through the spec-proposals plan. So a
   refusal is one of two: replayed (the single-use artifact is already used), or lapsed (the
   invitation's seat was removed by the Group's ordinary rule, read from the folded record).
   What the walk still asks is one thing: does the owner confirm Croft's declared dial,
   "**ordinary liveness window** (no faster lapse)" (profile l.127)? The answer's home is a
   profile row (IF.6).
   PHASE-GATED (IF.3) for that dial only; gates identity-and-pairing M3.7a and M3.7b (its open
   question 6).
10. **If a bare credential cannot carry the proof of descent, what is the credential?** Asked
    only if the build half of identity-and-pairing D1 says no. On openmls 0.8.1 a proof of
    2026-06-16 already says yes: a root-signed claim rode on a leaf and was checked by the
    application (V32). What could still say no is a bound on length or openmls 0.10, and both
    are results of the build. A read cannot give that result,
    so it is not IF.D2's; IF.3 does not put this question until the result is recorded (IF.3,
    Depends on), and the rest of IF.3 is walked without it. It is a wire-format choice ahead of
    the freeze. Facts from the spec and the profile, added 2026-12-22: membership keys descend
    "by signed credential" (`P2:184`), and Croft's sheet pins the "bare-signature credential"
    (profile l.139), so a change of credential is a wire row on the profile (IF.6). PHASE-GATED (IF.3); gates identity-and-pairing M3.1a (its open question 3).
11. **Who owns the format of the one card?** Its calling half belongs to connect's contract; its
    chat half is croft's. The envelope is in neither today. PHASE-GATED (IF.3); gates
    identity-and-pairing M3.2a (its open question 5).

**IF.4, the ring**

12. **What is a persona's ring before signed credentials exist?** This is the design half of
    the owner's walk item P1-7 (the ring of your own devices is used by delivery-engine M1.15
    and M1.5 and first defined in identity-and-pairing M3.1), moved here by the main session
    (ledger, 2026-12-21). It is the first question walked, and the same question as
    delivery-engine open question 3, which points here; it stays open until IF.4's walk.
    Facts: IF.D2 part (c), the code half of delivery-engine D8, says whether today's types can
    express it. What the ring is, is already the spec's and is not asked (read 2026-12-22): it
    is "an **ordinary first-order Group**" that "adds no leaf-to-leaf hierarchy" (`P2:764`),
    its admission lineage-restricted by default (`P2:768`); "Receivers **MUST** fold by
    following each client's lineage back to its root" (`P2:186`), and lineage is "not a
    maintained registry" (`P2:2006`). That every member is you is "a dial, not a fixed truth"
    (Part 1 l.435), and this plan has no question on that dial; none is added, and the note
    records it as a dial left at its default. So what is asked is build order only. Option 1
    below is a ring fact not derived from lineage, and if chosen it is labelled as the interim
    non-conformance the true-up already records: croft is "non-conformant on §4.5 until the
    lineage work lands" (`TU:93`). Three options, and what each leans on:
    Option 1, the first milestone builds a minimal ring fact of its own and the third replaces
    it. This option has to say what marks two devices as one persona while one key is both
    principal and device (V14). That is question 4 in small, asked before IF.1 and IF.2. An
    answer here is recorded as provisional: it stands only until IF.2's answer to question 4
    replaces it, and it settles nothing for question 4.
    Option 2, the ring work moves behind the third milestone. This changes the milestone order
    of parent decision 40.
    Option 3, the root and credential tasks (M3.1a, M3.1b) move ahead of the first milestone's
    ring tasks. M3.1a waits on question 1's answer in IF.1, and on question 10 if the D1 build
    says no, so under this option the first milestone's ring tasks wait on IF.1 and possibly
    IF.3. Choosing it at IF.4 commits to that wait before the root's job is known.
    PHASE-GATED (IF.4); gates delivery-engine M1.15a and M1.5a (its open question 3).
13. **Is the primary-device fact written into the spec now, and who states it?** Facts: parent
    decision 16 fixes the default (the first-joined fallback in it was the reviewer's addition,
    accepted); decision 17 is recorded as "a direction for M0.1, not a fixed design"; the owner
    kept this thread out of the spec (`TU:93`, `TU:94`). Options: specified now without naming a signer; specified with the signer left to
    this design; or recorded as direction, with first-joined as the default until the third
    milestone. Who signs the statement is not part of this question; it is asked in IF.3.
    Bounds from the spec, added 2026-12-22 and shown as facts: "primary" can only be a
    presentation and acknowledgement convention, because the ring "adds no leaf-to-leaf
    hierarchy" (`P2:764`); and the true-up lists three ways a persona's devices receive mail,
    "mutually inclusive, profile declares" (`TU:104`), so "the primary has it" must mean one
    stated thing under each (the spec-proposals plan's M0.1 carries that table).
    PHASE-GATED (IF.4); gates spec-proposals M0.1 (its open question 10).

**IF.5, external identities**

14. **What is a mapping, and where does it live?** Decided already and not asked: mappings ride
    in the archive (item 3); custody of the atproto rotation key is pluggable (item 12). The
    rest is pair 3 of § Decided already, and the owner is asked only which stands, or whether
    they are one thing, on two points. Point a is DECIDED, 2026-12-22 (§ Decided already item
    15; parent decision 75): *"root key is the identity, DID is an address"*. The root is a
    keypair, and a did:webvh document is one address that points at it. It is kept below as
    it was asked. Point a: is the root itself a did:webvh identity with an
    address of its own (2026-06-20, and decision A9 of 2026-07-09), or a keypair that a
    did:webvh document points an account at (`TU:94`)? Point b: is a mapping asserted from both
    ends, the account naming the root and the root naming the account (A9's reasoning home), or
    by the root's signed record alone (`TU:123` says "signed records" and does not say whose)?
    One thing neither record says, and still open: whether the mapping also appears in the
    person's published record (`TU:119` names a did:webvh document as one realization of a
    published record and does not say the mapping lives there). Walked after question 21.
    PHASE-GATED (IF.5); gates the second kind of connection the people plan defers (its open
    question 6; filed at PP.4), E120, and the entry format of the archive's section for
    identity mappings (identity-and-pairing M3.5b; by that plan's agent decision 17 the
    section is versioned and holds no entries until this answer).
15. **What does "attested at the comfort level of other personas" become in the product?**
    People open question 8 names this question as its home. Whether it is walked here or in the
    product-shell plan's phase S3 depends on question 21. Reworded by the spec alignment pass
    (2026-12-22). The options this question offered, "a person marks a contact as verified"
    and "a pairing by scan counts as attestation and a typed code does not", are struck,
    because no mark may read as the system having verified a person. Trust signals "**MUST**
    be graded, **MUST** be indexed by purpose ("trusted for *what*"), and **MUST NOT** be
    treated as automatically transitive or as an automatic grant" (Part 1 l.172-173); the spec
    avoids "personhood-verified" (`P2:228`); "to *recognize* is to decide to *treat as*, never
    to *verify*" (`P2:2948`); and a scan "**binds existing trust to a key**" (Part 1
    l.166-167). What is asked: whether any mark is shown at all, and for which purposes.
    Whatever is shown is worded as the person's own act ("you paired with Ben in person on
    this phone"), with how the pairing happened shown as context; or nothing is shown until
    there is a use for it. PHASE-GATED (IF.5). It
    informs, and does not gate, the people plan's row (its open question 8 is ADVISORY, PP.2a
    "shows provenance as recorded and claims nothing about attestation", and no PP task waits,
    V29) and the social-app plan's people view (A4); the answer is carried by IF.7a and
    IF.7c.
16. **When a mapping exists, does calling's rule read it?** "A muted person cannot ring you"
    needs the persona and the account related (connections open question 7, which that plan
    also cross-references to people open question 4 on mute; the connections plan stays PARKED
    as the calling-side rule by the owner's P1-2 answer). Options: the
    mapping is what relates them; or calling keeps its own list keyed by account until then.
    A bound from the spec, shown as a fact: relating a key to a person is "not a lookup but an
    adjudication" (`P2:264`), so a mapping the rule reads is one a person recorded.
    PHASE-GATED (IF.5); gates connections C6c.
17. **Is a persona allowed to have no external identity at all?** ANSWERED BY CITATION,
    2026-12-22: yes (§ Decided already item 14; Part 1 l.478, `P2:252`, `TU:123`). It is not
    walked; its entry in the note reads `CITED`. Every feature that reads a mapping therefore
    states its behaviour without one. As it stood: The standing principle says
    no central authority is required. If yes, every feature that reads a mapping needs its
    behaviour without one. On record, and shown in the walk as facts: the persona "is its own
    self-signed root, not the ATProto identity" (`TU:123`); the family's end goal is two phones
    with "no component outside the two clients" (ledger, decision 1); the social app has no
    account of any kind today (the helpers plan's open question 1); and the people plan builds
    its projection "for a person with a pairing and no external identity". No sentence of the
    owner's says in so many words that a persona may have none for good, which is why this is
    still asked. (Was PHASE-GATED, IF.5.) It informs, and does not gate, people PP.1a and PP.3:
    that plan has decided that no PP task waits on it (V29), and its open question 6 is the
    one that waits on this answer.

**IF.6, the record**

18. **Does the standing answer on the spec still hold?** *"I don't want to pollute the spec at
    this point"* (`TU:93`) was said before the messaging family existed. Also on record: the
    owner "agreed" that the spec changes of M0.1 and M0.4 go "through a walked proposals
    document" (parent row 39), so the path by which a spec proposal is made is decided; what
    is asked here is only whether this design's answers take it. Options: it holds, and
    every answer stays in the design note until a later true-up; or answers that a second
    implementation would need (what a verifier checks on a credential) become spec proposals
    now. PHASE-GATED (IF.6); gates spec-proposals M0.1.

**Order and scope**

19. **Is IF.4 walked first, out of order?** SETTLED 2026-12-21, decided by agent in the main
    session and stated to the owner for override; not an owner answer. Ledger, verbatim:
    "Decided by agent, stated to the owner: P1-4 and P1-7 move into the persona-identity plan's
    walk (its questions 4 and 12; IF.4 walked first)." IF.4 is walked first. It is the only
    section the first milestone needs, and walking it first unblocks M1.15a and M1.5a early.
    The cost, that the ring is asked about before the root's job is settled, is carried in
    IF.4's Risks. The owner may reverse this at the start of the walk.
20. **Does this design also govern the calling app's identity now, or only the social app's?**
    The accepted session-state plan covers the atproto sign-in session; the one-stream plan
    folds calling and chat into one app later. Decided already and not asked: the social app
    is "designed as the eventual single Croft app" and the calling app retires when calling
    lands in it (parent row 46). What stays open is whether the calling app, while it still
    exists, is in this design's scope. ADVISORY.
21. **Two plans design the link between an atproto account and a persona. Who owns which
    half?** Added by Pass 2. Facts (V27): phase S3 of croft
    `plans/2026-08-25-1-plan-product-shell-adoption.md`, "the E120 binding fact: DID ↔ persona
    as a recorded human act", has its passes complete and is not started. Its text: "Design
    first, ADR before code", and "the binding is a vouch-shaped fact — a human judgment the
    system records, never computes". It owns an ADR, the fact type in `social-tree-core`, the
    wire register row and a proposal document for connect, and the owner decided there on
    2026-08-26 that the ADR decides the fact's shape. Roadmap row E120 says "Retire by: the
    binding-fact design in Phase 7's successor plan", which is that plan. Later, true-up owner
    decision 42 named this plan for "external identities are mapped to it by signed records"
    and "trust is attested by other personas at their comfort level" (`TU:123`). The texts do
    not say how the two meet. What they do settle: every build item (the ADR, the fact type,
    the connect proposal) is S3's, because this plan builds nothing. What they leave open is
    the design. Options: (a) IF.5's walk is the design, and S3 records it in its ADR and builds
    it, with S3 gated on IF.5's answers; consequence: S3 cannot start before IF.5, and its
    "order-independent" standing in that plan changes. (b) S3 keeps its own design of the
    recorded vouch (what another persona records about you), and IF.5 is limited to the
    persona's own signed mapping (what you assert about yourself); consequence: question 15
    moves to S3, and two documents must agree on one seam. (c) S3's design half is withdrawn
    into this plan and S3 keeps only the build; consequence: that plan is edited and E120's
    "Retire by" changes. One owner answer bounds all three options: on 2026-08-26 the owner
    decided that S3's ADR "decides the fact shape, with the lean toward specializing `Vouch`
    recorded", with the reason *"I like [specialize] but I'm not sure yet based on how it's
    used"*. Under options (a) and (b) that stands as it is: IF.5's walk does not choose the
    fact's shape, and section 5 says so. Option (c) would move that choice out of the ADR, so
    choosing (c) supersedes the 2026-08-26 answer, and it is put to the owner as superseding,
    with both quotes, never as a consequence left unsaid. The owner's other answer there,
    that the proposal for connect lives in croft and the owner carries it, is untouched by
    every option. PHASE-GATED (IF.5; asked first in that walk); gates IF.5a's scope,
    IF.5b, questions 14 to 16, and phase S3 of that plan. connect's `TODO.md` expects S3's
    proposal and is not edited by this plan under any option.

Decided by agent (listed so the owner can override):

1. Decided by agent: the design note is `alpha/thinking/identity-flows-from-the-persona.md`,
   because that directory holds the three notes this design continues and the site build reads
   it, which it does not do for `alpha/plans/`.
2. Decided by agent: task ids use the prefix IF, because it is unused in the family (V21) and
   reads as the plan's name.
3. Decided by agent: this plan repeats no sibling's build task and moves none; it answers their
   questions and re-points their gates, because two owners of one piece of code was the defect
   the cross-plan check found elsewhere.
4. Decided by agent: the read halves of the three library and platform probes are run once
   here (IF.D2, parts a to c) and cited by the siblings, because the options put to the owner
   depend on them and the siblings would otherwise run them after the walk. Reworded in Pass 2;
   see agent decision 12 for what IF.D2 does not run.
5. Decided by agent: the design uses the spec's words "client" and "device" throughout, whatever
   question 7 decides about the code's names, because the note is read against Part 2.
6. Decided by agent: answers are numbered `IF-a.n` (section, then order) in the note and cited
   that way, because "decision N" already means two different lists in this family.
7. Decided by agent: no recommendation is written into this file for questions 1 to 22, because
   the facts that would ground one are Phase 0's and have not been read.
8. Decided by agent (main session, ledger 2026-12-21): the owner's walk items P1-4 and P1-7 are
   walked here as questions 4 and 12, and IF.4 is walked first; see question 19.
9. Decided by agent: with IF.4 first, the design note is created by IF.4 and not IF.1, and
   IF.4 no longer depends on IF.3; the signer of the primary-device statement is one open cell
   that IF.3 fills. Because a walk-first section cannot wait on the third section's answer.
10. Decided by agent (Pass 2): a consumer waits on an answer cited by id, not on a whole
    section, because a walk that pauses between two questions would otherwise block a sibling
    task whose answer already exists, and because the siblings' gates already name questions.
11. Decided by agent (Pass 2): a merged answer is never reverted, and one supersession rule
    covers every section and a late probe result, because the committed note is the only
    tracked copy of the owner's words and the first draft's rule reached one consumer only.
12. Decided by agent (Pass 2): IF.D2 runs the read half of identity-and-pairing D1, D5 as that
    plan words it (a read of the platform's published documentation) with one added question
    on export, and the code half of delivery-engine D8; it does not run D1's scratch build,
    because that build is the identity-and-pairing plan's by its agent decision 14 and one
    probe should have one owner. Question 10 waits on that build's recorded result.
13. Decided by agent (Pass 2): where an answer calls for a new build task in a sibling, IF.7
    files a stub and the sibling's own session writes and reviews the task, because a task
    written into a plan after its passes would be unreviewed. The identity-and-pairing plan's
    text says IF.7a adds such a task "with full fields"; that sentence is that plan's to
    change (listed for it in the Pass 2 report).
14. Decided by agent (Pass 2): IF.1 and IF.5 are each split into a walk (a) and a one-file
    pointer (b), and IF.7 gains part c, because each honest write-set was four files and the
    social-app, helpers and product-shell plans had no carrying task.
15. Decided by agent (Pass 2): IF.3's table has a row for a persona-issued capability, and
    relay admission itself stays the helpers plan's question, because the helpers plan says it
    needs "what a persona root is and what it can sign" and nothing here said who would tell
    it.
16. Decided by agent (Pass 2): decisions of 2026-07-09 are quoted in the register's wording and
    labelled as such, and parent rows are cited by row number, because the register does not
    hold the owner's verbatim words and the parent's line numbers moved twice in one day.
17. Decided by agent (Pass 2): whether an answer has been carried is read by `grep` for its id
    in each consumer, not kept in a table, because a table would be a fourth file in every
    IF.7 run and could disagree with the consumers.
18. Decided by agent (Pass 3): the identity-and-pairing plan's open question 13 (what a
    restore gives back inside a group) is walked here as question 22, in IF.2 after question
    6, and its question 14 (which key signs the card's chat section) as a cell of question
    8's walk, because that plan sends both here and one owner question should be asked once.
    That plan's question 13 does not yet say "walked there"; that line is that plan's to
    change (listed for it in the Pass 3 entry).
19. Decided by agent (Pass 3): the design note is written to one small format (numbered
    section headings, a `Status:` line, one entry line per question with its state and answer
    id), because every wiring check here is a grep or a read by set, and a check written
    against free prose either cannot fail or fails on wording.
20. Decided by agent (Pass 3): each task runs its wiring check before it writes and records
    the failing result, because that is the test-first rule applied to a document; and a row
    owed by the supersession rule is written by IF.7b, because croft `TODO.md` is already in
    its write-set and IF.7a and IF.7c stay at three files.
21. Decided by agent (Pass 3): where a question here informs a people-plan task and that plan
    has decided nothing of its own waits, this file says "informs" and not "gates"
    (questions 6, 15 and 17), because that plan has passed its third pass with that decision
    listed for the owner's override, and two plans stating opposite gates is a defect in
    both. If the owner overrides the people plan's decision, these three lines change back.
22. Decided by agent (Pass 3): a spec chapter is written `Part 2 §N` in the design note and
    the note has no dotted heading, because the site build tries the note's own numbered
    headings before the spec's, and a bare whole number would link to the note in silence.
23. Decided by agent (spec alignment pass, 2026-12-22): a question the record already answers
    is not walked and gets no answer id; its entry in the note reads `CITED` with the
    citations, because an answer id stands for the owner's quoted words and a citation is not
    one. Today that is question 17 only. Question 9 keeps an ordinary entry, because one dial
    of it is still walked.

## Review Log

### Pass 1: Gap-analysis step — 2026-12-21
Run in the session that wrote this plan, after compaction; not a fresh context (owner's choice,
flow item 3). Written and gap-checked in one sitting by a fork of that session.
Reverse search terms: `identity flows from the persona` (parent 4 lines, identity-and-pairing 5,
spec-proposals 2, true-up 3, croft outside `plans/` 0); `the identity plan` (parent rows 30, 32);
`IF.` followed by a digit (0 lines in `alpha/plans`, croft `plans`, croft `TODO.md`,
`alpha/ROADMAP_TODO.md`); `identity-flows` under `alpha/thinking` (0 files). Base: discovery
`origin/main` `1c3be6b`, worktree HEAD `549411d`; croft `origin/main` `a5a154f`, worktree HEAD
`b62c14c`.
**Found:**
- Three sibling questions are one question: who signs an invitation (identity-and-pairing 7),
  who states the primary device (spec-proposals 10), and whether the root is in daily use. They
  are walked together in IF.1 and IF.3 so the answers cannot disagree.
- The 2026-06-16 decision (a backup-only seed, `alpha/thinking/multi-device.md:165-170`) and
  true-up owner decision 13 (the root is the one backup and signs each client) are both on
  record and no document reads them together. Shown side by side; made IF.1's first question.
- The spec's restore ("rotating the lineage forward", `P2:1156`) and the archive's contents
  ("the root and the signed identity mappings", `TU:123`) describe different things. Stated in
  IF.2's risks and question 6.
- `PrincipalId` and `DeviceId` are each defined twice in croft (V15). Recorded as a fact for
  question 7; not this plan's to fix.
- The only section the first milestone needs (IF.4) is fourth in dependency order. Made an
  owner question (19), not reordered.
- The identity-and-pairing plan's header calls itself "the client half of what the true-up
  calls" this plan; consistent with this plan being design only.
- Value domains: the three section states (DRAFT, WALKED, and per-question open or answered)
  are the only ones used; the three homes of IF.6 are the only ones used.
- Neighbours: discovery pull request 89 and croft pull request 39 are open and carry the
  family's pass work; no worktree named `persona-identity` exists; the accepted session-state
  plan holds ADR-0005, and this plan names no ADR number. The people plan
  (croft `plans/2026-12-21-plan-people.md`) was being drafted at the same time and did not
  exist when this was written. (Updated the same day, walk answers applied: it exists, with tasks
  PP.1a, PP.1b, PP.2a, PP.2b, PP.3 and PP.4, and this plan now cites those ids.)
**Concurrency:**
- no changes — map confirmed; sequential.
**Changed:**
- Nothing existed before this pass. Written whole.
**Confirmed:**
- Every `TU`, `P2`, parent and croft line cited in § Verified Assumptions was opened today and
  says what the row claims.
- No task designs an answer; every undecided item is a numbered owner question with the sibling
  task it gates.
- Hedges: what the site build's `--check` verifies inside a thinking note is not established;
  stated in § Delivery shape as unverified and named as a Pass 2 target, not assumed.

### Pass 1: Gap-analysis step, walk answers applied — 2026-12-21
Applied by a fresh agent from the ledger (`ROADMAP-DECISIONS.md` beside the worktree: "The Pass
1 walk: answers", "The Pass 1 walk: the last four items", "Pass 2, carried items for other
plans", and the two DRAFTED notes). Read at discovery worktree HEAD `926a0d2` (origin/main
`1c3be6b`) and croft worktree HEAD `9053ca0` (origin/main `a5a154f`); pull requests croft 39 and
discovery 89 open. Sibling plans were being edited by other agents at the same time; they were
read as committed plus whatever was on disk at the read.
**Found:**
- The draft said the people plan "did not exist when this was written" and cited it by name
  only. It exists: croft `plans/2026-12-21-plan-people.md`, tasks PP.1a, PP.1b, PP.2a, PP.2b,
  PP.3, PP.4, discovery PP-D1 to PP-D4, six owner questions.
- The ledger settles the order question (19) by agent decision: IF.4 walked first, with P1-4
  and P1-7 walked here as questions 4 and 12. The draft's IF.4 depended on IF.3, and IF.1
  created the design note; neither can hold with IF.4 first.
- The header called this "the eleventh plan"; the family is twelve plans.
- V5's probe had not been run; V19, V21 and V22 described the tree before this file was
  committed.
- P1-5, P1-6, P1-8 and P1-9 name nothing in this plan: it has no M1 or M4 task, no invariant,
  no device tag, no release task and reads no phone data. The carried items (bare device tags,
  the dry-run tag form, "MR's results file") have no instance here: `grep -c` for `device:`,
  `croft-social-dry` and `results file` over this file returns 0 each outside this entry.
**Changed:**
- Header: twelve plans; Waits on marked ANSWERED with the owner's "12" (P1-1); Serves names
  the people plan's file and says the primary-device question lives here.
- Approach: the walk order stated (IF.4, IF.1, IF.2, IF.3, IF.5, IF.6) with the ledger quote.
  Reasoning: the owner's "8" quoted; a paragraph on the people plan as consumer, with the
  owner's P1-2 answer quoted and the connections plan PARKED as the calling-side rule.
- IF.4: marked walked first; creates the note; depends on IF.D1, IF.D2 and parent ACCEPTED;
  the IF.3 dependence replaced by one open cell. IF.1: adds section 1, depends on IF.4. IF.3:
  fills the cell, depends on IF.4. Concurrency Map restated for the order.
- Questions 4 and 12 carry the P1-4 and P1-7 notes and stay open; 13 says the signer is
  IF.3's; 19 marked SETTLED (agent decision, for override, not an owner answer); 3, 6, 14,
  15, 16, 17 and tasks IF.5 and IF.7a name people and social-app task ids in place of "the
  people plan". Agent decisions 8 and 9 added.
- Verified Assumptions V5, V19, V21, V22 and the opening line refreshed. Documentation Impact:
  the parent's row no longer numbered; who makes the sibling pointers stated.
**Confirmed (gap-analysis step re-run on the changed parts):**
- Dependencies are acyclic: IF.D1, IF.D2 → IF.4 → IF.1 → IF.2 → IF.3 → IF.5 (also IF.D3) →
  IF.6 → IF.7 → IF.8. No task depends on IF.3 from before it.
- Write-sets: IF.4 three (the note, new; the parent; this plan); IF.1 three (the note; the
  parent; the pair of the pointer line and this plan); IF.7a three files; none grew.
- Nothing here depends on work an answer moved (dormancy and re-entry out of M1; the relay
  cellular leg into M5): `grep -cE 'M1\.5e|M4\.4|M4\.7|M5\.1|dormanc'` over this file is 0
  outside this entry.
- Sibling task ids, each found as a task heading in the sibling as it reads now:
  identity-and-pairing D1, D5, M3.1a, M3.1b, M3.1c, M3.1d, M3.2a, M3.5a, M3.5b, M3.5d, M3.6,
  M3.7a, M3.7b, M3.9, and its open questions 2 to 7, 9 and 11 by number and subject;
  delivery-engine D8, M1.15a, M1.5a, M2.7 and its open question 3; spec-proposals M0.1 and its
  open question 10; connections C6c and its open question 7; people PP.1a, PP.1b, PP.2a,
  PP.2b, PP.3, PP.4 and its open questions 4 and 6; social-app A0 and A4.
- Not yet true in the siblings at this read, and the main session's or the sibling agents' to
  make: the parent still says "not written" (V19); identity-and-pairing still says "the
  unwritten plan"; spec-proposals open question 10 still says "(not written)"; the people
  plan does not yet cite IF.5. This plan's wiring checks are written to fail until they do.

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [0/9/5],
B [0/9/7], C [0/11/9]. Their reports are beside the worktree at
`grounding/pass2/persona-identity-A.md`, `-B.md` and `-C.md`. The vetting was done by a fresh
agent under the main session's brief, which re-opened every file a finding cites before the
finding entered this plan; the main session spot-checks the result before committing. Read at
discovery worktree HEAD `2e7dbea` (origin/main `1c3be6b`) and croft worktree HEAD `5f4a25a`
(origin/main `a5a154f`); pull requests croft 39 and discovery 89 open; the family is twelve
plans.
**Found (merged):**
- Decisions of 2026-07-09 were not read, and questions 5, 6 and 14 asked what they decide
  (lens B 2; lens C 10). Re-checked by reading `beta/DECISIONS.md` in full (186 lines), the
  spec at `P2:1156-1178`, and `beta/cairn/cross-platform-identity-provenance.md:127-133,
  231-252`. The register's entries are the owner's calls in the register's wording.
- A second plan owns the account-to-persona binding and was never named (lens B 1). Re-checked
  by reading croft `plans/2026-08-25-1-plan-product-shell-adoption.md:1-6, 796-860`, connect
  `TODO.md:38-46` and row E120; `croft:ffi/src/session.rs:126` names S3 in a comment.
- The site build gates a thinking note, and the plan said that was not established (lens C 1).
  Re-checked in `site/build.py:77, 91, 289-294, 630-690, 701-703, 743`,
  `site/resolver.py:255-273, 358, 387-392` and `.github/workflows/pages.yml:18-34`; Part 2 has
  a heading 10.1 at `P2:1700`.
- Probes ordered after the questions that need them (lens A 1, 2; lens C 9). Re-checked: D1's
  scratch build and agent decision 14 (identity-and-pairing `:246-258, 1187-1189`); D5's words
  (`:285-295`); D8's "and the applied M0.1 text" (delivery-engine `:294-300`) against
  spec-proposals open question 10 (`:736-749`).
- Question 12's first and third options lean on later sections (lens A 3; lens B 9).
  Re-checked: M3.1a "Depends on … IF.1 WALKED" (identity-and-pairing `:366-368`).
- Gating on a section's state blocks a consumer whose answer exists (lens A 4). Re-checked
  against this file's Approach and delivery-engine `:730`.
- Answers with no carrying task: the social-app plan, the parent's two "OPEN, re-pointed"
  bullets, helpers open question 1, people open questions 7 and 8, identity-and-pairing open
  question 12 (lens A 5; lens B 3; lens C 8, 11). Re-checked by `grep -n 'IF\.\|persona-identity'`
  over each sibling and by reading people `:459-468`, social-app `:98, 559-562, 871-873`,
  helpers `:427-435`, parent open question 19.
- IF.7 ran "after each walk" and was also "one pull request"; its check and IF.5's passed
  empty or could not fail (lens A 6; lens C 3, 4). Re-checked: `grep -c 'IF-[0-9]'` is 0 in
  every consumer today, while the bare "IF.5" already appears in the people and connections
  plans.
- IF.7a's scope differs from what the identity-and-pairing plan says of it (lens A 7).
  Re-checked at identity-and-pairing `:1030-1032` against agent decision 3 here.
- Supersession reached one consumer; rollback by revert would delete the owner's words (lens
  A 8, 9). Re-checked against § Delivery shape as it stood.
- Stale or wrong facts: who creates the note (lens B 4); parent line cites and V19 (lens B 6;
  lens C 2); "each is the owner's, quoted" (lens B 7, re-checked at ledger `:310-323`, `TU:122`
  and parent row 17); IF.2's check grepped a phrase that is gone (lens B 8; lens C 5); eleven
  and seven where the sibling has twelve and eight (lens C 6; lens B 3b); question 6 credited
  the spec with a new root (lens C 7, re-checked at `P2:1164`); the spec cites pointed at
  headings; "one random 32-byte key per install" is not shown by the lines cited; IF.1 and
  IF.5 each wrote four files (lens C 11).
- The identity-and-pairing plan's M3.1 gate does not name IF.3 for question 10 (lens B 5).
  Re-checked: its M3.1a line does carry "open question 3 only if D1 says no" (`:366-368`), so
  the gap is the missing order between the D1 build and IF.3's walk. The fix is that plan's.
**Dropped:**
- Lens B 2, the part that says question 6's "carry on under the same root" contradicts the
  2026-07-09 principle, and that `TU:123` may too. Not established: the spec's own wording of
  that decision restores "the backed-up parent-key material" and rotates to "a fresh device
  key" (`P2:1164`), and its ladder lists a kept artifact holding a full-entropy value as a
  rung (`P2:1166`). Whether the two records are one design or two is not this plan's to say; it
  is put to the owner as pair 2 (question 6, part a).
- Lens C 2, the fix "drop V19". The row is kept and rewritten to what the parent says now,
  because IF.4 and IF.2 close two bullets it names.
- Lens A 6, the fix "a carried column per answer in section 6". Not applied as written: a
  table would be a fourth file in every IF.7 run. Carried state is read by grep (agent
  decision 17).
- Lens A 1 and lens C 9, the alternative fix "state that a late probe result adds a
  superseding item" as the only rule for question 10. Kept as the general late-result rule, but
  question 10 is ordered behind the build instead, as the main session's brief directs.
**Changed:**
- § Decided already: items 9 to 12 added with the register's quotes (a lost device is the
  two-phase ban of the lost client; no backup is social or a new persona; the helper is always
  blind and recovery is a separate role; rotation-key custody is pluggable). Items 5 and 6
  labelled for whose words they are. Three pairs shown side by side, each to be asked as
  "which stands": the 2026-06-16 seed and `TU:94` (question 1); the 2026-07-09 Case 2 and
  `TU:94`, `TU:123` (question 6 part a); the root as a did:webvh identity with a two-ended
  link, and `TU:94`, `TU:123` (question 14).
- Questions 5, 6 and 14 rewritten: the decided parts are no longer asked; the pairs ask only
  which stands; what neither record covers stays open (the release question and who authors
  the ban; a stolen root; what paired people see; the published record). Question 6's "new
  root that the old one vouches for" is no longer credited to the spec.
- Question 21 added (PHASE-GATED, IF.5): who owns which half of the account-to-persona
  binding, this plan or the product-shell plan's phase S3. IF.5a walks it first; IF.5 Risks,
  IF.D1, IF.D3, the Problem Statement, Documentation Impact and V27 name S3.
- § Delivery shape: the site build's rules for the note and a `--check` run before each pull
  request; a consumer waits on an answer by id; a merged answer is never reverted; one
  supersession rule for every section and for a late probe result; pull requests per walked
  section and per IF.7 run.
- Phase 0: IF.D1 reads the register, the spec's recovery and revocation sections, both copies
  of the identity note, E12, E64 and S3. IF.D2 is three parts, each named before the question
  it serves: D1's read half, D5 in its own words plus one export question, D8's code half; the
  M0.1 half of D8 is recorded as waiting on IF.4. IF.D3 reads S3 and connect's pointer note.
- IF.3 depends, for question 10 only, on the recorded result of the D1 build; its table gains
  a row for a persona-issued capability. Question 8 carries the two extra cells.
- Question 12's options state what each leans on. Question 13 says row 17 is a direction.
- IF.1 split into IF.1a (the walk) and IF.1b (the pointer in `multi-device.md`); IF.5 into
  IF.5a and IF.5b (the pointer on E120); each new part has its own fields. IF.7 runs per merged
  section, has a per-answer check that cannot pass empty, files a stub where a build task is
  owed, and gains IF.7c (social-app, helpers, product-shell). IF.7a names people 7 and 8 and
  identity-and-pairing 12. IF.2's check names four literal strings and a state word. IF.4 and
  IF.2 close the parent's two re-pointed bullets. IF.4 creates the note everywhere it is said.
- Verified Assumptions: V8 to V11 cite the paragraphs, not the headings; V14 no longer claims
  where the key comes from; V18 and V19 cite parent rows by number and say what the parent
  says now; V23 to V31 added. The Problem Statement's counts corrected to twelve and eight.
- Agent decisions 10 to 17 added; decision 4 reworded for IF.D2's new scope.
**Confirmed:**
- Every quote in § Decided already items 1 to 8 matches `TU:93, 94, 122, 123` and parent rows
  16, 33 and 39 (lens B 1; lens C 1), re-read at `TU:91-94, 119-123, 138` in this pass.
- The ledger quotes "8", "12", "I think 5 and that includes 4 potentially?" and the two agent
  decisions on P1-4 and P1-7 match `ROADMAP-DECISIONS.md` (lens B 2), re-read at `:837-900`.
- Question numbers agree both ways with identity-and-pairing, delivery-engine, spec-proposals,
  connections and people (lens B 3; lens A 10), re-read by grep in each sibling.
- V13, V15, V16 and the `DeviceId` count of 156 lines in 19 files (lens C 4, 5): not re-run in
  this pass; taken as the reviewer's reading and left as Pass 1 verified them.
- The session-state plan has no line on a persona, a root or E120 (lens B 7): `grep -c -i`
  returns 0.
- No worktree named `persona-identity` exists and only pull requests croft 39 and discovery 89
  are open (lens B 6; lens C 9): not re-run against GitHub in this pass; the main session
  holds that state.
- An unanswered read does not stall a walk, and a paused walk is visible in the note (lens
  A 11, 13).
**For other plans or tooling (not edited here):**
- identity-and-pairing: its Documentation Impact says the note is created by "IF.1" (it is
  IF.4); its out-of-scope paragraph says IF.7a adds a build task "with full fields" (IF.7 files
  a stub); its agent decision 14 should order the D1 build before this plan's IF.3 walk of
  question 10; its gates read "sections … WALKED" where this plan now gates on answer ids.
- delivery-engine: D8 should say its M0.1 half is read after IF.4, and that IF.D2 runs the
  code half only.
- social-app: no pointer yet for questions 3 and 15 here (IF.7c adds them after the walks).
- product-shell-adoption: phase S3 does not name this plan, and its write-set names ADR 0004,
  which is taken; both wait on the owner's answer to question 21.
- parent: open question 19's two re-pointed bullets are closed by IF.4 and IF.2; nothing is
  owed before the walk.

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits
re-checked and committed by the main session.
Deliverable: one design note, `alpha/thinking/identity-flows-from-the-persona.md`, with six
walked sections in which every identity question the family's plans wait on is answered in the
owner's quoted words under an answer id; observed when each consuming plan's open question
cites that id (a grep per id per consumer, 0 everywhere today) and the pull request's
`build + broken-ref gate` job is green.
Spot-check: discovery worktree HEAD `0b2478b`, croft worktree HEAD `4dd0435` (origin/main
`1c3be6b` and `a5a154f`, unchanged). Since Pass 2's vetting read: one discovery commit (this
plan's Pass 2) and eight croft commits (the second passes of six siblings, one follow-up to
the helpers plan, and the people plan's third pass). Re-opened: `croft:ffi/src/session.rs:118-144` and
`croft:ports/store-redb/src/fold_derived.rs:278-292` (lines as cited);
`croft:docs/adr` (0001 to 0004) and no `croft:docs/proposals`; `site/build.py`,
`site/resolver.py`, `.github/workflows/pages.yml:18-34`; parent rows 8, 16, 17, 27, 30, 32, 33,
39, 40, 46 and 58; the identity-and-pairing, people, delivery-engine, social-app, helpers,
connections and product-shell plans wherever they name this plan. Read in full for the first
time by any pass of this plan: `alpha/plans/2026-07-09-proof-experiments-a11-and-recovery.md`
(670 lines), `P2` §7.6.12 (`:1507-1513`), `P2` §7.3.9 whole (`:1156-1176`),
`alpha/Proofs/lineage-groups/T1_LINEAGE_CREDENTIAL_FINDINGS.md` (64 lines), and
`beta/DECISIONS.md` again (185 lines by `wc -l`). The identity-and-pairing plan was being
edited by another session during the read; it is cited by heading. No design question was
answered and no recommendation was added.
**TDD ordering:**
- No task writes code, so the test-first rule is applied to the wiring checks: a new common
  field has every task run its check before writing and record the failing result, stop if it
  already passes, and run it again after (agent decision 20).
- Each wiring check now says what it returns if the work is missing or wrong, and what it
  returned today.
- IF.8 had no check; it has one (a line per question 1 to 22 compared as a set, the ledger's
  ids against the merged note's, the worktree gone).
**Tests that can fail:**
- Dry-run today, with results: the note does not exist, so every grep over it exits 2 ("No
  such file or directory"), which the plan now names as a failure and not a zero; IF.1b's
  grep over `alpha/thinking/multi-device.md` returns 0; IF.5b's over `alpha/ROADMAP_TODO.md`
  returns 0, and row E120 is `:252`; IF.7's `grep -c 'IF-[0-9]'` returns 0 in each of the nine
  consumer files and the parent; `grep -n 'DeviceId' croft:TODO.md` returns 0 lines; the
  `DeviceId` count is still 156 lines in 19 files; the session-state plan's count is 0; the
  parent's count for V19 is 15; `grep -n 'alpha/plans' site/build.py` returns nothing;
  `alpha/thinking/` holds 44 files; no worktree `persona-identity`; open pull requests are
  discovery 89 and croft 39 only (`gh pr list`, read-only).
- `python3 site/build.py --check` could not be run: the `markdown` module is not installed
  under any `python3` here and nothing was installed. The gate's rules were confirmed by
  reading the resolver instead, and V26 says "not observed".
- Quotes: a script compared 56 quoted strings of § Decided already, the pairs, the questions
  and the Verified Assumptions with their source files; 55 matched and one was a paraphrase in
  quotation marks (V28, reworded). A second run over the 46 strings this pass added matched
  all. The same check is now IF.D1's check on the note's opening table.
- Counts replaced by sets or distinct ids: IF.1a, IF.2, IF.3, IF.4, IF.5a count distinct
  answer ids against ANSWERED entries; IF.6 is a `diff` of two id lists plus `uniq -d`; IF.3
  compares seven row labels as a set and fails on a cell that reads "open".
- A check that a stub would pass: "status line reads WALKED" alone. Every walking task now
  ends with a read by set of the ledger's ids and words against the note's.
- IF.2's four literal strings: made plausible by naming where they are written (a table
  "Items other plans sent here" at the end of section 2), so the check does not depend on
  prose wording.
- IF.7 writes down the (id, consumer) pairs it owes and greps each before editing, expecting
  0; a pair already at 1 stops the run.
- Mutation testing: stated as not applicable, with the reason (no logic is written).
**Observability:**
- No runtime behaviour changes. In place of logging, a common field names the three records
  each task leaves in its pull request (the section's `Status:` and per-question lines, the
  parent's row numbers, an Execution Log line with ids, pull request and merge commit).
**Debugging readiness:**
- Three checkpoints added: after Phase 0 (the table against § Decided already and § Open
  Questions), after each section's merge (its IF.7 run), before IF.6 (the set of ANSWERED
  ids). A task with no Execution Log line has not run.
- A fourth entry state, `NOT ASKED`, for question 10 alone, so section 3 can reach WALKED when
  the D1 build says yes; the wait on that build is shown not to deadlock (it waits on the
  parent ACCEPTED only, by that plan's agent decision 22).
**Validation calibration:**
- Narrow for every task, as declared; unchanged. No task writes to an external system; the
  only outward acts are pull requests, which the workspace rules cover (push and open, ask
  before merging).
- The site gate's local run has a stated precondition and a stated way to fail loudly when
  the dependency is absent; the pull request's job is the run that binds.
- Write-sets: IF.1a, IF.2, IF.3, IF.4, IF.5a, IF.6 three files each; IF.1b and IF.5b one;
  IF.7a, IF.7b, IF.7c three each. The supersession rule's `TODO.md` row was a possible fourth
  file for IF.7a and IF.7c; it is now written by IF.7b, whose write-set holds that file.
**Concurrency honesty:**
- Map confirmed; sequential plan. No parallel set is worth declaring: the three Phase 0 reads
  all write into this file, and every design task writes the one note.
**Discovery (if Phase 0 exists):**
- IF.D1: partly resolved now. Read: the register, §7.3.9, §7.6.12, the recovery experiments
  plan, the 2026-06-16 decision in full. Results V34 and V35, item 13 of § Decided already,
  the reuse rule in item 9, the second half of pair 1. It gained a check that can fail (the
  quote check). Still to read at execution: the true-up's whole owner-decision list, the
  parent's log and the ledger as a table, both copies of the identity note and the resilience
  note beyond the cited lines, rows E12 and E64, croft's 2026-09-08 pairing decisions, ADR
  0003. Disposition keep-as-fixture, unchanged.
- IF.D2 part (a): resolved now by citation (V32): on openmls 0.8.1 identity bytes can carry a
  root-signed proof, checked by the application; the credential content has no bound at the
  type. What remains is the D1 build, another plan's. Part (c): resolved now by reading (V33):
  the resolver port and its registry can hold several devices under one principal and nothing
  feeds them one. Part (b): not run; it is a read of the platform's published documentation,
  an accepted source under the global rules, left to execution. Disposition throwaway,
  unchanged.
- IF.D3: not resolved now (it reads the connect repository and two notes in full).
  Disposition keep-as-fixture, unchanged. It reads the did:webvh method from the notes only,
  and says so; the walk of question 14 therefore rests on notes, as the task already states.
**Coherence:**
- Open questions checked against the record for whether each was already decided. Found
  decided and moved: where a backup may be kept, and the three rules on it (item 13; question
  2 no longer leaves it implied). Found decided in part and stated as facts, the question
  kept: question 5 part b (no second mechanism; the author of the ban is not on record);
  question 20 (one app in the end, parent row 46); question 18 (spec proposals go through a
  walked proposals document, parent row 39). Found not decided, with the nearest record now
  shown: question 6 part b (a stolen root), question 9 (clocks: parent row 8, `TU:120, 122`),
  question 17 (the record implies a persona needs no external identity; no sentence of the
  owner's says so). Questions 1, 3, 4, 7, 8, 10 to 16 and 21: no deciding record found in what
  was read.
- "Which stands" questions checked for leaning. Pair 1 quoted only the seed half of the
  2026-06-16 decision; the same decision also has a root key that signs in the live path, now
  quoted. Question 6 part a gave the one-design reading two supports and the two-design
  reading none; each now has the spec's words.
- Question 21's options checked against the product-shell plan's phase S3 and its owner
  answers. Option (c) would move the choice of the fact's shape out of S3's ADR, which the
  owner assigned to that ADR on 2026-08-26; the question now says (c) supersedes that answer
  and is put as superseding. Options (a) and (b) leave it standing.
- Carried in from sibling vettings (ledger, "From identity-and-pairing vetting" and "From
  people vetting"): sixteen open questions there, not twelve; question 22 added (that plan's
  13); the card's-chat-section cell and the "binds" cell in IF.3 (that plan's 14 and its D1
  build); question 14 names M3.5b; D5's widened scope in IF.D2 part (b); questions 6, 15 and
  17 now say "informs" where they said "gates" a people-plan task (agent decision 21).
- Scope: nothing found that does not serve the deliverable. The note's format rules are the
  smallest set the checks need.
- Hedges: none found in live text (searched "consider", "may need", "TBD", "grep to
  confirm", "probably", "likely"). The one "not run" (the site check) is now a stated result.
- Superseded text replaced in place: the status line, the count of the sibling's questions,
  V26, V28 to V30, the "Not verified" paragraph, IF.3's reference to agent decision 14, the
  people-plan gates, § Next pass.
**Documentation impact:**
- Every file in § Documentation Impact has a task that edits it, in the task that makes its
  reference stale; no closing docs task. `alpha/README.md` draws a partial tree of the
  thinking notes and is owed nothing. Reverse search for answer ids re-run (0 in ten files).
**For other plans or tooling (not edited here):**
- identity-and-pairing: its open question 13 should say it is walked in this plan's IF.2 as
  question 22, and its question 14 that it is a cell of question 8's walk; its Documentation
  Impact still says "its IF.1 creates it" (it is IF.4); its out-of-scope paragraph still says
  IF.7a adds a task "with full fields" (IF.7 files a stub); its M3.1 gate names sections
  WALKED where this plan gates on answer ids.
- social-app: its open question 9 (a first-run screen) and this plan's question 3 touch; a
  cross-reference there is IF.7c's, after the walk.
- people: if the owner overrides its decision that no PP task waits on this plan, questions
  6, 15 and 17 here change back to "gates".
- product-shell-adoption: phase S3's write-set names ADR 0004, which is taken; it does not
  name this plan. Both wait on question 21.
- discovery site: `site/build.py:16` and `site/README.md:109` say `markdown==3.7`;
  `site/requirements.txt` pins 3.8.1.
**Needs the owner, or a restructure:**
- No restructure is proposed. One thing is the owner's to see: question 22 is a new owner
  question in this plan, and its option (b) would add design work to IF.2 that no pass has
  reviewed; the plan says that work gets the gap-analysis step and the quality gates before
  it is walked.
**Confirmed ready:** yes, to start, and nothing starts before the parent plan is ACCEPTED
(the parent's own question, ledger P1-1). No owner question of this plan is BLOCKING.
PHASE-GATED, each walked in and gating the end of the task named: IF.4, questions 12 and 13;
IF.1 (IF.1a), questions 1, 2 and 3; IF.2, questions 4, 5, 6, 7 and 22; IF.3, questions 8, 9,
10 (asked only if the D1 build says no) and 11; IF.5 (IF.5a), questions 21 (first), 14, 15,
16 and 17; IF.6, question 18. ADVISORY: question 20. Settled by agent decision and open to
override: question 19.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22
Run by a fresh agent with no part in writing this plan, from the worktree ledger
(`ROADMAP-DECISIONS.md`: every "for other plans" bullet, "Pass 2, carried items for other
plans", and "State: ALL THREE PASSES DONE") and from the newest Review Log entry of each of
the eleven sibling plans, each read as it stood on disk on 2026-12-22. Only this file was
edited. No design question was answered.
**Found:**
- The identity-and-pairing plan now carries seventeen open questions: its own third pass
  added question 17 (a rule for the archive's passphrase), which is that plan's own to walk
  and names nothing here. The Problem Statement here still said sixteen.
- One disagreement that the texts do not settle, left as it is. This plan asks "what does a
  restore give back inside a group" once, here, as question 22 in IF.2, and carries the
  answer to the identity-and-pairing plan's open question 13 by IF.7a (agent decision 18).
  That plan's § Next pass lists its question 13 among the questions that are "this plan's
  own to walk", and its question 13 sends here only the design of its option (b). The ledger
  supports both readings ("IF.2 needs the restore-into-groups question"; and question 13
  listed as a new owner question of that plan, with only its question 14 marked as walked
  here). Which plan's walk asks the choice between options (a) and (b) is for the main
  session to rule; the question's text and options are the same in both plans, so nothing
  is asked twice with different words.
- Every item the ledger records for this plan was already applied by this plan's Pass 3:
  from the people vetting (questions 6, 15 and 17 say "informs"; IF.7a reaches people
  questions 7 and 8) and from the identity-and-pairing vetting (IF.D2 reads the June proof,
  V32; question 22; IF.3's client credential and card rows; question 14 names M3.5b). The
  people plan's Pass 3 line "Still disagreeing: the persona-identity plan says its question
  17 gates PP.1a and PP.3" is no longer true of this file: question 17 says it informs
  them.
- The carried items have no instance here: no device tag, no dry-run tag and no "results
  file" outside the Review Log (`grep -c 'device:\|croft-social-dry\|results file'`
  returned 2, both in the Pass 1 entry that records the same search).
- Branch protection on croft main (the owner's answer of 2026-12-22: on for the code checks
  gate, core-purity and ports-and-ffi, with the security scans and the macOS job advisory):
  this plan asks no question about it and makes no promise about a merge being stopped
  (`grep -n -i 'branch protection\|nothing stops\|cannot merge'` returned nothing), so no
  wording changes. Its croft pull requests (IF.7a, IF.7b, IF.7c) edit plan files and
  `TODO.md` and are bound by those required checks like any other.
**Changed:**
- Problem Statement, item 1: "sixteen open questions" is now "seventeen". The eight design
  questions named there (its 2 to 7, 9 and 11) and the three sent here (its 12, 13 and 14)
  are unchanged.
- V28: a dated note that the count is seventeen since that plan's third pass. The row is
  otherwise the record of what Pass 3 read and is not rewritten.
**Confirmed:**
- Every sibling task id this file cites exists in the sibling under that id today, found by
  grep for the task's heading: identity-and-pairing D1, D5, M3.1 and M3.1a to M3.1d, M3.2a,
  M3.2b, M3.4a, M3.5a, M3.5b, M3.5d, M3.6, M3.7a, M3.7b, M3.9, its open questions 2 to 7, 9
  and 11 to 15 by number and subject, and its agent decisions 2, 14, 17 and 22;
  delivery-engine D8, M1.15, M1.15a, M1.5, M1.5a, M2.7 and its open question 3 (M2.7 is now
  parts M2.7a to M2.7d under the same id; no one part is named for an added device, so
  question 5 keeps citing M2.7); spec-proposals M0.1 (not split) and its open question 10;
  connections C6c and its open question 7; people PP.1a, PP.1b, PP.2a, PP.2b, PP.3, PP.4,
  its open questions 4 and 6 to 8, and the agent decision quoted in V29; social-app A0 (flow
  2 is onboarding) and A4, and its open questions 8 and 9; helpers open question 1. Parent
  rows 8, 16, 17, 27, 30, 32, 33, 39, 40, 46 and 58 each exist, the two "OPEN, re-pointed"
  bullets of its open question 19 still stand, and V19's count is still 15.
- Quality gates re-checked on the changed lines: both are a count in prose. Dependencies are
  still acyclic (no Depends-on line changed); every write-set is still within three files
  (none changed); nothing here depends on moved work.
- Verdict unchanged: ready to start once the parent is ACCEPTED; no owner question is
  BLOCKING.
**For other plans or the main session (not edited here):**
- identity-and-pairing: its open questions 13 and 14 still say no question here asks them
  (they are question 22 and a cell of question 8's walk); its question 1 says this plan has
  twenty design questions (it has twenty-two); its Documentation Impact still says "its IF.1
  creates it" (IF.4 does); its out-of-scope paragraph still says IF.7a adds a task "with
  full fields" (IF.7 files a stub); its gates still name sections WALKED where this plan
  gates on answer ids; and the disagreement above on who walks its question 13.
- people: the "Still disagreeing" line of its Pass 3 entry can be closed.

### Spec alignment pass — 2026-12-22

Applied by a fresh agent from the worktree file `ALIGNMENT-ITEMS.md` (items AL-1 to AL-59 and
its minor rows) under the owner's instruction of 2026-12-22 (parent decision 69), and from the
owner's answer on AL-32 the same day (parent decision 75). Every spec line cited was opened
and its words confirmed before it was written here. No task id and no question number
changed; no owner quote in § Decided already was reworded; no spec file was edited.

- AL-3 and minor row 18: V36 marked stale; question 9 no longer says the clock rule is held.
- AL-17: question 15 reworded; the two "verified" options struck.
- AL-19: question 13 gains the spec's bounds on "primary".
- AL-23: question 9 answered by citation; the time-limit and count options struck; what is
  left is the owner's confirmation of the declared dial.
- AL-25: questions 1, 8 and 10 state the spec's answer (devices sign; the root certifies).
- AL-26: IF.2 and IF.3 cite the admission rules A1 to A8, each with a check.
- AL-27: question 22, "can open nothing sealed before it rejoined" scoped to live-plane keys.
- AL-28: question 4 gains the spec's add-a-device path, the cite beside the copy option, and
  the third shape.
- AL-29: item 9 and question 5 say "revoked"; question 5 part b narrowed to the missing
  client-scoped removal kind, which is filed with the spec-proposals plan.
- AL-30: question 22, the "someone must add the new client" fact corrected; option (a) named
  as declaring door C.
- AL-31 and minor row 14: question 12 (what the ring is, is the spec's; option 1 labelled an
  interim non-conformance); "by default" restored in Reasoning.
- AL-32 (parent decision 75): § Decided already item 15; pair 3 gains P2:510 and the ruling;
  point a of question 14 marked decided.
- AL-33: question 6 gains the spec's facts on a new root.
- AL-34: question 17 closed by citation; § Decided already item 14; the `CITED` entry form
  (agent decision 23); IF.4's and IF.5a's checks updated.
- AL-36: question 22 asks whether the archive carries the token and the re-provision material.
- AL-57: IF.6 has four homes; `profile row` added, with its check.
- Minor rows 15 to 17: question 7 (the rename is decided); questions 2, 3 and 16 gain bounds;
  the device-group trust dial is noted in question 12, and IF.3 names the correlation cost.

Not applied, and why:
- AL-28: the two reports differ on how firmly the spec rules out copying the root to a second
  device. The copy option is kept and shown with `P2:1164` beside it; it is not struck.
- Minor row 17 asks for a question on the device-group trust dial. Question numbers are the
  owner's walk; no question is added. The dial is recorded as a fact in question 12.
- V28 to V36 and earlier Review Log entries are dated records and are left, except the one
  note on V36.
- The disagreement recorded on 2026-12-22 about which plan walks question 22 is untouched.

Awaiting the owner: nothing from the items first held. From this pass, inside the walks that
already exist: the dial of question 9, what is left of questions 5, 8, 13, 15 and 22, and
point b of question 14.

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery/alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`

- **Plan path:** as above. **Pass file:** `skills/phase-plan/execute.md` (its § Discovery
  Exemption is read before Phase 0). The planning passes are complete: Pass 1 with its
  gap-analysis step, Pass 2, Pass 3 (2026-12-21).
- **Base:** discovery `origin/main` `1c3be6b` (re-check: `git -C <discovery worktree> rev-parse
  origin/main`), worktree HEAD `0b2478b` when Pass 3 read it; croft `origin/main` `a5a154f`,
  worktree HEAD `4dd0435`. The plan itself is on `claude/drystone-apply`, pull request 89, not
  yet merged (croft 39 carries the sibling plans). **Branch and worktree for the walk:** a new
  worktree `worktrees/persona-identity/discovery`, branch `claude/persona-identity`, cut from
  `origin/main` after pull request 89 is merged, with a `FEATURE.md` and the walk ledger beside
  it. It does not exist today (`git worktree list`, run in Pass 3). The family is twelve
  plans.
- **Before the first task starts:**
  1. The parent plan is ACCEPTED (its M0.6). Every task here waits on it, Phase 0 included
     (ledger P1-1, "12"). This is the only thing that blocks the start, and it is the
     parent's question, not one of this plan's. Met 2026-12-22 (parent decision 66).
  2. Pull requests discovery 89 and croft 39 are merged, so the plan and its siblings are on
     main.
  3. No owner question of this plan is BLOCKING. Since the spec alignment pass of 2026-12-22
     question 17 is closed by citation, question 9 is narrowed to one dial, and point a of
     question 14 is decided. Questions 1 to 16, 18, 21 and 22 are PHASE-GATED,
     each by the walk that asks it; question 20 is ADVISORY; question 19 is settled by agent
     decision and open to the owner's override at the start of the first walk.
- **Order of the first tasks:**
  1. IF.D1: finish the reading Pass 3 did not do (its "Still to read" line), build the table,
     run the quote check, and fix in this file any decision the table finds that is still
     asked.
  2. IF.D2: part (b), the read of the platform's documentation; parts (a) and (c) are
     answered (V32, V33) and are re-read for drift only.
  3. Checkpoint 1: the table against § Decided already and § Open Questions.
  4. IF.4, walked first: create the note, then question 12, then question 13, one per
     message. Its wiring check is run before writing and must fail.
  5. IF.7 for section 4 (delivery-engine open question 3, spec-proposals open question 10).
  6. IF.D3 may run at any point before IF.5a. Then IF.1a, IF.1b, IF.2, IF.3, IF.5a, IF.5b,
     IF.6, each followed by its IF.7 run, and IF.8.
- **Locked decisions:** § Decided already, items 1 to 15; parent decisions 68 (the clock rule)
  and 75 (the root key is the identity); the owner's choice that this is its
  own design-only plan (ledger P1-3, "8"); that every task here waits on the parent ACCEPTED
  (P1-1, "12"); that the people plan is the home of the social graph and the connections plan
  stays PARKED (P1-2); the parent's decisions 8, 16, 17, 27, 30, 32, 33, 39, 40 and 46; the
  owner's answers recorded in the product-shell plan for its phase S3 (the ADR decides the
  fact's shape; the proposal lives in croft). The three pairs shown side by side are not
  locked either way: they are the owner's to rule on.
- **Open items:** the owner's questions, by the task that walks each (§ Open Questions has the
  full text): IF.4 walks 12 and 13; IF.1a walks 1 (pair 1), 2 and 3; IF.2 walks 4, 5, 6 (part
  a is pair 2), 7 and 22; IF.3 walks 8 (with three extra cells), 9, 10 (only if the D1 build
  says no) and 11; IF.5a walks 21 first, then 14 (point b of pair 3), 15 and 16 (17 is closed by citation); IF.6 walks 18;
  question 20 is ADVISORY. Agent decisions 1 to 22 are open to override; 18 to 22 are new in
  Pass 3. The items "for other plans" in the Pass 2 and Pass 3 entries are not made in those
  files by this plan. One item from the reconcile of 2026-12-22 is the main session's to
  rule before IF.2's walk: whether question 22 is asked here (agent decision 18) or in the
  identity-and-pairing plan, whose § Next pass lists its question 13 as its own to walk.
- **Standing commit OK:** none recorded for this plan.
- **Risks carried into execution:**
  1. `python3 site/build.py --check` has never been run against a note by this plan's
     authors or reviewers (V26); the first section's pull request is the first observation of
     that gate on this note.
  2. The D1 build belongs to the identity-and-pairing plan; if it has not recorded its four
     results when IF.3 starts, question 10 and the "binds" cell stay open and section 3 stays
     DRAFT.
  3. Sibling plans were being edited while Pass 3 read them; V28 to V30 are re-read at the
     start of execution.
- **Deliverable of execution:** the design note with six WALKED sections, every answer
  carried into its consumer by id, and this plan closed by IF.8. **Done when:** § Phases,
  Exit.
