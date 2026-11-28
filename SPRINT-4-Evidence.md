# Sprint 4 — Connectivity, screenshots and acceptance evidence

[Back to Sprint 4](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4) · [Micro-optimizations](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Micro-optimizations)

## Evidence scope and provenance

This page indexes existing team records, including the November 27 signed-release logs and screenshots committed in [66b1953](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/commit/66b1953b60bc5c184a2ab35633138f1c7e2e3a00). This documentation update performed no app tests or deployment. Firebase availability is supported by the ready-to-test notification supplied by the team.

| Contributor / record | Device and backend | What is demonstrated |
|---|---|---|
| Juan Pablo: inventory, reviews and BQ13 | Samsung SM-S948U1, Android 17/API 37; profile build; Render + Neon. Separate AVD API 36 checks. | Eight inventory-event cases; review draft/pending restoration, effective single delivery, account isolation, BQ13 synthetic windows and offline report reopening |
| Natalia: alternative meals and BQ10 | Samsung SM-A336M, Android 16/API 36; Render + Neon | Student/analyst destinations, matching-cache hit/miss, reconnection, persisted filters and role presentation |
| Natalia: supplemental repository checks | Profile build, disposable real Room/DataStore, injected clock/fake API, physical device | 42/42 assertions: TTL boundaries, failure fallback, exact keys, account/session isolation, cancellation, 20-entry bounds, 403 deletion and exported v11→v12 migration |
| Daniel: sync and BQ1 | API 37 emulator and disposable local PostgreSQL/backend; assisted SM-S948U1 phone runs against Render by Juan Pablo | Crash import, original-account ownership, lost acknowledgement, double retry, report fixtures and pending review replay |
| S4-14 signed 0.5.0 walkthrough | Juan Pablo; SM-S948U1, Android 17; November 27, 23:01–23:25 Bogotá; Render + Neon | Matching signing certificates, prepared 0.4.0 fixture upgraded in place, offline work retained/delivered, inherited flows, review replay, alternatives cache/network sequence and role checks |
| Profiling owners | JP and Natalia on their physical phones; Daniel on the same emulator/host for both variants | Only the comparable before/after workloads documented on the measurements page |

The older contributor experiments used different debug/profile APKs and retain that provenance. S4-14 adds a separate common signed 0.5.0 walkthrough on Juan Pablo's phone. Its coverage and remaining owner acceptance fields are listed below; performance values still come from the original paired profiling builds.

Source reports: [Juan Pablo](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_JUAN_PABLO.md) · [Natalia, including supplemental section 9](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_NATALIA.md) · [Daniel, including assisted phone and pending-review replay](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_DANIEL.md).

## Selected actual application screenshots

These are the retained in-app captures already committed by the team. They show application behavior, not profiling results.

### Natalia — alternative meals and BQ10 supply gaps

| Compatible alternatives | Supply-gap report |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-07-bq10/A09-sushi-cards-bowls.png?raw=true" width="280" alt="S4-07 positive compatible alternative meal cards"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-07-bq10/B02-centro-full-report.jpg?raw=true" width="280" alt="S4-07 BQ10 synthetic Centro report"> |
| A09: Uniandes, 90 min, COP 40,000, SUSHI requested, no diet. Four compatible substitutes were observed; detail navigation and API cross-check match. Run by Juan Pablo on SM-S948U1 on November 26. | Synthetic categorized-search report. Historical demand stays fixed; current supply can change by response asOf time. See B02 and the dated query in Natalia's report. |

### Daniel — synchronization center and BQ1

| Synchronization center | Performance-health report |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-10-phone/analyst-sync.png?raw=true" width="280" alt="S4-10 synchronization center on a physical phone"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-10-phone/bq1-demo-1.png?raw=true" width="280" alt="S4-10 BQ1 performance-health demo fixtures on a physical phone"> |
| Assisted phone evidence collected by Juan Pablo. Account-owned pending/failed work and safe actions are detailed in Daniel section 5.1. | Demo thresholds and confidence labels compared with backend fixtures. Injected crashes are identified; screenshots do not establish production crash statistics. |

