# Generated prompts — index

Ready-made handoff prompts: copy one into a fresh session to run (or re-run) a discrete effort. Each is
comprehensive but still a pointer — the canonical rules live in `../../../AGENTS.md`, `../../../PLAYBOOK.md`,
and the standing indexes. Status notes whether the prompt has been run.

- [`beta-synthesis-discovery-prompt.md`](beta-synthesis-discovery-prompt.md) — kick off the `discovery/beta/`
  resolved synthesis from the alpha corpus. **Run (2026-06-24)** → produced `discovery/beta/` (8 themes +
  README), `alpha/BETA-ROLLUP.md`, `../../../MATURITY-ROLLUP.md`.
- [`beta-factcheck-prompt.md`](beta-factcheck-prompt.md) — adversarially fact-check the beta first pass
  (quote fidelity, verification flags, do-not-carry absence, ledger accuracy) on the highest-capability
  model. **Run (2026-06-24)** → `alpha/plans/2026-06-24-beta-factcheck-report.md` (0 blockers, 6 majors,
  16 minors); corrections applied + logged in `alpha/plans/2026-06-24-beta-factcheck-corrections-log.md`.
- [`beta-factcheck-pass2-prompt.md`](beta-factcheck-pass2-prompt.md) — second clean fact-check pass after
  the pass-1 corrections: re-verify each correction landed and is itself right (REGRESSION-first), plus a
  full fresh adversarial sweep. **Not yet run.**
- [`file-transcripts-prompt.md`](file-transcripts-prompt.md) — file incoming transcripts/dossiers per
  `PLAYBOOK.md` (classify → preserve raw → distill → update connective tissue). Reusable.
- [`build-match3-followups.md`](build-match3-followups.md) — plan + execute the four deferred match-3
  follow-ups in `CroftCommunity/fun`: full step-by-step cascade animation, deadlock reshuffle, an
  owner-chosen variant objective (clear-the-blockers / jelly / ingredients / specials), and stronger
  reference/par tuning. Grounded in the shipped code + `docs/BUILDING-GAMES.md`. **Run (2026-07-30)** →
  all four shipped/deployed on `CroftCommunity/fun`: cascade animation (`play_move_traced`), core deadlock
  reshuffle (`reshuffle_if_dead`, no golden vector changed), **clear-the-blockers** (owner-picked: new
  `match3-solver` crate + winnable-daily pack + mode-aware binding + UI toggle), and item 4 as "build tool,
  hold switch" (`reference_score_beam` built + validated, greedy par kept). Plan:
  `fun/plans/2026-07-30-match3-followups.md`. Remaining deferred → `build-match3-followups-round2.md`.
- [`continue-match3-parity-prompt.md`](continue-match3-parity-prompt.md) — continue the **match-3 →
  Candy-Crush parity program** (decisions D3–D6 locked 2026-07-30). Source of truth:
  `fun/plans/2026-07-30-match3-parity-roadmap.md`. **Partially run (2026-07-30):** jelly objective, mobile
  hardening (a mobile-webkit e2e project), and the player-ladder baked par table are all shipped/live on
  `CroftCommunity/fun` (latest `75ee5b8`). **Next: Track B — specials** (B0 gem model + shape detection →
  striped → wrapped → colour bomb → fish → combos → specials-aware solver/re-par), then C2 calibration,
  C3 re-par, Track D, and the backlogged hint/coach. (Renamed from `build-match3-followups-round2.md`.)
- [`process-claude-code-sessions-prompt.md`](process-claude-code-sessions-prompt.md) — process pasted
  Claude Code session logs: verify-against-main first, extract decisions/narrative, leave execution logs
  behind (they're already in RUN summaries + git + registers). Reusable.
- [`games-pond-research-prompt.md`](games-pond-research-prompt.md) — the ponds/pads + P2P-games research
  pass. **Run** → produced `thinking/app/ponds/*` (COHESION §19).
- [`structural-tests-visibility-regimes-prompt.md`](structural-tests-visibility-regimes-prompt.md) — the
  V1–V9 social-layer visibility-regime tests. **Run** → discharged in `lineage-group-model` (COHESION §2).
- [`achilles-heel-research-prompt.md`](achilles-heel-research-prompt.md) — adversarial pressure-test of the
  ordering/consensus "dirty secret" (is the blind superpeer secretly the MLS ordering authority). **Not yet
  run** — the adversarial complement to the F-group proofs (COHESION §4).
- [`beta-coverage-per-file-audit-prompt.md`](beta-coverage-per-file-audit-prompt.md) — per-file alpha→beta
  completeness audit (disposition every alpha file; close the coverage list to zero). **Run (2026-06-25)** →
  `alpha/plans/2026-06-25-beta-coverage-per-file-audit.md` (folded K13–K16; staged T18–T20).
- [`beta-01-review-refinement-prompt.md`](beta-01-review-refinement-prompt.md) — **STALE / SUPERSEDED
  (reference only).** Originally: turn the user's verbal read-through review of beta theme 01 into a
  refinement plan and edit `beta/01-epistemic-foundation.md`. What actually happened: the review was
  processed but the target was reframed — `beta/01` was **retired** and its reasoning became **Part 1 of
  the new Drystone protocol spec** (`beta/drystone-spec/`). The transcript moved to
  `beta/thinking/raw/01_beta_review.txt`. See the banner in the prompt and
  `../../plans/2026-06-26-beta-01-review-refinements.md`. Do not run as written.

- [`spec-currency-ccc-pass-prompt.md`](spec-currency-ccc-pass-prompt.md) — bring Part 1/2
  (`beta/drystone-spec/`) current, correct, clear, and consistent: a small currency step (apply
  any Part-1/2-affecting delta since the last spec-touching run) then a full consistency/clarity/
  correctness pass, RUN-05 FIX-vs-FINDING discipline. CORE-ONLY scope; lane graduation (ROADMAP
  A19) and primary-source re-verification are out of scope. Copy into a fresh session after a clear.
- [`drystone-implementation-trueup-prompt.md`](drystone-implementation-trueup-prompt.md) — true Drystone
  Part 1/2 up against two months of building (the spec was last edited 2026-08-25): a gap matrix and a
  proposals document of refinements, omissions, and clarity fixes, with Drystone stated as requirements
  and MLS/iroh/redb as the realizations that fulfil them. The evidence base is the **whole workspace**
  (croft, croft-stack, CISS, connect and a per-repo sweep), not discovery alone. Proposals only; Part 1/2
  are edited after owner approval. **Run** 2026-10-28 → `beta/drystone-spec/proposed-changes-2026-10-implementation-trueup.md`
  (46 proposals; owner walked all 46 on 2026-10-29 and 2026-11-06, decisions in its § Owner decisions, the
  retention thread settled 2026-11-29, T7 (owner decision 39) settled 2026-12-22; the application pass that edits Part 1/2 and the companions is being carried out 2026-12-22, and the owning repos' TODOs follow).
- [`async-messaging-plan-independent-review-and-continue-prompt.md`](async-messaging-plan-independent-review-and-continue-prompt.md)
  — take over the `drystone-apply` feature in a fresh session: an independent review of
  `alpha/plans/2026-11-29-plan-async-messaging-base-case.md` (DRAFT, #74) and the thinking behind it —
  gaps and issues, UI/UX and the two apps, a full grounding pass across plans / built / protocol, and
  whether the testing harness as defined gives the confidence needed — walked with the owner one item
  at a time; then the gated queue (ACCEPTED flip, T7 wording, the application pass, M0.5 release path,
  M1 onward). **Not yet run.**
