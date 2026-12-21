# Identity flows from the persona — the design the identity work builds from

date: 2026-12-21
**Status: DRAFT.** Pass 1 and its gap-analysis step done 2026-12-21, and the owner's Pass 1 walk
answers applied the same day; next Pass 2. Nothing below is started. The messaging family is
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
   eleven open questions, of which seven are design questions with no design behind them: how a
   second device joins a persona, which key signs an invitation, what makes an invitation stale,
   what the credential type is if a bare one cannot carry the proof, who owns the card's format,
   whether a release may add devices with no way to revoke one, and who carries the rename of
   `DeviceId`.
2. Work before the third milestone is deciding identity by accident. The delivery-engine plan
   needs "a persona's own devices" (the ring) and a primary device in the first milestone, and
   the spec-proposals plan proposes a signed primary-device statement, while who signs anything
   for a persona is exactly the undecided thread.
3. The design reaches past messaging and has no single home. The mapping of an atproto account
   to the persona root is what will later let the people plan treat a follow and a pairing as
   two connections to one person, and what calling needs to relate a caller's account to a
   persona. Today croft has one random 32-byte key per install, and principal and device are
   the same bytes (`croft:ffi/src/session.rs:123-126, 137-138`).

The name also caused confusion: several plans wrote "the identity plan" and meant the
identity-and-pairing plan. This file is the plan true-up item 42 named. The identity-and-pairing
plan is its first consumer.

## Approach

One design note, `alpha/thinking/identity-flows-from-the-persona.md`, written section by section.
Each section states what the owner has already decided, with the quote; then lays out each open
design question in plain English with the facts, the options and their consequences, and the
sibling task that waits on it. The owner is walked through the questions one per message; each
answer is quoted in the committed note and gets a row in the parent's Decision log. A section is
DRAFT until its walk ends, then WALKED. A consuming plan may build from a WALKED section only.

The plan designs nothing the owner has not decided. Where two earlier decisions appear to pull
apart, the plan shows both and asks; it does not reconcile them.

Six design tasks: the root (IF.1); devices joining and leaving (IF.2); which key signs what
(IF.3); the ring and the primary device, and what the first milestone may use before signed
credentials exist (IF.4); external identities such as an atproto account (IF.5); and where each
answer is recorded, in the spec or outside it (IF.6). Then the answers are carried into the
consuming plans (IF.7) and the plan closes (IF.8).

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
(`P2:190`, §4.5.1), a persona is one key-lineage (`P2:246`, §5.2), a persona's devices form a
lineage-restricted device-Group (`P2:760`, §6.6.5), and recovery restores parent-key material
and rotates the lineage forward (`P2:1156`, §7.3.9, mechanism pending). Whether any walked
answer should later become spec text is itself a question for the owner (IF.6), asked per
answer, not assumed.

**Why the note lives in `alpha/thinking/`.** That directory is the repository's exploratory tier
and already holds the three notes this design continues (`alpha/thinking/multi-device.md`,
`cross-platform-identity-provenance.md`, `plc-identity-resilience.md`). The site build
discovers every markdown file under it (`site/build.py:237-248`), which `alpha/plans/` does not
get. Decided by agent; see Open Questions.

**Alternatives rejected.** (a) Answering the sibling plans' questions in place, one plan at a
time: rejected because three of them are the same question seen from different tasks (who
signs; whether the root leaves the device that made it), and separate walks would produce
answers that disagree. (b) Writing the design as a croft ADR set: rejected for now because an
ADR records a decision already made, and these are not made; IF.6 asks which answers become
ADRs. (c) Running the library probes first and designing after: kept as Phase 0 for the facts
that bound the options, not as a substitute for the walk.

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
Anything not listed is unverified.