Juan Pablo's ReviewMealScreen and PartnerHealthScreen also have the earlier emulator E1–E15 and six phone-scenario records in the [owner report](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_JUAN_PABLO.md#5-physical-device-evidence). The reviewer's assisted captures are linked in [issue #42](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/42); S4-14 adds the committed review and BQ13 captures in the signed-release sequence below.

## Signed 0.5.0 physical-device walkthrough

[Release record, §4.1–4.2](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/SPRINT4_RELEASE.md) · [Complete steps and captures](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release). All rows below refer to Juan Pablo's SM-S948U1 / Android 17, November 27, Bogotá time. **Executed** means the specific recorded scenario; each owner's formal acceptance remains separately tracked.

| Area | Recorded signed-release result | Scope / limit |
|---|---|---|
| Signature and installation | Final APK SHA-256 `0337fb3b1b5b5213506c860069be884b099182d3ef89c10ec8b1515f243243d0`; both releases share certificate SHA-256 `1e1a1c28e65a44b2cda258571034c83439fc388e6e78608aeb5d8474526d12ed`. `adb install -r` Success; code 4→5 with unchanged firstInstallTime. | Signature verified by apksigner v2. Exact APK build source SHA remains Pending; 66b1953 is the evidence commit. |
| v9→v12 storage/session | Opens offline while signed in; Uniandes/60 min/COP 40,000 context, one inventory draft, previous Sent and pending work retained. Crash log empty. | The November 19 installation was removed accidentally. Test used the exact distributed 0.4.0 APK reinstalled at 23:01 and a fresh schema-9 fixture. Room v12 is validated indirectly by successful opening/use, without a release PRAGMA dump. |
| Reconnect and inventory | Waiting work drains to zero. BQ6 eventsReceived 645→648, unchanged after 60 sec; restored draft submitted online produces one inventory item. | Controlled fixture validates retention/replay, rather than the removed installation's original history. |
| Authentication and authorization | Student login on 0.4.0, continued requests after the 15-minute token TTL on 0.5.0; logout, analyst login and return to student. Student has no analytics entry; BQ6/BQ1/BQ13 API requests return 403. | Refresh inferred across the token lifetime; dedicated arbitrary refresh-failure/expiry cases not added. |
| Inventory / recipes | One inventory item from restored draft; six recipes and missing-ingredient explanations. | Functional smoke, not new profiling. |
| Restaurants and comparison | Three vegetarian matches; The Garden detail; WALK ranked first at 19 min / COP 14,500. Offline Choose queues the selection, reconnect reaches Sent and Home shows Walk plan. | Positive late-night availability depends on the temporary opening-hours fixture below. |
| Reviews / BQ13 | Offline review → queued → force-stop/reopen → delivered. Summary 6→7 (seven distinct reviewers), stable after 45 sec. Nov 21–27 BQ13: Green Bowl five reviews, mean 4.00; four other review cells suppressed; API cross-check recorded. | Feedback is team/test content; no new adoption or causal-correlation claim. |
| Alternatives / network sequence | Online SUSHI FOUND at 23:20:32 → airplane mode → BOWLS cache miss → SUSHI matching historical result → reconnect Refresh at 23:21:24, without crash. BQ10 screenshot committed. | These flows were observed by Juan Pablo. Natalia's formal final feature/BQ10 acceptance row is still Pending. |
| Synchronization / BQ1 | Pending/Sent and zero-waiting behavior observed during upgrade, review and selection delivery; student API role rejection checked. | Daniel's formal final sync/BQ1 acceptance row remains Pending. Earlier BQ1 report/crash fixtures are separate evidence. |
| BQ6 / BQ9 | Analyst report screens opened; synthetic labels retained. | Dated team/test report views, not student pilot data. |

**Temporary catalogue fixture:** an authorized additional Friday 22:00→04:00 opening period was applied to five active restaurants for late-night testing; existing periods were retained. [Prior opening-hours snapshot](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/restaurants-opening-hours-before-2026-11-27.json). The source record leaves restoration time Pending. Availability-dependent screenshots reflect this fixture; menus/prices were not changed by it.

### Signed-release screenshot sequence

The following captures are committed evidence from the walkthrough. They are app screenshots, separate from profiler artifacts.

| Upgrade retains offline session | Upgrade retains pending work |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/05-050-home-offline.png?raw=true" width="260" alt="Upgrade retains offline session"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/06-050-sync-offline.png?raw=true" width="260" alt="Upgrade retains pending work"> |
| Offline home after the in-place update; retained session and context. | Pending work visible locally after updating. |

| Retained inventory draft | Offline structured review |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/09-050-inventory-draft.png?raw=true" width="260" alt="Retained inventory draft"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/23-review-queued.png?raw=true" width="260" alt="Offline structured review"> |
| Draft prepared on 0.4.0 restored on 0.5.0. | Review admitted locally before reconnection. |

| Review delivered | Offline WALK selection |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/25-sync-review-sent.png?raw=true" width="260" alt="Review delivered"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/28-sync-selection-pending.png?raw=true" width="260" alt="Offline WALK selection"> |
| Review reaches Sent after reconnect; summary checked separately. | Selection is pending until connection returns. |

| Alternative cache miss | Alternative cache hit |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/36-alternatives-offline-miss.png?raw=true" width="260" alt="Alternative cache miss"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/37-alternatives-offline-hit.png?raw=true" width="260" alt="Alternative cache hit"> |
| BOWLS query has no matching offline snapshot. | Returning to SUSHI restores its matching historical snapshot. |

| BQ13 on the signed release | BQ10 on the signed release |
|---|---|
| <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/43-bq13.png?raw=true" width="260" alt="BQ13 on the signed release"> | <img src="https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/evidence/sprint4/s4-14-release/46-bq10.png?raw=true" width="260" alt="BQ10 on the signed release"> |
| Analyst report and protected small-sample results. | Retained analyst report capture; formal Natalia acceptance row remains Pending. |

## Backend calculation and integration evidence

| BQ / feature | Recorded validation | Data provenance and limit |
|---|---|---|
| BQ13 / reviews | Migration applied on Neon; Render verification records 20 cases, including 201 initial submission, 200 replay with same receipt, conflict codes, five concurrent sends giving one creation/four replays, USER 403 and synthetic A/B reports. | Seed window A selection association ρ=0.8944 is expected synthetic behavior. Its review association initially has insufficient visible restaurants; later API-created demo reviews can change this. |
| BQ10 / alternatives | All 12 migrations applied; PostgreSQL integration checks and seven business-logic tests passed per owner record; 39 synthetic search events. Positive deployed alternatives subsequently demonstrated in A09–A10. | Real categorized demand snapshot has NO_OBSERVATIONS. Unknown mapped supply is not zero. Backend's earlier positive-result pending note is superseded by the later device/API cross-check. |
| BQ1 | Corrected verification script: 55/55 checks on disposable local PostgreSQL and again on Render + Neon, per owner record. Includes threshold boundaries, deduplication, validation and access. | Verification creates real-flagged test rows. Rate is monitored JVM crash coverage; injected sessions and synthetic inclusion remain explicit. |

Source records: [BQ13 sections 7.1–7.2](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/1910b13522dbe2b16d8b6adbcd5954c57fc3892b/docs/SPRINT4_BQ13_REVIEWS.md) · [BQ10 section 7 and committed evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/1910b13522dbe2b16d8b6adbcd5954c57fc3892b/docs/SPRINT4_BQ10.md) · [BQ1 section 7](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/1910b13522dbe2b16d8b6adbcd5954c57fc3892b/docs/SPRINT4_BQ1.md).

## Repository and log entry points

- [Inventory usage and inherited scope evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_SCOPE.md#33-device-evidence)
- [BQ10 controlled 42-assertion log](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-07-bq10/controlled/repository-check.log)
- [Room-cache profiler and 16-assertion correctness evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-08-room-cache)
- [Synchronization/BQ1 emulator evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-10-emulator)
- [Assisted phone steps and captures](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-10-phone)
- [Dated value-proposition report snapshots](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-12-value)

## All-feature connectivity and failure matrix

Status notation: **D** = a scenario demonstrated in cited device/emulator/controlled evidence; **P** = partial or a related scenario only; **S** = behavior described by source/design or earlier sprint report, not newly executed here; **N/A** = not a meaningful operation for that feature. D identifies the cited evidence, which can be a controlled, emulator or device check. The signed-release table above identifies which scenarios were additionally exercised with 0.5.0. For report rows, offline data is historical even within TTL; no cache is silently replaced with a different query. For every row, 401/session expiry and account change must not allow old-account results to become current; 403 is an authorization response, not an offline fallback. A server 403 cannot be learned while disconnected.

| Feature | Offline with local data | Offline without local data | Interruption / 5xx | Reconnect | Restart | Account change | 403 | Evidence |
|---|---|---|---|---|---|---|---|---|
| Authentication / profile | S: existing scoped session/profile; no offline new authentication claim | S: network required for new sign-in | S: generation guard and arbitrary transient failures; signed-run continued requests across token TTL support refresh inference | D: signed-run student/analyst sign-in | D: signed-upgrade offline session retained | D: signed-run student→analyst→student | D: signed-run API BQ6/BQ1/BQ13 returns 403 for student; UI analytics entry absent | Scope §2; Natalia §4 D01, §9.2 |
| Inventory / expiry | D: synchronized snapshot and offline usage admission | D: not synced vs empty inventory distinguished | S: drafts / unknown mutation outcome reconciled, no blind replay; dedicated latest mutation interruption missing | D: pending usage delivered | D: usage persists after reopen | D: event sent only as original account | N/A: no analyst-only report; permission error not tested | Scope §3.3; Sprint 3 inventory; Natalia §9.2 |
| Recipes | S: evaluate local catalog and inventory | S: explicit missing-data state | S: keep stored catalog if refresh fails; cancel obsolete evaluation | P: latest filters/refresh observed; reconnect not independently tested | S: persisted catalog/filters | S: scoped inventory and filters | N/A: no analyst-only report | Sprint 3 BQ3; JP micro-opt; Natalia §9.2 |
| Restaurant search | D: exact stale context fallback | D: different context offline miss; empty distinct | D: controlled stale/offline fallback and corrupt JSON; S: HTTP 5xx behavior | P: manual online recovery; force-refresh checks | S: Room persistence | D: controlled search isolation; manual partial | S: non-401 HTTP failures handled; no direct role-specific test | Natalia S4-08 R01–R08 |
| Restaurant detail | D: controlled exact cached/stale result | D: controlled missing/corrupt detail failure | D: controlled offline and corrupt recovery; S: HTTP 5xx behavior | D: simulated recovery and force refresh | S: persisted detail cache | D: controlled account and old-session isolation | S: normal authenticated endpoint; no direct role test | Natalia S4-08 R01–R08; JP A09–A10 positive detail |
| Cook / Walk / Order / history | D: emulator OFFLINE_HISTORY is historical, not selectable as current | S: explicit retry | D: emulator timeout/cancellation; no claim of server 5xx test | P: explicit recalculation observed on emulator | S: stored previous comparison | S: account-scoped history | N/A: no analyst-only report | Daniel §5; Sprint 3 decision; Natalia §9.2 |
| BQ8 impression/selection | D: durable outbox plus signed-run offline WALK selection | S: admitted event stored first, no cache required | D: shared lost-ack/retry evidence; P: BQ8-specific case not isolated | D: shared drain and signed-run selection reaches Sent | D: shared outbox process recovery | D: shared account isolation | N/A: event write not analyst report; BQ8 analytics authorization not re-tested | Scope §2; Daniel §5/5.1; value proposition |
| BQ6 feature adoption | S: exact month cache and dated result | S: explicit no saved report | S: retain exact report on failure | P: month navigation observed, dedicated reconnect not re-tested | S: Room/filter persistence | S: scoped report | D: signed-run student API 403; S: mobile 403 display not exercised | Sprint 3 delivery; Scope §3.3; Natalia §9.2 |
| BQ9 zone demand | S: same range/zone cache | S: no unrelated cached result | S: stale fallback and obsolete-request guard | P: query changes observed; dedicated reconnect not re-tested | S: filters/cache persisted | S: account scope | S: existing 403 handling; live latest UI not established | Sprint 3 delivery; Natalia §9.2 |
| Structured review drafts/submission | D: restore draft, queue complete review | D: no cached summary; local review can be drafted | D: durable pending state, 409 rejection; D: shared lost-ack infrastructure, not review-specific 5xx | D: one delivered review and refreshed summary | D: force-stop and reopen draft/pending | D: no delivery using other token | S: permanent 4xx visible; no direct mobile 403 review test | JP §4 E3–E11, §5 |
| Review summary | D: offline cached/draft behavior; P: dedicated stale timestamp not separately reproduced | D: no saved reviews message | S: preserve cached result; invalidate after own delivery | D: summary updates after submission | S: Room persistence | S: cleanup | S: authenticated read; not analyst-only | JP §4 E3/E8, §5 |
| BQ13 partner health | D: saved report and filters | S: explicit unavailable state | S: retain matching cache, report cancellation | P: online and offline queries tested, separate 5xx/reconnect not established | D: force-stop/reopen | S: account cleanup | S: backend restriction and cache invalidation; mobile 403 not executed | JP §4 E12–E15, §5 |
| Alternative meals | D: canonical exact snapshot marked historical | D: category, budget, time, noncanonical and absent-campus misses | D: controlled 503 + cancellation; partial physical interrupted refresh | D: A06 and controlled refresh | P: navigation persistence, not independent process death | D: controlled account isolation | S: repository handles 403; no live alternative 403 test | Natalia §5 A01–A10, §9.1–9.2 |
| BQ10 supply gaps | D: exact historical result with saved time | D: zone/date/dataset misses | D: controlled 503/IOException, session cancellation; P: live response ordering not instrumented | D: B08 and controlled reconnect | D: app reopen from recents, not OS process-death instrumentation | D: UI role switch and controlled storage cleanup | D: simulated mobile repository 403 deletes report rows; backend USER 403 verified; live UI not exercised | Natalia §4, §9; backend BQ10 |
| Synchronization center | D: pending/failed states visible locally | D: local empty/zero waiting state | D: lost ack, double retry, expired/failed fixtures | D: one effective delivery | D: pending work retained, emulator and phone | D: events kept with original account | S: worker handles endpoint-specific permanent/retryable status; no center-only 403 | Daniel §5/5.1 |
| Session/crash/comparison telemetry | D: durable marker and pending events | N/A: admission creates local record | D: injected crash, timeout, cancel; force-stop not counted as crash | D: marker import and effective delivery | D: crash/reopen, account-owned marker | D: marker never attributed to later account | S: authenticated event endpoints; analyst restriction is report-specific | Daniel §3, §5/5.1 |
| BQ1 performance report | D: exact saved report | D: other range without copy (emulator) | S: matching cache fallback and cancellation; no separate physical 5xx timing | P: online and cached report exercised | S: Room/filter persistence | D: USER no entry (emulator); S: scoped cleanup | D: emulator 403 clears saved copies; backend USER 403 | Daniel §5 and §5.1 |

Report-specific TTLs and exact keys are described in owner reports. This matrix combines original evidence and the explicitly identified S4-14 results; the wiki update did not execute the tests. The signed walkthrough covers the listed critical inherited/new flows. Unexecuted combinations retain their S/P status and are not implied passes.

## Integrated release acceptance and distribution

| Acceptance item | Current evidence / status |
|---|---|
| Final APK and signing identity | **Recorded:** 0.5.0/code 5 hash and certificate above; certificate matches distributed 0.4.0. |
| Signed in-place upgrade | **Executed:** prepared 0.4.0/schema-9 state → 0.5.0/schema-12, with retained session/draft/events and delivery; fixture and indirect schema-validation limits above. |
| Common signed-APK walkthrough | **Executed for the named flows:** Juan Pablo's physical-device record. Formal Natalia feature/BQ10 and Daniel sync/BQ1 rows are still Pending. |
| Firebase availability | **Confirmed by team-provided notification:** “CampusMeal 0.5.0 (5) for Android is ready to test”, package `com.campusmeal.android`. Release notes list the three new feature/BQ families, three micro-optimizations and sync/banner fixes. |
| APK source provenance | **Pending:** Natalia's exact build `git rev-parse HEAD`. Evidence commit 66b1953 does not identify the APK's build commit. |
| Integrated profiling correctness harnesses | **Pending:** OutboxBurstActivity, RestaurantCacheCheckActivity and Bq10CheckActivity rows in §4.3. Earlier paired measurements remain valid within their documented scope. |
| Backend deployment identity | **Pending:** exact Render deployed SHA; documented health, migrations and endpoint checks are separate evidence. |
| Catalogue fixture cleanup | **Pending record:** opening-hours restoration time. |
| Evaluator delivery | **Pending record:** exact recipients/invitations and independent evaluator download/install confirmation. Ready-to-test availability does not establish individual installation. |

Natalia holds the distributed signing key; Daniel coordinates release and Juan Pablo reviews. [S4-14 / #51](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/51) remains open. [Current pinned release record](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/SPRINT4_RELEASE.md). The source still has a draft header and blank acceptance fields; the completed rows are transcribed above without promoting the remaining fields to passes.

## Team submission responsibilities

The course also requires real-device operation, official evaluator access, ethics video, peer evaluation and repository collaboration. The team has linked the [ethics video](https://youtu.be/CY06xh7cqT8); its rubric compliance was not reviewed here. Firebase 0.5.0 availability and the signed-device record are documented above. Course-platform submission, evaluator installation, peer evaluation and Swift parity/authorized exception are not established by this wiki update.

Use the official course instructions for recipients, naming and deadlines, and the current S4-14 record for the actual signed artifact.
