# Drystone Part 2 — the evidence map (spec ↔ experiment traceability index)

`Status: living index, first built RUN-08 (2026-07-15). One row per Part 2 status-tagged claim at
or above` Modeled `on the A.9 ladder, plus the load-bearing` Load-bearing, unearned `beam. Built by
the RUN-08 traceability pass (Part 2) from links verified in that pass.`

`Trued up 2026-12-22 (application pass of proposed-changes-2026-10-implementation-trueup.md, T-E-1,
T-3-1, T-6-8, T-6-9): section F adds the rows for the convergence harness, the production fold in
croft, and the read-helper seam; section G records the delivery-layer tags whose only evidence is a
report; section H (the reconcile of the same pass) adds the rows for the tags Part 2 itself gained:
§6.6.2, §6.10.4, the §7.6.2 instantiation mechanics, and the §10.2 and §10.3 realization notes. Rows in
F, G and H cite paths outside this repository where the evidence lives there
(` croft/… `is the croft repository of the same workspace).`

## What this is, and what it is NOT

- **This map is an index, never a source of truth.** The authoritative statement of any claim's
  status is the **tagged sentence in Part 2** (`part-2-certifiable-design.md`). If this map and a
  Part 2 sentence disagree, the sentence wins and this row is the bug. The map never *sets* a
  status; it only points at where the evidence for a Part 2 tag lives.
- Tags are the A.9 ladder (`conventions-and-decisions.md` §A.9): `Verified`, `Verified-RFC`,
  `Modeled`, `Measured`, `Established`, `Design`, `Synthesis`, `Load-bearing, unearned`,
  `[gates-release]`, `[confirm]`. Rows below `Modeled` (pure `Design`/`Synthesis`) are out of scope
  for this map except the one load-bearing beam, which is included because it is the program's
  spine.
- **Unresolved links carry a FINDING id** (`FND-T*` in `alpha/experiments/CONSISTENCY-FINDINGS-2026-07.md`,
  RUN-08 section), never an invented pointer. A blank evidence cell with a FINDING id means "the
  Part 2 tag stands, but this pass could not resolve a named test/report/RUN for it."

## Regeneration recipe (the 2.0 scan)

1. `grep -nE '\`(Verified|Verified-RFC|Modeled|Measured|Established|Load-bearing)' part-2-certifiable-design.md`
   for the tagged sentences; A.9 for the ladder; A.11 for the adjudication vocabulary.
2. Cross-reference each tag's evidence against: the `RUN-0N-SUMMARY.md` files, the per-experiment
   reports (each now opens with a `Serves:` header, RUN-08 §2.2a), the spec-earning test
   doc-comments (each names its §, RUN-08 §2.2b), `SPEC-DIVERGENCE-REGISTER.md`, and
   `EXPERIMENT-BACKLOG.md`.
3. A row is *fully linked* when its tag ≥ `Modeled` resolves to a named test/report + RUN with its
   environment bound stated. Otherwise it carries a `FND-T*` id.

## Columns

`section | claim (short clause) | tag | bounds | evidence (tests / reports / RUN) | register | gates`

---

## A. Governance-fold claims earned by the experiment program (the RUN-driven core)

| § | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| 7.2 R7 | content-bound-quorum **count** enforced (approval binds to the change hash) | `Verified` | cross-package mutation-clean; count only (role model open) | `rulechange_threshold_enforced.rs`, `rulechange_quorum_via_api.rs`; `X3-AUTOMATED-SWEEP.md` (RUN-07) | `rulechange-quorum` (Reconciled), `fold-auth-duplicate` (Reconciled), mutation-gate note | — |
| 7.2 | R7 residual: two competing quorum-met RuleChanges → `contradiction:{byte-head}` | `Modeled` | fold-side; loopback | `two_competing_rulechange_quorums` (RUN-03) | `competing-quorum-autoresolve` (Reconciled) | — |
| 7.2 R7 | `MembershipRemove` / `RoleGrant` / `RoleRevoke` driven end-to-end through the real `Session` emit API (propose→approve across sessions→enact at k-of-n; same content-bound counting and co-signed-op antecedents as RuleChange; subject = target principal) | `Verified` | two live sessions, loopback replication; fold/API only — no MLS re-key linkage, no authority-model change, no trust tier | `session_emit_governance_via_api.rs` (RUN-12 Part 4, 3 tests: remove-at-quorum + removed persona's later fact rejected; role-grant authorizes an act; role-revoke withdraws it) | Session-emit residual (SPEC-DIVERGENCE-REGISTER, Closed) | — |
| 7.3.2 | effective-roles projection order-independence | `Modeled` | fold-side; a reference fold (no crypto, no transport) | `alpha/experiments/drystone-convergence/tests/convergence.rs` (properties D1–D5, E1–E3; in-tree, gated in `smoke.yml` since 2026-10-27) | — | — |
| 7.3.2 | absent-target no-op / absent-predecessor gap (R3 no-fold-time-rejection) | `Modeled` | fold-side | `completeness.rs`, `heal.rs` (referenced-gap detection); `drystone-convergence/tests/stage2.rs` (`stage2_referenced_gap_detected`) | — | — |
| 7.3.2 | competing rule changes hard-stop | `Modeled` | fold-side; loopback | `two_competing_rulechange_quorums` (RUN-03) | `competing-quorum-autoresolve` (Reconciled) | — |
| 7.5.2 | subgraph-closure (attributable acceptance) | `Verified` | vs Matrix State-Res v2.1 guide | §7.5.2 cite | — | — |
| 7.6 | contradiction hard-stop; identical reformed genesis across independent nodes | `Verified` | loopback (in-process nodes) | `contradiction.rs`, `mutual_expulsion.rs`, `removed_then_included.rs`, `role_thrash.rs` | — | — |
| 7.6.1 | contradicted-group byte-head naming is `min(H(F),H(G))`, order-independent | `Modeled`→run | fold-side | `competing_quorums.rs::contradicted_group_byte_head_is_min_hash_order_independent` (RUN-01 EXP-4) | — | — |
| 7.6.1 | Under-determination escalation shape hard-stops | (§7.6.1) | fold-side | `under_determination.rs` | — | — |
| 7.6.2 | re-plant **membership** continuity: MLS group stamps exactly the fold-derived set | `Verified` | membership half; real openmls 0.8.1 | `e12_7_1/2/3_*.rs` (E12.7; **imported: replant-continuity @ `d52ed6f`** — import provenance carries the evidence in place of a discovery-RUN stamp per the RUN-12 A.9 ruling, closing the FND-T4 §7.6.2 gap); `mls-replant` e12_* | `e12.4-byteproxy` | — |
| 7.6.2 | re-plant **message** continuity: in-flight conversation survives the repoint, no loss/dup | `Modeled` | loopback / B1 hash-structure grade; the four claims re-asserted over **real iroh-gossip** at loopback (RUN-12); test-only record serialization, no wire pinning; real-NAT = X1 | `e12_2_message_continuity.rs` (RUN-09, 5 tests: pre-repoint exactly-once, in-flight causal-order, cross-order digest equality, dup/drop detection); `iroh_message_continuity.rs` (RUN-12, 2 tests: the four claims over real gossip + fault injection) | — | `[gates-release]` B1 record encoding (App-B); real-NAT = X1 |
| 7.6.9 | horizon manifest determinism (frontier head + sorted open byte-heads) | `Design` (spec); manifest determinism earned | fold-side; test-only serialization, NOT the release encoding | `horizon_manifest.rs` (4 tests, RUN-07 EXP-H1) | — | `[gates-release]` §7.6.9 manifest encoding (App-B) |
| 7.6.9 / 7.3.3 | horizon checkpoint as a foldable **fact**: corroboration count over independent identical folds | `Design` (spec unchanged); fact-form corroboration determinism earned (`Modeled`) | fold-side fact shapes; test-only serialization, NOT the release encoding; §7.3.3 semantics unchanged (co-signature corroborates, never substitutes) | `horizon_checkpoint.rs` (3 tests, RUN-12 EXP-H2: corroboration deterministic across members/orders; no false corroboration; open contradiction persists across successive checkpoints) — reuses `horizon_checkpoint::{CheckpointFact, corroboration_count}` | — | `[gates-release]` §7.6.9 manifest encoding (App-B) |
| 7.3.3 / 7.4.1 | completeness-ahead contract (stall-at-threshold, stamp gap, solicitation reach, formula-k) | `Design` (spec); contract demonstrated | loopback / fold grade | `completeness_ahead.rs` (4 tests, RUN-07 EXP-C1) | — | `[gates-release]` stamp + (G,D) cursor encodings |
| 8.2(e) | policy-change enforcement + origination freshness precondition | `Verified` (count) / exercised (freshness) | count cross-package mutation-clean; freshness at **loopback** grade, real-NAT = X1 | §7.2 R7 evidence; `completeness_ahead.rs` (EXP-C1, RUN-07) | `hermetic-gossip` | — |

## B. Delivery / transport / convergence claims (substrate-verified)

| § | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| 4.1–4.6 | tagged wire derivations; forged-message reject; two-devices-fold-to-one | `Verified` | against real Ed25519 / live iroh; conformance cats 1–3; the Proofs corpus, on SHA-256 (the Croft client hashes BLAKE3 and has run only the signing slice of the vectors; its status is on the profile sheet) | conformance-core `run-vectors` cats 1–4 (66/0); `convergence.rs`, `iroh_convergence.rs` | — | — |
| 6.x | iroh transport: EndpointId=pubkey, blind relay, direct-first, dedup, gap-fill | `Verified` / `Verified-RFC` | against iroh 1.0 / RFC 9420, RFC 9750; **loopback** for the live-gossip rows | `iroh_convergence.rs` (loopback); relay-lab-runs; iroh TEST-LOG | `hermetic-gossip`, `sharddir-standin` | — |
| 6.6.4 | content-addressed dedup is idempotent under duplication/reorder | `Verified` | loopback | `dedup.rs` (G3) | — | — |
| 6.8.1 | steady-state anti-entropy: a frame lost between connected peers is detected + repaired without reconnect, folds re-converge | `Modeled` | loopback; whole-set `(device,lamport)` range-compare stand-in | `steady_state_anti_entropy.rs` (RUN-09); `anti_entropy.rs` (range-summary/diff) | — | — |
| 6.8.1 | range-**partitioned** production form: a large divergent range repaired in O(log)-ish rounds shipping only the divergence (Negentropy-style 1-d recursive reconciler over `(device,lamport)`) | `Modeled` | loopback; test-only additive-monoid fingerprint, `[gates-release]` wire fingerprint (App-B) unpinned; real-NAT/real-transport = X1 | `partitioned_anti_entropy.rs` (RUN-12 Part 3b, 3 tests: diff-only equivalence, fingerprint composition, O(log) rounds at scale); recommended in `beta/impl/drystone-design/rbsr-construction.md` (Part 3a) | — | `[gates-release]` wire fingerprint (App-B); real-transport loss = X1 |
| 7.7 / 7.9 | late-joiner partial-reconstruction inertness | `Verified` | automerge 0.7.4 ship target | `automerge-partial-reconstruction/REPORT.md` (RUN-01 EXP-2), `run_output.txt` | `automerge-0.6.1` (Reconciled) | — |
| 11.11 #1 / 11.4–11.5 | per-commit **and** fan-out cost scales on the live set | `Measured` | per-node linear `2N+1`, O(N²) aggregate; **loopback**; magnitude replicated K=5 (RUN-09), open at hardware hot-N | `m1_per_commit_cost.rs`, `m1_populated_tree.rs`; `FANOUT-M1.md` (RUN-01 EXP-1 + RUN-09 addendum) | `fanout-single-run` (Reconciled, RUN-09) | — |
| 9 / 10.5 | conformance suite built + re-proven | `Verified` (suite) | 66/0; cats 8/9 TS-authoritative (`Modeled`-grade); over-the-wire authority distribution open | conformance `run-vectors` 66/0 (RUN-08 reprove, `relay-lab-runs/C-mls-welcome-2026-07-15-run08/conformance-suite-reprove.txt`) | — | — |
| 10.5 (a) | MLS key-distribution over the wire (verifying-key/standing registry sourced from real MLS) | `Verified` | **loopback** grade; not yet wired into the conformance emitter; real-NAT = X1 | `mls-welcome-over-iroh` (RUN-08, `relay-lab-runs/C-mls-welcome-2026-07-15-run08`) | — | — |
| 10.2 / 10.5(a) / 7.6.2 (croft-group **L2a**) | MLS-sealed happy-path frame: seal≠plaintext round-trip, Welcome key distribution (`epoch_secret` match), governed removal re-keys the departed reader out (PCS), Zeroize/no-`Debug` secret newtypes, pure core stays crypto-free, firewall guard | `Verified` | **loopback** grade — real openmls 0.8.1 crypto; in-process harness delivery (no real transport, no wire pinning); real-NAT = X1; **mechanism half only** (R1–R7) | `croft-group/crates/group-seal/tests/l2a_sealed_frame.rs` (RUN-11, 6 assertions); reuses `lineage-mls`/`mls-welcome-over-iroh` (§10.5(a)) + `replant-continuity` (§7.6.2) | — | R8-tier/R9/R10 firewalled (I9, parked resolution-ACL / croft-group L3) |
| 10.5 (b) | threshold-revoke as real k-of-n over the wire + co-sign-vs-vote ordering | `Design` (gated) | firewall — the revocation-authority trust model (I9) | — (MD-G5 sha-256 MAC stand-in) | — | I9 revocation-authority decision |
| 5.2 / 5.10 (group-principal seam, §2e) | Group principal = communal namespace `H(tag ‖ group_id)`; personae = self-authorizing subspaces; capability issuance downstream of the folded Group Role, **re-issued not revoked-in-place** across a fold-driven authority change (stale cap fails, re-issued succeeds, deterministic on both members) | `Design` | model — no trust tier (I9), test-only serialization; the `SubspaceId` byte encoding stays `[gates-release]` (E.1) | `group-principal-seam/tests/seam.rs` (RUN-11 Part 3, 5 assertions) | — | `[gates-release]` `SubspaceId`/genesis-id encoding (App-B, E.1) |
| 5.2 / 5.10 (subspace-derivation half, E.1) | a persona's several real MLS device leaves fold to one subspace identity (the client→subspace fold) | `Verified` | **loopback** grade — real openmls 0.8.1 leaf credentials, via the `Verified` `fold_by_lineage`; the `SubspaceId` byte encoding stays `[gates-release]` | `group-principal-seam/tests/subspace_fold_green_real.rs` (RUN-11 follow-on); reuses `lineage-mls` `fold_by_lineage` (RUN-08 `fold_matches`) | — | `[gates-release]` `SubspaceId` byte encoding (E.1); revocation-authority trust tier = I9 |

## C. The load-bearing beam and the Tier-1 lock

| § | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| App-B / 11.11 #3 | completeness-ahead beam (system-level order-independence ahead of the frontier) | `Load-bearing, unearned` | the intrinsic isolated-node limit is not eliminable; the *contract* is demonstrated (EXP-C1); the harness **reproduces** the limit and does not discharge it | `completeness_ahead.rs` (RUN-07, loopback); convergence-v2 (behind-checkpoint half); `drystone-convergence/tests/stage2.rs` (a referenced gap is detected, `stage2_referenced_gap_detected`; an unreferenced tail gap is not, `stage2_unreferenced_tail_gap_not_detectable`); `croft-chat/tests/fold_ordering_keys.rs` (`two_peers_folding_different_subsets_can_resolve_standing_differently`) | — | the beam contract; the open obligation is the liveness-under-partition argument for the fail-closed stall (Appendix B (2)) |
| 7.3.9 | recovery-anchor **Tier-1 lock** mechanism (BIP39 round-trip + secretbox-wrap) | `Verified` (experiment-grade) | in-process; crate choice not `[gates-release]`; the **trust tier is I9** | `bip39-recovery-roundtrip` (RUN-08, 11 tests) | — | Tier-2 trust predicate (I9, firewall) |

## D. Substrate `Verified` / `Verified-RFC` rows without a named test+RUN pointer

The §4–§6, §7.3, §7.4.2, §7.6.3–§7.6.4, §8.1, §10.2–§10.4 `Verified` / `Verified-RFC` tags (≈40)
resolve to a **primary-source reference** (an RFC/draft/spec section, or "against iroh 1.0",
"measured") rather than a named experiment test + RUN. Per A.9, `Verified-RFC` *is* a
literature-anchored rung and needs no experiment pointer; the substrate `Verified` rows are
anchored in the feasibility review and the conformance-core (cats 1–6). This whole band is tracked
as **FND-T1** (RUN-08): none uses the standardized `(evidence: …, RUN-NN[, grade])` parenthetical,
and adding a test/RUN pointer where the claim rests on an RFC would be an invented link. The
parenthetical is adopted here in the map's columns (section B) rather than retro-fitted into every
spec sentence.

**Settled RUN-09 (2026-07-15).** FND-T1's forward-link target is now defined per band in A.9:
literature-anchored / `Verified-RFC` rows resolve to their primary source (their correct evidence);
the experiment-earned substrate rows already carry a test+RUN pointer in section B. The band re-audit
found no experiment-earned tag still lacking a pointer, so it closes as satisfied. FND-T4's
parenthetical is adopted as the recommended forward form (A.9), not retrofitted; FND-T6's legacy
vocabulary is fixed as alpha-tier only (A.9). See `CONSISTENCY-FINDINGS-2026-07.md`,
`## Settlement (RUN-09, 2026-07-15)`.

---

## E. HIST lane — the PDS-backed history store (own-lane band, RUN-HIST-01)

Own-lane rows serving `beta/impl/drystone-design/history-durability.md` and
`rbsr-construction.md` (not Part 2 sections — the lane is renumberable to mainline later). Index
only, never a status source; the five `HS OC-*` owner calls are pending
(`HIST-ATPROTO-MATCHUP.md` §6) and nothing here decides them.

| § served | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| hist-dur §G | B1: §G envelope ↔ `ing.croft.hist.entry` record round-trip is lossless bytewise; malformed records rejected whole | `Modeled` | pure mapping; spike-local canonical form + record encoding, no wire pin | `b1_roundtrip.rs` (RUN-HIST-01) | — | `[gates-release]` canonical/record encodings; HS OC-2 (digest≡CID) pending |
| hist-dur §J | B2: rkey lexicographic order ≡ (subspace, counter) total order, property-swept incl. every decimal padding boundary + u64 ceiling | `Modeled` | spike-local 20-digit width (the width itself `[gates-release]`-adjacent); 8-byte hash prefix | `b2_rkey_order.rs` (RUN-HIST-01) | — | padding width + prefix length are byte choices, deferred |
| hist-dur §I; rbsr req. 3 | B3: chain gap over cursored, stateless listRecords-shaped pages is named by its two bounding digests | `Modeled` | mock responder mirroring the *fetched* lexicon surface (cursor/limit/reverse; no range bounds) | `b3_gap_pages.rs` (RUN-HIST-01) | — | — |
| hist-dur §K; GROUPS.md A.7 | B4: delivery permutations (chain / reversed / strided) fold to identical state; delivery cursor structurally unreadable by the fold (compile-level) | `Modeled` | in-process; 2 compile_fail doc-tests pin the type boundary | `b4_fold_order.rs` + `src/delivery.rs` doc-tests (RUN-HIST-01) | — | — |
| hist-dur §D (store replacement) | B5: CAR re-hydration rebuilds the envelope index to convergence equality; a missing root-referenced block is NAMED, never silent | `Modeled` | fixture-grade in-crate CARv1 codec (declared; not a wire pin) | `b5_car_rehydrate.rs` (RUN-HIST-01) | — | — |
| rbsr req. 5; §I admission | B6: omission detected regardless of responder honesty (withheld-with-valid-sigs → NonContiguous; re-signed payload gap → EnvelopeGap by bounding digests; stranger → UnauthorizedAuthor; renumbered → BadSignature); admission REUSES `lineage-history::backfill_import` (A2.3) unmodified | `Modeled` | reused machinery cited at its own grade (Proofs Phase 2.5 A2.3); fixture keypairs | `b6_omission.rs` (RUN-HIST-01) | — | — |
| hist-dur §L | B7: prune below a boundary permitted ONLY with a present, verifiable checkpoint marker covering it; ungated/under-covering/cross-subspace/tampered markers all gate closed | `Modeled` | gate only — §L's checkpoint CONSTRUCTION stays open; placeholder commitment shape declared | `b7_prune_guard.rs` (RUN-HIST-01) | — | §L checkpoint construction (open item) |
| matchup row 1 (blob lifecycle) | live legs: uploadBlob → temporary storage; re-upload of identical bytes → identical CID before AND after referencing; referencing requires a record (created + deleted, cleanup); GC-window entry state observed | `Verified` (narrow: live observation) | real bsky.social PDS, attended, creds-supplied; GC *deletion* itself NOT observed (≥1 h grace floor > session scope — backlog §6h) | `live_legs.rs` (RUN-HIST-01 attended run) | — | full GC-window observation deferred |

## F. The convergence harness, the production fold, and the read-helper seam (true-up 2026-10, T-E-1)

A production governance fold has existed in the workspace since 2026-08-23
(`croft/core/social-tree-core`, E117 Phase 2), beside the harness's reference fold
(`alpha/experiments/drystone-convergence`). The harness tests the specification's reference fold; the
croft tests exercise the implementation. Grades are the ones the true-up's matrix 1.4 states, each
with its bound; the tagged sentence in Part 2 governs.

| § | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| 7.3.1 | the three-key order: permutation-invariance of the fold and its projections | `Modeled` | a **reference** fold: no crypto, no transport, single facts not quorums, sampled; cross-author facts always concurrent in the generator, so causal structure appears only in the hand cases; Stage 3 (adversarial) unbuilt | `alpha/experiments/drystone-convergence/tests/convergence.rs` (properties A–F, D6/D7; 27 green; gated in `smoke.yml` since 2026-10-27; MASTER-INDEX A7) | — | — |
| 7.3.1 (precondition) | fewer than k concordant facts leaves the slot unchanged everywhere, signatories included | `Modeled` / `Measured` | quorum model, no crypto (harness); production fold, in-memory (croft) | `drystone-convergence/tests/stage4.rs` (G1–G5, H1/H2); `croft/core/social-tree-core/tests/threshold_decisions.rs` (`a_contested_subjects_approval_does_not_count`) | — | — |
| 7.3.1 key 3 | the concurrent tiebreak is the content address, never the device | `Measured` | the production fold over a real store, loopback | `alpha/experiments/croft-chat/croft-chat/tests/fold_ordering_keys.rs` (`the_concurrent_tiebreak_is_the_content_address_never_the_device`, `merge_cmp_agrees_with_lamport_then_hash_on_every_pair`) | comparator v2, croft `WIRE-REGISTER.md` | — |
| 7.3.2 | the subject of an open contradiction projects `CONTESTED`, in both arrival orders; mutual expulsion is withheld from the replay with no verdict | `Measured` | production fold; real ed25519, in-memory (fold pins); loopback (croft-chat) | `croft/core/social-tree-core/tests/fold_pins.rs` (pin1–pin5, incl. `pin1_mutual_expulsion_projects_contested_both_orders`); `alpha/experiments/croft-chat/croft-chat/tests/contested_projection.rs` | — | — |
| 7.3.2 | the `Resolution` fact: charter quorum, a contested subject signs but never counts, five arrival-order pins (E117 P1) | `Measured` | production fold; real ed25519, in-memory | `croft/core/social-tree-core/tests/fold_pins.rs`; `threshold_decisions.rs` | — | — |
| 7.4.1 | a departure racing a re-add reconciles identically in both orders; a ban racing a re-add still contests (E117 P4) | `Measured` | production fold, in-memory | `croft/core/social-tree-core/tests/removal_kind.rs` (`a_departure_racing_a_readd_reconciles_identically_in_both_orders`, `a_ban_racing_a_readd_still_contests`) | — | — |
| 10.2.2 | the A-series admission interface on the production fold: the merge-side cross-check (a banned subject refused on standing, a contested subject refused without a verdict) and the admission facts | `Measured` | production fold, in-memory | `croft/core/social-tree-core/tests/admission_pins.rs`, `admission_facts.rs` | — | — |
| 3.2 | the read/search helper holds clear text and can search, and holds no standing | `Verified` | loopback; real openmls; no-authority shown structurally, as the absence of an API through which the helper could act | `alpha/experiments/helper-seam/tests/helper_seam.rs` (RUN-14 EXP-C, 3 tests) | — | — |

## G. Delivery-layer tags whose evidence is a report only (true-up 2026-10, T-6-8, T-6-9)

The delivery-layer rounds 1 to 3 ran on mls-rs 0.55.2 and their crates (`e0-probe` to
`e5-integration`) are not retained anywhere in the workspace, so these claims resolve to a report and
cannot be re-run from the tree. Part 2 carries them as `Measured` (report only), with the push half
of §6.7 split out as `Design`; the re-earn on the openmls stack is a harness-extension item
(`open-threads.md` §5).

| § | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| 6.6.1 | exactly-once delivery down to the D-self floor | `Measured` (report only) | mls-rs 0.55.2, loopback; crates not retained | `beta/impl/delivery-layer/05/06/07-…Results.md` (E5.1) | — | re-earn on openmls |
| 6.6.3 | a gap is filled by reconciling with a member reached off the fabric | `Measured` (report only) | mls-rs 0.55.2, loopback; crates not retained | the same reports (E3.3, E3.4) | — | re-earn on openmls |
| 6.6.5 | two co-entitled devices each decrypt and converge; a non-lineage credential is rejected before the commit is built (the mls-rs credential-validation hook) | `Measured` (report only) | mls-rs 0.55.2, loopback; crates not retained; no device-Group exists in the tree (`meer-queue/tests/s4_multi_device.rs`: "with a device group: NOT TESTED") | the same reports | — | re-earn on openmls |
| 6.7 | a backgrounded device presents identical, complete, ordered history on waking by foreground poll | `Measured` (report only) | mls-rs 0.55.2, loopback; crates not retained. The woken-by-push half is `Design`: no push path exists anywhere | the same reports | — | re-earn on openmls |
| 6.8.3 | exactly-once delivery holds under every combination of surviving paths | `Measured` (report only) | mls-rs 0.55.2, loopback; crates not retained | the same reports | — | re-earn on openmls |

## H. Tags Part 2 gained in the application pass (true-up 2026-10; T-6-7, T-6-14, T-7-1, T-10-2)

Each row is a tagged sentence the application pass of 2026-12-22 wrote into Part 2, at or above
`Modeled`. The evidence cell gives the pointer Part 2 or the true-up names; where the true-up names
a croft path and no test, the cell says so, and no pointer is invented. Croft line numbers are the
true-up's (read 2026-10-28), not re-opened here.

| § | claim | tag | bounds | evidence | register | gates |
|---|---|---|---|---|---|---|
| 6.6.2 | a meer serves two targets, both blind: a group queue named by a per-epoch exporter output, and a personal inbox per recipient | `Measured` | spike, loopback; no meer is deployed | `alpha/experiments/meer-queue/tests/` s9 to s14 (S9–S14); `meer-queue/TEST-LOG.md` | — | — |
| 6.10.4 | the net-layer subscriber event set is exactly `NeighborUp`, `NeighborDown`, `Received`, `Lagged`; no per-recipient ack | `Verified` | against iroh-gossip 0.101.0; view sizes and PRUNE/GRAFT stay `[confirm]` | croft `transport-iroh` `transport.rs:232-271` and `Cargo.toml:22-26` (true-up T-6-7) | — | — |
| 6.10.4 | swarm empty: a broadcast into a swarm with no neighbours is delivered to nobody and reports success | `Verified` | against iroh-gossip 0.101.0 | croft `transport-iroh` `transport.rs:331-335` (true-up T-6-7); the true-up names no test | — | — |
| 7.6.2 | instantiation mechanics: per-boundary cost (E12.1) and drift reset (E12.4, byte-size proxy) | `Measured` | in-process; real openmls 0.8.1; E12.4 by a byte-size proxy, not a resolution count | `alpha/experiments/mls-replant/tests/e12_1_baseline_cost.rs`, `e12_4_drift_reset.rs` | `e12.4-byteproxy` | — |
| 7.6.2 | instantiation mechanics: planter nondeterminism is a dedup, not a fork (E12.3); a fresh stamp rotates every leaf, except a last-resort seat (E12.5); the last-resort package seats an unreachable member (E12.6) | `Verified` | in-process; real openmls 0.8.1 | `alpha/experiments/mls-replant/tests/e12_3_dedup_not_fork.rs`, `e12_5_leaf_rotation.rs`, `e12_6_last_resort.rs` | — | the stale-`GroupInfo` composed guarantee and the `epoch_authenticator` fold stay `[confirm]` |
| 10.2 | the resumption PSK is unreachable through external commit on the reference stack | `Measured` | the reference MLS stack; spike, loopback | `alpha/experiments/meer-queue/tests/s16_governance_attestation.rs` (S16) | — | — |
| 10.2 | the key layer is a port that stages a commit and never answers "admit?" | `Verified` | loopback | croft `ports/keylayer.rs` and croft ADR-0003 (true-up T-10-2); the true-up names no test | — | — |
| 10.3 (realization notes) | fabric admission: a signed pass bound to the attaching `EndpointId`, three gates, re-presented and re-minted | `Verified` | loopback matrix; in production | croft-stack `token.rs`, `camp.rs:21-26`; croft-stack `docs/ENFORCEMENT-SCENARIOS.md` (true-up T-10-2, §3) | — | — |
| 10.3 (realization notes) | a dial never lowers admission (R0) | `Measured` | device run | croft `call-core/src/dial.rs:146-168`; croft runbook sections 15.3 and 16 (true-up T-10-2) | — | — |
| 10.3 (realization notes) | the severance as a boundary in the code | `Verified` | loopback | croft ADR-0004 (true-up T-10-2); the true-up names no test | — | — |
| 10.3 (realization notes) | the broadcast size ceiling and the two-form record it forced | `Verified` | loopback | croft `transport-iroh/src/record.rs:11-27` (true-up T-10-2) | — | — |
| 10.3 (realization notes) | a residual: the relay flap | `Measured` | two devices at rest; cause unnamed | croft runbook section 17 (true-up T-10-2, §3) | — | E128 first |

## Open FINDINGs referenced by this map

- **FND-T1** — the substrate `Verified`/`Verified-RFC` band carries no standardized evidence
  parenthetical and no test/RUN pointer (resolves to RFC/substrate reference). **Settled RUN-09**:
  forward-link target defined per band (A.9); band re-audit closes as satisfied.
- **FND-T2** — the §10.5 footnote's "cats 7/8/9 not yet emitted" was superseded by the folded
  conformance-core (66/0); reconciled by RUN-08 Part 1B, residual meaning-ambiguity recorded.
- **FND-T3** — a few spec-earning test §-refs (convergence P7, iroh_convergence P18, regress_free
  V3′) were mapped at the section level from the corpus rather than a prior explicit mapping.
- **FND-T4** — the standardized `(evidence: <test/report>, RUN-NN[, grade])` parenthetical (2.1d)
  exists nowhere in Part 2; proposed for the reconciled governance claims where all components exist.
  **Settled RUN-09**: adopted as the recommended forward form (A.9), not retrofitted.

See `alpha/experiments/CONSISTENCY-FINDINGS-2026-07.md`, `## Traceability findings (RUN-08)`.
