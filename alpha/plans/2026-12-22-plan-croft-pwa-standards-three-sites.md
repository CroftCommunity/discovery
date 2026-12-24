# croft-pwa's standards on fun, forage and croft.ing (roadmap)

**Status:** opened 2026-12-22 from the owner walk. S1 is done (2026-12-23): croft.ing serves a
built, checked site. Its usage counts (M10 of the usage roadmap) are live since the same day. S2 is
live since 2026-12-24 except its last phase; what it leaves out is S2b. S3 is next.

## Problem Statement

croft-pwa is the workspace's reference for CI, accessibility, mobile layout, design, page
security and installability. The three public sites follow it unevenly. Asked whether to
bring them only usage counting or the whole set, the owner chose the whole set: "let's do the
croft-pwa full swuite across, consistency" (2026-12-22).

This is a parent roadmap. Usage counting itself is the other roadmap
(`2026-11-29-plan-usage-measurement-roadmap.md`, R24–R30), kept apart so that it can finish
without waiting for, say, fun's installable app.

## Approach

Audit each site against croft-pwa's documents, then close its gaps in its own child plan, using
croft-pwa's shared code and workflow shapes at a pinned commit. Anything a site needs that
croft-pwa lacks lands in croft-pwa first. One site at a time, in the order S1 to S4 below,
interleaved with usage counting as R30 of the usage roadmap sets out.

## What exists (first survey, 2026-12-22)

From tracked files, workflow files and GitHub Pages settings. It says what is present, not
how good it is; each child plan starts with a real audit against croft-pwa's documents.

| | fun | forage | croft.ing |
|---|---|---|---|
| Build | esbuild, TypeScript | none; plain JavaScript modules | none; HTML and one stylesheet |
| Publishes | a deploy job that needs build, rust and e2e | Pages serves `main`: a merge is live whatever CI says | Pages serves `main` |
| Checks in CI | full gate | unit, conformance, browser journeys | the security scan only; `check_site.py` runs nowhere |
| Lint, type check | yes | neither | neither |
| Accessibility, phone width | yes | yes | neither |
| Content security policy, script fingerprints | neither | neither | neither |
| Manifest, offline worker | neither (planned, not built) | both | neither |
| Pull request previews | no | no | no |

## Decisions and reasons

**D1. forage gets a publish step and bundling, and stays JavaScript.** Owner: "let's do 7d for
now". *Measured in a scratch clone:* croft-pwa's esbuild bundles `js/main.js` unchanged, 102
input files of 432 KB compressed becoming 10 files of 192 KB (minified; the bundled app was
not run). Converting to TypeScript is the expensive part: 2,413 strict errors in 74 files, 78
of 92 unit test files naming source paths, on files another session is editing. *Accepted:* a
looser type check (208 errors in 22 files to fix first). *Rejected:* a publish step without
bundling (keeps about 100 separate downloads and leaves most scripts outside the page's
fingerprints).

**D2. croft.ing gets croft-pwa's build and deploy** (usage roadmap R26).

**D3. Each site keeps its character.** croft.ing's pages read in full with scripts off;
forage takes on no framework; a game's files stay with the game in fun.

## Milestones

### S1: croft.ing gets its build
Pinned toolchain and croft-pwa dependency; one gate command that includes `check_site.py`; a
build that adds the content security policy and fingerprints; publication from a built
branch, with previews; accessibility and phone-width checks on every page.
**Done when:** a change that breaks a check cannot publish, shown by a draft pull request that
fails; the live pages carry the policy; every address that works today still works.
**Owner step:** the switch of the Pages source, asked for first.
**Done 2026-12-23** (crofting_site `plans/2026-12-23-plan-site-build.md`, pull requests #5 to #9). The
exception to "every address": 27 addresses for working files, which nobody links to, now answer 404.

### S2: forage's publish step and bundling (D1)
Also ends the vendored copy of croft-pwa's library: a pinned package, as arecipe has. The
offline list is generated. **Starts after** forage #100 lands and M9 is done.
**Done when:** a failing check cannot publish; forage's whole browser suite passes against the
bundled app; an installed copy of today's app updates to it cleanly.

**Live 2026-12-24** (forage `plans/2026-12-23-plan-publish-step-and-bundling.md`, pull requests #115 to #119): all three
hold. A failing journey left nothing published, on a throwaway branch allowed to publish. **Left, phase 7, after a few
quiet days:** the vendored copy of croft-pwa's library and the hand-kept offline list go. They stay until then because
the way back to serving `main` needs them.

### S2b: what S2 leaves out for forage

A content security policy, lint, and the looser type check D1 accepted (208 errors in 22 files first). Forage's S2
plan (`plans/2026-12-23-plan-publish-step-and-bundling.md` § Not in this plan) says why each waits: the policy
touches 217 inline styles, sign-in and video; the others edit files another session is working in. D1 counted
fingerprinted scripts among the gains of bundling, and that gain comes with the policy. No previews for forage in S2:
a copy under forage.fyi would share the real site's sign-in and saved data. **Forage meets the croft-pwa standards
only when S2 and S2b are both done.**

### S3: fun's remaining gaps
Content security policy and fingerprints; previews; the installable app, whose own plan (fun
`plans/2026-08-11-pwa-install-per-game-and-shelf.md`) opens with a test that can stop it:
whether one origin can hold a separate install per game.

### S4: Close-out
Re-run the survey table; file what is left in each repo's `TODO.md`.

## Open Questions

None block S1. Each child plan brings its own.

## Next pass

S2's child plan, in forage `plans/`. M10 of the usage roadmap, which it waited for, is done.
