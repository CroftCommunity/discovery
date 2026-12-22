# Messaging with no centre — the spec proposals (status words, primary device, clocks, follow rules)

date: 2026-12-21
**Status: DRAFT.** Nothing below is started. Pass 1 and its gap-analysis step done 2026-12-21;
Pass 2 (independent review) done 2026-12-21; Pass 3 done 2026-12-21 (quality gates); cross-plan reconcile 2026-12-22; spec alignment pass applied 2026-12-22 (§ Review Log). Open Questions 1 was
answered by the owner the same day: this plan waits on the parent's ACCEPTED, which the owner gave on 2026-12-22 (parent decision 66). This is one plan of a family; it was split out of
the parent on 2026-12-21 at the owner's direction ("this is a family of plans … we could refactor
how the plans are laid out and linked"), moving text without changing any decision.
**Parent:** discovery `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` — the scene, the standing principle, the scenario ladder
(B0…B+8), the milestone order, the Decision log ("plan decision N" below means a row of the
parent's log), the open questions and the learnings. Read it first.
**Serves:** parent milestone M0 (tasks M0.1–M0.4).
**Waits on:** the parent plan ACCEPTED (M0.6; owner, 2026-12-21, walk item P1-1: "12", looking may start and building waits, and spec drafting is not looking; met 2026-12-22, parent decision 66); true-up item 39 (T7), which the owner settled on 2026-12-22 (parent decision 68; M0.2 writes the settled wording into the true-up, which reads held until it does); the owner, for each walk.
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
(T7) was held open as true-up item 39 until the owner settled it on 2026-12-22 (parent decision
68), and the true-up does not yet carry the settled wording. Whose clock measures a Group's
liveness window is said by the spec, though not at the line that sets the window (P2:2158):
liveness is tracked "*locally*" (P2:1180) and "measured locally as a private input only"
(P2:1646). The "always follow Bob" rules the owner asked for exist only in a parked thinking note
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
`.github/`, croft `core/` or `android/` changed between those commits. Re-checked in Pass 3 the
same day: discovery `origin/main` still `1c3be6b` (`git ls-remote`), worktree HEAD `549411d` (the
Pass 2 commit; the only file changed since `392d3b6` is this plan); croft `origin/main` `a5a154f`,
worktree HEAD `b62c14c` (two sibling plan files changed since `4a7cb92`, nothing under `core/`,
`android/`, `ffi/` or `ports/`). Rows 29 to 36 are Pass 3's. `P2` is `beta/drystone-spec/part-2-certifiable-design.md`;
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
| 15 | The true-up's T series ends at T-6-15, T-7-6 and T-10-2; `T-6-16` has no hit in croft or discovery other than this plan, which names it as the number not yet used | `grep -oE 'T-6-[0-9]+'` and `T-(7|10)-[0-9]+` on TU; `grep -rIl T-6-16` (Pass 3: 1 file, this one) |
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
| 29 | (D2, resolved in Pass 3.) No: the cursor the spec describes is not a per-author high-water mark reported to the author. The per-author mark is something a member knows locally from the sealed sequence indices it holds, and it "can name precisely which positions it is missing" (P2 l.818, §6.8.1); arrival over any path updates it (l.822). The `(G, D)` cursor a returning member reports is one position on the governance stream and one on the dataplane stream (l.1186, §7.4). Reconciliation compares summaries of ranges (l.820). No sentence says either side tells the other its per-author mark, and none lets an author read a peer's holdings as an acknowledgement. Smallest addition: one sentence in §6.8.1 that a reconciliation exchange lets each side learn which of the other's author-indexed positions the peer holds, and that an author MAY treat a peer's holding of its own position k as that client's acknowledgement of k. A high-water mark alone over-claims when the peer has a gap below it | Read P2 l.742-754 (§6.6.3), l.818-822 (§6.8.1), l.1186-1194 (§7.4); `grep -n 'per-author\|sequence index\|high-water'` on P2: l.660, 818, 822, 1581, 2968 only, none in §6.6.2; the delivery-engine plan's M1.13 and M1.15c read (M1.15c said then that reconciliation start "carries the primary's high-water mark"; M1.13's text does not mention one. Reconcile, 2026-12-22: M1.15c now records that draft as wrong, cites this row, and its part M1.15c-i waits on the answer through that plan's D2 (a); § Open Questions 14) |
| 30 | (D3, resolved in Pass 3 except the proposed columns.) The rows M0.4 writes, against what the true-up already writes: (a) Deployment mode, split in two columns: OVERLAP, the true-up rewrites it (decision 28, §6.1 l.1267); owner, § Open Questions 12. (b) Fan-out model: no overlap; true-up decision 23 says "profile declares" but §6.1 has no fan-out row and the roll-up (l.129) does not list item 23, so M0.4 owns the row. (c) Hold schedule: no overlap; the true-up's Retention row (decision 27) is a helper's hold, a different thing. (d) Delivery techniques: no overlap; parent decision 15 names two, reconciliation and a re-sealed push, so two rows. (e) Local-clock uses (retry, hold, liveness counting): no overlap in rows; adjacent to the fabric's wall-clock rows the true-up adds under decision 40 (camp TTL, mint TTL), which stay the true-up's. Row sets: §6.1 has 23 table rows (22 named dials and one "(no row)" line that adds rows); the profile's §3 croft table has 22. They are not the same 22: §3 has "Invite-lapse window" and "Enactment for returns", which §6.1 never reads; §6.1 has "Resolution threshold", "Readmission threshold" and "Exit voice", which §3 lacks | Read `implementation-profile.md` l.1-177 and TU l.1250-1278 in full, TU l.129; first columns listed with `awk` over TU l.1256-1278 (23) and the profile l.123-144 (22) |
| 31 | (D1, partly resolved in Pass 3.) Four candidate homes for a primary-device statement, from the sections read: (1) the device-Group (§6.6.5, l.760-768): "all its leaves belong to one owner", so a statement there is readable by the persona's own devices only and no other member can read it; (2) the client's leaf or credential in each conversation Group (§5.2 l.260: a client is one leaf, one signature key, one credential; l.1759: members can already tell a principal's clients apart): readable by that Group's members, per Group, and it adds to the client-correlation cost l.1759 accepts; a mark in the credential is signed by whoever signs the credential, which is the thread of true-up decisions 12, 13 and 42; (3) a new fact in the conversation Group's chain, authored by one of the persona's clients: readable by members, a new fact type, and "which client may speak for the persona" is the same thread; (4) the published record (true-up decision 38, §6.9.3, not yet written): readable by anyone who resolves it, and it needs a host, so it cannot be the only home under the standing principle. None fits without new text. Not read in this pass: §4.5, §4.5.1, §10.2 and the identity-and-pairing plan's M3.1 text | Read P2 l.246-266, l.760-768, l.1759; `grep -ciE 'primary\|first-joined'` on the identity-and-pairing plan: 0 |
| 32 | The reference loop of M0.1's Done when prints nothing, and exits 0, when the document does not exist or contains no `§n` reference. On a line holding `§99.9` and `§6.6.5` it prints `UNRESOLVED §99.9` and resolves `§6.6.5`; on the true-up it prints 7 lines of 97 (row 19, re-run) | Run on 2026-12-21 in Pass 3: on the missing proposals file (silent), on a two-reference line through a pipe, and on TU |
| 33 | M0.1's read (3) run today: every backticked status token in the delivery-engine, social-app, helpers and test-rig plans is one of the eight, with five residual hits that are not statuses a task says a person sees: a bare `delivered` in the delivery-engine plan's "what we expect to learn" sentence and in its and the social-app plan's review-log lines that quote the old finding, and a bare `held by` in the helpers plan's prose ("`held by` and the helper's name") and its search-term list. Counts: delivery-engine `held` 4, `offered` 3, `lapsed` 8, `delivered to <persona>` 3, `received on another of <persona>'s devices` 1, `delivered` 2; social-app `held` 2, `held by <helper>` 2, `delivered to <persona>` 3, `delivered` 1; helpers `held by <helper>` 6, `held by` 2; test-rig `held` 1, `lapsed` 1. So read (3) does not fail today: the siblings were corrected by the cross-plan fix | The command in M0.1's wiring test, run 2026-12-21 at croft worktree HEAD `b62c14c`; the five residual lines opened |
| 34 | M0.2's reads run today: `grep -c '^39\. .*held open'` on TU is 1; `grep -c '^Since the walk'` is 0; the narrow held-state grep returns the 7 lines of row 21; a wide sweep for any mention (`grep -nE '\bT7\b\|item 39\|decision 39\|T-10-1'`) returns 19 lines: 8, 48, 50, 51, 76, 120, 122, 134, 138, 231, 1020, 1022, 1028, 1033, 1072, 1210, 1219, 1234, 1316. The tally sentence (l.76) sits in the middle of a paragraph that runs l.74-80 | Run 2026-12-21 in Pass 3; l.74-80 read |
| 35 | Nothing under `beta/drystone-spec/` records a proposals file in `CHANGELOG.md` or `README.md` (0 hits for `proposed-changes` in both); true-up owner decision 5 (l.86) has the application pass write a changelog entry "for this true-up" | `grep -n 'proposed-changes\|true-up\|trueup'` on both files; l.86 read |
| 36 | § Open Questions 1 is not answered: the ledger's last lines on it read "P1-1 still NOT ANSWERED" and list the options as put | `grep -n 'P1-1'` on `worktrees/drystone-apply/ROADMAP-DECISIONS.md` (l.746-846), read 2026-12-21 about 4:30 PM (UTC-6) |

Not observed live: nothing here runs. Every output is `Design` (rung C).

Since 2026-12-22 (spec alignment pass): item 39 is settled by the owner (parent decision 68).
Rows 2, 21 and 34 describe the true-up as it still reads, which is the file M0.2 edits; they
are the failing state of M0.2's reads and are left as dated records. Row 4 stands (P2:2158 does
not say whose clock) and is completed by P2:1180 and P2:1646, which do. Row 36 was overtaken the
day it was written (§ Open Questions 1). Row 30 (d) names "a re-sealed push" as a delivery
technique: parent decision 72 removed it, and M0.4 writes no row for it.

## Documentation Impact

This plan adds one file and edits one. Search terms and hits (2026-12-21, croft and discovery
worktrees, build and dependency directories excluded):

- `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` — NEW (name
  decided by agent, § Open Questions). Created by whichever of M0.1 and M0.3 runs first; M0.3 and
  M0.4 add their sections to it. "proposals document": 6 files in discovery (this plan, the
  parent, the two review files, two generated prompts), 0 in croft; none names a file, so no
  reference goes stale.
  Two sibling tasks may hand this document an item, and neither is a task of this plan: the
  delivery-engine plan's M1.9b-iii, only if its reconciliation key differs from the "linear
  `(device, lamport)` key space" Part 2 l.824 names, and its M1.13a, for each place its D7
  finds the reconciliation design departing from the spec. Such an item takes its numbers the
  way this plan's do (the T series after the greps of D4 on the day; a P-n entry continuing the
  list), starts at `State: proposed`, and is walked with the owner like any other.
  Four items are handed to this document by the spec alignment pass of 2026-12-22 (parent
  decision 69). The task that creates the document writes each in as a stub, numbered and
  stated like any other item, at `State: proposed`, and its pull request lists the four by
  name; a missing one fails that task's Done when.
  1. *No removal kind scoped to one client.* The spec's removal kinds are departure and ban,
     and "Bans are lineage-scoped and cover all of a lineage's clients" (P2:2022), yet a lost
     device is "revoked by ordinary two-phase expulsion" (P2:1164). From the persona-identity
     plan's question 5.
  2. *An erratum.* Part 1 l.176 points at "Part 2 §5 `vouch` and `get_trust_signals`"; Part 2
     has neither. Three MUSTs on vouching (Part 1 l.172-173) and no mechanism.
  3. *A loopback run is graded two ways.* `Modeled` "because it runs at loopback" (P2:824;
     P2:1301 the same) and "`Verified` at **loopback grade**" (P2:1920). The family follows
     the first except where nothing is stood in (parent decision 23's gloss); the item asks
     the spec to say one thing.
  4. *Phone measurements that contradict a platform fact the spec states as given.* "only a
     push can wake the app" (P2:782); "the OS drops it from the swarm" (P2:798). A Measured row
     of the real-constraints plan that shows otherwise is filed here by that plan's MR.9. It
     changes wording, never the rule that mobile wake is "**not a requirement of the design**"
     (P2:798).
  No proposal is filed for a re-sealed push: by the owner's answer of 2026-12-22 (parent
  decision 72) a message is sealed once and that envelope is retried, which is the spec's
  floor as written, so the delivery-engine plan has no such departure to hand over.
