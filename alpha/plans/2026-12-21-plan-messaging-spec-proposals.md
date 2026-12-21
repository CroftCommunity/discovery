# Messaging with no centre — the spec proposals (status words, primary device, clocks, follow rules)

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
Pass 2 (independent review) done 2026-12-21; next Pass 3 (quality gates). This is one plan of a family; it was split out of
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

Checked 2026-12-21 against discovery `origin/main` `1c3be6b` and croft worktree HEAD `739c50a`;
re-checked in Pass 2 the same day with discovery worktree HEAD at `392d3b6` (two plan-only
commits ahead of `origin/main`, pull request 89 open) and croft `origin/main` `a5a154f`, worktree
HEAD `4a7cb92` (croft pull request 38 merged, 39 open). No file under `beta/`, `site/`,
`.github/`, croft `core/` or `android/` changed between those commits. `P2` is `beta/drystone-spec/part-2-certifiable-design.md`;
`TU` is `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`. Anything not
listed here is unverified.

| # | Claim | How it was checked |
|---|---|---|
| 1 | The true-up's owner decisions are one numbered line per item under `## Owner decisions` (TU l.68), and items 21, 23, 24, 26, 27, 31, 33 and 39 say what this plan says they say | Read TU l.68-131 in full. 21 = T-6-7 three-state send seam; 23 = T-6-9 fan-out models enumerated, profile declares; 24 = T-6-10 session control; 26 = T-6-12 dedup before MLS; 27 = T-6-13 retention, "settled 2026-11-29"; 31 = T-7-2 the live-signal MUST; 33 = T-7-4 fork not verdict, "neither a hash"; 39 = T-10-1 "held open for discussion" |
| 2 | The held T7 draft is at TU l.134 and reads as M0.2 quotes it (the task's first ellipsis elides "(Part 1 §2.0.1). A node MAY use its own clock as a private input to the mechanics of exchange (leases, timeouts, freshness windows, retry); such uses", which is the permission clause and the draft's own cite of Part 1 §2.0.1; the second elides "and able to affect only whether and when a node is heard, never the authority or validity of what it says"). The walk shows the line in full | `sed -n 134p` on TU, read in full |
| 3 | T7 lives today in the P2 §10.3 table at l.1860: "Not require a wall-clock for any authority-bearing decision", pointing at Part 1 §2.0.1, which exists (Part 1 l.178, "Time is an assertion, never a fact"). The LABEL "T7" does not occur in Part 1 | `sed -n 1860p` on P2; `grep -n '\bT7\b'` on P2 and Part 1: P2 l.544, 1860, 1880, 1914; no hit in Part 1; Part 1 l.178 read |
| 4 | P2 l.2158 states "retention ≥ the liveness window, a per-Group governance value" and does not say whose clock measures the window | Read l.2158 |
| 5 | No delivery-status vocabulary exists in P2. Whole-word, case-insensitive line counts: sent 5, held 54, offered 3, delivered 7, abandoned 0, lapsed 1, "primary device" 0, "hold window" 0, "hold schedule" 0, "horizon" 8 (11 as a substring) | `grep -ciE` per word on P2; every hit for sent, offered, delivered and lapsed read (l.264-2436): all are prose with other meanings; none defines a sender-side status |
| 6 | "dial-home acks" appears once in P2, at l.940 in §6.10.4 (heading l.936), undefined; "dial-home" appears on 4 lines (728, 730, 940, 2788) | `grep -c 'dial-home acks'` = 1; `grep -n 'dial-home'` |
| 7 | "Exactly-once" appears on 2 lines of P2 (724, 842), both describing the selector's floor, not a sender status | `grep -niE 'exactly-once'` |
| 8 | §7.6.5 (heading l.1345) carries the standing-preference sentence at l.1357 as MAY; the subject "MUST NOT be given a 'both' option" is at l.1369 (in §7.6.6, heading l.1361) | Read both lines and the headings between l.1340 and l.1430 |
| 9 | The protocol/product division is §7.6.9 (heading l.1399; l.1411 and l.1417) | Same heading read. The plan said "§7.6"; corrected in place |
| 10 | §9 is at P2 l.1680 and names the profile as the declaration artifact at l.1688; the profile says the same at l.17-25 | Read |
| 11 | The profile's croft reference column says "Deployment mode: Mode 1 (relay + meer; relay.croft.ing)" at `implementation-profile.md:133`; TU l.1267 records it as a mismatch; TU l.226 records that the social port configures no discovery service | Read all three lines |
| 12 | The follow-policy grammar exists only in `alpha/thinking/the-shape-of-disagreement.md:113-131`; its header (l.8) says "Nothing here is committed to Part 2"; `follow_canonical` is described there as "smaller-hash" (l.120) | Read l.1-12 and l.113-131. `grep -rIl follow_canonical`: 4 files in discovery (that note, this plan, the parent, the grounding review), 0 in croft |
| 13 | chat-core has `Standing{Seated, PendingResolution, Voided}` (`core/chat-core/src/model.rs:37-46`), `OPTIMISTIC` as the only send state (l.76) and `fork: Option<String>` (l.97) | Read those lines in the croft worktree |
| 14 | The social app's fork banner is `blocking = true` (`android/social/src/main/java/ing/croft/social/Rendering.kt:80-86`) and the whole composer (draft field and Send) is disabled while it shows (`SocialScreen.kt:113-115`, `enabled = state.forkBanner == null && …`) | Read both |
| 15 | The true-up's T series ends at T-6-15, T-7-6 and T-10-2; `T-6-16` has 0 hits in croft and discovery | `grep -oE 'T-6-[0-9]+'` and `T-(7|10)-[0-9]+` on TU; `grep -rIl T-6-16` |
| 16 | The owner's T7 sentence quoted in M0.2 is in the feature ledger (`worktrees/drystone-apply/ROADMAP-DECISIONS.md:107`) and summarised in parent decision 8 | `grep -rn 'really has to consider'` |
| 17 | Parent decisions 15, 16, 17, 21, 23, 35 and 39 say what the tasks cite them for | Read the rows (parent l.386-417 after the index check of 2026-12-21; rows 8, 15, 16, 17, 21, 23, 35, 39) |
| 18 | The broken-reference gate (`site/build.py`, CI job "build + broken-ref gate") publishes and checks a fixed set: Part 1, Part 2, EVIDENCE-MAP, conventions-and-decisions, open-threads, part-2-changelog, the dag-cbor primer and the 2026-07 proposed-changes file, plus every note under `alpha/thinking` (`build.py:237-246`). It does not read the 2026-10 true-up, any new proposals document, `implementation-profile.md`, or `alpha/plans/` | Read `site/build.py:40-125` and `:237-246`. Not run locally: `python3 site/build.py --check` exits 1 with `ModuleNotFoundError: No module named 'markdown'` on this laptop; CI installs `site/requirements.txt` first |
| 19 | A scripted section-reference check works on a proposals document, within stated limits: of the true-up's 97 distinct `§n` references, 90 resolve to a Part 1 or Part 2 heading and 7 do not (§6.9.3 is a section the application pass creates; §8.5, §15, §15.2, §15.3, §16 and §17 point at runbooks, RFCs or the true-up's own sections). §11.6, §11.9.1 and §11.11 exist in Part 2 (l.2148, 2370, 2617; the true-up calls §11.9.1 a "rewrite", l.138). The loop as first written required a period after the number and reported those three as unresolved (10, not 7): 21 Part 2 headings have the form `### 11.6 Title` with no period | The loop in M0.1's Done when (pattern `\.? `), run on TU on 2026-12-21: `total 97 unresolved 7`; the first pattern re-run for comparison: 10 |
| 20 | Nothing in `beta/drystone-spec/` other than the true-up itself mentions the true-up (README, CHANGELOG, reference-index, EVIDENCE-MAP: 0 hits) | `grep -rnil 'true-up\|trueup' beta/drystone-spec` |
| 21 | Item 39's held state is stated in eight places of the true-up, not three: the Status block (l.7-8, "T7 (item 39) is still held open"), the tally (l.76), the item line (l.120), item 41 (l.122, "the lifetime bound waits on T7"), the draft under "Open threads" (l.134), "New work … by home" (l.138, "Croft-stack: … the T7 row held"), the per-item text T-10-1 (l.1020-1033, "needs-call"), and the §5 croft-stack row (l.1234, "**held** until T7's two-rule wording settles") | `grep -nE 'held\b.*(39\|T7)\|T7.*held\|waits on T7\|Draft for discussion'` on TU: 7 lines (8, 76, 120, 122, 134, 138, 1234); the T-10-1 block at l.1020-1033 read |
| 22 | When item 27 was settled the true-up was edited in six hunks and the tally sentence (l.76) was left as the walk's record; it still reads "2 held open for discussion (27 retention, 39 T7)" while l.8, l.108 and l.133 say 27 is settled | `git show b34bc58 -- <TU>`: 6 hunks; l.74-76 read today |
| 23 | True-up owner decision 28 (l.109, accepted) already corrects the profile's Deployment row: "profile Deployment row corrected", with the wording at l.1267, "Mode 1: relay live; meer designed, not deployed". The whole §6.1 table (l.1250-1278) is written against ONE croft column | Read l.109 and l.1250-1279 |
| 24 | The persona-root thread is one the owner kept out of the spec: true-up owner decision 12 (l.93) quotes "we need to do more work here but I don't want to pollute the spec at this point"; decision 13 (l.94), "§5.2 unchanged. Direction recorded outside the spec (item 42's plan)"; decision 42 (l.123) names the plan "identity flows from the persona" (l.138), which does not exist in `alpha/plans/` | Read the three lines; `ls alpha/plans \| grep -i 'identity\|persona'`: 0 |
| 25 | True-up owner decision 21 (l.102) has three send states: (1) refused or failed; (2) accepted with at least one neighbour; (3) swarm empty, where "the sender MUST treat it as not sent (surface it, or hand the bytes to another carriage per §6.6)". M0.1's words map state 2 to `offered` and name no word for states 1 and 3 | Read l.102 and M0.1 |
| 26 | The feature ledger is untracked: it sits under the workspace's ignored `/worktrees/` | `git -C /Users/cpettet/git/chasemp/CroftC check-ignore -v worktrees/drystone-apply/ROADMAP-DECISIONS.md` prints `.gitignore:29:/worktrees/` |
| 27 | The application pass is defined by the feature's `FEATURE.md` intent line as editing "per § Owner decisions of" the true-up, and the true-up's Status block (l.3-8) is where a reader learns what is applied ("REVIEWED, not applied"); the 2026-07 proposals file opens with the same kind of line ("Status: PROPOSED, not applied") | Read `worktrees/drystone-apply/FEATURE.md` l.4-7, TU l.3-8 and the 2026-07 file l.3 |
| 28 | The true-up's T series has a fourth family, T-C (only T-C-1 today, the profile, §6.1) | `grep -oE 'T-C-[0-9]+'` on TU |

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
  in § Owner decisions and every other place that says item 39 is held (§ Verified Assumptions
  row 21: the Status block, item 41's clause, the draft under "Open threads", the "New work"
  line, the per-item T-10-1 text and the §5 croft-stack row), and adds one dated line after the
  tally; the first task to create the new document adds a pointer to it in the true-up's Status
  block and one line under "Open threads", because the application pass reads the true-up and
  would not otherwise find the new file. Referenced by 5 discovery files (the parent, the grounding review, three generated
  prompts), all by file name, none by a line that moves.
