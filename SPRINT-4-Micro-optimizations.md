# Sprint 4 — Micro-optimizations and before/after evidence

[Back to Sprint 4](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4) · [Connectivity and device evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Evidence)

This page addresses rubric item 3: identify repeated work, implement a small change, demonstrate equivalent behavior and evaluate before/after performance with profiling evidence. It consolidates existing team measurements. The wiki publication did not rerun the experiments.

**Profiling source snapshot:** Android a816687ad9c87284bed8f5b67a0d3037038f5c14. PR #65 is now merged and S4-08/#45 is closed; references to its evidence head preserve the original measured version. The other optimization issues #41 and #50 are also closed.

## Final release context — S4-14

CampusMeal **0.5.0 (5)** is available through Firebase App Distribution according to the team's ready-to-test notification. The final APK SHA-256 is `0337fb3b1b5b5213506c860069be884b099182d3ef89c10ec8b1515f243243d0`; the release record verifies that its signing certificate matches distributed 0.4.0. S4-14 adds a signed in-place upgrade and physical functional walkthrough on SM-S948U1. [Release record at 66b1953](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/66b1953b60bc5c184a2ab35633138f1c7e2e3a00/android/docs/SPRINT4_RELEASE.md) · [Signed-device evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Evidence#signed-050-physical-device-walkthrough).

The final release notes include ingredient lookup, single-fetch restaurant caching and lighter event timestamping. The before/after numbers below retain their original profile APKs, devices, source commits and workloads. The signed-release walkthrough adds functional evidence; it does not constitute a new before/after performance experiment. The exact source SHA used for the signed APK is still Pending in the release record.

Section 4.3 still leaves the integrated OutboxBurstActivity, RestaurantCacheCheckActivity and Bq10CheckActivity smoke rows Pending. No new profiler captures, CPU/energy results or phone measurements for Daniel are inferred from distribution. Original paired measurements and their limitations remain unchanged.

## Measurement protocol

The release-derived profile build is non-debuggable and profileable, uses the same minification setting as release (off), and installs separately as com.campusmeal.android.profile. The team verified the merged manifest and package flags. Perfetto/System Trace markers measure specific sections. Suspending Room/admission spans use asynchronous trace sections; same-thread code uses synchronous sections.

Each comparison keeps its device/build/data/instrumentation conditions fixed, warms up the workload and reports every official run with median and range. CPU frequency, thermal state and emulator host scheduling were not fully controlled and are described per pair. Allocation profiles were not collected. Under the team's descriptive decision rule, overlapping run ranges do not establish an improvement beyond observed variation; disjoint ranges are evidence specific to those conditions, not a claim of population statistical significance.

The complete protocol and reproduction scripts are linked in the source reports. Before/after logs and extracted CSVs are the published profiling artifacts; original binary traces are retained according to the team's evidence procedure. UI screenshots and the per-run plot below are not screenshots of the profiler.


[Common protocol](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_PROFILING_PROTOCOL.md), [evidence index](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/README.md). Each pair uses the release-derived profile build with trace sections and its own dataset/device. Do not compare across devices or treat durations as CPU time, energy or end-to-end UI latency. Reduction = (before median − after median) / before median × 100%. Spread = (max run median − min run median) / median. Under the team protocol, overlapping ranges do not establish improvement beyond measured variability. Runs are not paired observations. Original traces are retained locally according to the protocol; extracted CSVs, logs, conditions and source reports are the reviewable evidence. The official criterion 3 accepts profiling logs or screenshots, plus supporting code. Internal #46 also requests same-region screenshots; these are not present for all pairs. Reviewers should agree whether existing profiling logs satisfy the internal checklist or attach actual captures from retained traces. UI screenshots and generated graphs are not profiler screenshots.

### Supporting source excerpts (from pinned versions)

Juan Pablo — ingredient lookup (before / after; surrounding code and preserved order in the linked source):

```kotlin
// before: df0a40e
val named = usable.filter { it.normalizedName in keys }
// after: 97eed47
val index = UsableIndex(usable)
// inside checkIngredient:
val named = index.rowsMatching(ingredient.matchingKeys)
```

Natalia — fresh search return path, after the existing TTL check (detail follows the same pattern):

```kotlin
// before: db1fe82
return cachedSearch(scope, contextKey)
// after: d72b9ce
return decodeCachedSearch(scope, entity)
```

Daniel — formatter creation (before / after; format call and trace in linked sources):

```kotlin
// before: dad0a47
SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss'Z'", Locale.US)
    .apply { timeZone = TimeZone.getTimeZone("UTC") }
    .format(Date(epochMillis))
// after: cd52361
private val formatter = object : ThreadLocal<SimpleDateFormat>() {
    override fun initialValue() =
        SimpleDateFormat(PATTERN, Locale.US).apply { timeZone = TimeZone.getTimeZone("UTC") }
}
```

These excerpts show the changed mechanisms, not standalone compilable programs. The pinned sources below provide the complete context.