- `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` — M0.2 also adds one
  new owner-decision entry: the sentence at P2:510 that calls the identity "the DID" is to be
  corrected to the persona's root (parent decision 75). M0.2 rewrites item 39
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
  pass (the feature's queue step after this plan), from the accepted proposals. The changelog
  entry that records the new proposals document is the application pass's too, as true-up owner
  decision 5 did for the true-up (§ Verified Assumptions row 35); each section's "Owner
  decisions" list ends with a line that asks for it, so the pass writes it without designing.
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
  repository; listed so the hand-off is not lost). The task whose section is accepted first
  (M0.1 or M0.3) carries this as a step of its Done when and records it in the Execution Log.

## Delivery shape

- **Pull requests:** one per accepted walk, each in discovery, each a merge commit, opened
  without asking and merged once its checks are green (parent decision 65, owner 2026-12-22): (1) M0.2, the T7 wording; (2) M0.1 with M0.4,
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
- **Every read is seen to fail first.** Nothing here is code, so test-first means this: each
  task's first step, before its first edit, runs every read and grep of its wiring test against
  the files as they stand and writes the command and what it returned into the Execution Log.
  A read that already passes before the edit is recorded as a guard, not as proof, and the task
  says which fixture would make it fail. The results of 2026-12-21 are in § Verified Assumptions
  rows 32 to 34 and in each task; they are re-run on the day, because the files will have moved.
- **The state of each item is a fixed, searchable form.** In the new document every item of an
  "Owner decisions" list ends with exactly one of `State: proposed`, `State: accepted`,
  `State: reshaped` or `State: open`, and an open item names what waits on it. Before a pull
  request that claims a section accepted is opened, two reads run on the document and their
  output goes in the pull request: `grep -c 'State: proposed'` must print 0, and
  `grep -n 'State: open'` must print only items the section's Status line names. A third
  read stops the first passing on nothing: `grep -cE 'State: (proposed|accepted|reshaped|open)'`
  must equal the number of P-n items in the document (`grep -cE '^P-[0-9]+'` or the form the
  list uses), and be above 0; a 0 from the first read on a document with no `State:` line at
  all is a failure (the first read prints 0 on the true-up today, which has none). Before the
  walk both fail in the wanted way (the draft has every item proposed), which is the first
  recorded run. A section whose Status line says WALKED while the first read prints anything
  but 0 does not merge.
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
- **Calendar:** none. The order is set by the owner's availability; item 39 no longer holds anything (settled 2026-12-22).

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
    spec, and the identity-and-pairing plan had 0 hits for "primary" or "first-joined" on 2026-12-21; since
    its own passes it says it names no primary device and that which device is primary, who
    states it and whether the spec says so are the persona-identity plan's questions 12 and
    13 (IF.4).
  - **Pass 3, 2026-12-21:** partly answered by reading; the four candidate homes and who can
    read each are § Verified Assumptions row 31, and none fits without new text. What is left
    of the probe: §4.5, §4.5.1 and §10.2 (lineage and the credential), and the
    identity-and-pairing plan's M3.1, read for who signs; then the table below, starting from
    row 31. Row 31 also raised § Open Questions 13 (first-joined in what).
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
  - **Pass 3, 2026-12-21: RESOLVED by reading. No.** The answer, the cites and the smallest
    addition are § Verified Assumptions row 29. Nothing is left to run; execution re-reads the
    three cited lines if Part 2 has changed since `549411d` and otherwise uses the row.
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
  - **Pass 3, 2026-12-21:** the row list and the overlaps are answered by reading
    (§ Verified Assumptions row 30): one overlap, the Deployment-mode row. What is left of the
    probe is the proposed column, and the set it covers is wider than §6.1: the 22 rows of the
    profile's §3 croft table and the 23 rows of §6.1, taken together by name (§3 has two rows
    §6.1 never reads, "Invite-lapse window" and "Enactment for returns"; §6.1 has three §3
    lacks). Proposing a column needs each row's "What Croft runs" cell re-read against the
    croft tree on the day, which is why it is not done here.
  - **Disposition:** keep-as-fixture.
- [ ] **D4: Re-check the T series ends on the day of writing.**
  - **Probe:** the two greps of § Verified Assumptions row 15 and the T-C grep of row 28, on
    `origin/main` that day.
  - **Success criteria:** the next free numbers, recorded in the Execution Log before any item
    is numbered.
  - **Pass 3, 2026-12-21:** run today: the series end at T-6-15, T-7-6, T-10-2 and T-C-1, so
    the next free are T-6-16, T-7-7, T-10-3 and T-C-2. This cannot be settled ahead of time
    (the task exists because a scan of this kind once went stale), so it is run again on the
    day and the day's answer is the one used.
  - **Disposition:** throwaway.