- `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the parent) — family table row 2
  State column, updated in each task's pull request and again at Close-out. The parent is the only file that references this plan
  (1 hit; 0 in croft, 0 in `CroftC/.claude`).
- Part 1, Part 2, `implementation-profile.md`, `part-1-changelog.md`, `part-2-changelog.md`,
  `CHANGELOG.md`, `EVIDENCE-MAP.md` — NOT edited by this plan. They are edited by the application
  pass (the feature's queue step after this plan), from the accepted proposals.
- `beta/drystone-spec/README.md` — no change. It does not list the 2026-10 true-up today
  (row 20), so a new proposals document beside it leaves nothing stale. Recorded as an advisory
  gap, not fixed here.
- `site/build.py` — no change (decided by agent, § Open Questions).
- croft: no file. The delivery-engine and social-app plans cite M0.1, M0.3 and M0.4 by task id
  (lines matching `M0\.[134]` on 2026-12-21 after the cross-plan fixes: 23 in
  `plans/2026-12-21-plan-delivery-engine.md`, 14 in `…-plan-social-app.md`, 9 in
  `…-plan-helpers.md`; 11, 1 and fewer at the Pass 1 base); ids are unchanged.
- `worktrees/drystone-apply/FEATURE.md` (worktree-local, untracked) — its intent line names only
  the true-up as what the application pass applies. The session that holds the worktree adds
  the new document's name to that line when the first section is accepted (not a file of this
  repository; listed so the hand-off is not lost).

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
  `worktrees/drystone-apply/ROADMAP-DECISIONS.md` before the next question. That ledger is
  untracked working state (§ Verified Assumptions row 26), so it is not the record: the owner's
  words are quoted inline in the committed document, as the true-up does (its items 12, 21, 39).
- **A walk that stops halfway is visible.** Each task commits and pushes its draft section
  before the walk starts, headed `Status: DRAFT, not walked`, with every item of its "Owner
  decisions" list carrying one state: proposed, accepted, reshaped or open. Each answer changes
  that item's state and quote in the same sitting, is committed and pushed, and gets one
  Execution Log line here. A section with any item still proposed or open does not merge as
  accepted: it merges only with its Status line saying which items are open and which sibling
  task waits on each.
- **What is applied is readable in the document.** Each section's Status line is one of DRAFT,
  not walked / WALKED, not applied / APPLIED (with the changelog entry that applied it), the
  true-up's own form (§ Verified Assumptions row 27). The application pass changes it to APPLIED;
  until then a reader of the spec can see the proposal is not in Part 2.
- **Progress is visible before Close-out.** Each task's pull request updates this file's Status
  line and the parent's family-table State cell, so a held item 39 does not leave the parent
  reading DRAFT for work that has landed.
- **An answer that contradicts an earlier decision.** It is echoed back naming the earlier
  decision (parent decision N or true-up owner decision N) and its wording. On the owner's
  confirmation the earlier row is marked superseded by a new row (the parent's Decision log, or
  a new owner-decision item for a true-up decision), never edited silently. An answer that
  renames a status word is carried outward before M0.1's read (3) is claimed: a named croft pull
  request corrects the sibling plans' spellings.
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
- **Rollback:** three cases. (1) Before the application pass has applied a section: revert the
  pull request's merge commit; the only readers are sibling plans that carry the words marked
  "pending M0.1's walk", and they are corrected in a croft pull request if a word changed.
  (2) After the application pass has applied a section, Part 2, the profile and the changelogs
  already carry it: a change is then a NEW proposal item that supersedes the old one, not a
  revert. (3) M0.2 is not reverted to "held" once the owner has accepted wording: a later change
  of mind is a new owner decision that supersedes item 39's accepted text, so the document never
  says held while the record says accepted.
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
    statement could extend, and each place that would have to change if none fits. Read also
    true-up owner decisions 12, 13 and 42 (l.93, 94, 123; § Verified Assumptions row 24) and the
    identity-and-pairing plan's M3.1 (the persona root signs each client credential): who signs
    a primary-device statement, root or client, is inside the thread the owner kept out of the
    spec, and the identity-and-pairing plan does not mention a primary device today (0 hits for
    "primary" or "first-joined").
  - **Success criteria:** a short table in the Execution Log: candidate home, what it already
    carries, what a primary-device fact adds, who can read it. Either one candidate fits, or the
    answer is "new construct" with the sections it touches named. The table says, for each
    candidate, whether it needs anything decisions 12, 13 or 42 left outside the spec
    (§ Open Questions 10).
  - **Disposition:** keep-as-fixture (the table becomes the "situation today" of the M0.1 walk).
- [ ] **D2: What does the reconciliation handshake report today that a primary could acknowledge with?**
  - **Probe:** read P2 §6.6.2, §6.6.3 and §7.4 for the returning member's `(G, D)` cursor (named
    at l.2788) and croft `plans/2026-12-21-plan-delivery-engine.md` task M1.13; record whether a
    per-author high-water mark is already in the cursor the spec describes.
  - **Success criteria:** a yes or no with line cites, and if no, the smallest addition named.
  - **Disposition:** keep-as-fixture (feeds M0.1's "how the author's client learns it").
- [ ] **D3: Which profile rows does M0.4 touch, and which of them the true-up already changes?**
  - **Probe:** read `implementation-profile.md` l.54-177 and TU § 6.1 (l.1250-1278; the profile
    table changes, with the rows the true-up's roll-up line l.129 says items 10, 18, 19, 37, 38
    and 40 call for, plus the rows changed by decisions 8, 27 and 28 and by T-C-1 itself); list
    the rows M0.4 adds or splits and mark any the true-up already rewrites. One overlap is known
    before the probe: the Deployment-mode row, which accepted true-up owner decision 28 already
    corrects (§ Verified Assumptions row 23). Because §6.1 is written against one croft column,
    the list also gives every §6.1 row a proposed column: calling, social or both.
  - **Success criteria:** a row list with no row written by both documents, or each overlap
    named with which document owns it.
  - **Disposition:** keep-as-fixture.
- [ ] **D4: Re-check the T series ends on the day of writing.**
  - **Probe:** the two greps of § Verified Assumptions row 15 and the T-C grep of row 28, on
    `origin/main` that day.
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
  (Pass 2: the items live in the new document, numbered and cited as § Open Questions' "Decided
  by agent" line on numbering says; "a true-up item" here means it continues the T series.)
  - **Produces:** a document, no code.
  - **Call chain:** the owner's answers (parent decisions 16, 17; ledger) → the status-words and
    primary-device sections of `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` → the pointer line under "Open threads" in
    `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` → the application pass (the feature's next queue step) → Part 2 §6.10.4, §6.6
    and §6.6.5 → croft `plans/2026-12-21-plan-delivery-engine.md` M1.3, M1.15, M1.4 and M1.16,
    which build on the words.
  - **Wiring test:** nothing automated reads this document (§ Verified Assumptions row 18). The
    check that it is connected is three reads, each failing today: (1) the pointer exists in
    the true-up, in its Status block and under "Open threads" (`grep -n 'delivery-status-and-follow-rules' ` on it: 0 hits today, 2 wanted); (2) each
    walked status has, in the document, one named observable and the spec section it
    amends (all eight if M0.2 is done; seven, with `lapsed` marked open, if item 39 is still
    held: § Open Questions 3); (3) every status word used in the delivery-engine, social-app,
    helpers and test-rig plans is one of the
    eight (`held`, `offered`, `on my other devices`, `held by <helper>`, `received on another of
    <persona>'s devices`, `delivered to <persona>`, the group count, `lapsed`) and no other.
    This plan is the authority for the words; the delivery-engine and social-app plans use
    exactly these, written "pending M0.1's walk" where not final. Read (3) fails today on more
    than absence: the cross-plan check of 2026-12-21 found delivery-engine tasks writing a bare
    `delivered` (M1.16) and "received on another device" (M1.15), which those plans correct.
    A screen sentence that is not a status of a message ("no path to this person right now") is
    not one of the eight; it is the social-app plan's wording and is outside this read. Test
    names and identifiers that abbreviate a status (the delivery-engine plan's M1.16 wiring test
    is named `a message reads held, then delivered`) are outside it too; the read is of the words
    a task says a person sees or the core stores. The test-rig plan's MH.2 invariant "every held
    message ends delivered or lapsed, never both, never neither" is inside it and is reported to
    that plan: `received on another of <persona>'s devices` and a group count are resting states
    under these words (§ Open Questions 6).
  - **Depends on:** M0.6 (the parent ACCEPTED; § Open Questions 1); M0.2 (`lapsed`, the hold
    window and the hold schedule rest on the clock wording; § Open Questions 3 asks whether the
    other seven words wait too); D1, D2, D4; § Open Questions 10 and 11 answered in the walk.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (create, or edit if M0.3 created it); `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` (the pointer
    in its Status block and under "Open threads", only if not already added); `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** a word accepted here and changed later is rebuilt in the core, the app and the
    export. The primary-device fact is a new signed construct, and D1 may show it needs more than
    a sentence. The "primary that never connects" case (parent open question 11) may not close in
    one walk; if it stays open the document says so and M1.15 carries it as a gate. The words
    `held`, `offered` and `delivered` already appear in Part 2 prose with other meanings (row 5),
    so the proposal has to say which uses it leaves alone. The primary-device fact may fall inside
    the persona-root thread the owner kept out of the spec (§ Open Questions 10). True-up owner
    decision 21 has three send states and these words name one (§ Open Questions 11), while the
    delivery-engine plan's M1.4 already says swarm-empty "is a state the shell must show". If
    item 39 stays held, `lapsed` cannot be walked and the delivery-engine plan's M1.3d (bounds,
    the refusal at a bound, and `lapsed`) is the task that stalls.
  - **Done when:** (behavioural) the owner has answered every item of the walk; each answer is
    quoted in the committed document beside its item, in the owner's words (the ledger is
    untracked working state, § Verified Assumptions row 26); and the document carries an "Owner
    decisions" list in the true-up's one-line-per-item form, each item with its state, that the
    application pass can apply without designing anything.
    (verification) the three reads above pass; `cd beta/drystone-spec && f=<the document> && grep -oE '§[0-9]+(\.[0-9]+)*' $f | sort -u | while read s; do n=${s#§}; grep -qE "^#+ ${n}\.? " part-2-certifiable-design.md part-1-reasoning-underpinnings.md || echo "UNRESOLVED $s"; done` prints only lines the document itself
    explains (sections it proposes to create, or references outside the spec); every `l.N` line
    cite and every quoted phrase in the document is opened and read by hand, and the pull
    request says so; the pull request's CI is green.
    *What the loop cannot catch (it is a floor, not a gate):* it searches Part 1 and Part 2
    together, so "Part 1 §2.0.1" passes if either file has that number; a reference to the
    document's own section numbers resolves against Part 2 (the true-up says "§5" for its own
    §5 at l.33, 38 and 64 and the loop counts it resolved); it checks no line number, no quoted
    phrase and no appendix reference (A.9); it checks only the first number of a range; and the
    dots in the number are unescaped in the pattern. The hand read covers those.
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
    and must show the accepted wording. Item 39's held state is written in eight places
    (§ Verified Assumptions row 21), and all are read, not one:
    `grep -nE 'held\b.*(39|T7)|T7.*held|waits on T7|Draft for discussion' ` on the
    true-up (7 lines today: 8, 76, 120, 122, 134, 138, 1234), every hit opened, plus the
    T-10-1 per-item block read by hand (its Decision line says "needs-call", a phrase 22 lines
    of the true-up share, so it is not in the pattern). After the task: the Status block (l.7-8), item 41's clause
    (l.122), the draft under "Open threads" (l.134), the "New work" line (l.138), the T-10-1
    per-item text (l.1020-1033) and the §5 croft-stack row (l.1234) each say settled, with the
    date. The tally sentence (l.76) is the record of the walk of 2026-10-29 and 2026-11-06 and
    was left unchanged when item 27 settled (row 22); it stays unchanged, and one dated line is
    added directly after it: "Since the walk: item 27 settled 2026-11-29; item 39 settled
    <date>." so no reader of the tally sees either as held.
  - **Depends on:** M0.6 (§ Open Questions 1); the owner taking up item 39 (§ Open Questions 2).
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`; `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** the owner's wording may differ from the held draft, which is the point of the
    walk; the task then records the owner's words and marks the draft superseded, it does not
    defend the draft. The task's own quotation of the draft uses two ellipses, and the first
    drops the permission clause and the draft's cite of Part 1 §2.0.1 (row 2): the walk shows
    true-up l.134 in full. "Not in Part 1 §2.0.1" above is true of the label T7 only; the draft
    itself points at Part 1 §2.0.1, which exists. Item 27 sits in the same tally sentence and is
    settled: the tally sentence is not edited, and the dated line added after it (wiring test)
    states item 27's settlement without reopening it. The draft requires local-clock uses to be
    "few, declared on the profile"; the rows that declare them are M0.4's, which therefore
    depends on this task for those rows. The whose-clock answer (parent decision 21) is new relative to the held
    draft, so it is walked as its own item, not folded in silently.
  - **Done when:** (behavioural) item 39 is no longer held: the true-up states the accepted T7
    wording and the whose-clock rule in the owner's words, and the application pass can apply it.
    (verification) the reads above, every hit of the grep opened; the owner's words are quoted
    in item 39 itself (the ledger also holds them, as working state); CI green.
  - **Validation:** narrow. The owner's acceptance is the validation.