### 5.1 Juan Pablo — BQ3 ingredient lookup (S4-05)

[Before source](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/df0a40e/android/app/src/main/java/com/campusmeal/android/feature/recipes/domain/RecipeEvaluator.kt) · [After source](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/97eed472ff0df37bfeedd5ae266a14eede6af20c/android/app/src/main/java/com/campusmeal/android/feature/recipes/domain/RecipeEvaluator.kt) · [Diff](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/compare/df0a40e...97eed47) · [Owner report, raw run values and reproduction](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_MICROOPT_JP.md) · [Evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-05-bq3/).

Previously scanned the usable inventory for every ingredient; now builds a local normalized-name index, preserving row order and numeric summation. No cross-account memo added. Two golden equivalence tests pass; sensitivity check without merge sort fails both. Physical Samsung SM-S948U1, Android 17/API 37, speed compilation, three warmup runs, airplane mode, USB charging. APK hashes and conditions: [before](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-05-bq3/before/conditions.md), [after](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-05-bq3/after/conditions.md).

| Dataset | Runs/variant | Before median (range), ms | After median (range), ms | Interpretation |
|---|---:|---|---|---|
| Representative, 6 recipes / 50 rows | 10 | 2.043 (1.861–2.299) | 2.014 (1.907–2.523) | ~1.4% descriptive only; ranges overlap |
| Stress, 300 recipes / 500 rows | 5 | 28.412 (26.497–29.484) | 17.669 (17.132–18.682) | **37.8% reduction**, disjoint ranges |

Raw representative and stress values and sections CSVs are in the evidence folder. Natalia reproduced the four medians and the unit-test command in #42. Same-region profiler screenshot pair: not located in the inspected evidence tree; the available published evidence is linked below.

### 5.2 Natalia — one Room snapshot per fresh restaurant lookup (S4-08)