**Done when:** D1, D3 and D4 are recorded in the Execution Log with their evidence (D2 is
row 29), and any answer that changes a task below has changed it, with a Review Log line.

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
  local policy), 39 (T7; held when this was written, settled by the owner on 2026-12-22, parent
  decision 68, and not yet written into the true-up). The application pass that applies them has not run.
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
  - `lapsed` — the hold window passed, counted on the author's own clock; the author is told.
    Since 2026-12-22 (parent decisions 68 and 69) three things are fixed and not walked. The
    window is the Group's value (below), not each author's. The word says the author's client
    stopped actively retrying; it never says the message left the history, because a member
    has "the history of a Group you are a member of, for the period of your membership"
    (P2:276), "the protocol must never allow *invisible* loss" (P2:714), and later messages
    chain over the lapsed one, so its absence is a gap a peer can name and fetch (P2:174). And
    it is a local record, or a value the author asserts in the payload, never a chain fact.
  New constructs to define: the primary-device fact and the opt-in (a signed statement in the
  persona's ring that members can read; the spec has no such concept today); how the author's
  client learns it — a primary that pulled the message from a ring sibling acknowledges
  implicitly, in what it reports when it next connects to the author (its high-water mark in the
  reconciliation handshake), with no separate receipt; and the open detail of a primary that
  never connects to the author directly. The **hold window** and **hold schedule** are
  owner-declared: the sending device's own setting, from several local factors (parent decision
  76, the owner: "14, it's a local device option based on several factors"). This does not change "**Loss-tolerance is a Group dial**"
  (P2:714), which is about a Group accepting visible loss: a device that stops retrying shows
  `lapsed`, and the record can still arrive by reconciliation. (For part of 2026-12-22 this read
  "a value of the Group"; that was the reviewer's over-reading, reversed the same day.) They are counted on the local clock, as the settled T7 wording
  permits. Do not reuse "horizon". *Success:* the owner has walked and accepted each word and the primary-device
  rule; every status has a named observable and none is shown without a live signal. True-up
  decision 31 states that rule for "an identity, reachability or admission state" only
  (TU:112), so its extension to the status of a message is written as an item of its own in the
  document and is not cited as if decision 31 already covered it; `Design` (rung C; nothing run). *Disposition:* items in the new
  document that continue the true-up's T series, numbered on the day after D4 (T-6-15 is the
  last today), with the "Owner decisions" entries numbered P-n (§ Open Questions, the decided
  by agent line on numbering). *Gates:* none since 2026-12-22 (it was M0.2 while item 39 was
  held; the clock wording is settled, parent decision 68).
  - **Added by the spec alignment pass, 2026-12-22 (parent decision 69).** Seven things the
    walked document must carry. None is a new status word; each is checked by read (4) below.
    1. *What `delivered to <persona>` claims under each fan-out model.* True-up owner decision
       23 lists three, "mutually inclusive, profile declares" (TU:104): race delivery;
       deliver-once via the device-Group; pull-on-wake. The document has a table with those
       three rows and, for each, the event on the author's client that makes the word true.
    2. *"Primary" carries no authority.* It is a presentation and acknowledgement convention:
       the ring "adds no leaf-to-leaf hierarchy" (P2:764). One sentence, with the cite.
    3. *Why the recommended acknowledgement is the courier form* (§ Open Questions 6).
       "acknowledging on behalf of a principal" is authority-bearing and "roots in a *living*
       principal's standing" (P2:370), so a ring sibling may carry the primary's signed
       acknowledgement and may never sign one for it.
    4. *The row when no acknowledgement can exist.* The Group "sets whether D-peer is allowed
       at all" (P2:754), and a departed member reconciles nothing: "Current membership only,
       exit is final" (P2:752). The document says what the row reads in each case, and that
       the group count's denominator is the current membership.
    5. *A view that may be behind.* A participant "**MUST NOT** display a view as "current"
       unless it is both caught up to the best-seen tip **and** has heard a beacon within the
       tier's freshness horizon; otherwise the view **MUST** surface as "behind" or
       "unverified."" (P2:1180). The document names the word or words for a whole view and
       their observable. This describes a view, not a message, so it sits in an entry of its
       own outside the eight-row table and does not change the named set of reads (2) and (3).
       The state is the delivery-engine plan's and the invariant the test-rig plan's.
    6. *Swarm empty is not sent, and custody words rest on what this phone saw.* Both rules are
       fixed and only the wording is walked. True-up owner decision 21: "the sender MUST treat
       it as not sent" (TU:102), so no word for it may imply the message went (§ Open
       Questions 11). And "Any belief about another node's state is **comparative** ... or
       **asserted** ..., never canonical" (Part 1 l.233-237): `held by <helper>` starts and
       ends on events this phone observed (the helper's acknowledgement, the recipient's
       acknowledgement, the declared window counted on this phone's own clock), and no word
       comes from the helper's account of the past (TU:108, binary presence; § Open
       Questions 16).
    7. *Which interaction tiers show the count and `lapsed`.* The tiers are "chosen at **Group
       creation**": interactive, quiet-large and broadcast (P2:892). The document says, per
       tier, whether the per-member count and `lapsed` are shown.
    **Read (4), failing today because the document does not exist:** the document has the
    three-row table of item 1, compared by row name; the sentences of items 2 and 3 with
    `P2:764` and `P2:370` beside them (`grep -c` of each cite is at least 1); a stated reading
    for each of the two cases of item 4; the view entry of item 5 with `P2:1180` cited and an
    observable that names both halves (caught up, and a beacon heard); for item 6, no
    observable cell of the `held by <helper>` row that names the helper's present state; and
    the three tier names of item 7 each beside a yes or a no for the count and for `lapsed`.
    A missing row, cite or tier fails the read.
  - **First step (before any edit):** run reads (1) to (4), the reference loop and the
    two state reads of § Delivery shape on today's files, and write each command and its output
    into the Execution Log. Expected on the day, from the runs of 2026-12-21: read (1) prints
    nothing; reads (2) and (4) and the loop report the document missing; read (3) passes and is
    a guard.
  - **Produces:** a document, no code.
  - **Call chain:** the owner's answers (parent decisions 16, 17; ledger) → the status-words and
    primary-device sections of `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` → the pointer line under "Open threads" in
    `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` → the application pass (the feature's next queue step) → Part 2 §6.10.4, §6.6
    and §6.6.5 → croft `plans/2026-12-21-plan-delivery-engine.md` M1.3, M1.15, M1.4 and M1.16,
    which build on the words.
  - **Wiring test:** nothing automated reads this document (§ Verified Assumptions row 18). The
    check that it is connected is three reads. Reads (1) and (2) fail today; read (3) passes
    today and is a guard (below). (1) the pointer exists in
    the true-up, in its Status block and under "Open threads" (`grep -n 'delivery-status-and-follow-rules' ` on it: 0 hits and exit 1 on 2026-12-21; 2 lines wanted, one inside l.3-8 and one under the "Open threads" heading, so a pointer placed twice in one of them fails). (2) the
    document has a status table with exactly these eight rows, compared by name and not by
    count: `held`, `offered`, `on my other devices`, `held by <helper>`, `received on another of
    <persona>'s devices`, `delivered to <persona>`, the group count, `lapsed`. Each row carries
    four cells that are each non-empty: the observable (the signal the author's client has
    actually received, named so that a test in the delivery-engine plan can produce it and
    withhold it), what the row shows when that signal is absent (the weaker status it falls
    back to; never a stronger one), the spec section it amends, and its `State:`. A missing
    row, an empty cell, or an observable that is the author's own intent and not a received
    signal fails the read (true-up owner decision 31). Item 39 was settled on 2026-12-22 (parent
    decision 68), so the `lapsed` row is walked with the other seven and is not left open for
    the clock wording. While the true-up still reads held (until M0.2 has run), the row's
    spec-section cell says "item 39, settled 2026-12-22, written by M0.2" and names the
    delivery-engine plan's M1.3d-ii; a `lapsed` row that is absent fails, so the read cannot
    pass by leaving the row out (§ Open Questions 3, now moot).
    The edges each row's observable must state, because each is where a wrong status would
    show: `offered` at zero neighbours (never `offered`; § Open Questions 11) and at one;
    `on my other devices` when the only holder is the author's own tablet (never any word
    containing "delivered"); `received on another of <persona>'s devices` then the primary
    connecting (it moves to `delivered to <persona>`), and the primary never connecting (it
    rests; § Open Questions 6); `delivered to <persona>` when the persona names no primary
    (§ Open Questions 13), when the persona has opted in to any device, and when the primary
    holds a later message of the author's but has a gap at this one (not delivered: the
    observable is that the peer holds this position, not that its high-water mark is past it;
    § Verified Assumptions row 29); the group count at 0 of N, at N of N and with one member
    whose only acknowledging device is non-primary (not counted); `lapsed` at the instant the
    hold window ends by the author's clock, and for a message already `delivered to <persona>`
    (it never lapses). (3) every status word used in the delivery-engine, social-app,
    helpers and test-rig plans is one of the
    eight (`held`, `offered`, `on my other devices`, `held by <helper>`, `received on another of
    <persona>'s devices`, `delivered to <persona>`, the group count, `lapsed`) and no other.
    This plan is the authority for the words; the delivery-engine and social-app plans use
    exactly these, written "pending M0.1's walk" where not final. The command, run from the
    croft worktree's `plans/` directory, lists every backticked status token with its count:
    ``grep -noE '`(held|offered|delivered[^`]*|lapsed|received on another[^`]*|on my other devices|held by[^`]*|abandoned|sent|failed|refused)`' 2026-12-21-plan-{delivery-engine,social-app,helpers,test-rig}.md``;
    any token not one of the eight is opened and read. Read (3) does NOT fail today
    (§ Verified Assumptions row 33): the cross-plan fix of 2026-12-21 corrected the bare
    `delivered` (M1.16) and "received on another device" (M1.15) it had found, and the five
    residual hits are review-log quotations, a search-term list and two prose sentences. It is
    therefore a guard, and the thing it guards against is this task's own walk: if the owner
    renames or adds a word, the read fails on every sibling line that still carries the old
    spelling, and the task is not done until the named croft pull request of § Delivery shape
    has corrected them and the read is run again. The command sees backticked tokens only; a
    status written in quotation marks is caught by the hand read of each sibling's status
    tasks (delivery-engine M1.3, M1.4, M1.15, M1.16; the social-app plan's status strings; the
    helpers plan's custody wording; the test-rig plan's MH.2).
    A screen sentence that is not a status of a message ("no path to this person right now") is
    not one of the eight; it is the social-app plan's wording and is outside this read. Test
    names and identifiers that abbreviate a status (the delivery-engine plan's M1.16 wiring test
    is named `a message reads held, then delivered`) are outside it too; the read is of the words
    a task says a person sees or the core stores. The test-rig plan's MH.2 invariant is inside
    it. Its first wording, "every held message ends delivered or lapsed, never both, never
    neither", was reported to that plan and has been reworded there: a message never carries
    two resting states at once, never ends with none, and one that reached
    `delivered to <persona>` never becomes `lapsed`; the set of resting states is read from
    this task's walked document by the task that adds the invariant. The document therefore
    says, for each of the eight rows, whether it is a resting state
    (`received on another of <persona>'s devices` and a group count short of N of N are,
    § Open Questions 6; whether `lapsed` stays one after a late delivery is § Open Questions
    15).
  - **Depends on:** M0.6 (the parent ACCEPTED, met 2026-12-22; § Open Questions 1). Not on
    M0.2 any longer: `lapsed`, the hold window and the hold schedule rest on the clock wording,
    which the owner settled on 2026-12-22 (parent decision 68), so the document quotes it from
    there and no word waits (§ Open Questions 3, moot); D1, D4 (D2 is answered, § Verified Assumptions row 29);
    § Open Questions 10, 11, 13, 14, 15 and 16 answered in the walk; for the primary-device
    rule, the persona-identity plan's IF.4 walked (its question 13, which is § Open Questions
    10 and is asked there first).
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (create, or edit if M0.3 created it); `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` (the pointer
    in its Status block and under "Open threads", only if not already added); `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** a word accepted here and changed later is rebuilt in the core, the app and the
    export. The primary-device fact is a new signed construct, and D1's first read shows it
    needs more than a sentence: none of the four candidate homes fits without new text
    (§ Verified Assumptions row 31). The "primary that never connects" case (parent open question 11) may not close in
    one walk; if it stays open the document says so and M1.15 carries it as a gate. The words
    `held`, `offered` and `delivered` already appear in Part 2 prose with other meanings (row 5),
    so the proposal has to say which uses it leaves alone. The primary-device fact may fall inside
    the persona-root thread the owner kept out of the spec (§ Open Questions 10). True-up owner
    decision 21 has three send states and these words name one (§ Open Questions 11), while the
    delivery-engine plan's M1.4 already says swarm-empty "is a state the shell must show". Item
    39 is settled (2026-12-22), so `lapsed` no longer stalls on it: the delivery-engine plan's
    M1.3d-ii (`lapsed` at the window's end) waits on this task's walk of the word and not on
    the clock wording. The hold window is the sending device's own setting (parent decision 76), which is what
    the parent's scene says in the owner's accepted words ("retrying on a schedule its owner
    declares for as long as its owner declares").
  - **Done when:** (behavioural) the owner has answered every item of the walk; each answer is
    quoted in the committed document beside its item, in the owner's words (the ledger is
    untracked working state, § Verified Assumptions row 26); and the document carries an "Owner
    decisions" list in the true-up's one-line-per-item form, each item with its state, that the
    application pass can apply without designing anything.
    (verification) the three reads above and read (4) pass; the four items the alignment pass
    filed (§ Documentation Impact) are present by name if this task creates the document; the
    two state reads of § Delivery shape give
    their wanted output; `cd beta/drystone-spec && f=<the document> && test -s $f && echo "total $(grep -oE '§[0-9]+(\.[0-9]+)*' $f | sort -u | wc -l)" && grep -oE '§[0-9]+(\.[0-9]+)*' $f | sort -u | while read s; do n=${s#§}; grep -qE "^#+ ${n}\.? " part-2-certifiable-design.md part-1-reasoning-underpinnings.md || echo "UNRESOLVED $s"; done` prints a total above 0 and then only lines the document itself
    explains (sections it proposes to create, or references outside the spec). The `test -s`
    and the total are there because the loop alone prints nothing for a missing file or a file
    with no reference, which reads as a pass (§ Verified Assumptions row 32); no total line, or
    `total 0`, is a failure. The step for `FEATURE.md` (§ Documentation Impact) is done and
    logged if this is the first section accepted. Every `l.N` line
    cite and every quoted phrase in the document is opened and read by hand. So that this read
    can be failed, the pull request body carries the list: one line per cite or quotation, with
    the file, the line and the first words found there, and the count (`grep -oE 'l\.[0-9]+' $f | wc -l`
    for the line cites). A cite whose line does not hold the words, or a list shorter than the
    count, fails. The pull request's CI is green.
    *What the loop cannot catch (it is a floor, not a gate):* it searches Part 1 and Part 2
    together, so "Part 1 §2.0.1" passes if either file has that number; a reference to the
    document's own section numbers resolves against Part 2 (the true-up says "§5" for its own
    §5 at l.33, 38 and 64 and the loop counts it resolved); it checks no line number, no quoted
    phrase and no appendix reference (A.9); it checks only the first number of a range; and the
    dots in the number are unescaped in the pattern. The hand read covers those.
  - **Validation:** narrow (a document). The owner's walk is the validation; the reference loop
    and the three reads are the mechanical floor.