- [ ] **M0.3 Follow rules: a design task with its own walk (plan decision 35).** *Probe:* the
  grammar in `the-shape-of-disagreement.md:113-131` is from a parked note; only its verb list is
  defined, the match side is one example, and its `follow_canonical` is a hash where true-up
  decision 33 says "neither a hash". Decision 33 added one sentence, not a grammar. Draft the
  rule shape, the defaults and the screen behaviour and walk them with the owner before anything
  enters Part 2: what a rule may match on, which verbs exist, that the protocol never evaluates
  it, that bystanders default to both lineages and the subject MUST NOT receive "both"
  (P2:1369), and what the client shows and allows while a fork is unresolved (today's banner
  blocks sending, `android/social/…/Rendering.kt:80-86` with the whole composer disabled at
  `SocialScreen.kt:113-115`, the opposite of this model). The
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
    in its Status block and under "Open threads", only if not already added); `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** the parked note's grammar reads as finished and is not: its match side is one
    example and one of its verbs contradicts decision 33, so drafting from it imports the
    contradiction. The screen behaviour reverses what the app does today (send blocked under the
    banner), which is a product decision the owner has not been shown as a screen; the walk needs
    the current screen beside the proposed one. The delivery engine waits on this task.
  - **Done when:** (behavioural) the owner has walked what a rule may match on, the verb list,
    the bystander and subject defaults, and what the client shows and allows during an unresolved
    fork; each answer is quoted in the section beside its item; the section carries an "Owner
    decisions" list with a state per item.
    (verification) the reads above; the reference loop of M0.1 on the document and its hand
    read of line cites and quoted phrases; CI green.
  - **Validation:** narrow. The owner's walk is the validation.
- [ ] **M0.4 The profile tells the truth about two apps.** *Probe:* split the croft reference
  column into calling (Mode 1, relay live, no meer) and social (direct, no relay, no meer,
  pairing-card discovery, local announcement from M2.1), add the fan-out-model row (true-up
  decision 23), the hold-schedule row, and one row per delivery technique (plan decision 15).
  Rides the M0.1 proposals document. *Success:* no row claims something the tree does not run
  (true-up l.1267 mismatch closed); `Design` (rung C). *Disposition:* promote. *Gates:* M0.1.
  (Pass 2: the l.1267 mismatch is already closed on paper by accepted true-up owner decision
  28, with different wording, "Mode 1: relay live; meer designed, not deployed". The two-column
  split replaces that correction, so it AMENDS decision 28 and is walked as its own item:
  § Open Questions 12.)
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
  - **Depends on:** M0.1; D3; M0.2 for the hold-schedule row and for the rows that declare a
    node's local-clock uses (the held T7 draft says such uses are "declared on the profile";
    retry, hold and liveness counting are the ones this family builds). Those rows are marked
    open if M0.2 is not done, and the rest of the section can be walked without them.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md`; `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** the fan-out-model row rests on true-up decision 23, which the application pass
    has not yet written into §6.6.5, so the row cites the decision, not a section that exists.
    Rows for techniques that land in M1 and M2 can be read as claims; the realized mark is what
    prevents that, and the task's own Success ("no row claims something the tree does not run")
    is checked against the tree on the day, not against this plan. One row is already written by
    both documents: the Deployment-mode row, which true-up owner decision 28 corrects one way
    and this task another (§ Open Questions 12); D3 lists any others. Every accepted §6.1 row
    (decisions 8, 10, 18, 19, 27, 28, 37, 38, 40 and T-C-1) was written against one croft
    column, so after a split each needs a column, and choosing it is design the application
    pass may not do: the section's "Owner decisions" list assigns each to calling, social or
    both.
  - **Done when:** (behavioural) the owner has accepted the two-column split as an amendment of
    true-up owner decision 28, each new row, and a column for every existing §6.1 row; the
    section carries its "Owner decisions" list with the owner's words and a state per item.
    (verification) the read above; every §6.1 row of the true-up appears in the list with a
    column; CI green.
  - **Validation:** narrow.
- [ ] **Close-out (always last).** Outcome Summary in this file; Status updated; the parent's
  family table row 2 State column updated; deferred work listed (anything a walk left open,
  with the task that now gates on it); Discoveries, each answering "which pass should have
  caught this?". The worktree is NOT removed: it is the feature's claim and the application pass
  runs in it next (the workspace's teardown rule removes a worktree when its branch has landed
  and the feature directory when its last member lands; this feature has a further step, so
  the removal belongs to the session that lands that step).
  - **Write-set:** this file; `alpha/plans/2026-11-29-plan-async-messaging-base-case.md`
    (one table cell).
  - **Depends on:** M0.1 to M0.4.
  - **Done when:** the Status line says what was accepted and where; `grep -n 'Spec proposals'`
    on the parent shows the new state. Each task's pull request has already moved both, so
    Close-out confirms them and does not write them for the first time.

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
   the delivery engine (M1.3, M1.15) waits on M0.1. Recommendation: only `lapsed`, the hold-window
   paragraph and the hold-schedule row wait (`lapsed` is defined by the hold window passing, so
   it cannot be walked before the clock wording); the other seven words and the primary-device
   rule are walked as soon as the parent is accepted, and the M0.1 and M0.4 pull request lands
   with `lapsed` and those rows marked open. What then stalls while item 39 is held is one
   task, the delivery-engine plan's M1.3d.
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
10. **PHASE-GATED (M0.1). Is the primary-device fact specified now, or recorded as direction
    outside the spec?** M0.1 proposes "a signed statement in the persona's ring" for Part 2. Who
    signs it, the persona root or a client, belongs to a thread the owner already placed: true-up
    owner decision 12, *"we need to do more work here but I don't want to pollute the spec at
    this point"*; decision 13, "§5.2 unchanged. Direction recorded outside the spec"; decision
    42, the plan "identity flows from the persona" (not written). Options: specify the fact now
    in a form that does not depend on who signs; specify it with the signer left to the
    identity work; or record it as direction and let the delivery engine use the first-joined
    default until identity lands. No recommendation is recorded here until D1's table exists.
    The identity-and-pairing plan does not mention a primary device and needs a cross-reference
    either way.
11. **PHASE-GATED (M0.1). What does the sender see for the two send states the eight words do
    not name?** True-up owner decision 21 (accepted) has three: refused or failed; accepted with
    a neighbour (`offered`); and swarm empty, which the sender "MUST treat … as not sent
    (surface it, or hand the bytes to another carriage per §6.6)". Options: both stay `held`
    with a stated reason shown beside it; or a ninth word. The delivery-engine plan's M1.4
    builds the swarm-empty state and needs the answer. Recommendation: `held` with a reason, so
    the status set stays the owner's eight.
12. **PHASE-GATED (M0.4). Does the two-column split replace the correction the owner already
    accepted for the profile's Deployment row?** True-up owner decision 28: "profile Deployment
    row corrected", worded at true-up l.1267 as "Mode 1: relay live; meer designed, not
    deployed". M0.4 would instead split the croft column into calling (Mode 1, relay live, no
    meer) and social (direct, no relay, no meer). Accepting the split amends decision 28 and
    means every other accepted profile row needs a column. Recommendation: accept the split,
    recorded as a new item that supersedes the Deployment-row clause of decision 28.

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
  of writing after D4, as the task already says; today's ends are T-6-15, T-7-6, T-10-2 and
  T-C-1 (profile items continue T-C). The new document's "Owner decisions" entries are numbered
  P-1, P-2 and onward across its three sections and cited as "proposals decision P-n", because
  a third list starting at 1 would give the family a third row 27 and row 31 (Pass 2, lenses A
  and B). The parent's Documentation impact line that says "as true-up items" is the parent's
  to align.
- Decided by agent (Pass 2): the tally sentence at true-up l.76 is left as the walk's record
  and a dated "Since the walk" line is added after it, because that is what was done when item
  27 settled (commit `b34bc58` left the tally alone) and it corrects the stale clause about 27
  without touching item 27's text.
- Decided by agent (Pass 2): the pointer to the new document goes in the true-up's Status
  block as well as under "Open threads", because "Open threads" is headed as a list of things
  unsettled and accepted text listed only there would read as unsettled.
- Decided by agent (Pass 2): each section of the new document carries a Status line (DRAFT, not
  walked / WALKED, not applied / APPLIED) and a state per item, and the draft is committed and
  pushed before its walk, because a walk has paused for three weeks in this worktree before and
  a branch once sat unpushed.
- Decided by agent (Pass 2): the owner's words are quoted in the committed document; the ledger
  stays the working record, because it is untracked.
- Decided by agent (Pass 2): this file's own Status and Execution Log lines are execution
  records and are not counted in a task's write-set; the parent's State cell is counted, which
  puts M0.1 and M0.3 at three files each.
- Decided by agent (Pass 2): M0.1's read (3) covers the helpers and test-rig plans too, and
  excludes test names and identifiers, because the delivery-engine plan kept its abbreviating
  test names as identifiers in the cross-plan fix.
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

### Pass 2: Independent review — 2026-12-21
Reviewers: general-purpose, model fable passed explicitly, one per lens. Raw totals: A [0/9/6],
B [0/8/9], C [0/8/7]. The vetting (every claim re-opened at the cited file and line, commands
re-run) was done by the session that wrote the plan, in a fork of it; the reviewers were fresh.
Reports: worktree-local `grounding/pass2/spec-proposals-A.md`, `-B.md`, `-C.md`.
**Found (merged):**
- The reference loop reported existing sections as missing (C1). Re-run: pattern `\. ` gives 97
  references, 10 unresolved; `\.? ` gives 7; §11.6, §11.9.1 and §11.11 are at P2 l.2148, 2370,
  2617. Row 19 was wrong on three of its ten.
- The loop's limits were not stated (C2): both files searched together, the document's own
  section numbers, line cites, quoted phrases, appendices, ranges. True-up l.33, 38, 64 read.
- Item 39's held state is in eight places, and M0.2 read three (A4, B3). The grep re-run: l.8,
  76, 120, 122, 134, 138, 1234, plus the T-10-1 block at l.1020 read.
- The tally cannot "agree" (C3, B3): it still names item 27 as held. `git show b34bc58`: six
  hunks, tally untouched.
- A written proposal had no applied marker and the pointer sat under a list of unsettled things
  (A1, B8). FEATURE.md intent and true-up l.3-8, l.131 read. The 2026-07 file's l.3 is "PROPOSED,
  not applied"; the reviewer's "all items landed" block was not looked for and is not relied on.
- A walk stopped halfway left no visible state (A2); the owner's words lived only in an
  untracked ledger (A3; `check-ignore` re-run, `.gitignore:29:/worktrees/`).
- `lapsed` is one of the eight and is defined by the hold window, so Open Question 3's
  recommendation ("the eight words … are walked") contradicted itself (A5). The delivery-engine
  plan's M1.3d builds `lapsed` (read).
- Rollback covered one window only (A6); no rule carried a renamed word or a contradicting
  answer outward (A7); progress showed only at Close-out (A8).
- A third numbered "Owner decisions" list would collide with the other two (A9, B6); T-C-1
  exists and D4 did not check T-C (grep re-run).
- M0.4 rewrites a row accepted true-up owner decision 28 already corrects, and §6.1 is written
  against one croft column (B1, C7). True-up l.109, l.1250-1279 read. Needs the owner.
- The primary-device fact enters the thread decisions 12, 13 and 42 kept out of the spec (B2).
  True-up l.93, 94, 123 read; 0 hits for those items here and 0 for "primary" in the
  identity-and-pairing plan. Needs the owner.
- The eight words name one of decision 21's three send states (B4). True-up l.102 and the
  delivery-engine plan's M1.4 read. Needs the owner.
- Read (3) was too narrow (B5, C4): the helpers plan uses `held by <helper>`, the test-rig
  plan's MH.2 pins "delivered or lapsed, never both, never neither", and the delivery-engine
  plan's M1.16 test name abbreviates a status (all three read).
- The T7 draft's "declared on the profile" had no owner (B7). True-up l.134 read.
- The elision note understated what M0.2's first ellipsis drops; "not in Part 1 §2.0.1" was
  true of the label only (C5). Part 1 l.178 read.
- Stale facts (A, B8, C6): the HEADs; parent row lines (now l.386-417); the M0.x counts in
  siblings (23, 14, 9 re-counted); "horizon" 8 whole-word; the composer, not only Send, is
  disabled (`SocialScreen.kt:113-115` read).
**Dropped:**
- B8's "the worktree is NOT removed … has no row in the Exceptions register": the teardown rule
  (`COORDINATION.md` l.312-320) removes a worktree when its branch has landed and the feature is
  done; this feature has a further step in the same worktree. Not a defect of this plan; the
  Close-out now says why. Whether a feature that lands several pull requests from one standing
  branch needs a register row is the workspace's question, reported to the main session.
- A1's citation of a "Historical record — all items landed" block in the 2026-07 file: not
  checked and not needed; the Status-line precedent stands on the true-up and that file's l.3.
- C4's alternative fix (rename the delivery-engine test): not applied; test names are excluded
  from the read instead, matching that plan's own cross-plan decision.
**Changed:**
- § Verified Assumptions: preamble HEADs; rows 2, 3, 5, 14, 17, 18, 19 corrected; rows 21 to 28
  added.
- § Documentation Impact: the true-up edit list, sibling counts, the FEATURE.md hand-off, the
  parent cell per pull request.
- § Delivery shape: the owner's words in the committed document; draft pushed before the walk
  with a state per item; a Status line per section; progress per pull request; the
  contradicting-answer rule; rollback in three cases.
- D1 reads true-up decisions 12, 13, 42 and identity M3.1; D3 names the known overlap and gives
  every §6.1 row a column; D4 checks T-C.
- M0.1: wiring reads (1) to (3) widened; Depends on, Write-set, Risks and Done when; the loop
  corrected to `\.? ` with its limits and a hand read beside it.
- M0.2: the wiring test reads all eight places; the tally rule; the elision and Part 1 notes;
  Write-set gains the parent cell.
- M0.3: composer wording; Write-set; Done when.
- M0.4: the amendment of decision 28 stated; Depends on M0.2 for the local-clock rows; Risks
  and Done when.
- Close-out: the teardown note; per-pull-request status.
- § Open Questions: item 3's recommendation corrected; items 10, 11, 12 added (owner-owned,
  PHASE-GATED); seven decided-by-agent lines added.
**Confirmed:**
- No BLOCKER from any lens. Item 27 is nowhere reopened; item 39 is treated as held throughout
  and the quoted draft matches true-up l.134.
- True-up items 21, 23, 24, 26, 31, 33 as cited; P2 l.1357 a MAY and l.1369 the subject MUST
  NOT; T7 at P2 l.1860; every Part 2 line in rows 4 to 10; the status-word counts of row 5
  other than "horizon".
- Green CI says nothing about this plan's output (`site/build.py:44-62`).
- M0.3 landing first is coherent (create-or-edit, pointer-if-absent in both write-sets).
- Hand-offs accepted by task id on the other side: delivery-engine M1.5 and D2 (walked, then
  applied), M4.6 mirrored in three plans, helpers M5.3 for the per-helper and cellular rows, the
  application pass named as the feature's step. Sibling spellings corrected and marked pending.
- Parent decisions 8, 15, 16, 17, 21, 23, 35, 39 and family row 2. The file-name pattern. No
  other open pull request or worktree touches `beta/drystone-spec/` (`gh pr list`: only 89).
- Every write-set is three files or fewer.

## Execution Log

(empty; nothing is started)

## Next pass

Paste to resume: `/phase-plan pass3 /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery/alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`

- **Plan:** the path above (discovery repo, `alpha/plans/`).
- **Base commit:** discovery `origin/main` `1c3be6b`, worktree HEAD `392d3b6` plus this pass's
  uncommitted edit (pull request 89 open and carrying this work); re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery rev-parse origin/main HEAD`
  after a fetch. Croft facts were re-read at `origin/main` `a5a154f`, worktree HEAD `4a7cb92`
  (croft pull request 39 open).
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery`.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/pass3.md` (after
  `skills/phase-plan.md`).