| # | Fact | Evidence |
|---|---|---|
| V1 | The owner's framing of the root and the client assertion, ending "I don't want to pollute the spec at this point" | `TU:93` (true-up owner decision 12), quoted in § Decided already, item 1 |
| V2 | The root is a user-generated keypair and the one backup; the root signs each client credential; signing chosen over derivation; the atproto DID maps to the root through a did:webvh document; "DID = locator, root = standing"; §5.2 unchanged; direction recorded outside the spec | `TU:94` (decision 13) |
| V3 | Persona-issued capabilities: one issuer, one key; revocation is the issuer deleting or rotating its own grant | `TU:122` (decision 41, A11a) |
| V4 | The archive is the floor for disaster recovery, carries the root and the signed identity mappings; this plan is named; decisions 12 and 13 hang off it | `TU:123` (decision 42) |
| V5 | The rename of `DeviceId` to the spec's "client" is filed as a croft TODO | `TU:91` (decision 10). No TODO row carries it: `grep -n 'DeviceId' croft:TODO.md` returns 0 lines (run at croft worktree HEAD `9053ca0`), as the identity-and-pairing plan's open question 2 records |
| V6 | The true-up lists this plan under new work for discovery | `TU:138` |
| V7 | The published record is the owner's noun for what one persona publishes about itself | `TU:119` (decision 38) |
| V8 | The spec: the principal key is its own certificate authority for its clients; adding a client is a deliberate act the principal attests | `P2:190` (§4.5.1, second paragraph) |
| V9 | The spec: persona, client, device defined; quorums count personae resolved by lineage, never clients | `P2:246` (§5.2) |
| V10 | The spec: a persona's devices form an ordinary Group whose admission requires proof of descent from the rooting key | `P2:760` (§6.6.5) |
| V11 | The spec: losing one device is ordinary expulsion; losing all with a backup restores parent-key material and rotates the lineage forward; mechanism deferred | `P2:1156` (§7.3.9) |
| V12 | An earlier decision (2026-06-16): live path uses independent device keys bound logically; an optional seed is reserved purely as a lose-all-devices backup | `alpha/thinking/multi-device.md:165-170` |
| V13 | croft today: the leaf credential's identity bytes are the 32-byte `PrincipalId`; ciphersuite Ed25519 | `croft:ports/keylayer-openmls/src/identity.rs:1-6, 14` |
| V14 | croft today: principal and device are the same bytes, called "an S0 simplification and not the end state" | `croft:ffi/src/session.rs:123-126, 137-138` |
| V15 | croft today: `PrincipalId` and `DeviceId` are each defined twice | `croft:core/social-tree-core/src/model.rs:62, 74` and `croft:core/social-tree-core/src/ports/mod.rs:20, 24` |
| V16 | croft's key-layer ADR names the custody seam and does not design it | `croft:docs/adr/0003-keylayer-port.md:110` |
| V17 | The DID to persona-key binding is a filed roadmap item: "a recorded human act … never a lookup" | `alpha/ROADMAP_TODO.md:252` (E120) |
| V18 | Parent decisions that bear on identity: the recipient's ring decides delivered, primary by default (16); a non-primary acknowledgement is its own status (17); `croft-peer` is the ring's extra device (27); M3.1 gates on this plan's draft (30); revocation, rotation and invite expiry go to this plan by name (32); an unsigned invite is refused by default with a warned setting (33); scan, typed and archive pairings all count (39) | parent, Decision log rows 16, 17, 27, 30, 32, 33, 39 (`alpha/plans/2026-11-29-plan-async-messaging-base-case.md:394, 395, 405, 408, 410, 411, 417`) |
| V19 | The parent, as committed at discovery worktree HEAD `926a0d2`, still names this plan as "not written and is not one of the ten". That text is stale since this file was drafted; correcting it is the parent's own edit (ledger, persona-identity DRAFTED note), not this plan's | parent, order-table row 6 (`:164`) and open question 18 (`:478`) |
| V20 | The site build discovers every markdown file under `alpha/thinking/` and has no entry for `alpha/plans/` | `site/build.py:237-248`; `grep -n 'alpha/plans' site/build.py` returns nothing |
| V21 | No file of this name existed before this plan was drafted and the id prefix `IF.` was unused | At drafting (HEAD `549411d`): `git cat-file -e HEAD:alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md` exited 128, and `grep -rnE '\bIF\.[0-9]'` over `alpha/plans`, croft `plans`, croft `TODO.md` and `alpha/ROADMAP_TODO.md` returned 0 lines. At HEAD `926a0d2` the same `cat-file` exits 0: the file is this plan, committed as `6ee6724` |
| V22 | No design note of the planned name exists | `ls alpha/thinking \| grep -c identity-flows` returns 0 (44 files in the directory); the same at HEAD `926a0d2` |

Not verified, and carried as discovery tasks: what openmls 0.8.1 lets an application check on a
credential; where a key can rest on Android and whether it can be exported from there; what the
did:webvh method requires; what connect's contract says about a persona. None is assumed below.

## Decided already (stated, not reopened)

Each is the owner's, quoted from the record. The design note opens with this list.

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
   revocation is the issuer deleting or rotating its own grant (`TU:122`).
6. **Delivered is the recipient's ring's choice, primary by default.** *"what is considered
   "delivered" for someone shoudl be their self-device-ring choice w/ a default … default is an
   advertised "primary" device receives as delivered, then any self ring device maybe as an
   optin"* (plan decision 16). First-joined when none is named.