- [x] **M0.2 T7, the settled wording written into the true-up — ✅ DONE 2026-12-22** (§ Execution Log) (titled "the held draft
  verbatim" until the owner settled item 39 on 2026-12-22). *Probe:* M0.2 writes the settled
  wording into the true-up word for word (parent decision 68; the ledger):
  "Not require nodes to agree on a wall clock, or one node to bound another's clock (its
  difference, its drift, or a duration measured on it), for any decision that bears on Group
  standing, ordering, or the validity of a fact: between nodes a time is only an assertion
  (Part 1 §2.0.1). A node MAY use its own clock as a private input to the mechanics of exchange
  (leases, timeouts, freshness windows, retry); such uses MUST be few, declared on the profile,
  and able to affect only whether and when a node is heard, never the authority or validity of
  what it says. The fabric plane MAY compare clocks across helpers for reachability leases,
  never for a Group act."
  The first sentence is the owner's, from their guidance of that day (*"not require agreement
  on a wall clock where it can only be an assertion between nodes for authority bearing
  decisions"*). The second and third are the held draft's at true-up l.134, except that the
  third no longer carries the draft's "(§6.5.2)". It stands beside the owner's earlier
  sentence: *"a device can and really has to consider
  its own local time as authoritative for its own operations … it's other devices that you can't
  ever assert time is accurate on."* T7 lives at Part 2 l.1860 today, as one row of the §10.3
  transport table ("Not require a wall-clock for any authority-bearing decision"), and the same
  rule is stated in eleven other places of Part 2. The item M0.2 writes lists all twelve, so
  that the application pass rewords each or leaves it knowingly:
  P2:154 (a wall-clock "**MUST NOT** appear in any identity, ordering, or authority-bearing
  computation"); P2:1000 (R4: a bound is "an epoch boundary or membership-graph generation and
  **not** a wall-clock interval"); P2:1180 (time-since-last-heard is tracked "*locally*");
  P2:1646 ("Liveness is measured locally as a private input only"); P2:1745 (a disqualifier:
  "a **wall-clock** dependency for epoch validity or ordering"); P2:1813 (an invite's lapse is
  "never wall-clock"); P2:1827 (an admission lifetime in "**wall-clock time**" is a
  disqualifier); P2:1860 (the T7 row); P2:2233 (token expiry is "generation- or
  epoch-denominated, never wall-clock"); P2:2322 (precedence, then a content address: "Never a
  wall-clock"); P2:2752 (an expiry bound is "an epoch or generation bound, not a wall-clock
  interval"); P2:2756 ("the timestamp tiebreak is uncorroborable").
  Two uses of a duration are checked against the settled wording, and the verdict on each is
  written beside the list: the liveness-window table, which is in days (P2:2174-2179), and the
  24 h cadence of the strict post-compromise posture (P2:2580). Each is either a node's own
  clock used as a private input and declared on the profile, or it is named as a place the
  spec must reword.
  The same task writes the answer to whose clock measures a Group's liveness window (plan
  decision 21, amended by parent decisions 68 and 71). Each member's device counts for itself.
  What it counts is observed processing epochs: the key-update rounds it did not itself see the
  other member process, never how long since that member last wrote. "Migration to cold
  **MUST** be triggered by liveness (epoch-processing) and **MUST NOT** be triggered by
  activity (message-authoring) alone, because migrating a silent-but-syncing reader would evict
  a fully-functioning member" (P2:2189). The member may propose the removal. The removal is the
  departure kind, with standing intact and no ban ceiling: "liveness machinery carries the
  roster consequence, standing intact" (profile l.64). The Group accepts or refuses under its
  ordinary removal rules, never by comparing timestamps. The spec already says whose
  measurement it is (P2:1180, P2:1646), though not at the line that sets the window (P2:2158).
  The owner's answer to this correction, 2026-12-22: "y" (parent decision 71).
  The task also adds one new entry to the true-up's § Owner decisions, numbered on the day
  after D4: the sentence at P2:510, "Identity is **flat, permanent, cryptographic**, the DID
  and the rights-floor beneath it", is to be corrected to name the persona's root. The owner,
  2026-12-22: "root key is the identity, DID is an address" (parent decision 75). True-up
  owner decision 13 ("DID = locator, root = standing", TU:94) stands and is cited by the new
  entry. No spec file is edited by this task; the application pass applies the entry.
  *Success:* the settled wording, the twelve homes, the two duration checks, the whose-clock
  rule and the P2:510 entry are in the true-up; `Design` (rung C). *Disposition:* promote.
  *Gates:* none since 2026-12-22: the wording is settled and this task is the writing of it.
  - **Produces:** accepted wording in an existing document, no code.
  - **Call chain:** the settled wording (parent decision 68), the held draft it grew from
    (true-up l.134) and the owner's sentences (ledger l.107; parent decisions 8, 21, 71) → item 39 in the true-up's § Owner decisions, rewritten from "held open" to
    the accepted wording → the application pass → Part 2 §10.3 table row T7 (l.1860), the
    whose-clock sentence at the liveness window (l.2158) and Part 1 §2.0.1 if the owner's wording
    touches it.
  - **First step (before any edit):** run the four commands of the wiring test on the true-up
    as it stands and write their output into the Execution Log. On 2026-12-21 they returned 1,
    0, the 7 lines and the 19 lines of § Verified Assumptions row 34.
  - **Wiring test:** `sed -n '/^39\. /p' ` on the true-up shows "held open for discussion" today
    and must show the accepted wording; as a read that can fail, `grep -c '^39\. .*held open' `
    prints 1 today and must print 0, and `grep -c '^Since the walk' ` prints 0 today and must
    print 1. Item 39's held state is written in eight places
    (§ Verified Assumptions row 21), and all are read, not one:
    `grep -nE 'held\b.*(39|T7)|T7.*held|waits on T7|Draft for discussion' ` on the
    true-up (7 lines today: 8, 76, 120, 122, 134, 138, 1234), every hit opened, plus the
    T-10-1 per-item block read by hand (its Decision line says "needs-call", a phrase 22 lines
    of the true-up share, so it is not in the pattern). After the task: the Status block (l.7-8), item 41's clause
    (l.122), the draft under "Open threads" (l.134), the "New work" line (l.138), the T-10-1
    per-item text (l.1020-1033) and the §5 croft-stack row (l.1234) each say settled, with the
    date. The tally sentence (l.76) is the record of the walk of 2026-10-29 and 2026-11-06 and
    was left unchanged when item 27 settled (row 22); it stays unchanged, and one dated line is
    added as its own paragraph directly after the paragraph that holds it (the tally sentence
    is in the middle of a paragraph that runs l.74-80, so the line goes after l.80, starting at
    the left margin): "Since the walk: item 27 settled 2026-11-29; item 39 settled
    <date>." so no reader of the tally sees either as held.
    Two reads close the task, and both can fail. The narrow grep above, run after the edit,
    must return l.76 and nothing else that says held; any other line it returns is a place
    still held. Because that pattern finds only lines that already say "held" beside "39" or
    "T7", a place worded differently, or one a later edit adds, would escape it; so the wide
    sweep `grep -nE '\bT7\b|item 39|decision 39|T-10-1' ` (19 lines on 2026-12-21, row 34) is
    run before and after, every line of it is opened, and each is marked in the pull request
    as one of: says settled; the walk's record, left as written (l.76 and the per-item
    proposal text); or not about the held state. A line that still tells a reader item 39 is
    open fails, whatever its wording. If the count before the edit is not 19, the difference is
    read first: someone has edited the true-up since this plan was checked.
  - **Depends on:** M0.6 (§ Open Questions 1; met 2026-12-22). The owner took up item 39 and
    settled it the same day (§ Open Questions 2, answered), so nothing else is waited on.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`; `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** the owner's wording did differ from the held draft, in its first sentence; the
    task records the owner's words and marks the draft's first sentence superseded, it does not
    defend the draft. A thirteenth home of the rule that the list misses would be left saying
    the old thing: the wide sweep of the wiring test is run on Part 2 as well
    (`grep -n -i 'wall-clock\|wall clock\|timestamp'` on `part-2-certifiable-design.md`), and
    every hit not among the twelve is opened and marked in the pull request as a home or as
    not about the rule. The task's own quotation of the draft uses two ellipses, and the first
    drops the permission clause and the draft's cite of Part 1 §2.0.1 (row 2): the walk shows
    true-up l.134 in full. "Not in Part 1 §2.0.1" above is true of the label T7 only; the draft
    itself points at Part 1 §2.0.1, which exists. Item 27 sits in the same tally sentence and is
    settled: the tally sentence is not edited, and the dated line added after it (wiring test)
    states item 27's settlement without reopening it. The draft requires local-clock uses to be
    "few, declared on the profile"; the rows that declare them are M0.4's, which therefore
    depends on this task for those rows. The whose-clock answer (parent decisions 21 and 71) is new relative to the held
    draft, so it is written as its own item with its own quotes, not folded in silently.
  - **Done when:** (behavioural) item 39 is no longer held: the true-up states the accepted T7
    wording and the whose-clock rule in the owner's words, and the application pass can apply it.
    (verification) the reads above, every hit of both greps opened and marked; the accepted
    text keeps or knowingly drops each of the held draft's three sentences (the between-nodes
    rule, the within-a-node permission with "few, declared on the profile", the fabric-plane
    sentence), and item 39 says which, so a sentence lost in rewording is seen; the whose-clock
    rule is a separate quoted answer; the owner's words are quoted
    in item 39 itself (the ledger also holds them, as working state); CI green.
    Added 2026-12-22, each a read that prints 0 on the true-up today: for each of the twelve
    line numbers 154, 1000, 1180, 1646, 1745, 1813, 1827, 1860, 2233, 2322, 2752 and 2756,
    `grep -c 'l\.<n>\b'` over the lines of the rewritten item 39 is at least 1; the two
    duration uses appear as `l.2174` and `l.2580`, each with its verdict; `grep -c 'observed
    processing epochs'` and `grep -c 'departure'` on the whose-clock item are each at least 1,
    and that item does not give time since a member last wrote as the thing counted; and
    `grep -c 'l\.510'` on § Owner decisions is at least 1, on a line that quotes "root key is
    the identity, DID is an address".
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
  `SocialScreen.kt:113-115`, the opposite of this model). Since 2026-12-22 (parent decision
  69) two parts of that are the spec's and are stated in the draft, not walked as choices.
  What is allowed: "Reads and content-plane operations **MUST** use best-known state and
  **MUST NOT** be gated" (P2:1080); the gate "**MUST NOT** be extended to reads or to the
  content plane" (P2:1150); the finality gate "binds only irreversible governance acts and
  never the content plane" (true-up decision 44, TU:125). So the composer stays on and only
  the contested Group's governance controls are paused. No single sentence of §7.6 says that
  sending continues during a fork; the rule is read from those three, and keeping the block
  would be a spec change proposed here like any other. What is shown: the subject of an open
  contradiction is `CONTESTED`, "Visible by default, not a dial" (P2:1066); both parties are
  shown with "no presumed wrongdoer" (P2:1289) and "no editorial resolution" (P2:1064); a
  prompt "**MUST** state the disagreement factually" (P2:1371); a standing preference is
  "overridable in the moment" (P2:1357); there are two exits, "a `Resolution` by the Group,
  or the fork" (true-up decision 33, TU:114). What is left for the walk is the follow rules,
  their defaults and their worked examples. The
  owner's examples ("Alice is my wife, any split I go with her"; "drop any group left without my
  connections") are fixtures. *Success:* the owner has walked it; §7.6.5 text drafted in the
  proposals document; `Design` (rung C). *Disposition:* promote after the walk. *Gates:* none.
  - **Produces:** a document section, no code.
  - **Call chain:** the owner's examples and true-up decision 33 → the follow-rules section of
    `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (rule shape, verbs, defaults, screen behaviour, drafted §7.6.5 text) → the
    pointer line in the true-up → the application pass → Part 2 §7.6.5 → croft delivery-engine
    task M1.5 (which cites "as walked in M0.3" and gates on M0.3; the part that needs the rule
    is M1.5d) and the social-app plan's fork
    surface. Neither sibling has a task today that BUILDS the rules or the changed fork screen
    (delivery-engine M1.5 is scenarios only, and its M1.5d names the follow rule as code no task
    builds until M0.3 is walked; the social-app plan lists the blocking
    banner as a problem no task changes): § Open Questions 9.
  - **First step (before any edit):** run the reads below and the two state reads of
    § Delivery shape on today's files and log the output. On 2026-12-21 the document does not
    exist, so every one of them fails for that reason.
  - **Wiring test:** read, failing today: the document's follow-rules section exists; each of the
    two owner examples is written as a rule in the drafted shape and evaluates to the outcome the
    owner stated; the drafted §7.6.5 text contains no verb that resolves by hash (true-up
    decision 33) and no "both" for the subject of a contested removal (P2 l.1369).
    Made failable: the section carries a table of worked cases, each with the fork, the
    member's rules, and the lineage or lineages the member ends in, where the expected outcome
    is the owner's stated one and is written before the rule shape is drafted. The cases, by
    name, so a missing one is seen: (a) "Alice is my wife, any split I go with her", Alice in
    one lineage; (b) "drop any group left without my connections", with no connection left in
    one lineage, and with at least one left in each; (c) a member with no rule (a bystander:
    both lineages, the default); (d) the subject of the contested removal with a rule that
    says follow both: the subject is "placed by the *outcome* in each lineage, not by their
    own preference" and "**MUST NOT** be given a "both" option" (P2 l.1369), so no rule of
    the subject's own is evaluated; (e) rule (a) when Alice herself follows both lineages; (f) two of the member's
    rules that point at different lineages (what decides is an item of the walk, § Open
    Questions 7); (g) a rule naming a persona who is not in the Group; (h) a member who voted
    on the contested act and whose rule points the other way: voters "have effectively placed
    themselves by voting and land in the lineage their vote implies" (P2 l.1365), so the vote
    places them and the rule does not fire; (i) the same conflict under Croft's declared
    posture, "**hold-on-conflict**" (profile l.142): the conflict "holds the *decision*" and
    "**suspends enactment**: no epoch rolls" (P2 l.1381), so nothing has forked, and the case
    states when a follow rule may fire at all (not before the Group's own `Resolution` exit
    has been tried, true-up decision 33). Cases (h) and (i) were added by the spec alignment
    pass of 2026-12-22. Every worked case also carries the words of its prompt, which "**MUST**
    state the disagreement factually" (P2 l.1371): a prompt that names a wrongdoer fails. A
    case with no stated outcome, or an outcome the drafted shape cannot produce, fails. On the drafted §7.6.5 text,
    `grep -niE 'hash|canonical|smaller' ` is run and every hit opened: a line that picks a
    lineage by a hash fails, and a line that says the protocol does not is the passing case
    (the parked note's `follow_canonical`, "smaller-hash", is the fixture this must refuse;
    its other verbs are the owner's to keep or drop in the walk). The section states in one sentence that
    the protocol never evaluates a rule, and names where a rule lives (local to the member).
  - **Depends on:** M0.6 (§ Open Questions 1). Not on M0.2 or M0.1.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (create, or edit if M0.1 created it); `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md` (the pointer
    in its Status block and under "Open threads", only if not already added); `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** the parked note's grammar reads as finished and is not: its match side is one
    example and one of its verbs contradicts decision 33, so drafting from it imports the
    contradiction. The screen behaviour reverses what the app does today (send blocked under the
    banner), which the spec requires (P2:1080, P2:1150) and the owner has not been shown as a
    screen; the walk needs the current screen beside the proposed one. The delivery engine waits on this task.
  - **Done when:** (behavioural) the owner has walked what a rule may match on, the verb list,
    the bystander and subject defaults, and the wording of what the client shows during an
    unresolved fork (what it allows, and most of what it shows, are the spec's and are stated,
    not chosen); the nine worked cases (a) to (i) are present by letter; each answer is quoted in the section beside its item; the section carries an "Owner
    decisions" list with a state per item.
    (verification) the reads above; the two state reads of § Delivery shape; the reference
    loop of M0.1 on the document (with its `test -s` and total) and its hand read of line cites
    and quoted phrases, listed in the pull request; the current fork screen and the proposed
    one were shown to the owner side by side, by full path on disk, in the form the workspace's
    `CroftC/.claude/MOCKS.md` requires (read at the start of the task), and the Execution Log
    names the files; the `FEATURE.md` step if this is the first section
    accepted; CI green.
  - **Validation:** narrow. The owner's walk is the validation.