- **Standing commit OK:** none recorded for this plan. Pushing and opening a pull request need
  no asking; merging does.
- **Locked decisions:** parent decisions 8, 15, 16, 17, 21, 23, 35, 39; true-up owner decisions
  12, 13, 21, 23, 24, 26, 28, 31, 33, 42 as accepted (28 is amended only if the owner says so,
  § Open Questions 12); item 27 is settled and not reopened; item 39 is held; the status words
  as quoted in M0.1 are the owner's starting text.
- **Open items:** § Open Questions 1 to 12. 1 is BLOCKING and in the main session's walk
  (P1-1). 10, 11 and 12 were added by Pass 2 and are owner-owned, PHASE-GATED. Item 39 is held.
- **Risk targets for the quality gates:** (1) nothing here is code, so "TDD ordering" means
  each read is written and seen to FAIL on today's files before the task's edit: check each
  wiring read and grep states its failing result today; (2) the reference loop is a floor with
  stated limits: is the hand read specific enough that someone can fail it; (3) M0.2's eight-
  place grep: would it miss a ninth place a later edit adds; (4) M0.1's read (2) when `lapsed`
  is open: can it pass vacuously; (5) M0.4's "every §6.1 row has a column": is the row count
  stated so a missing row is detectable; (6) the per-item state and Status line: is there a
  read that fails if a section merges with an item still proposed.
- **Next deliverable and done-when:** Pass 3, the quality gates, logged as
  `### Pass 3: Quality Gates — <date>` in the Review Log; done when every task's checks can be
  seen to fail today and the open items are walked or tagged.