7. **An unsigned invitation is refused by default, with a setting.** *"I thikn it's a by deault
   w/ an ability to turn on b like enabling install via apk on android etc I think"* (plan
   decision 33).
8. **Every pairing counts, with its provenance shown.** *"they are legit pairings all, even if
   they have additinal context"* (plan decision 39).

One earlier decision is shown beside these and not reconciled here: the 2026-06-16 key-hierarchy
decision (`alpha/thinking/multi-device.md:165-170`) reserved a seed "purely as a
lose-all-devices backup" and kept derivation out of the live path. Item 2 above is consistent
with it on derivation. Whether the root of item 2 is that backup-only secret or a key in daily
use is IF.1's first question.

## Documentation Impact

Reverse search run 2026-12-21: `identity flows from the persona` — 4 lines in the parent, 5 in the
identity-and-pairing plan, 2 in the spec-proposals plan, 3 in `TU` (among them `:123`, `:138`), 0 in croft
outside `plans/` (`grep -c` per file). `the identity plan` — used for this plan in the parent's rows 30 and 32.

- `alpha/thinking/identity-flows-from-the-persona.md` — NEW. Created by IF.1; one section added
  by each of IF.1 to IF.6.
- `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (parent) — the family table gains
  a row for this plan (the family is twelve plans); order-table row 6 and open question 18 stop
  saying "not written"; rows 30 and 32 gain a gloss that "the identity plan" is this file; each
  walk adds Decision log rows. The first edit is the main session's (ledger, persona-identity
  DRAFTED note: "Sibling changes it needs"); later rows by IF.1 to IF.6 as answers arrive.
- `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` — `TU:123` and `TU:138`
  name this plan as future work. A pointer line is added by IF.8 (close-out) only, and only if
  the owner's IF.6 answer allows a note there; the true-up is otherwise not edited by this plan.
- `alpha/ROADMAP_TODO.md` row E120 — gains a pointer to the WALKED IF.5 section, by IF.5.
- croft `plans/2026-12-21-plan-identity-and-pairing.md`, `plans/2026-12-21-plan-delivery-engine.md`,
  `plans/2026-12-21-plan-people.md` — open questions closed and gates re-pointed, by IF.7a. The
  pointers from those plans to this file (which question here is which question there) are
  made earlier, by the main session's apply step of 2026-12-21, and are not IF.7's work.
- `alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`, croft
  `plans/2026-10-07-plan-connections-core.md`, croft `TODO.md` — by IF.7b.
- `alpha/thinking/multi-device.md` — a one-line pointer at §10.1 to the WALKED IF.1 section, by
  IF.1, so the older decision is read with the newer one.
- No file is renamed or removed.

## Delivery shape

- **Repository and branch.** discovery, in the worktree of whichever feature runs the walk; the
  drafting of this plan is on `claude/drystone-apply` (pull request 89). The walk itself gets its
  own worktree, `worktrees/persona-identity/discovery`, branch `claude/persona-identity`.
- **Pull requests.** One per walked section (IF.1 to IF.6), each carrying the note's section,
  the parent's new rows and this plan's Execution Log line; merge commits; push and open without
  asking, ask before merging. IF.7a is one croft pull request, IF.7b one croft and one discovery.
  A section never merges half-walked except marked DRAFT with a per-question state.
- **Gates.** discovery's CI: `build + broken-ref gate`, `test + clippy` per experiment,
  `security`. The site build does not read `alpha/plans/`, so its green says nothing about this
  file. It does discover the design note under `alpha/thinking/` (V20); what its `--check` mode
  verifies inside such a file is not established here and is a Pass 2 target. The checks that
  bind this plan's output are therefore the hand-run wiring checks in each task, and the
  consuming plans' own gates on "WALKED".
- **The owner's words.** The walk ledger beside the worktree's `FEATURE.md` is working state and
  is untracked. Every answer is quoted in the committed note; that is the record.
- **Calendar.** Each section needs the owner's time for a walk. Nothing else.
- **Rollback.** Before a consumer builds from a section: revert the pull request. After: an
  answer is changed by a new walked item that supersedes the old one by number, never by
  editing the quote.
- **Devices.** None. No task here touches a phone.

## Concurrency Map

All phases sequential, in the walk order IF.4, IF.1, IF.2, IF.3, IF.5, IF.6: each adds a section
to the same design note, and from IF.1 on each later section's options depend on the earlier
answers (who holds the root bounds how a device joins, which bounds who can sign). IF.4 goes
first because it needs only Phase 0's facts, and leaves one cell, who signs the primary-device
statement, for IF.3 to fill.

## Phases

A task here is the skill's "phase". Tasks produce document sections, not code, so each has a
wiring check in place of a wiring test: a command or read that fails if the section is not
connected to what consumes it.

### Phase 0: Discovery

- [ ] **IF.D1: What has already been decided about identity, and does any pair disagree?**
  - **Probe:** read `TU` § Owner decisions in full, the parent's Decision log, the ledger's
    walks, `alpha/thinking/multi-device.md` §10, croft's 2026-09-08 pairing decisions (cited by
    parent row 30) and croft `docs/adr/0003-keylayer-port.md`; build one table: decision, date,
    quote, source line, what it fixes.
  - **Success criteria:** the table in the design note's opening section; § Decided already
    above matches it row for row or is corrected; every pair in tension is listed as a question
    in the task it belongs to.
  - **Disposition:** keep-as-fixture (it becomes the note's first section).
- [ ] **IF.D2: What do the libraries and the platform allow?** Three facts bound the options of
  IF.1 to IF.3, and each is a probe a sibling plan already defines.
  - **Probe:** run, read-only, identity-and-pairing D1 (where openmls 0.8.1 lets an application
    refuse a credential and what a bare credential can carry), identity-and-pairing D5 (where a
    key can rest on Android, and whether a hardware-backed key can be exported, which decides
    whether "the root is the one backup" and "the root rests in hardware" can both hold), and
    delivery-engine D8 (whether a ring can be expressed before signed credentials). Record each
    result here with the source lines read.
  - **Success criteria:** each of the three answered yes or no with evidence, or recorded as
    "not answerable by reading" with what would answer it. An unanswered fact does not block a
    walk: the question is put to the owner with both branches stated.
  - **Disposition:** throwaway. The sibling plans cite the result as "persona-identity IF.D2"
    and do not repeat the probe.
- [ ] **IF.D3: What do did:webvh and the published record require?**
  - **Probe:** read `alpha/thinking/cross-platform-identity-provenance.md`,
    `alpha/thinking/plc-identity-resilience.md`, `TU:119` (the published record), E120, and the
    connect repository's contract and lexicon files for anything naming a persona or a root.
    Web sources are read only if the owner asks; the notes' own citations are listed.
  - **Success criteria:** a short list of what a mapping record must contain to be checkable,
    what is volatile (the notes mark native atproto did:webvh support as volatile), and what
    connect already commits to. Marked as read from notes, not from the method's specification.
  - **Disposition:** keep-as-fixture (it becomes the facts paragraph of IF.5's section).

### Design tasks

Common fields, stated once. **Call chain** for every design task: the owner's walk → an answer
quoted in the design note's section → a parent Decision log row → the consuming sibling task's
gate, which names the section. **Validation tier:** narrow for the document itself; the design
is validated only when a consuming plan builds and runs it, and this plan claims no more.
**Done when**, for each: (behavioural) a reader of the consuming task can find the decision it
depends on, in the owner's words, without this conversation; (verification) the task's wiring
check below returns what it says.

- [ ] **IF.1 The root: what it is for, and where it rests.**
  **Goal:** settle the root's job day to day, so every later section knows who holds it.
  **Changes:** add section 1 to the design note that IF.4 created; walk questions 1 to 3 of
  § Open Questions.
  **Wiring check:** `grep -n 'Status: WALKED' alpha/thinking/identity-flows-from-the-persona.md`
  shows section 1; `grep -c 'persona-identity IF.1'` over croft
  `plans/2026-12-21-plan-identity-and-pairing.md` is at least 1 after IF.7a (0 today, so the
  check can fail).
  **Depends on:** IF.4 (the note exists; walk order); IF.D1, IF.D2 (the Android storage fact).
  **Write-set:** `alpha/thinking/identity-flows-from-the-persona.md`; the parent plan (rows);
  the pair `alpha/thinking/multi-device.md` pointer line and this plan's Execution Log, one
  unit.
  **Risks:** an answer that the root rests in hardware and an earlier answer that the root is
  the exportable backup cannot both hold if IF.D2 finds hardware keys do not export; the walk
  shows that fact before asking.
- [ ] **IF.2 Devices: how one joins a persona, leaves it, and is lost.**
  **Goal:** settle adding a second device, removing one, a stolen one, and a restored one.
  **Changes:** section 2; walk questions 4 to 7. Question 4 is the owner's walk item P1-4,
  moved here by the main session (ledger, 2026-12-21).
  **Wiring check:** every one of identity-and-pairing open questions 4, 9 and 11 and the four
  items that plan lists as out of scope "named for the unwritten plan" (revoking one client;
  root compromise or rotation; invite expiry and replay; whether the root signs invites) is
  named in section 2 or section 3 with a state: `grep -c` for each phrase returns at least 1.
  **Depends on:** IF.1 (who holds the root bounds every option here).
  **Write-set:** the design note; the parent plan; this plan.
  **Risks:** the spec's "rotating the lineage forward" (`P2:1156`) and an archive that carries
  the root itself (`TU:123`) describe different restores; the section states both and asks.
- [ ] **IF.3 Which key signs what.**
  **Goal:** one table: each signed thing, the key that signs it, how a reader checks it, how it
  ends.
  **Changes:** section 3; walk questions 8 to 11; fill the cell section 4 left open (who signs
  the primary-device statement), asked as part of question 8's walk and quoted in both
  sections. The client credential row is already decided (the root, § Decided already item 2).
  **Wiring check:** the table has a row for each of: client credential, invitation, the card's
  chat section, the primary-device statement, an identity mapping, a pairing record; and
  identity-and-pairing open questions 5, 6 and 7 and spec-proposals open question 10 each cite
  the row after IF.7. A row with an empty "signed by" cell fails the check.
  **Depends on:** IF.1, IF.2, IF.4 (the open cell).
  **Write-set:** the design note; the parent plan; this plan.
  **Risks:** a signer chosen for convenience keeps the root in daily use on a phone; each option
  states how often the root is touched.
- [ ] **IF.4 The ring and the primary device, and what the first milestone may use.**
  **Goal:** say what "a persona's own devices" is before signed credentials exist, so the
  delivery engine's first milestone does not wait on the third or invent its own answer.
  **Walked first** (ledger, 2026-12-21; question 19). Question 12 is the owner's walk item P1-7.
  **Changes:** create the design note with IF.D1's table and section 4; walk questions 12 and
  13. Who signs the primary-device statement is not asked here: section 4 records that cell as
  "open, IF.3", and IF.3 fills it.
  **Wiring check:** `grep -n 'Status: WALKED' alpha/thinking/identity-flows-from-the-persona.md`
  shows section 4; delivery-engine open question 3 (the ring before M3.1) and spec-proposals
  open question 10 are each marked answered with a pointer to section 4 after IF.7; today both
  are open and the note does not exist, so the check can fail.
  **Depends on:** IF.D1 (the note's opening table), IF.D2 (delivery-engine D8's fact); parent
  ACCEPTED. It does not depend on IF.3: the dependence the first draft carried is replaced by
  the open cell above.
  **Write-set:** `alpha/thinking/identity-flows-from-the-persona.md` (new); the parent plan
  (rows); this plan.
  **Risks:** the ring is asked about before the root's job is settled. An answer in IF.1 to IF.3
  that changes what section 4 says is recorded as a new walked item that supersedes the old one
  by number, and IF.7 is re-run for delivery-engine M1.15a and M1.5a. If question 12's answer
  is that the ring waits for the third milestone, that changes the milestone order of parent
  decision 40 and is put to the owner as such in the same walk.
- [ ] **IF.5 External identities: an atproto account and the root.**
  **Goal:** settle what a mapping is, where it lives, and what another persona does with it.
  **Changes:** section 5; walk questions 14 to 17; the pointer on E120.
  **Wiring check:** `grep -n 'identity-flows-from-the-persona' alpha/ROADMAP_TODO.md` shows the
  E120 row; people open question 6 (can a pairing and a follow disagree), the deferred item
  PP.4 files for a second kind of connection, and connections open question 7 each cite
  section 5 after IF.7.
  **Depends on:** IF.D3, IF.3 (who signs a mapping).
  **Write-set:** the design note; the parent plan; the pair `alpha/ROADMAP_TODO.md` row and this
  plan, one unit.
  **Risks:** the accepted session-state plan (croft `plans/2026-09-28-plan-session-state.md`)
  owns the atproto sign-in session for calling; this section must not restate or contradict it.
  It is read before the section is drafted.
- [ ] **IF.6 What is recorded where.**
  **Goal:** for every walked answer, one of three homes: a spec proposal (through the
  spec-proposals plan's document), a croft ADR (next free number at write time), or direction
  that stays outside the spec in the design note.
  **Changes:** section 6, a table of answer against home; walk question 18 once, then any
  answer whose home is not obvious from it.
  **Wiring check:** every WALKED answer in sections 1 to 5 has exactly one row in the table;
  `grep -c` of answer ids in section 6 equals the count of answers.
  **Depends on:** IF.1 to IF.5.
  **Write-set:** the design note; the parent plan; this plan.
  **Risks:** drift into the spec by default. The standing answer is the owner's "I don't want to
  pollute the spec at this point" (`TU:93`); a spec home needs a new answer saying so.
- [ ] **IF.7 Carry the answers into the plans that consume them.** Run after each walk for the
  questions it answered, not once at the end.
  - **IF.7a (croft):** identity-and-pairing (open questions 1 to 7, 9, 11; the M3.1 gate names
    the WALKED sections it needs), delivery-engine (open question 3; M1.15a and M1.5a), people
    (its open question 6 and the second-kind item PP.4 defers; PP.2a where question 15 here
    changes what a person's row shows).
    **Write-set:** those three plan files. **Depends on:** the section walked.
    **Wiring check:** each closed question quotes the answer id and no closed question still
    carries a BLOCKING or PHASE-GATED tag.
  - **IF.7b (croft and discovery):** croft `plans/2026-10-07-plan-connections-core.md` (open
    question 7), croft `TODO.md` (the `DeviceId` rename row, if question 7 here gives it an
    owner), `alpha/plans/2026-12-21-plan-messaging-spec-proposals.md` (open question 10).
    **Write-set:** those three files. **Depends on:** IF.3, IF.4, IF.5 as each applies.
    **Wiring check:** the same as IF.7a.
  **Risks:** a consumer edited before its section is WALKED builds on a draft; the pull request
  for IF.7 cites the merged section's commit.
- [ ] **IF.8 Close-out.** Outcome summary: each section's state and the count of answers; what
  was deferred and to which plan; the parent's State cell for this plan updated; the pointer
  line in the true-up if IF.6 allows it; worktree `worktrees/persona-identity` removed;
  Discoveries, each answering "which pass should have caught this?".
  **Write-set:** this plan; the parent plan; the true-up (only if allowed).
  **Depends on:** IF.1 to IF.7.

**Exit.** The design note has six WALKED sections; every design question of the
identity-and-pairing plan, delivery-engine open question 3, spec-proposals open question 10 and
connections open question 7 is answered in the owner's words or explicitly deferred by the
owner to a named plan; the identity-and-pairing plan's M3.1 gate names sections that exist. Not
a normative claim; `Design` in A.9 terms.

## Open Questions

All are the owner's, and are the content of this plan: each is walked in the task named, one per
message. Tags: BLOCKING (before any task starts), PHASE-GATED (before the named task ends;
"gates" names the sibling task that waits), ADVISORY. None is recommended on here; the
recommendation is made in the walk, once Phase 0's facts exist.

**IF.1, the root**

1. **Is the root a key used every day, or a secret taken out only for rare acts?** Facts: it
   signs each client credential (decided). If it also signs invitations or mappings it is in
   use daily. The 2026-06-16 decision kept a seed "purely as a lose-all-devices backup". Options:
   rare-use only (credentials and mappings; everything daily is signed by a client), or
   daily-use. PHASE-GATED (IF.1); gates identity-and-pairing M3.1a and M3.1d.
2. **Where does the root rest on a phone?** Facts: IF.D2 says whether a hardware-backed key can
   leave the hardware; the root is "the one backup", so it must be exportable to the archive.
   Options: in app storage under a device-bound wrapping key; in hardware if exportable; shown
   once as words and not stored at all between uses. PHASE-GATED (IF.1); gates
   identity-and-pairing M3.1d and M3.5a.
3. **What does a person see and do at first run?** A persona is made silently, or the person is
   told they are making an identity and asked to back it up before or after. PHASE-GATED (IF.1);
   gates identity-and-pairing M3.1d and the social-app plan's onboarding flow (flow 2 of its
   A0 study).

**IF.2, devices**

4. **How does a second device join a persona?** This is the owner's walk item P1-4, moved here
   by the main session so it is asked with its grounding (ledger, 2026-12-21: "walk item P1-4
   (how a second device joins a persona) moves into that plan's own design walk"). It is the
   same question as identity-and-pairing open question 4, which points here; it stays open
   until IF.2's walk. Facts: nothing today gives a second phone, or
   `croft-peer`, a credential under the first phone's root. Options: the root is copied to each
   device through the archive; or the root stays where it was made and signs a credential for
   each new device in an add-a-device exchange (the spec's "scanning a code, that the principal
   then attests", `P2:190`). Consequence: the first makes every device able to mint devices and
   a stolen phone a stolen persona; the second makes the first device special and its loss a
   restore. PHASE-GATED (IF.2); gates identity-and-pairing M3.1c, M3.5b and M3.9, and whether
   M3.9's first rung moves ahead of M3.5d (that plan's open question 11).
5. **How is one device removed, and is a release allowed to add devices before that exists?**
   Facts: the spec calls a lost device ordinary expulsion (`P2:1156`); parent decision 32 sent
   revocation here; the 2026-09-08 rule says not to offer what cannot be taken back, or to say
   plainly that it cannot. PHASE-GATED (IF.2); gates identity-and-pairing M3.6 (its open
   question 9) and delivery-engine M2.7's coverage of an added device.
6. **What happens when the root itself is lost or stolen?** Restore from the archive and carry
   on under the same root; or restore and rotate to a new root that the old one vouches for
   (`P2:1156` describes rotating the lineage forward); and what the people who paired with the
   old root see. PHASE-GATED (IF.2); gates identity-and-pairing M3.5d, and what a person's row
   shows after their root changes (people PP.2a; that plan carries no question on it today).
7. **Who carries the rename of `DeviceId` to "client"?** True-up owner decision 10 files it as
   croft work; no plan or TODO carries it; it is 156 occurrences in 19 files by the
   identity-and-pairing plan's count. Options: one mechanical pull request before M3.1c; or the
   design and the code keep `DeviceId` until the wire-freeze. PHASE-GATED (IF.2); gates
   identity-and-pairing M3.1c (its open question 2).

**IF.3, signing**

8. **Which key signs an invitation?** The root (a reader needs only the root's public key; the
   root is in daily use) or a client credential (a reader checks descent; the root stays out of
   daily use). PHASE-GATED (IF.3); gates identity-and-pairing M3.7a (its open question 7).
9. **What makes an invitation stale?** A time limit by the inviter's own clock, single use, a
   count, or until withdrawn; clocks are assertions in this design, so a time limit needs its
   wording. PHASE-GATED (IF.3); gates identity-and-pairing M3.7a and M3.7b (its open
   question 6).
10. **If a bare credential cannot carry the proof of descent, what is the credential?** Asked
    only if IF.D2 says no. It is a wire-format choice ahead of the freeze. PHASE-GATED (IF.3);
    gates identity-and-pairing M3.1a (its open question 3).
11. **Who owns the format of the one card?** Its calling half belongs to connect's contract; its
    chat half is croft's. The envelope is in neither today. PHASE-GATED (IF.3); gates
    identity-and-pairing M3.2a (its open question 5).

**IF.4, the ring**

12. **What is a persona's ring before signed credentials exist?** This is the design half of
    the owner's walk item P1-7 (the ring of your own devices is used by delivery-engine M1.15
    and M1.5 and first defined in identity-and-pairing M3.1), moved here by the main session
    (ledger, 2026-12-21). It is the first question walked, and the same question as
    delivery-engine open question 3, which points here; it stays open until IF.4's walk.
    Facts: IF.D2 (delivery-engine D8) says whether today's types can express it. Options: the first milestone builds a
    minimal ring fact of its own and the third replaces it; the ring work moves behind the
    third milestone (this changes the milestone order of parent decision 40); or the root and
    credential tasks (M3.1a, M3.1b) move ahead of the first milestone's ring tasks.
    PHASE-GATED (IF.4); gates delivery-engine M1.15a and M1.5a (its open question 3).
13. **Is the primary-device fact written into the spec now, and who states it?** Facts: parent
    decisions 16 and 17 fix the behaviour; the owner kept this thread out of the spec (`TU:93`,
    `TU:94`). Options: specified now without naming a signer; specified with the signer left to
    this design; or recorded as direction, with first-joined as the default until the third
    milestone. Who signs the statement is not part of this question; it is asked in IF.3.
    PHASE-GATED (IF.4); gates spec-proposals M0.1 (its open question 10).

**IF.5, external identities**

14. **What is a mapping, and where does it live?** Decided: an atproto DID maps to the root
    through a did:webvh document, and mappings ride in the archive. Open: whether the mapping is
    also a record in the person's own published record; whether both sides sign (the root says
    "this account is mine" and the account says "this root is me"). PHASE-GATED (IF.5); gates
    the second kind of connection the people plan defers (its open question 6; filed at
    PP.4) and E120.
15. **What does "attested at the comfort level of other personas" become in the product?** A
    person marks a contact as verified; a pairing by scan counts as attestation and a typed
    code does not; or nothing is shown until there is a use for it. PHASE-GATED (IF.5); gates
    people PP.2a and PP.2b (the row's "how and when") and the social-app plan's people view
    (A4).
16. **When a mapping exists, does calling's rule read it?** "A muted person cannot ring you"
    needs the persona and the account related (connections open question 7, which that plan
    also cross-references to people open question 4 on mute; the connections plan stays PARKED
    as the calling-side rule by the owner's P1-2 answer). Options: the
    mapping is what relates them; or calling keeps its own list keyed by account until then.
    PHASE-GATED (IF.5); gates connections C6c.
17. **Is a persona allowed to have no external identity at all?** The standing principle says
    no central authority is required. If yes, every feature that reads a mapping needs its
    behaviour without one. PHASE-GATED (IF.5); gates people PP.1a and PP.3 (the projection
    and the grant rule must hold for a person with no mapping).

**IF.6, the record**

18. **Does the standing answer on the spec still hold?** *"I don't want to pollute the spec at
    this point"* (`TU:93`) was said before the messaging family existed. Options: it holds, and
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
    folds calling and chat into one app later. ADVISORY.

Decided by agent (listed so the owner can override):

1. Decided by agent: the design note is `alpha/thinking/identity-flows-from-the-persona.md`,
   because that directory holds the three notes this design continues and the site build reads
   it, which it does not do for `alpha/plans/`.
2. Decided by agent: task ids use the prefix IF, because it is unused in the family (V21) and
   reads as the plan's name.
3. Decided by agent: this plan repeats no sibling's build task and moves none; it answers their
   questions and re-points their gates, because two owners of one piece of code was the defect
   the cross-plan check found elsewhere.
4. Decided by agent: the three library and platform probes are run once here (IF.D2) and cited
   by the siblings, because the options put to the owner depend on them and the siblings would
   otherwise run them after the walk.
5. Decided by agent: the design uses the spec's words "client" and "device" throughout, whatever
   question 7 decides about the code's names, because the note is read against Part 2.
6. Decided by agent: answers are numbered `IF-a.n` (section, then order) in the note and cited
   that way, because "decision N" already means two different lists in this family.
7. Decided by agent: no recommendation is written into this file for questions 1 to 20, because
   the facts that would ground one are Phase 0's and have not been read.
8. Decided by agent (main session, ledger 2026-12-21): the owner's walk items P1-4 and P1-7 are
   walked here as questions 4 and 12, and IF.4 is walked first; see question 19.
9. Decided by agent: with IF.4 first, the design note is created by IF.4 and not IF.1, and
   IF.4 no longer depends on IF.3; the signer of the primary-device statement is one open cell
   that IF.3 fills. Because a walk-first section cannot wait on the third section's answer.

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

## Execution Log

(empty)

## Next pass

Paste: `/phase-plan pass2 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery/alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`

- **Plan path:** as above. **Pass file:** `skills/phase-plan/pass2.md`.
- **Base:** discovery `origin/main` `1c3be6b` (re-check: `git -C <discovery worktree> rev-parse
  origin/main`); croft `origin/main` `a5a154f`. **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery`; pull request 89.