- [ ] **M0.4 The profile tells the truth about two apps.** *Probe:* split the croft reference
  column into calling (Mode 1, relay live, no meer) and social (declared as the spec's Mode 2,
  §6.11.2: direct, no relay, no meer,
  pairing-card discovery, local announcement from delivery-engine M2.1b), add the fan-out-model row (true-up
  decision 23), the hold-schedule row, and one row per delivery technique. Plan decision 15
  named two, reconciliation and a re-sealed push; parent decision 72 (2026-12-22) removed the
  second, so the rows are reconciliation, and the push of one envelope sealed once and
  retried, which is the spec's D-self floor (P2:724) and needs no proposal.
  Rides the M0.1 proposals document. *Success:* no row claims something the tree does not run;
  `Design` (rung C). *Disposition:* promote. *Gates:* M0.1.
  The mismatch at true-up l.1267 is already closed on paper by accepted true-up owner decision
  28, with different wording, "Mode 1: relay live; meer designed, not deployed". The two-column
  split replaces that correction, so it AMENDS decision 28 and is walked as its own item:
  § Open Questions 12.
  - **First step (before any edit):** run the reads below and the two state reads of
    § Delivery shape on today's files and log the output; on 2026-12-21 the document does not
    exist and each fails for that reason. Re-list the two row sets by name (§ Verified
    Assumptions row 30: 22 and 23 on 2026-12-21) and log them; they are the expected list.
  - **Produces:** a document section, no code.
  - **Call chain:** M0.1's accepted words and D3's row list → the profile section of
    `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md` (the proposed rows, each marked realized or not realized by the reference) →
    the application pass → `beta/drystone-spec/implementation-profile.md` (croft column, l.133
    and the rows the true-up's §6.1 already changes).
  - **Wiring test:** read, failing today: for every proposed row that says the reference runs
    something, the document cites the croft file that runs it; every row for something not yet
    built (local announcement from delivery-engine M2.1b, the delivery techniques of parent
    decision 15, the hold schedule) is marked not realized. For local announcement the mark
    agrees with accepted true-up owner decision 15, which lists mDNS under "Not realized" in
    §6.9.2; M2.1b's pull request hands the application pass the fact when it lands, and this
    section does not change decision 15. A row with neither a cite nor the mark fails. Each cite
    is opened on the day and must show the thing running in the column it is claimed for: a
    calling-app file does not support a social-column claim. The two refusing cases the section
    must get right, taken from today's sheet: "Mode 1 (relay + meer)" for the social app (no
    file runs it; fails), and "Sealing ON, in force". By the owner's answer of 2026-12-22
    (parent decision 74) the sealing row reads by the spec's own condition, never "not
    realized" in both columns: ON "for any confidentiality-regime group whose scope includes
    non-member carriers", which here means a Group that uses a non-member storage helper, and
    there it is declared ON and marked not realized until the helpers plan's outer-seal task
    has passed (true-up §6.1: not in the client today); OFF "where every carrier is a member
    (§6.11.2, Mode 2)" (P2:678), which is the social app as built, with no relay and no
    custodian. No Group is chartered `carrier-visible`, and the row says so. The rows
    per helper (relay, meer, discovery) and the rows for the two cellular legs (the no-helper
    leg, delivery-engine M4.4; the relay leg, the helpers plan's M5.1f) are NOT written here:
    they are the helpers plan's M5.3, which lands them in its own discovery pull request.
  - **Rows added by the spec alignment pass and the owner's answers of 2026-12-22 (parent
    decisions 69, 70, 72, 73 and 74).** Each is present by name in the section, marked realized
    or not realized, and walked like the others. Where a row is a helper's, the helpers plan's
    M5.3 writes the sheet's row and this section fixes its wording, so no row has two authors.
    1. *Durability by the spec's names:* D-self (P2:724), D-peer and D-meer, with the D-peer
       dial: "The **Group** sets whether D-peer is allowed at all; within that, members enroll
       individually" (P2:754). D-meer is offered for the personal inbox only; a per-group
       queue reads "not offered" (parent decision 74; backlog row E171).
    2. *Every use of a node's own clock,* since such uses "MUST be few, declared on the
       profile". The list: retry; the hold window; liveness counting (observed processing
       epochs); and, handed over by the plans that add them, the relay pass's remaining life
       counted on the client's clock, the admit retry span and the custodian window counted on
       the author's clock from when the receipt arrived (helpers M5.3); the stored pairing time
       (identity-and-pairing M3.4a); the rig's `Clock` port (test-rig M1.2a's ADR); and which
       Android clock the core's timers read, the one that counts through sleep or the one that
       stops. That item was read on 2026-12-22 (croft
       `ops/real-constraints/D4-platform-rules-reading.md`, § 5; reading, not yet observed on
       a phone): Rust's `std::time::Instant` reads `CLOCK_MONOTONIC` on Android and tokio's
       timers are built on it, so a timer inside the shared library does NOT advance while
       the phone is in deep sleep, where Android's `elapsedRealtime()` does. So each row also
       says WHICH of the node's own clocks it reads, one that counts through sleep or one that
       stops, because "an hour" means different things on the two and a declared use that
       does not say cannot be checked. This is a statement about Croft's implementation on
       its profile, not spec text (parent decision 77): the spec's rule is that the use is
       the node's own and declared. Each row says whose
       clock, what it can affect ("only whether and when a node is heard"), and the task that
       adds it. A use found in a sibling task with no row here fails the read.
    3. *Two reachability leases, one row each* (the owner, 2026-12-22: "I agree"; parent
       decision 70). The minted relay pass: the admit service mints it and the relay checks
       it, on one deployment's clocks, and the phone only counts its remaining life on its own
       clock (the fabric rows the true-up adds under its decision 40 stay the true-up's; this
       section adds the label). The call grant in the published record: its date is "the
       issuer's assertion, read by the helper acting for her". Each row carries the sentence
       that it is never evidence of standing in a Group.
    4. *The kept-key window.* openmls `max_past_epochs`, which croft does not set today,
       becomes a declared value: an envelope sealed at an epoch the recipient has moved past
       is accepted inside the window and arrives by history reconciliation beyond it (parent
       decision 72, case C). It is key retention, so the row states its forward-secrecy cost,
       as the spec requires of any mechanism that retains keys: "make the retention cost
       explicit and tunable" (P2:1720).
    5. *Chat relay admission.* The relay is fallback carriage for chat (P2:702; T3, P2:1856).
       Admission for chat is a stub that lets anyone through, on a listener of its own with a
       byte budget; the production calling relay stays "enforce". The row reads "stub, not
       authenticated" until backlog row E172 is done (parent decision 73).
    6. *Declared limits.* Thresholds count devices, not people, until M3 (true-up owner
       decision 12, TU:93: "non-conformant on §4.5 until the lineage work lands"). The re-entry
       token is declared "at-join" (profile l.124) and is issued by no code of this family.
    7. *A home for three answers of the persona-identity plan.* Its questions 9 (the
       invite-lapse window), 10 (the credential) and 22 (the serving door and enactment for
       returns) land on existing rows of the sheet; that plan's IF.6 names "profile row" as a
       home and hands them here.
  - **Depends on:** M0.1; D3. The hold-schedule row and the rows that declare a node's
    local-clock uses rest on the T7 wording, which is settled (2026-12-22, parent decision 68:
    such uses are "declared on the profile"), so they are walked with the rest and are not
    left open for M0.2.
  - **Write-set:** `beta/drystone-spec/proposed-changes-2026-12-delivery-status-and-follow-rules.md`; `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (the
    family-table State cell).
  - **Risks:** the fan-out-model row rests on true-up decision 23, which the application pass
    has not yet written into §6.6.5, so the row cites the decision, not a section that exists.
    Rows for techniques that land in M1 and M2 can be read as claims; the realized mark is what
    prevents that, and the task's own Success ("no row claims something the tree does not run")
    is checked against the tree on the day, not against this plan. One row is already written by
    both documents: the Deployment-mode row, which true-up owner decision 28 corrects one way
    and this task another (§ Open Questions 12); D3 found no other (§ Verified Assumptions row 30). Every accepted §6.1 row
    (decisions 8, 10, 18, 19, 27, 28, 37, 38, 40 and T-C-1) was written against one croft
    column, so after a split each needs a column, and choosing it is design the application
    pass may not do: the section's "Owner decisions" list assigns each to calling, social or
    both.
  - **Done when:** (behavioural) the owner has accepted the two-column split as an amendment of
    true-up owner decision 28, each new row, and a column for every existing row; the
    section carries its "Owner decisions" list with the owner's words and a state per item.
    (verification) the read above; the two state reads of § Delivery shape; the column list is
    compared BY NAME against two sources and the comparison is pasted in the pull request:
    the first column of the profile's §3 croft table (22 rows on 2026-12-21) and the first
    column of true-up §6.1 (23 rows, the "(no row)" line counted and expanded into the rows it
    adds). A name in either source that is not in the list fails; so does a name in the list
    with no column. Both sources are needed: §3 has "Invite-lapse window" and "Enactment for
    returns", which §6.1 never reads, and §6.1 has "Resolution threshold", "Readmission
    threshold" and "Exit voice", which §3 lacks (§ Verified Assumptions row 30). The new rows
    are present by name: fan-out model, hold schedule, reconciliation, the one-envelope push,
    and the seven groups of rows added on 2026-12-22 (D-self, D-peer and D-meer with the
    D-peer dial; each local-clock use; the two reachability leases; the kept-key window; chat
    relay admission; the two declared limits; the three persona-identity answers or their
    open state). `grep -c -i 're-sealed'` on the section prints 0. CI green.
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
    on the parent shows the new state (it shows `DRAFT` at l.290 on 2026-12-21, which is the
    failing result). Each task's pull request has already moved both, so
    Close-out confirms them and does not write them for the first time.

**What we expect to learn or settle.** Whether the status words can be stated so that each
delivery technique reports honestly through the same words. Whether a primary-device fact is
small enough to live in the ring without new machinery. Whether follow policy can be normative in
shape while never evaluated by the protocol.

**Questions this milestone is expected to raise.** Does a `lapsed` message leave a fact in the
chain or only a local record? Recommendation: local only (answered 2026-12-22: § Open
Questions 4). Does the hold schedule belong on the
profile or per conversation? Recommendation: the profile declares the allowed range and default;
payload class and the owner's setting pick within it. What does the author see when the
recipient's primary never connects to the author directly?

**Exit.** The proposals document walked and accepted (`Design`, rung C); T7 written into the
true-up as the owner settled it (item 39), with the P2:510 entry; the application pass has what it needs for these items.

## Open Questions

Owner-owned, to be walked one per message:

1. **ANSWERED 2026-12-21 (was BLOCKING). Does this plan wait on the parent being ACCEPTED
   (M0.6)?** Yes. The owner was asked what may start before acceptance (everything waits;
   looking may start and building waits, meaning the witnessed run of today's app and the phone
   measurements that need no new probe app; or looking and spec drafting may start) and answered
   *"12"*, the second: spec drafting waits. The header says so and every task lists M0.6 under
   Depends on. The wait is met: the parent was ACCEPTED on 2026-12-22 (parent decision 66).
2. **ANSWERED 2026-12-22 (was PHASE-GATED, M0.2). True-up item 39 is settled.** The owner
   accepted the wording quoted in M0.2: "yes, did you read part 1 and 2 of the current drystone
   protocol spec?  we should do a pass over those and our current plans to ensure they align,
   bc this is straigth from that reference" (parent decision 68). What is left is M0.2's
   writing of it. As it stood: the T7 wording is the owner's to take up;
   nothing in M0.2 starts before that. Carried from the true-up, not new.
3. **MOOT since 2026-12-22 (was PHASE-GATED, M0.1). Does all of M0.1 wait on M0.2, or only the
   hold window and hold schedule?** Item 39 is settled and the parent is ACCEPTED, so no word
   of M0.1 waits on the clock wording. As it stood: As written the status words and the primary-device rule wait on a held item, and
   the delivery engine (M1.3, M1.15) waits on M0.1. Recommendation: only `lapsed`, the hold-window
   paragraph and the hold-schedule row wait (`lapsed` is defined by the hold window passing, so
   it cannot be walked before the clock wording); the other seven words and the primary-device
   rule are walked as soon as the parent is accepted, and the M0.1 and M0.4 pull request lands
   with `lapsed` and those rows marked open. What then stalls while item 39 is held, as the
   siblings read on 2026-12-22: the delivery-engine plan's M1.3d-ii (`lapsed`) and the cadence
   half of its M1.11d, and the helpers plan's M5.2c (from which instant a helper's window is
   counted).
4. **ANSWERED 2026-12-22 by the settled clock rule (was PHASE-GATED, M0.1). Is a `lapsed`
   message a fact in the chain or a local record?** Parent open question 2. A local record, or
   a value the author asserts in the payload; never a chain fact, because "between nodes a
   time is only an assertion". As it stood: Recommendation: local only.
5. **PHASE-GATED (M0.1). Does the hold schedule live on the profile or per conversation?** Parent
   open question 3. Recommendation: the profile declares the allowed range and the default;
   payload class and the owner's setting pick within it. Decided 2026-12-22 (parent decision
   76): the window is the sending device's own setting, not a Group value. What is still asked
   is where the range and the default are declared.
6. **PHASE-GATED (M0.1). What does the author see when the recipient's primary device never
   connects to the author directly?** Parent open question 11. Recommendation: a ring sibling
   relays an acknowledgement signed by the primary. The spec bounds the answer (read
   2026-12-22): the sibling may carry and may not sign, since "acknowledging on behalf of a
   principal" is authority-bearing (P2:370), and "primary" itself carries no authority
   (P2:764).
7. **PHASE-GATED (M0.3). The follow-rules walk itself:** what a rule may match on, which verbs
   exist, and what the client shows and allows while a fork is unresolved (today sending is
   blocked). These are the items of the M0.3 walk, listed here so they are not mistaken for
   settled. Closed by the spec on 2026-12-22 and no longer an item of the walk: what the
   client allows (ordinary sending is not gated, P2:1080, P2:1150, TU:125), and the fixed
   parts of what it shows (M0.3's Probe lists them). Pass 3 adds one item the list did not have: what decides when two of a member's
   own rules point at different lineages (case (f) of M0.3's wiring test). No recommendation
   is recorded; the options are an order the member sets, or the client asking.
8. **ADVISORY. `beta/drystone-spec/README.md` does not list the 2026-10 true-up**, so it will
   not list the new proposals document either. Recommendation: leave it to the application
   pass, which already rewrites the README (true-up items 2 to 6).
9. **PHASE-GATED (before delivery-engine M1.5d and M4.6). Who builds the follow rules and the
   changed fork screen?** M0.3 hands its result to delivery-engine M1.5 and to "the social-app plan's
   fork surface". M1.5 is scenarios only (its part M1.5d needs the rule and says no task builds
   it yet), the social-app plan has no task
   that changes the banner that blocks sending, and M4.6 (seven on the desk) needs both on a
   screen. No task is invented now, because what is built depends on M0.3's answers. After the
   M0.3 walk the delivery-engine plan gains the rule task and the social-app plan the screen
   task. The same question is recorded in both of those plans. Narrowed 2026-12-22: the
   screen's content is mostly fixed by the spec (M0.3's Probe); until a screen exists, a
   visible `CONTESTED` (P2:1066) is a requirement a release does not meet, and its release
   note says so.
10. **PHASE-GATED (M0.1). Is the primary-device fact specified now, or recorded as direction
    outside the spec?** M0.1 proposes "a signed statement in the persona's ring" for Part 2. Who
    signs it, the persona root or a client, belongs to a thread the owner already placed: true-up
    owner decision 12, *"we need to do more work here but I don't want to pollute the spec at
    this point"*; decision 13, "§5.2 unchanged. Direction recorded outside the spec"; decision
    42, the plan "identity flows from the persona" (written 2026-12-21, see the note below). Options: specify the fact now
    in a form that does not depend on who signs; specify it with the signer left to the
    identity work; or record it as direction and let the delivery engine use the first-joined
    default until identity lands. No recommendation is recorded here until D1's table exists.
    The identity-and-pairing plan now carries the cross-reference: it names no primary device
    and points at the persona-identity plan's questions 12 and 13.
    *Main session, 2026-12-21:* the same question is question 13 of the persona-identity plan
    (`alpha/plans/2026-12-21-plan-identity-flows-from-the-persona.md`, task IF.4), written the same
    day at the owner's direction; it is walked there first and the answer is carried here.
    *Reconcile, 2026-12-22:* that plan lists two more of its questions against this task. Who
    signs the primary-device statement is its question 8 (IF.3), a cell IF.4 leaves open. Its
    question 18 (IF.6) asks whether answers of that design become spec proposals now or stay in
    its design note, and is recorded there as gating M0.1. The primary-device rule of M0.1 is
    not walked before question 13 is answered; the delivery-engine plan's M1.15a waits on the
    same walk.
    *Spec alignment pass, 2026-12-22:* the spec already answers who signs in general, and the
    walk shows it as a fact: "an assertion is **authored and signed per client**" (P2:192),
    and the root's one job is the credential, "the principal signs each client's credential"
    (P2:194; true-up owner decision 13, TU:94). So a primary-device statement, if there is
    one, is signed by a client whose credential the root signed. What stays the owner's:
    whether the "primary" mark enters the spec at all, and whether any statement carries an
    extra root signature.
11. **PHASE-GATED (M0.1). What does the sender see for the two send states the eight words do
    not name?** True-up owner decision 21 (accepted) has three: refused or failed; accepted with
    a neighbour (`offered`); and swarm empty, which the sender "MUST treat … as not sent
    (surface it, or hand the bytes to another carriage per §6.6)". Options: both stay `held`
    with a stated reason shown beside it; or a ninth word. The delivery-engine plan's M1.4
    builds the swarm-empty state and needs the answer: its step M1.4a-i takes what a line that
    read `offered` at one neighbour reads at zero from this answer (that plan's D2 (c)) and
    does not guess it. Recommendation: `held` with a reason, so
    the status set stays the owner's eight. Narrowed 2026-12-22: the rule is fixed by the
    accepted decision and only the word is walked; whatever is shown may not imply the message
    was sent, and the test-rig and real-constraints plans stop treating a silent loss here as
    an observation.
12. **PHASE-GATED (M0.4). Does the two-column split replace the correction the owner already
    accepted for the profile's Deployment row?** True-up owner decision 28: "profile Deployment
    row corrected", worded at true-up l.1267 as "Mode 1: relay live; meer designed, not
    deployed". M0.4 would instead split the croft column into calling (Mode 1, relay live, no
    meer) and social (direct, no relay, no meer). Accepting the split amends decision 28 and
    means every other accepted profile row needs a column. Recommendation: accept the split,
    recorded as a new item that supersedes the Deployment-row clause of decision 28. The
    helpers plan's M5.3 and its D6 wait on this answer, since it decides the shape of the
    Deployment row M5.3 amends.
13. **PHASE-GATED (M0.1). When a persona names no primary, "first-joined" means first joined
    to what?** The owner's default is "the first-joined ring device is primary". The author's
    client has to work that out from something it can read. A persona's own device group is
    readable only by that persona's devices (§ Verified Assumptions row 31), so another member
    cannot see its join order. What a member can see is the order in which the persona's
    devices joined the conversation they share, and that order can differ from one conversation
    to the next: the phone may be first in one group and the tablet first in another. Options:
    first-joined in each conversation (readable today, but the primary may differ per
    conversation); first-joined in the persona's own ring, published by the persona (the same
    signed statement as naming a primary, so the default would need the fact it stands in
    for); or no default, and `delivered to <persona>` waits until a primary is named. No
    recommendation is recorded until D1's table is complete.
14. **PHASE-GATED (M0.1). What evidence lets the author's screen say `delivered to <persona>`,
    and how does the author's client come to have it?** Handed over by the delivery-engine
    plan (its D2 (a); its M1.15c-i builds nothing until this is answered). Fixed already and
    not asked: the evidence is that the primary holds this message, never that its high-water
    mark is past it (§ Verified Assumptions row 29; the edge list of M0.1's read (2)). The
    owner's starting text in M0.1 says the primary acknowledges through "its high-water mark
    in the reconciliation handshake", and the spec has no sentence by which either side
    learns what the other holds. What is asked: how the author learns that holding from a
    reconciliation exchange (row 29 names the one sentence §6.8.1 lacks as the smallest
    addition), and what the owner's sentence becomes. Two edges ride on the answer and are
    stated in the walked document: the group count's denominator when a member has been
    removed since the message was sent, and an acknowledgement that arrives after a helper's
    window has closed (the helpers plan's M5.2c, case 5). No recommendation is recorded here.
    Read 2026-12-22: the first edge is bounded by the spec, "Current membership only, exit is
    final" (P2:752), so a removed member acknowledges nothing afterwards and the denominator is
    the current membership (M0.1, added item 4).
15. **PHASE-GATED (M0.1). A message read `lapsed`, and reconciliation later delivers it: what
    does it read?** Handed over by the delivery-engine plan (its D2 (b) and its open question
    8). Fixed already: a message that reached `delivered to <persona>` never becomes `lapsed`
    (M0.1's edge list; the test-rig plan's MH.2 hand-over). Not said anywhere: the reverse.
    The options as that plan puts them: the message leaves `lapsed` for the delivered word,
    or a `lapsed` message is withheld from reconciliation. A message with two resting states
    fails the delivery-engine plan's M1.3e-i on an honest run, and its M1.15d leaves the case
    open until this is answered. Bears on § Open Questions 4. No recommendation is recorded
    here. Narrowed 2026-12-22 (parent decision 69): the second option is ruled out by the spec
    for an ordinary message. It cannot be withheld from reconciliation (P2:276, P2:714; "a real
    message is never silently treated as throwaway", P2:846), so a `lapsed` message that later
    arrives leaves `lapsed` for the delivered word, and only the wording of that move is
    walked. The one class the spec lets opt out is § Open Questions 17.
16. **PHASE-GATED (M0.1; BLOCKING for the helpers plan's M5.2c). What does the author's screen
    say once a helper's declared window has closed and the recipient has not acknowledged?**
    This is the helpers plan's open question 9, the owner's, asked there; the word it settles
    is landed by M0.1. `held by <helper>` may not go on claiming custody past the window
    (true-up owner decision 27), and the eight words have none for it: `lapsed` is defined for
    the author's own hold window. The choices as that plan puts them: reuse `lapsed`, add a
    ninth word, or fall back to the author's own `held`; its second half asks whether
    `held by <helper>` is acceptable between accept and window, when the screen can know only
    "accepted, and kept until" a time. A ninth word changes the named set of M0.1's read (2)
    and read (3) in the same commit (the decided-by-agent line on the eight rows). No
    recommendation is recorded here. Narrowed 2026-12-22: the rule is fixed and the wording is
    what is asked. The words start and end on events this phone observed, and none comes from
    the helper's account of the past (M0.1, added item 6). From which instant the window is
    counted is answered by the settled clock rule: on the author's own clock, from when the
    receipt arrived. An accept receipt or an "is it still there" query, if built, is a new
    artifact and comes through this document as a proposal.
17. **ADVISORY (added 2026-12-22). Does a self-destruct class of message exist in this
    iteration?** It is the one class the spec lets out of history: it "deliberately chooses
    *less* durability" (P2:854). No task of the family builds one. Asked only if the owner
    wants it; until then every message is ordinary and § Open Questions 15 reads as narrowed.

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
  per delivery technique only (since 2026-12-22 also the rows listed in M0.4 under "Rows
  added", with the helper rows' wording fixed here and written to the sheet by M5.3), because M5.3 already owns "profile rows per helper" and two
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
- Decided by agent (Pass 3): each item's state is written as `State: proposed`, `accepted`,
  `reshaped` or `open`, because a fixed form is what lets a grep refuse a section that merges
  with an item still proposed.
- Decided by agent (Pass 3): the status section of the new document is a table of exactly the
  eight named rows with four cells each, because a prose list lets the read pass with a row
  missing. If the owner adds or removes a word, the named set changes in this plan in the same
  commit.
- Decided by agent (Pass 3): the reference loop is guarded by `test -s` and prints its total,
  because it is silent on a missing or empty file.
- Decided by agent (Pass 3): M0.1's read (3) is recorded as a guard and not as a failing
  check, because it passes today; it is re-run after the walk, where a renamed word makes it
  fail.
- Decided by agent (Pass 3): no mutation-testing step and no logging step are added, because
  no task writes code or changes anything that runs; the Execution Log line per answer and
  per read is the trace.
- Decided by agent (Pass 3): the changelog entry for the new document is left to the
  application pass and asked for by a line in each section's "Owner decisions" list.
- Decided by agent (spec alignment pass, 2026-12-22): the four items that pass files with the
  document (§ Documentation Impact) are stubs written by the task that creates it, and the
  P2:510 correction is one more entry M0.2 writes into the true-up; no new task id is made for
  either, because M0.5 to M0.7 belong to other plans and a filed item is walked like any
  other.
- Decided by agent (spec alignment pass, 2026-12-22): the word for a view that may be behind
  is not a ninth status, because it describes a view and not a message; it has its own entry
  and its own read (4), and the eight-row set of reads (2) and (3) is unchanged.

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

### Pass 3: Quality Gates — 2026-12-21
Run by a fresh agent (general-purpose, model fable) that did not write the plan; edits re-checked and committed by the main session.
Deliverable: one proposals document beside the true-up (status words and the primary-device
rule, follow rules, profile rows) and accepted T7 wording in the true-up's item 39, each walked
with the owner; observed by the owner's quoted answer on every item, a `State:` on every item,
and the reads of each task returning their wanted output. Spot-check: discovery `origin/main`
`1c3be6b`, worktree HEAD `549411d` (only this file changed since Pass 2's base); croft
`origin/main` `a5a154f`, worktree HEAD `b62c14c` (two sibling plans changed, no code). Re-read
and still as cited: true-up l.3-8, 74-80, 86, 93-94, 102, 104, 108-109, 120, 122-123, 129,
134, 138, 1020-1033, 1250-1278; P2 l.246-266, 742-754, 760-768, 818-822, 940, 1186-1194, 1357,
1369, 1759, 1860; the profile in full; `model.rs:37-46, 76, 97`; `Rendering.kt:80-86`;
`SocialScreen.kt:113-115`; parent rows 8, 15, 16, 17, 21, 23, 35, 39 and family row 2; ledger
l.107. Only pull request 89 is open on discovery.
**TDD ordering:**
- No task had a step that runs its reads before its edit. Added a "First step (before any
  edit)" to M0.1, M0.2, M0.3 and M0.4, and the rule in § Delivery shape that each read's
  command and output go in the Execution Log first.
- M0.1's read (3) was written as "failing today" and does not fail: the siblings were already
  corrected. Replaced in place: it is a guard, its command is written out, and what makes it
  fail (the walk renaming a word) is named.
- No code, so no mutation-testing step; said in § Open Questions (decided by agent).
**Tests that can fail:**
- The reference loop passed silently on a missing or empty document (dry-run: prints nothing,
  exit 0). Guarded with `test -s` and a printed total; `total 0` or no total fails.
- M0.1's read (2) could pass with `lapsed` left out, or with a prose list short a word. Now a
  table of the eight rows compared by name, four non-empty cells each, `lapsed` present and
  open with its two names when item 39 is held; the edges each observable must state are
  listed (zero and one neighbour, author's own tablet only, primary with a gap below its
  high-water mark, no primary named, the group count at 0 and N, `lapsed` at the boundary).
- M0.2's narrow grep finds only lines that already say "held"; a ninth place would escape.
  Added a wide sweep (19 lines today) read before and after, each line marked, and two
  countable reads (1 to 0, 0 to 1). The "directly after the tally" line had no place to go:
  the tally is mid-paragraph (l.74-80); the line goes after l.80.
- M0.3's read had two fixtures and no refusing cases. Added seven named cases with outcomes
  written before the shape, and the hash grep with `follow_canonical` as the fixture it must
  refuse.
- M0.4's "every §6.1 row has a column" named no count and the wrong set: the profile's §3
  table (22 rows) and §6.1 (23) differ by five names. Now compared by name against both.
- A section could merge with an item still proposed. Added the `State:` form and three
  pre-merge reads, the third so a document with no `State:` line cannot pass on a count of 0.
- The hand read of line cites had no way to fail. The pull request now lists each cite with
  the words found, against a count.
- Dry-run today, all read-only: M0.1 read (1) (0 hits, exit 1); the reference loop on the
  true-up (97 total, 7 unresolved), on a missing file (silent), on a two-reference line
  (resolves §6.6.5, refuses §99.9), and in its guarded form (prints `total 97`; stops with
  exit 1 on a missing file); M0.1 read (3) across the four sibling plans; M0.2's `sed`, both
  counts, the narrow grep (7 lines) and the wide sweep (19); the T-series greps (T-6-15, T-7-6,
  T-10-2, T-C-1); `grep -rIl T-6-16` (this plan only); Close-out's `grep -n 'Spec proposals'`
  on the parent (l.290, DRAFT); `gh pr list --repo CroftCommunity/discovery` (89 only).
  Not run: `python3 site/build.py --check` (row 18: it needs a module this laptop lacks, and it
  does not read these files); any CI.
**Observability:**
- Nothing here runs, so no logging is planned. The trace is the Execution Log: one line per
  read with its output, one per owner answer.
**Debugging readiness:**
- The draft pushed before each walk, a state per item and a Status line per section were
  already there from Pass 2. Added: the first-step record, so a later reader can tell a read
  that failed before the edit from one that never ran.
**Validation calibration:**
- Narrow for all four tasks is right: documents, no external write, no deploy. The owner's
  walk is the validation and the reads are the floor; unchanged.
**Concurrency honesty:**
- Map confirmed; sequential plan. No parallel candidate: every task needs the owner and the
  same one or two files.
**Discovery (if Phase 0 exists):**
- D2 resolved now by reading: no, the spec's cursor is not a per-author mark reported to the
  author (row 29), with the smallest addition named and one edge it exposed (a gap below the
  high-water mark).
- D3 resolved now except the proposed columns (row 30): one overlap, the Deployment-mode row;
  parent decision 15 names two techniques, so two rows; the column list must cover two row
  sets, not one.
- D1 partly resolved (row 31): four candidate homes, none fits without new text; §4.5, §4.5.1,
  §10.2 and the sibling's M3.1 are left. It raised § Open Questions 13.
- D4 run today and kept: by its nature it is run again on the day.
- Dispositions: all four declared (D1 to D3 keep-as-fixture, D4 throwaway); none is promote.
**Coherence:**
- Superseded text replaced in place: M0.1's Disposition and its Pass 2 parenthetical; M0.4's
  "mismatch closed" and its Pass 2 parenthetical; "D3 lists any others"; the D1 risk; row 15
  (T-6-16 now has one hit, this plan).
- Hedges: no "consider", "may need", "TBD" or "grep to confirm" outside quotations. "Allocated
  at writing" is D4.
- § Open Questions: 13 added (owner-owned, PHASE-GATED M0.1); 7 gains the two-rules-disagree
  item; six decided-by-agent lines added. No owner question was answered or reopened here.
  Item 27 is not reopened; item 39 stays held.
- Scope: unchanged; every task still serves the deliverable.
**Documentation impact:**
- The changelog entry for the new document had no owner: assigned to the application pass,
  asked for by a line in each section's list (row 35). The `FEATURE.md` hand-off had no task:
  now a step of whichever of M0.1 and M0.3 is accepted first. Pointer and parent-cell updates
  were already in the tasks that cause them.
**Confirmed ready:** no. § Open Questions 1 is BLOCKING and unanswered (the ledger reads "P1-1
still NOT ANSWERED", row 36): whether this plan waits on the parent being ACCEPTED. PHASE-GATED,
with the task each gates: 2 (M0.2, item 39 held); 3, 4, 5, 6, 10, 11, 13 (M0.1); 7 (M0.3);
12 (M0.4); 9 (before delivery-engine M4.6). ADVISORY: 8.

*Main session, after the pass, 2026-12-21:* the owner answered Open Questions 1 the same day (it waits on the parent's ACCEPTED). No BLOCKING question remains; the plan is ready to start once the parent is ACCEPTED, with the PHASE-GATED questions walked before the task each gates. Questions 13 and the addition to 7 were raised by this pass and are not yet put to the owner; they are walked with M0.1 and M0.3.

### Pass 3: Quality Gates, cross-plan reconcile — 2026-12-22
Run by a fresh agent that wrote none of the family's plans, after all twelve had their third
pass. Scope: the corrections other plans' reviews recorded for this plan (the ledger's "for
other plans" bullets, its carried-items section and its closing state; each sibling's newest
Review Log entry and the text it points at), each opened in the sibling as it reads now.
Only this file was edited.
**Found:**
- The delivery-engine plan split the parts this plan cites. `lapsed` is its M1.3d-ii (the
  bounds are M1.3d-i and do not wait on item 39); the swarm-empty answer is read by M1.4a-i;
  the follow rule is needed by M1.5d; local announcement is M2.1b; the implicit
  acknowledgement is M1.15c-i. It also names a second thing item 39 holds, the cadence half of
  M1.11d, and the helpers plan a third, its M5.2c.
- The delivery-engine plan hands M0.1's walk two answers it must not invent (its D2 (a) and
  (b)): the evidence rule for `delivered to <persona>` with how the author learns it, and a
  `lapsed` message later delivered by reconciliation. The helpers plan hands it a third (its
  open question 9): the word once a helper's window closes undelivered. The fourth, the two
  unnamed send states, was already § Open Questions 11. Each is the owner's; none is answered
  here.
- The delivery-engine plan may hand the proposals document items of its own (M1.9b-iii on the
  key Part 2 l.824 names; M1.13a on departures its D7 finds), and its Documentation Impact
  says M2.1b realizes what true-up owner decision 15 lists as not realized (mDNS). This plan
  said nothing of either.
- Since the owner's answer P1-6 the two cellular legs have two homes (delivery-engine M4.4
  with no helper; helpers M5.1f with the relay); this plan named M4.4 for both.
- Stale in this plan: "the identity-and-pairing plan does not mention a primary device" (it
  now says it names none and points at the persona-identity plan's questions 12 and 13); the
  MH.2 wording quoted as current (the test-rig plan reworded it and reads the resting set
  from M0.1's document); row 29's quotation of M1.15c (that part now says what the row says);
  Next pass still calling § Open Questions 1 unanswered.
- The persona-identity plan records its questions 13 and 18 as gating M0.1, and its question
  8 as who signs the primary-device statement. The helpers plan's M5.3 and D6 wait on § Open
  Questions 12.
**Changed:**
- Cited ids: M1.3d-ii (M0.1 read (2), Risks, § Open Questions 3); M1.5d (M0.3 call chain,
  § Open Questions 9, whose tag now reads "before delivery-engine M1.5d and M4.6", as that
  plan's own question 17 does); M2.1b (M0.4, twice); M1.4a-i (§ Open Questions 11); M5.1f
  beside M4.4 (M0.4 wiring test).
- § Open Questions: 14, 15 and 16 added, PHASE-GATED (M0.1), with no recommendation; 3, 9, 10,
  11 and 12 each gain the sibling fact above. M0.1's Depends on names 14 to 16 and the
  persona-identity plan's IF.4.
- § Documentation Impact: the two sibling tasks that may hand the document an item, and how
  such an item is numbered. M0.4: the not-realized mark for local announcement tied to
  true-up owner decision 15. M0.1: the document says which rows are resting states. D1, row
  29, the header Status line and Next pass brought up to date.
**Confirmed:**
- Already agreeing, nothing changed: § Open Questions 1 and the header carry P1-1's answer;
  § Open Questions 10 already points at the persona-identity plan's IF.4; the `FEATURE.md`
  hand-off, "proposals decision P-n" and the profile-reading check of helpers M5.3 are stated
  here or are the other plan's and are fixed there; no device tag is in this file; this plan
  makes no promise about croft `main` or its checks (its gates are discovery's), so the
  branch-protection answer of 2026-12-22 changes no line here.
- Every sibling task id cited outside the dated Review Log entries exists under that id in
  the sibling today (grep of task headings): delivery-engine M1.3, M1.3d-i, M1.3d-ii, M1.3e-i,
  M1.4, M1.4a-i, M1.5, M1.5d, M1.9b-iii, M1.11d, M1.13, M1.13a, M1.15, M1.15a, M1.15c,
  M1.15c-i, M1.15d, M1.16, M2.1b, M4.4, M4.6; helpers M5.1f, M5.2c, M5.3; test-rig MH.2;
  identity-and-pairing M3.1; release-path M0.5; the parent's M0.6 and M0.7; persona-identity
  IF.3, IF.4, IF.6. Earlier Review Log entries keep the ids of their day.
- Quality gates re-checked on the changed lines: dependencies are still acyclic (M0.1 gains a
  wait on the persona-identity plan's IF.4, which waits on nothing here; no sibling task this
  plan waits on waits on M0.1's primary-device rule in turn); every write-set is unchanged
  and within three files; nothing depends on moved work (each moved id is cited by the part
  that does the thing). No task id changed. No owner answer or "Decided already" item was
  touched; item 27 is not reopened and item 39 stays held.
- Not applied, and why: the delivery-engine plan's retag list (P2:822, P2:824) is the
  application pass's, not a task here; the three handed-over questions are recorded and not
  answered, because each is the owner's.

### Spec alignment pass — 2026-12-22

Applied by a fresh agent from the worktree file `ALIGNMENT-ITEMS.md` (items AL-1 to AL-59 and
its minor rows) under the owner's instruction of 2026-12-22 (parent decision 69), and from the
owner's four further answers of that day (parent decisions 72 to 75). Every spec line cited
was opened and its words confirmed before it was written here. No task id was renamed, merged
or removed; no spec file was edited.

- AL-1: M0.4, added row 3 (two reachability leases, one profile row each; never standing).
- AL-2: M0.2's whose-clock rule says "observed processing epochs" and names the removal as the
  departure kind with no ban ceiling; a read in its Done when.
- AL-3: the header, Problem Statement, Grounding, M0.2 (retitled; the settled wording
  verbatim; the twelve Part 2 homes and the two duration uses), M0.1 (Gates, Depends on, read
  (2), Risks), M0.4 (Depends on), § Open Questions 2, 3 and 4, Exit, Next pass. Minor row 5:
  § Open Questions 1 and 3 say the parent is ACCEPTED.
- AL-4: M0.4, added row 2 (the full list of local-clock uses, with the plans that hand rows
  over).
- AL-5 (the owner's "seal late, then never again", parent decision 72): no proposal and no
  profile row for a re-sealed push (§ Documentation Impact; M0.4 Probe and Done when); the
  kept-key window is M0.4's added row 4.
- AL-7: M0.1, the hold window and hold schedule are a Group value; `lapsed`; § Open Questions
  5; a Risk naming the parent's scene sentence. *Reversed the same day by the owner (parent
  decision 76): the sending device's own setting; the three passages are rewritten.*
- AL-9: M0.1's `lapsed`; § Open Questions 15 narrowed; § Open Questions 17 added.
- AL-10: M0.4, added row 1 (D-self, D-peer, D-meer and the D-peer dial).
- AL-13: M0.3 Probe, Risks and Done when; § Open Questions 7.
- AL-14: M0.1, added item 6; § Open Questions 11.
- AL-15: M0.3 Probe; § Open Questions 9.
- AL-16: M0.1, added item 6; § Open Questions 16.
- AL-18 and minor row 31: M0.1, added item 5 and read (4); Success no longer cites true-up
  decision 31 for message status.
- AL-19: M0.1, added items 1 to 4; § Open Questions 6 and 14.
- AL-20: M0.3's worked cases: (d) tightened, (h) and (i) added, the factual-prompt check.
- AL-25: § Open Questions 10.
- AL-26: M0.4, added row 6 (no at-join token issued).
- AL-29, AL-51, AL-52 and minor row 21: four items filed with the document (§ Documentation
  Impact).
- AL-32 (parent decision 75): M0.2 writes the P2:510 correction as a new true-up entry.
- AL-35: M0.4, added row 6 (thresholds count devices until M3).
- AL-42 with AL-43 (parent decision 74): M0.4's sealing reading; D-meer for the personal
  inbox only.
- AL-44 (parent decision 73): M0.4, added row 5 (chat relay admission is a stub).
- AL-57: M0.4 (the social column as Mode 2; rows by the spec's names; added row 7, a home for
  three persona-identity answers).
- Minor row 32: M0.1, added item 7 (interaction tiers).

Not applied, and why:
- § Verified Assumptions rows, earlier Review Log entries and the "held" wording inside them
  are dated records and are left; one note under the table says what has changed.
- AL-7 against the parent's scene sentence: not this file's to edit; carried as a Risk of M0.1.
- AL-11, AL-12, AL-17, AL-23: no line of this file is named by them.

Two items pull on one passage. AL-57 has the sealing row read "by the spec's condition" and
AL-42 asked what a custodian needs; the owner's answer (parent decision 74) settles both the
same way, and M0.4's wiring test carries the one reading. And M0.4 says helper rows are the
helpers plan's M5.3 while AL-1 and AL-4 put lease and clock rows here: this file fixes the
wording and M5.3 writes the sheet's row.

Awaiting the owner: none of the five items first held (each is decided). From this pass:
§ Open Questions 17, and the wording questions 5, 11, 15 and 16.

## Execution Log

- **2026-12-22, M0.2, before any edit.** The four reads on the true-up as it stood:
  `grep -c '^39\. .*held open'` printed 1; `grep -c '^Since the walk'` printed 0; the narrow
  grep returned 7 lines (8, 76, 120, 122, 134, 138, 1234); the wide sweep returned 19 lines.
  All four match the figures of 2026-12-21, so nobody had edited the true-up since.
- **2026-12-22, M0.2, D4 for the two entries it adds.** `grep -o '^#### T-5-[0-9]*'` ends at
  T-5-3 and `grep -o '^#### T-10-[0-9]*'` at T-10-2, so the entries are T-5-4 and T-10-3
  (owner decisions 47 and 48).
- **2026-12-22, M0.2, after the edit.** `grep -c '^39\. .*held open'` prints 0;
  `grep -c '^Since the walk'` prints 1; the narrow grep returns l.76 and nothing else (the
  walk's tally, left as written). The wide sweep returns 23 lines, each opened: l.8, 82, 122,
  124, 138, 142, 1040, 1041, 1227 and 1242 say settled or closed; l.48, 50, 51, 235, 1024,
  1026, 1032, 1037, 1079, 1217 and 1226 are the walk's own record or proposal text, left as
  written (l.1226 is followed by the line that closes it); l.76 is the tally; l.1324 is a
  pointer row that is not about the open state. Item
  39 carries all twelve line numbers and both duration uses (each `grep -c 'l\.<n>\b'` over
  the item's line prints 1). Item 48 carries "observed processing epochs" and "departure".
  Item 47 carries `l.510` and the owner's sentence. The Part 2 sweep for "wall-clock",
  "wall clock" and "timestamp" found six more lines that state the rule (l.196, 876, 1044,
  1046, 1182, 1525), now listed in item 39 as left unchanged. No spec file other than the
  true-up was edited.
- **2026-12-22, a rule for everything this plan writes** (parent decision 77), the owner:
  *"the protocol spec should not be read as just an announcement of some speciic params our
  reference implementation has, nor is any ref impl going to be the final word on the spec"*.
  Entries state the mechanism and the kinds of setting; Croft's figures go on the profile
  sheet (M0.4) as what this implementation declares.

## Next pass

Paste to resume: `/phase-plan execute /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery/alpha/plans/2026-12-21-plan-messaging-spec-proposals.md`

- **Plan:** the path above (discovery repo, `alpha/plans/`). All three planning passes are
  logged; the Pass 3 entry is `### Pass 3: Quality Gates — 2026-12-21`, and it ends "Confirmed
  ready: no" on one BLOCKING question, which the owner answered the same day (Open Questions
  1: this plan waits on the parent's ACCEPTED). Nothing BLOCKING remains; the first task starts
  only after the parent is ACCEPTED.
