# Grounding for the async-messaging plan — seven read-only sweeps (2026-11-29)

Companion to `2026-11-29-plan-async-messaging-base-case.md`. Each section is one sweep over the
workspace (croft, discovery, connect, CroftC/.claude), facts only, cited by path and line as of
2026-11-29, under HAVE / PLANNED / SPEC SAYS / PRACTICALS VS PROTOCOL / GAPS. The plan's milestone
grounding summarizes these; this file is the evidence behind every HAVE and GAP. Paths are
relative to `CroftC/` unless a section says otherwise; `P2` = Part 2, `TU` = the true-up proposals
document, `IP` = the implementation profile, `SoD` = `alpha/thinking/the-shape-of-disagreement.md`.

## Grounding sweep — M0 "name the thing" (2026-11-29, read-only)

P2 = discovery/beta/drystone-spec/part-2-certifiable-design.md; TU = …/proposed-changes-2026-10-implementation-trueup.md; IP = …/implementation-profile.md; SoD = discovery/alpha/thinking/the-shape-of-disagreement.md.

## HAVE
- chat-core model.rs:61-77 MessageLine{lamport,author,author_principal,body}; the ONLY send state is lamport==OPTIMISTIC (u64::MAX) "unconfirmed optimistic local line", replaced by the folded line on Refresh (update.rs:50-66). Android: TimelineEntry.pending (Rendering.kt:107). No sent/delivered/failed/abandoned variant.
- model.rs:127-168 Intent::SendMessage, Effect::Send{group,channel,body} fire-and-forget; no effect carries a send result back.
- Standing IS modeled: model.rs:37-46 Standing{Seated, PendingResolution (E108 CONTESTED), Voided (§7.6.4)}; Model.fork: Option<String> renders a blocking banner.
- transport.rs:331-340 wait_for_peer doc: send into empty swarm "reports success … shell will show a message as sent that no one can ever receive"; neighbour count tracked (229-262) not surfaced through chat-core.
- HeadAck (social-tree-core project/head_ack.rs) = governance head-currency ack, NOT a delivery receipt.
- Social port: presets::Minimal + MemoryLookup, RelayMode::Disabled, pairing-code discovery, no meer (TU:226,253,1267).

## PLANNED (TU § Owner decisions)
#21 three-state send (refused / accepted ≥1 neighbour, no ack / swarm empty = MUST treat as not sent). #23 fan-out models enumerated, profile declares (race; deliver-once via device-Group; pull-on-wake §6.8.1). #24 session-control payload class. #26 dedup before MLS. #27 retention settled. #31 T-7-2 MUST: never present identity/reachability/admission state unconfirmed by a live signal. #33 fork not verdict; lineage choice = local policy (SoD:118,145,175). #39 T7 HELD. Direction 2026-11-29 (TU:135).

## SPEC SAYS
- §6.6.1-6.6.4 (P2:722-758): D-self "buffers the sealed bytes and retries"; D-meer "until they drain on dial-home" (730); D-peer; dedup content hash "first delivery winning" (758). "Exactly-once" only as selector property, never a sender-visible state.
- §6.8.4 (844-854) four payload classes. §6.10.4 (936-940): gossip best-effort, NeighborUp/Down/Received/Lagged; "no per-recipient ack … ride MLS epoch acknowledgement and dial-home acks instead" — "dial-home acks" named ONLY at line 940, never defined.
- Conformance P2:1680-1688: "Drystone-compatible" = agree §4.2-4.5, §5, §7.3, §7.5.2; MUST pass §9 vectors (66/0, §4-6 only); claim = vectors + filled profile sheet. IP:17-25 profile = compliance declaration; dial scopes [wire]/[deployment]/[charter] (IP:33-43).
- Mode mismatch: IP:133 croft "Mode 1 (relay + meer)"; IP:131 Sealing ON. Nothing states the social app is Mode 2; calling (relay) and social (direct) not separated on the sheet.
- Fork §7.6 (1277-1443) MUSTs: hard-stop never auto-resolve (1279); ban ≠ deletion (1329); departure vs ban discriminant (1327); voter/bystander/subject placement (1361-1371); factual cause in announcement (1371); hold suspends enactment (1381); both-membership permanent, merge cheap not required (1391-1395). Standing preferences "always follow this persona's lineage" / "always join both" are MAY, Design (1357). Protocol/product division 1411-1417 (1413: protocol = mechanisms safe in every configuration; product = defaults by temperament).

## PRACTICALS EXPOSE THE PROTOCOL AS NAIVE
- Gossip reports success into an empty swarm; P2:940 says no-ack "is the point" but gives the sender no vocabulary for the result.
- P2:940 defers drop decisions to undefined "dial-home acks"; with #27 binary presence, a sender can never learn a message aged out.
- Effect::Send has no return intent; optimistic line replaced by refresh, not confirmation — the "stored intent, not live signal" shape croft/CLAUDE.md forbids and #31 makes a MUST (messages not yet covered).
- Croft profile column declares a meer it does not run; the social app's real posture has no row.