[Before](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/db1fe82ec9a84f02660bc1f3a8167568791218b2/android/app/src/main/java/com/campusmeal/android/feature/restaurants/data/RestaurantRepository.kt) · [After](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/d72b9cee67328eb95fca7b77a25e10848608442c/android/app/src/main/java/com/campusmeal/android/feature/restaurants/data/RestaurantRepository.kt) · [Diff](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/compare/db1fe82...d72b9ce) · [Owner report](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/205830c211b0bc73610bdc0e1a56fcc7d735e150/android/docs/SPRINT4_MICROOPT_NATALIA.md) · [Evidence, PR #65 head](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/205830c211b0bc73610bdc0e1a56fcc7d735e150/android/docs/evidence/sprint4/s4-08-room-cache).

Freshness check and decoder reuse one entity instead of querying twice. Preserves timestamps, forced refresh, stale fallback, exact context and account generation; no schema change or new memory cache. Physical Samsung SM-A336M, Android 16/API 36. 40 representative and 40 controlled traces. Controlled runs: disposable real Room, fixed clock, fake API (zero calls during measured bursts), 10 runs per size per variant, 100 searches + 100 details per run; 8,000 operations total. 8,000 before reads vs 4,000 after reads, 4,000 decodes each. The four payload SHA-256 signatures match across variants; payload lengths 802/31,997 bytes (search), 471/11,191 (detail). Whole burst includes mapping; read/decode sections exclude outside mapping. Sequential run order and unrecorded thermal state limit inference.

| Workload / metric | Before median (range), ms | After median (range), ms | Median reduction / evidence |
|---|---|---|---|
| Representative detail, per-operation sections | 15.765 (13.134–16.398) | 12.672 (10.988–13.498) | 19.62%; overlap |
| Representative search, per-operation sections | 4.279 (3.275–9.312) | 2.963 (2.200–4.192) | 30.76%; overlap |
| Controlled small search, whole burst | 88.216 (77.483–135.701) | 59.415 (50.400–81.491) | 32.65%; overlap |
| Controlled small detail, whole burst | 80.847 (66.317–106.799) | 48.024 (39.055–93.400) | 40.60%; overlap |
| Controlled large search, whole burst | 273.396 (264.896–300.157) | 203.524 (196.725–212.106) | **25.56%; disjoint** |
| Controlled large detail, whole burst | 132.272 (116.067–150.265) | 105.091 (85.720–120.316) | 20.55%; overlap |
| Controlled large search, read + decode | 259.032 (250.786–285.050) | 188.809 (182.871–196.775) | **27.11%; disjoint** |

Controlled APK SHA-256 before `ACFDCCDDB8CAB66CB71D9106E6495353E22E19D869C490E745B9C71E46763EBB`; after `7C4180AB67EC68A8CDFB1D60C907EE55905BD47204478277C391C0689CD2A0DD`. Representative before full hash not available. Build blobs, 40 CSV/log pairs, run-level values and audit in owner report. 16 controlled correctness assertions passed on device; representative CSVs and controlled binary-to-CSV audit reported by owner documentation. Neither CPU/energy nor every intermediate timed return is asserted. Same-region profiler screenshot pair: not supplied; original binaries retained locally, not in PR. PR #65 is now merged and #45 is closed; the measurement limitations remain.

### 5.3 Daniel — reusable UTC timestamp formatter (S4-11)

[Before](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/dad0a47/android/app/src/main/java/com/campusmeal/android/core/outbox/OutboxRepository.kt) · [After](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/cd52361/android/app/src/main/java/com/campusmeal/android/core/outbox/UtcTimestamps.kt) · [Diff](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/compare/dad0a47...cd52361) · [Owner report](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_MICROOPT_DANIEL.md) · [Raw data and conditions](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-11-iso-utc/) · [Per-run graph](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-11-iso-utc/isoutc-per-run.svg).

Replaces a new `SimpleDateFormat` per event with a thread-local formatter. Preserves UTC, US locale, truncation and original instant. Four JVM tests pass (boundaries, locale/zone, 100,000 random instants, 160,000 timestamps from 8 threads); unsafe shared-formatter sensitivity fails. Payload hashes match; one vs eight callers MATCH. Emulator API 37, 4 vCPU, 4 GB, Apple M4 Pro host; owner has no Android device. Ten runs per variant per dataset, fresh process and 50-event warmup. Exact APK hashes and conditions are in [conditions](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-11-iso-utc/conditions.md).

| Metric | Before median (range), ms | After median (range), ms | Interpretation |
|---|---|---|---|
| Formatter, 20-event representative workload | 0.136 (0.092–0.244) | 0.022 (0.013–0.038) | ~84% less, disjoint |
| Formatter, 500-event stress workload | 0.073 (0.016–0.099) | 0.008 (0.002–0.009) | ~89% less, disjoint |
| Whole admission, representative burst | 227.3 (47.2–503.6) | 430.5 (40.5–908.0) | Overlap, no improvement established |
| Whole admission, stress burst | 2169.2 (397.6–2871.6) | 1683.6 (401.2–2967.9) | Overlap, no improvement established |

The formatter itself improves; full Room/session admission does not show improvement beyond variability. Emulator evidence is not a phone measurement. The graph is not an Android Studio screenshot; same-region profiler screenshot pair and physical profiling requirement remain to be reconciled with reviewer/course policy. #50 is closed; no new claim of physical equivalence.

## Raw evidence and reproduction index

| Owner | Before / after implementation | Raw measurements and conditions | Correctness / reproduction |
|---|---|---|---|
| Juan Pablo | [Before evaluator](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/df0a40e/android/app/src/main/java/com/campusmeal/android/feature/recipes/domain/RecipeEvaluator.kt) · [After evaluator](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/97eed472ff0df37bfeedd5ae266a14eede6af20c/android/app/src/main/java/com/campusmeal/android/feature/recipes/domain/RecipeEvaluator.kt) · [Diff](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/compare/df0a40e...97eed47) | [BQ3 evidence folder](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-05-bq3) | [Full owner report: golden outputs, sensitivity checks, run-level values and APK metadata](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_MICROOPT_JP.md) |
| Natalia | [Before repository](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/db1fe82ec9a84f02660bc1f3a8167568791218b2/android/app/src/main/java/com/campusmeal/android/feature/restaurants/data/RestaurantRepository.kt) · [After repository](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/d72b9cee67328eb95fca7b77a25e10848608442c/android/app/src/main/java/com/campusmeal/android/feature/restaurants/data/RestaurantRepository.kt) | [Room-cache evidence folder](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-08-room-cache) | [Controlled pairs, payload hashes, 40 runs, 16 correctness assertions and audit](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_MICROOPT_NATALIA.md) |
| Daniel | [Before outbox](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/dad0a47/android/app/src/main/java/com/campusmeal/android/core/outbox/OutboxRepository.kt) · [After formatter](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/cd52361/android/app/src/main/java/com/campusmeal/android/core/outbox/UtcTimestamps.kt) · [Diff](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/compare/dad0a47...cd52361) | [Timestamp evidence folder](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/tree/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-11-iso-utc) | [Full report: boundaries, locale, concurrent callers, payload hashes and full-admission variability](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_MICROOPT_DANIEL.md) |

### Daniel's published run-level visualization

This is a plot of extracted per-run values, not a profiler screenshot.

![Per-run UTC formatter medians before and after](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/evidence/sprint4/s4-11-iso-utc/isoutc-per-run.svg?raw=true)

## Interpretation boundaries

- BQ3's stress improvement is supported; the six-recipe representative dataset did not show a timing difference.
- The Room change halves successful fresh-path DAO fetches. Only the controlled large search has disjoint elapsed-time ranges for both whole burst and read/decode sum.
- UTC formatting improves on the measured emulator. The whole Room/session event-admission duration does not show a benefit beyond variation.
- None of these measurements demonstrates network round-trip, battery/energy, memory-allocation or student decision-time improvement.
- Same-region profiler screenshot pairs are not supplied for every experiment. Published logs/CSVs and code support the numerical results, with the original-trace availability limitations documented.