- **Base commit:** discovery `origin/main` `1c3be6b`, worktree HEAD `549411d` plus Pass 3's
  uncommitted edit to this file (pull request 89 open and carrying this work); re-check with
  `git -C /Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery rev-parse origin/main HEAD`
  after a fetch. Croft facts were re-read at `origin/main` `a5a154f`, worktree HEAD `b62c14c`.
- **Branch and worktree:** `claude/drystone-apply`,
  `/Users/cpettet/git/chasemp/CroftC/worktrees/drystone-apply/discovery`.
- **Pass file:** `/Users/cpettet/git/chasemp/coding-agents/skills/phase-plan/execute.md` (after
  `skills/phase-plan.md`; read its § Discovery Exemption before Phase 0).
- **Standing commit OK:** none recorded for this plan. Pushing and opening a pull request need
  no asking; merging does.
- **Locked decisions:** parent decisions 8, 15, 16, 17, 21, 23, 35, 39; true-up owner decisions
  12, 13, 21, 23, 24, 26, 28, 31, 33, 42 as accepted (28 is amended only if the owner says so,
  § Open Questions 12); item 27 is settled and not reopened; item 39 is settled (2026-12-22)
  and M0.2 writes it; parent decisions 68 to 75; the status words
  as quoted in M0.1 are the owner's starting text.