- **Locked decisions:** § Decided already, items 1 to 8; the owner's choice that this is its own
  design-only plan (ledger P1-3, "8"); that every task here waits on the parent ACCEPTED (P1-1,
  "12"); that the people plan is the home of the social graph and the connections plan stays
  PARKED (P1-2); the parent's decisions 16, 17, 27, 30, 32, 33, 39. Not reopened by a reviewer.
- **Open items:** questions 1 to 18 and 20, all for the walks this plan schedules (4 is the old
  P1-4, 12 the old P1-7); question 19 is settled by agent decision, IF.4 first, open to the
  owner's override; the family is twelve plans, and the parent and the siblings were being
  re-pointed at this file by other agents when the walk answers were applied (re-check each
  pointer named in the last Review Log entry).
- **Standing commit OK:** none recorded for this plan.
- **Risk targets for Pass 2, in order:**
  1. Any place this plan states as decided something the record does not say. Check each quote
     in § Decided already against its line.
  2. Any design question missing: read the identity-and-pairing, delivery-engine,
     spec-proposals, people and connections plans for an identity question this plan does not
     carry.
  3. IF.D2 runs probes that sibling plans define; confirm the siblings' discovery tasks say the
     same thing and that running them early breaks nothing those plans assume.
  4. What discovery's site build checks inside a file under `alpha/thinking/` (V20 establishes
     discovery of the file only).
  5. Whether IF.7's two parts really stay within three files each now that the people plan
     exists and social-app A0 and A4 are named as waiting on questions 3 and 15.
  6. The session-state plan and connect's contract: anything there that already decides part of
     IF.5.
  7. Whether IF.4 can truly be walked first: read question 12's options against questions 1
     and 4 for an option that cannot be stated before the root's job is known.
- **Deliverable of Pass 2:** a `Pass 2: Independent review` entry, findings re-checked and
  folded in. **Done when:** every reviewer claim is applied, dropped with a reason, or put to
  the owner.