## MUST DEFINE REGARDLESS OF PLATFORM
Three-state send (#21) as sender floor; fan-out enumeration (#23); payload classes incl. session control (#24); dedup-before-MLS (#26); meer retention/erasure/service-level/binary-presence (#27); no-live-signal MUST (#31); fork-follow local policy (#33); T7 split (#39 held).

## GAPS (absent)
- sent/held/offered/delivered/abandoned vocabulary: zero hits in P2; "horizon" means §7.6.9 reconciliation cadence or retention horizon, never per-message abandonment.
- recipient-side state ("held by meer", "offered", "drained"): absent. Sender-visible terminal state for D-self retry: absent (724 "retries when Bob returns", no bound).
- Follow policy grammar: match→verb ACL (follow(P), multi_home, follow_default, follow_canonical, follow_larger/drop/escalate) only in SoD:113-131, "Nothing here is committed to Part 2"; P2:1357 MAY/Design only.
- Fan-out declaration row on IP: absent. Three-state send in P2:940: absent. Social-app profile column: absent. chat-core Standing has no fork-lineage state.

---

## Grounding sweep — M1 "two cores, one process, no network" (2026-11-29, read-only)

## HAVE
- chat-core: Intent::SendMessage (model.rs:137) → update.rs:50-77 optimistic MessageLine{lamport: OPTIMISTIC u64::MAX}; Effect::Send{group,channel,body} (150-159); project.rs:40 pending = lamport==OPTIMISTIC; replaced wholesale on Refresh (106-113). Only effects: Send, LoadTimeline, PersistMuted. Queue/retry/outbox: ABSENT.
- ffi session.rs:785-815 send_sealed: dispatch, fold locally, MLS-seal, return bytes; link.rs:197 broadcast_sealed → transport.rs:356 iroh-gossip broadcast fire-and-forget; Event::Lagged ⇒ warn "messages were dropped" (248-251). lib.rs:8-10 NOT for "offline delivery". session.rs:770-775 sender folds its own message "rather than waiting on an acknowledgement that this transport will never send".
- store-redb tables.rs:97-215 (AUTH_ASSERTIONS, _BY_DEVICE DeviceId||lamport→hash, GOV_LOG, ARTIFACTS, GENESIS, IDX_*, STATE_*, META, LOCAL_GROUP_TITLES); local.rs:1-7 = "local truth: facts this device holds that are never folded and never sent" — an outbox table fits this charter; none exists.
- social-tree-core projections: horizon.rs (governance frontier digest, NOT a time/retry horizon); horizon_checkpoint.rs; completeness_ahead.rs:19-40 quorum_k, detect_stamp_gap; head_ack.rs "No wall-clock, anywhere".
- Clock/RNG: social-tree-core/clippy.toml bans SystemTime/Instant; ports/mod.rs:108 trait LamportSource is the only time-like port; CLAUDE.md "If a core needs the time, it is an effect." No Clock trait, no RNG injection in croft/core. call-core camp.rs:41-44 plan(signed_in, cached, now_ms) = time as parameter. CI job core-purity enforces.
- Discovery precedents: experiment-suite.md:11-42 ("Partition, delay, and reconnect are functions"; layout core/social/harness/experiments/report; soak G1/G2 243-262; report 373-387); thesis-lineage-groups.md:141-150,274-284 (deterministic logical clock + seeded RNG; bit-reproducible gate; PHASE_N_FINDINGS.md); drystone-convergence simulation.rs:1-44 Node{facts} deliver/reconcile_from/fold, no clock/RNG/scheduler; croft-chat runs real iroh, no sim time. CISS/src/clock.rs SimClock day counter (used by meer-queue S5).

## PLANNED
- one-stream plan R5–R8 (101-104, 121-191): R5 call-from-member-list; R6 local QR first contact; R7 rung 7 departure/token return; R8 non-local first contact via social tree (key-package record). NO overlap with an outbox.
- connections-core plan PARKED 2026-10-27 ("are we mutuals", mute, E134).
- croft/TODO.md: no chat durability/outbox row. Discovery: "outbox" only as the atproto write-outbox of the account-kernel spike; "store-and-forward" always = meer; D-self/self-buffer/backoff/abandon as delivery state: ABSENT in thinking/plans/ROADMAP_TODO.

## SPEC SAYS
- §6.6.1 D-self (722-724) "Alice, or any node on the path, buffers the sealed bytes and retries when Bob returns" `Verified`; §6.8.2 (830) "D-self is C-direct"; §6.8.3 (842) every cell's no-helper fallback is D-self with P-none.
- §6.6.2 (728-730) D-meer "an optimization over D-self". §6.8.4 payload classes (844-856); Self-destruct = opting out of meer AND D-peer; "the selector never guesses".
- §6.8.1 recipient-side only. §11.6 liveness window = recipient dormancy rule, not sender retry. §11.9 (2344-2366) store-and-forward vs swarm "as a race, first-to-reach wins"; MUST NOT rely on delivery layer for order. Horizon cadence (1403) = governance cadence.
- Retry cadence / how long a sender keeps trying / abandon: ABSENT (only retr* hit = MLS commit collision 1577).
- P1 §2.0.1 (178-200) time is an assertion; local clock = each node's private proxy. T7 true-up draft (TU:134) "MAY use its own clock as a private input to the mechanics (leases, timeouts, freshness windows, retry) … few, declared on the profile … only whether and when a node is heard" — item 39 held.
- Sender obligation stated in one sentence (724); only recipient-side recovery developed.

## PRACTICALS EXPOSE THE PROTOCOL AS NAIVE
- TU:252,1229: §6.6.1 `Verified` rests on an mls-rs spike whose crates are absent; croft is "gossip only, Lagged = drop + WARN" → "spec-ahead; floor obligation". T-6-8 downgrades four Verified tags.
- PLATFORM-POSTURE.md:17,36,69-71,88: no background socket on iOS; Doze/OEM killers; "retries when Bob returns" presumes a sender awake to notice.
- Local fold ≠ delivery: the optimistic line turns "confirmed" on the sender's own refresh regardless of any peer receiving it (violates "never reports an outcome it did not observe").
- TODO.md:13-19 caller learns a backgrounded phone is unreachable only after 20 s.

## MUST DEFINE REGARDLESS OF PLATFORM (gaps, not proposals)
(1) owner-declared retry schedule and horizon for a held sealed message; (2) terminal state when the horizon passes and its visibility to the author (§6.5.3 / P1 §2.2 forbid invisible loss); (3) what constitutes "delivered" at D-self with no gossip ack (940); (4) payload class × sender retention; (5) local clock driving retry (T7 draft); (6) what a diagnostics/integrity replay of a sender's hold log contains.

## GAPS
No Clock/RNG port; LamportSource only. Thesis "deterministic clock + RNG" harness specified, never built in Rust. No outbox table or states. No scenario harness in croft (per-crate pins). "horizon" is taken (governance) — a retry horizon is a NEW term. CISS retention is CISS's, not croft's.

---

## Grounding sweep — M2 "real sockets, hostile network; first release" (2026-11-29, read-only)

## HAVE
- Testbed discovery/alpha/experiments/croft-chat/: FROZEN provenance (alpha/ read-only), separate Cargo workspace, depends on croft as git dep at rev 9f7d0c6; pins iroh 1.0.0 / iroh-gossip 0.101.0 (croft today: iroh 1.1.0 / iroh-gossip 0.101.0). Scripts are plain bash, portable; code not reusable without re-pinning. RUN.md same-host recipe: two `serve` processes, localhost.toml relay_mode=disabled, EndpointAddr JSON via --addr-out/--peer; verified 2026-07-13. MASTER-INDEX §5 (197).
- X2 scripts/x2-fault-injection.sh: ONLY fault = kill -9 of node B (and A for the single-writer redb), restart on same store. No proxy/hook, no drop/delay/reorder/duplicate. Result: crash-consistency PASS; catch-up GAP: "iroh-gossip dedups them by message id — so a node that rejoins AFTER a frame's first broadcast never receives it … 1 of 815 re-broadcasts … fix is sync-on-connect (pull/refresh on NeighborUp)".
- FANOUT-M1.md N=2/4/8/16 (scripts/fanout-measure.sh, star bootstrap): live_sent=2N+1; creator resync_sent 3→15→64→479; head-convergence 0.3–3.2 s; fully settled 2/2, 4/4, 2/8, 0/16; cause (NeighborUp events) × (retained log ≈ 2N); RBSR named as fix; K=5 addendum reproduces.
- croft: transport-iroh testing.rs SwarmLock (cross-process create_dir lock; ~20 concurrent endpoints stall formation) — not a fault injector. tests/loopback_gossip.rs N=2 per test, in-process, relay disabled, PATIENCE 60 s; only clean shutdown restart test (198). two_relay_modes.rs N=2. keylayer loopback_e2e.rs no transport. No fault injection, no "outbox" anywhere. ffi record_pins.rs:290 host restart via drop(alice). bin/croft-arc = headless CALLING arc only (callee | call <handle>; relay) — not a gossip/chat peer. ffi/src/link.rs Link object (start, dial_card, add_peer, pairing_code, neighbour_count, wait_for_peer, broadcast_*, next_artifact, shutdown) = the chat-peer surface; link_pins.rs all single-link.
- Release: ops/RELEASING.md:3 "croft has NO CI yet… releases are cut by hand with gh"; ./gradlew assembleDebug of `app` → croft-call-X.Y.Z-rc.N-debug.apk; rc → two-device test → promote same commit; line 70 "Candidates are debug-signed… no secrets"; release keystore deferred. workflows: ci.yml + security.yml only; no release workflow ever. Signing key references: NONE anywhere. VERSIONING.md three clocks; versionCode not a clock. v0.5.0 = app versionCode 6; v0.6.0 "the owner's cut". ops/JOURNAL.md:844 and RUNBOOK:950,980 call v0.5.0 "the CI-signed release" — CONTRADICTS RELEASING; no laptop-vs-CI decision note exists. .claude/VERSIONING.md tags vX.Y.Z/-rc.N; DEPLOYED.md generated (croft row v0.5.0). CHANGELOGS.md [Unreleased] rule.
- social module build.gradle.kts: com.android.application, applicationId ing.croft.social, versionCode 1 / 0.1.0, "DEV-ONLY app"; no buildTypes/signingConfig/release config; not in RELEASING/Makefile/CI (Makefile targets `app` only).

## PLANNED
Nothing names 7/14/21 processes or fault injection. X2 backlog line "A4/M2 return-backfill".

## SPEC SAYS
§6.5.1 (694) C-direct Verified, "carriage and durability fused into D-self … queue-and-retry". §6.10.4 (936) gossip best-effort; NeighborUp/Down/Received/Lagged. Dedup §6.6.2 (736) gossip dedups beneath MLS; §6.6.4 (758) content-hash dedup; 2354-2358 history order-tolerant, commits order-required; key retention under reordering = FS cost (1662, K7 1732). Hot-N §11.6 (2181) ~1500 "Load-bearing, unearned". Decision 26 (TU:107, T-6-12 778-796): dedup on outermost sealed bytes MUST precede MLS; croft receive_sealed opens MLS first (session.rs:823-845), "masked today by iroh-gossip's message-id dedup".

## PRACTICALS VS PROTOCOL
Testbed proved convergence + kill/restart at 2–16 on iroh 1.0.0 with a redb log, not croft's MLS stack. Catch-up gap is a gossip property (message-id dedup suppresses re-broadcast) → "outbox survives restart" needs a sync-on-connect/pull path croft lacks. Settle degraded past N≈8 → relevant to 14/21.

## GAPS
No multi-process harness, no headless gossip peer, no fault injector, no outbox; `social` has no release/signing/versioning path; no signing key anywhere; "CI-signed" vs "no CI" inconsistency; testbed frozen on a different iroh minor.

---

## Grounding sweep — M3 "pairing that asserts a persona" (2026-11-29, read-only)

## HAVE (croft)
- PairingBlob (ports/transport-iroh/src/pairing.rs:62-71) {card: DialCard, key_package, group_id}; BLOB_VERSION=2 (two-way host/joiner); base32 RFC4648 no-pad for QR alphanumeric (15-19); version byte + body + 4-byte blake3 checksum keyed croft/s2/pairing-blob/v1 (44-47, 282-287). NO persona/root assertion field; key package opaque. Pins: tests/pairing_pins.rs (round-trip, QR-safe, corruption refused, future version refused).
- FFI link.rs: pairing_code(key_package, group_id) (148-161); read_pairing_code (268-277).
- Android SocialScreen.kt PairingPanel (303-347): code as selectable text + "their code" field; comment 321-322 "a 569-character code is not something anyone should have to read aloud if a camera works." SocialSurface.kt pairWith (147-162): pairedPeer in memory only, no persisted binding. SocialActivity.kt 179-196: device key 32 random bytes in files/social/device.key — "not a persona … Real identity arrives with S3's DID↔persona binding." PairingJourneyTest.kt 36-151.
- identity.rs: CS MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519; Persona{provider, signer, cwk}; credential = BasicCredential(principal bytes) (59-64); lib.rs:452-454 joiner_lineage = asserted 32 bytes, NO chain to a root verified. session.rs:123-138 principal == device id, "S0 simplification".
- ADR-0003 Decision 5 (110-121): KeyCustody "a separate future port … designed with the recovery-anchor prototype"; recovery "extends the lineage forward rather than exporting live group state".
- Key storage pattern: android/app identity/IdentityStore.kt (17-23) EncryptedSharedPreferences + MasterKey AES256_GCM (security-crypto 1.1.0-alpha06). Direct Keystore/StrongBox: absent.
- m3-identity-proof plan SHIPPED v0.4.0 = atproto DID via OAuth (DPoP ES256) for the calling app's callability evaluation. Not an iroh key, not a persona root.
- BIP39 in croft: absent. Prior art: discovery spike bip39-recovery-roundtrip (beta/impl/experiments/drystone-reviews-and-experiments-log.md:151; 24-word + XSalsa20-Poly1305 via dryoc, experiment-grade).

## PLANNED
- TU item 42: KeyCustody around root export/import; archive = root + signed identity mappings; HIGH priority. Discovery plan "identity flows from the persona": NOT written.
- one-stream plan R6 (124-127): desktop shows a QR a phone scans; "largely UI work" (150).
- product-shell-adoption plan 789-791: "A QR or paste blob is enough for a dev app"; S3 = DID↔persona binding fact (E120), connect/TODO.md:40-48.
- alpha/thinking/multi-device.md §10.1 (165-202) DECIDED 2026-06-16: (a) independent device keys each with a credential signed by the lineage root (lineage_sig); optional (b) HD seed/mnemonic as lose-all-devices backup only.

## SPEC SAYS
- Root IS: "a root key pair standing for a single cryptographic lineage" (P2:65); one persona per rooting key pair (185, §5.2 258); §5.2 (246-268) principal = permission-holding entity identified by one key-lineage; client = one leaf/one sig key/one credential; "Open seam: the principal that anchors a multi-client lineage."
- Own CA §4.5.1 (194): principal signs each client's credential; "adding a device … the deliberate, high-trust act, for example scanning a code, that the principal then attests."
- P1 §2.0 (165-167) scanning "binds existing trust to a key"; §2.3 weight flat per lineage; thresholds count personae by lineage (P2:431 "more devices does not grant more rights").
- §6.6.5 (760-768) device-Group lineage-restricted admission at the credential-validation hook.
- §7.3.9 (1156-1170) recovery: backup to "an air-gapped QR or printed sheet, a file export, or a blind encrypted-blob-vault"; passphrase and/or quorum; rungs 1-6; ciphertext only; memory-hard KDF; MUST be portable; restores "exactly the lost principal's authority and never more."
- Left to implementation: root format, credential wire format, custody medium, archive format, KDF. IP:92 Ed25519 pinned; IP:94/139 openmls 0.8.1 bare-signature credential, final pin at wire-freeze; P2:2582 one ciphersuite + one credential type per run.

## PRACTICALS VS PROTOCOL
- Owner decisions 12, 13, 38, 41, 42 (TU:93,94,119,122,123) — root signs client credentials (signing over derivation); DID = locator, root = standing via did:webvh; "published record"; A11a/A11b split; protected archive = disaster-recovery floor; "identity flows from the persona".
- connect: did:webvh / persona / published record absent in code and docs; E161 = connect #10; TODO.md:40-48 expects croft S3 proposal (E120). did:webvh thesis: discovery/beta/cairn/cross-platform-identity-provenance.md:81-124; alpha/thinking/plc-identity-resilience.md:53-65.

## GAPS
1 no persona root anywhere (principal == device key) · 2 no signed client credential, no descent verified · 3 PairingBlob has no assertion field (v3) · 4 no camera/QR dep, no CAMERA permission · 5 no persisted "binding as human act" · 6 KeyCustody/archive/KDF/export-import: named only · 7 device-Group lineage admission unimplemented · 8 "identity flows from the persona" plan unwritten; did:webvh unbuilt in connect.

---

## Grounding sweep — M4 "two phones, no relay" (2026-11-29, read-only)

## HAVE
- TESTBED.md 39-42: Samsung SM-S947U1 standing phone, NO SIM, Wi-Fi only; Pixel 9 Pro borrowed per run, ONLY cellular. 44-52: re-sign-in step 0; never `adb install -r` over the released APK (clears data + iroh secret → unreachable). Claims + device queue (121-168; `[device: android x2]`, `[device: android=pixel]`). No iOS. 100-102: emulated offline labelled EMULATED; "real airplane mode stays owed".
- VERIFICATION.md four shapes (14, 43, 109, 179) + rule 255 "confirm the thing happened".
- S2 runbook (croft/ops/RUNBOOK-s2-two-device-sealed-chat.md): rungs 1-6 GREEN 2026-09-08/09 (installed; distinct identities; MLS epoch 0; two-code pairing 0→1; sealed both ways; force-stop both + relaunch, far device still opens); rung 7 departure/token return not built. 54-58/321-324: one Wi-Fi, RelayMode::Disabled, no discovery, no relay by construction. 276-278: SWARM DOES NOT SURVIVE RESTART — pairing code must be re-exchanged.
- Call runbook: 52-54 "client is foreground-only by design; staying reachable while suspended needs a foreground service and push-to-wake". §17 998-1024 backgrounded Pixel ~45 min → endpoint shut down, screen "NOT camped on relay; calls cannot reach this device". Pixel on LTE 1029-1067: ~65 s to camp; both directions `relayed` first then HOLEPUNCHED DIRECT across carrier NAT within ~5 s; a stay-relayed call never observed. Flap 1073-1124: Pixel Wi-Fi 6 reconnects/107 min, LTE 16/80 min, Samsung 0; iroh Android netwatch route monitor is a no-op (1105-1115). Flap RUN 1126-1213: Pixel 7/31 min, Samsung 1 connection 34.6 min; a phone call backgrounded the app → endpoint shut down; E128 (1192-1197) no tracing subscriber on Android → tracing-subscriber into __android_log_write; E113 refresh dead after 5 days idle.
- Code: MainActivity onStop→onBackground; MainViewModel 315-333 "Android tears down background sockets … shut down cleanly on background"; CallPeer.stop → ep.shutdown. Manifests: INTERNET only; NO <service>. ffi endpoint.rs/call.rs discovery_n0 bool (n0 DNS only); transport-iroh MemoryLookup; NO mDNS crate anywhere. transport.rs 329-335 empty-swarm send reports success.

## PLANNED
- croft/TODO.md 25-31 foreground service + push-to-wake "a later phase" [device: android x2]; 37-52 flap, E128 first; 110-126 E113 WorkManager — SUPERSEDED by plans/2026-09-28-plan-session-state.md 215-222 "Why no WorkManager refresh" (battery cost + background surface for no survival); D3 (c) decided 2026-10-26; 401-402 foreground service / push out of scope ("stop and ask"). CLAUDE.md 99-100 "foreground the callee before every dial until a foreground service exists". No row for mDNS/NSD, Bluetooth, hotspot, Doze, battery exclusion. JOURNAL 907-923: hotspot run taken off the plan.

## SPEC SAYS
- §6.11.2 (958-968) Mode 2 = mDNS discovery (§6.9.2), direct QUIC on LAN, D-peer; §6.9.2 (904) `iroh-mdns-address-lookup` [confirm republish on interface change]. CROFT HAS NONE OF THIS.
- §6.5.1 (696) same network, no internet, first-class; carriage + durability fused into D-self queue-and-retry.
- §6.10.4 (938-940) gossip offers nothing to an absent node. Three-state send = TU T-6-7 (102), check 1237.
- §6.7 (782-798): backgrounded mobile OS forbids a live connection, only a push can wake; wake is a conditional accommodation, P-none poll "always suffices"; NO dial-home cadence number anywhere. TU:277-278: §6.7 `Verified` is UNEARNED (no EVIDENCE-MAP row, no push path).
- §11.6 (2148-2180) liveness window 14-90 days per band; hours absent = phase-1 "absent but seated". §11.5 (2134) forced periodic healing = felt battery cost.
- P1 §2.4 (476-478) bare node MUST; no-helper path MUST stay exercised.

## PRACTICALS VS PROTOCOL (platform facts in tree)
- croft/docs/PLATFORM-POSTURE.md 67-73: foreground services + WorkManager workable; Doze, app-standby, OEM killers throttle with per-OEM variance; Keystore; FCM as wake path. 86-96 push dependency = unresolved owner values question; push-as-hint first. 11-32 promise "best effort, stated plainly — and not forever".
- alpha/thinking/app/platforms/android.md stub (6-16). Transcripts: FCM high-priority breaks Doze; WorkManager/BGTaskScheduler.
- ABSENT in tree: App Standby buckets, foregroundServiceType, REQUEST_IGNORE_BATTERY_OPTIMIZATIONS, dontkillmyapp, WorkManager 15-min minimum, Wi-Fi Aware, Wi-Fi Direct, NsdManager, Bluetooth.

## GAPS
1 nothing receives while killed/backgrounded (endpoint shuts down on onStop; no service/WorkManager/push); "arrives on return" = D-peer catch-up on relaunch, but the swarm does not survive restart and there is no mDNS to rediscover → persisted addresses or discovery required. 2 no send-state surface for swarm-empty/no-path in the social app. 3 **"direct path fails on cellular" CONTRADICTS measurement**: LTE↔Wi-Fi holepunched direct both ways; stay-relayed/no-path never observed — the M4 cellular leg must be reframed as measuring when direct fails, not assuming it. 4 real airplane mode + soak owed; longest rest measured 34.6 min; E128 unbuilt. 5 no Doze/standby/One UI killer data; only the flap asymmetry. 6 runs obey VERIFICATION 1-4, TESTBED step 0, no reinstall; cellular leg = Pixel borrow.

---

## Grounding sweep — rungs B+3..B+8, groups and governance (2026-11-29, read-only)

## HAVE
- B+3: admission.rs:301 authorize_invite_enactment refuses CONTESTED invitee; evaluate_admission (179) finality gate first then standing. charter.rs:28-38 defaults add=1, remove=2, resolution=2, readmission=1. keylayer-openmls lib.rs: create_group 176 (single-member only, no re-plant), key_package_bytes 199, deposit_key_package 212, join_from_welcome 240, group_info_with_tree 292, return_via_external_commit 313 (external commit + external-PSK), enact_departure 356 ("NOT yet slip-gated" 349), add_with_welcome 512. Welcome carriage no meer: pairing blob carries dial card + KeyPackage; Welcome broadcast over gossip topic (link.rs:191-193; frame.rs:42-43), group record alongside (200-205). `Vouch` is an assertion type (model.rs:218-219; update.rs:383-407) but NOT an admission input; "vouchers" in admission.rs:95 = HeadAck freshness corroborators. loopback_e2e.rs:61 both admission paths, two personae only; :226 stranger's commit stages but never seats.
- B+4: croft-chat tests steady_state_anti_entropy / partitioned_anti_entropy (RBSR RUN-12, 2 sessions) / heal.rs (held-back fact heals, G2) / completeness_ahead; X2 fault injection scripts/x2-fault-injection.sh (2 processes, SIGKILL B, A sends, B rejoins — catch-up first refuted via gossip dedup, fixed with nonce backfill, EXPERIMENT-BACKLOG:71). Multi-node: drystone-convergence stage2.rs:80 3 nodes; croft-chat RUN.md:115-141 two- and FOUR-process real gossip convergence; iroh_convergence.rs 2 nodes. No 7-node, no 3-of-7.
- B+6: mutual expulsion detected update.rs:786-800; ForkStatus{Clean,ForkedFrom,Contested} model.rs:1070-1091; MembershipView::Contested 1148; RaceDisposition 1026-1040 (Contested vs BenignReconcile); Resolution fact 64-byte ordered pair, quorum-gated, closes named pair only (1180-1216). Tests: fold_pins 280/333/382; removal_kind 145/178/243; admission_pins 171/197; croft-chat contested_projection 175-418, mutual_expulsion 62, competing_quorums, benign_concurrent_removes, under_determination. Governance harness: drystone-convergence stage4.rs ceilings G/H/I/K (36-356).
- B+7: RemovalKind wire discriminant update.rs:190-223 (departure = voluntary/liveness/dormancy; ban = quorum ceiling); self-authored ban refused 261-262; readmission clears ceiling 698-701.

## PLANNED (not built)
- Fork projected as two followable lineages + local follow policy: ABSENT in croft (TU:1238 check). Re-plant arities: absent (TU:1232 spec-ahead; measured in replant-continuity, mls-replant). Liveness/dormancy→cold: ABSENT (comments only).
- GroupInfo served by peers: alpha/plans/2026-08-14-1-plan-readmission-and-groupinfo.md "planned, not started"; superseded in shape by DOSSIER Part 3.5 (owner 2026-08-16, 493-512): "there is no server… every member holds live group state and can export a GroupInfo… the serving decision is a policy every peer applies"; S22 measured 10 members. E105 to be retired (plan 44, 94); CISS "no GroupInfo channel" (TU:1241). Dossier §4.1 541-560 Croft default positions, "Nothing in this section is decided."
- Stage 3 adversarial scheduler / equivocation: RESULTS.md:232-236 not implemented. Backlog L3 fork/merge Sketched (267); croft-group L5 real-iroh adapter Sketched (269); Track 2 3-replica reconnect-after-partition Specified (392); fork-variant A/B owner decisions not taken (456, 488).

## SPEC SAYS
- §10.2.2 A1–A8 (1792-1842): A1 KeyPackage+Welcome; A2 GroupInfo+tree "through the charter's door"; A5 proposal gate; A7 refused joiner forks alone; A8 admission fact. No meer-free Welcome carriage mechanism beyond "safe in untrusted storage"; QR only as personhood-binding example (398, 418, 574).
- §6.6.3 D-peer (740-754) invariants (self-verifying; dataplane only never governance; current membership only) — owner decision 22 retags to `Measured report-only`.
- §7.3.2 (1054-1070) CONTESTED at equal standing; Resolution default 2. §7.3.5 ceiling (1096-1110). §7.3.8 finality gate (1142-1154).
- §7.6 (1277-1312) "fork and not a verdict"; §7.6.1 two escalation shapes; §7.6.2 one primitive three arities; §7.6.4 (1321-1343) ban = fork from one side, kind discriminant `Measured` E117 P4; §7.6.5 (1357) standing preferences MAY; §7.6.6 (1361-1373) voters/bystanders/subject; §7.6.8 both-is-permanent.
- §11.6 (2148-2200): cold = three artifacts; phase 1 seated catch-up vs phase 2 evicted re-entry (token + served GroupInfo+tree + external commit + DAG backfill); bands 250–1k 90/45d … 7–10k 30/14d (2189-2194). **2160: "no-meer phase-1 catch-up additionally requires some member to retain and serve the commit stream, a mechanism no experiment has exercised."** §11.7 doors A/B/C (2237-2243).
- Appendix E 2972-2994: E5–E10. Follow-policy examples SoD:118 follow(wife), 145, 175.

## PRACTICALS VS PROTOCOL
- FANOUT-M1.md:62-80 verbatim: "3. FLAG (reported prominently, per the FALSIFY clause): the connect-time resync path is super-linear, and full-settle degrades past N ≈ 8." Table 45-48: pending==0 reached 2/8 at N=8, 0/16 at N=16; fingerprints match at all N. Diagnosis 65-80: creator resync_sent ≈ O(N²) = NeighborUp × retained log in star bootstrap; "concrete evidence for why RBSR matters: a diff-only range reconciliation would replace the O(N²) hub re-flood and is the mechanism that would let full-settle scale past N ≈ 8." Loopback, star topology (90-94). RUN-09 built steady-state repair (Modeled).

## GAPS
No >2-node partition-and-heal test; no 4|3; no 7-member run. Croft holds CONTESTED, never projects a fork or lineage choice; no follow policy code. No liveness/dormancy/cold code; §11.6 commit-stream retention for no-meer phase-1 unexercised. No peer GroupInfo serving in croft (group_info_with_tree exists; no door/standing check at serve). Re-plant absent; departure not slip-gated. Owner decisions 22, 29, 33, 34, 35, 44 bear (TU:103,110,114,115,116,125).

---

## Grounding sweep — harness + maintainability conventions (2026-11-29, read-only)

## HAVE
- House scenario-matrix pattern: croft-stack/docs/ENFORCEMENT-SCENARIOS.md:1-19 rows `| Scenario | Outcome MUST ADMIT/REFUSE/DEGRADE | Reason/observable | PIN:<file>.rs::<fn> |`; walker tests/enforcement_matrix.bats:16-62 (doc exists + all outcome classes; every PIN resolves; no GAP rows; every emitted refusal reason has a row; BPINs resolve). Client half croft/docs/ENFORCEMENT-SCENARIOS.md:10-20 + EnforcementMatrixTest.kt (PIN:/RUST: pins; `DEVICE-VERIFIED <date>` with runbook §). .claude/ENFORCEMENT.md:9-32; audit check 17.
- Verdict/rung: 08-experiment-methodology.md:21-53 Rung A/B/C; "A bare CONFIRMED is not acceptable" (53); Rung-B results generate Rung-A follow-ups (61). SPEC-DIVERGENCE-REGISTER.md:14-36 stand-in kinds proxy-measurement / declared-stand-in / test-scaffold / absent; ~25 rows. meer-queue TEST-LOG.md S-numbered, resolved-versions block, "Registered stand-ins in force", `S2 MEASURED (real-lib): …` lines.
- Harness prior art: experiment-suite.md:29-41 layout + INV→experiment map (373-385); behavior-scale-methodology.md:113-139 scenario library (deterministic, "timestamps as offsets resolved at replay", seat-level observable assertions, "no new mutation without a scenario touching it", scenarios double as UX repro cases Export/Import; tolerances per assertion referencing a divergence ledger; agent-readable report); design-philosophy.md:352-357 CLI "cheapest test harness"; 448-458 "test and snapshot harnesses are part of the first walking skeleton's definition of done". TEST-PLAN.md sequencing by what unblocks. drystone-convergence seeded sim (README:57), PROPTEST_CASES, SmallRng::seed_from_u64, proptest-regressions committed. keylayer fold_harness (MemStore).
- Deterministic time/RNG: CISS/src/clock.rs SimClock (ported from item-storage-protocol clock.ts), meer-queue S5. croft core: time as parameter (call-core camp.rs plan(.., now_ms)); clippy.toml disallowed SystemTime::now/Instant::now; CI core-purity (ci.yml:34-66, also wasm32 + no-default-features). Seeded RNG patterns: ap-ambassador fixtures.rs ChaCha20 from blake3(seed_id); lineage-core rng.rs. proptest in fold_pins, fold_derived, tests_stage7 (+ regressions committed).
- Maintainability in croft: VERSIONING.md three clocks; tables.rs u8 version || payload; META comparator_version (absent = v1); fold_derived.rs rebuild/needs_rebuild/stamp (910-983) + tests 2431/2479 ("byte-identical derived state, arrival order erased"); wire.rs loud refusal of unknown version; WIRE-REGISTER.md; MUTATION.md recipes (social-tree-core, call-core); ffi/tests/tracing_pins.rs (crossing DEBUG never WARN; every refusal WARNs); Makefile gate (cargo test --workspace, gen-kotlin-bindings, gradlew testDebugUnitTest); CI jobs gate/core-purity/ports-and-ffi/shell-apple; make logcat/crash; bin/croft-arc (Callee/Caller, --state-dir --relay --label --hold --wait --device; exit 0/2/1); tests/live_arc.rs #[ignore] `:live`. One data fixture: conformance-vectors/signing.json (emitted by discovery).

## PLANNED
- FFI tracing → logcat: ffi/Cargo.toml:53-57 "belongs to S1", not done. Register rows meer-spike-clock/-namespace/-drain-auth "code lands Phase 3/4".

## CONVENTIONS THAT BIND
- VERIFICATION.md four shapes + rule (253-267); audit checks 23/37 enforce shape 2.
- PATTERN.md:59-102 make it checkable, RED-first on harvested fixtures, confirm the harness REPORTS it (check 36); "a rule with no check decays into prose".
- TRACKING.md:120-123 plan path, no ordinal; 183-188 Status line, Review Log, Problem/Approach/Reasoning floor; readiness axis.
- CHANGELOGS.md:94-127 [Unreleased] entry on the branch for anything a consumer runs; shape `- **<context>:** … (<plan>)`.
- VERSIONING.md DEPLOYED.md generated by bin/deployed-versions.sh (check 18); device-queue.sh --write/--check/--have (check 46).
- ENFORCEMENT.md:49-52 new refusal reason lands with its row and pin in the same change.

## GAPS (absent)
No declarative scenario FILE format anywhere (scenarios are Rust test fns / TS code; data files only signing.json vectors and run manifests). No Clock trait in croft core/ports; ports read SystemTime::now directly (call-session steps.rs:155, call-transport-iroh endpoint.rs:103, transport-iroh testing.rs:107). No tokio start_paused/time::advance, no turmoil/madsim/loom. No diagnostics export/state-dump in croft-arc or FFI; no integrity-replay CLI (in-test rebuild only, fold_derived.rs:2019). No migration test beyond comparator rebuild; no fixture harvested from a phone store; no insta snapshots. make gate runs no mutants, no live arc, no multi-process harness; no fault-injection layer. Plan Status vocabulary unnormalized.

---