- **What must be answered before the first task starts:** § Open Questions 1 is answered
  (walk item P1-1, "12"): this plan waits, and nothing below starts until the parent's Status
  says ACCEPTED, which it does since 2026-12-22. Nothing further: item 39 is settled (§ Open
  Questions 2) and § Open Questions 3 is moot, so M0.2 and M0.1 can each start.
- **Order of the first tasks:** (1) Phase 0: D4 (the T-series greps, on the day), D1 (the rest
  of the probe: §4.5, §4.5.1, §10.2 and the identity-and-pairing plan's M3.1; start from
  § Verified Assumptions row 31), D3 (the proposed column for each row of both row sets, row
  30). D2 is answered (row 29). Phase 0 needs no owner answer and writes only this file's
  Execution Log, but it is still inside § Open Questions 1. (2) Then, by what the owner has
  answered: M0.3 depends on neither M0.1 nor M0.2 and can be walked first; M0.2 at any time
  (it writes settled wording and needs no walk beyond the owner's read of the result); M0.1
  after D1 and D4, in full; M0.4 after
  M0.1 and D3. (3) Close-out last. Each task begins with its "First step (before any edit)":
  run its reads on the files as they stand and log the output.
- **Open items:** § Open Questions 1 to 17. BLOCKING: none (1 is answered). Answered or moot
  since 2026-12-22: 2, 3 and 4. PHASE-GATED:
  5, 6, 10, 11, 13, 14, 15, 16 (M0.1; 5, 11, 15 and 16 narrowed to wording); 7 (M0.3); 12 (M0.4); 9 (before
  delivery-engine M1.5d and M4.6). ADVISORY: 8 and 17. Question 13 and the last item of 7 were added
  by Pass 3, and 14, 15 and 16 by the cross-plan reconcile of 2026-12-22 (handed over by the
  delivery-engine and helpers plans); none of these has been put to the owner. Question 16 is
  the helpers plan's open question 9 and is asked once, there or here. Question 10 is walked
  in the persona-identity plan's IF.4 first.
- **Risk targets for execution:** (1) a read that passes before the edit is a guard, not
  proof: M0.1's read (3) is one, and it is re-run after the walk; (2) the reference loop is a
  floor: the listed hand read of cites is what covers line numbers and quotations; (3) the
  true-up's line numbers in this plan are of 2026-12-21: if the wide T7 sweep does not return
  19 lines before M0.2's edit, read the difference first; (4) D1 is half done and its answer
  shapes § Open Questions 10 and 13, so it is finished before the M0.1 walk reaches the
  primary-device rule.
- **Next deliverable and done-when:** the Phase 0 records in the Execution Log (D1, D3, D4),
  then the first walked section; done when its three state reads give their wanted output, the
  owner's words are quoted beside every item, and the pull request is open with the reads'
  output in its body.
