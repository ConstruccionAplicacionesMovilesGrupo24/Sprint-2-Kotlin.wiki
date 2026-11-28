# Sprint 4 — CampusMeal Android

**Team 24 — Kotlin subgroup:** Juan Pablo Bedoya (@bedoya0611), Natalia Espitia (@NataliaEspitia) and Daniel Vargas (@dvargasl2)

Ethics video: https://youtu.be/CY06xh7cqT8

[Micro-optimizations and before/after measurements](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Micro-optimizations) · [Connectivity, screenshots and acceptance evidence](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Evidence)

## Delivery overview and source snapshot

Sprint 4 adds structured restaurant reviews, context-compatible meal alternatives, and a synchronization center with durable performance telemetry. Each contributor delivers a new feature family, a new original business question and two distinct Android destinations. Three micro-optimizations have recorded before/after measurements.

This wiki consolidates the team's existing implementation and evidence. Publication did not run new app tests or collect new measurements. Findings below distinguish source behavior, controlled checks, emulator checks and physical-device observations.

| Item | Reviewed state |
|---|---|
| Android source | [main a816687](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/commit/a816687ad9c87284bed8f5b67a0d3037038f5c14) |
| Shared backend source | [main 1910b13](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/commit/1910b13522dbe2b16d8b6adbcd5954c57fc3892b) |
| Planned integrated release | 0.5.0, versionCode 5, Room schema 12 |
| Workflow at publication | S4-01 through S4-13 closed; S4-14 / [#51](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/51) open. PRs #65–#70 are merged; no open Android PRs were listed. |
| Release acceptance | Signed APK hash, signing-certificate comparison, installed 0.4.0 → 0.5.0 upgrade, common-APK device walkthrough and final distribution remain pending in S4-14. |
| Platform scope | Android subgroup and shared backend. These pages do not establish Swift feature parity or count iOS views. |

The repository delivery index describes a November 26 review snapshot. This wiki updates workflow state from the current issues and merged PR list while preserving the dates and limits of each original experiment. Older reports remain historical records.

## Rubric navigation

| Required deliverable | Wiki location |
|---|---|
| 1. Inherited Sprint 2/3 features | Section 1 below and the all-feature evidence matrix |
| 2. Value proposition, implemented features/BQs, revenue and collected data | Section 2 |
| 3. Measured micro-optimization strategies, code and profiling logs/screenshots | Section 3 and the micro-optimizations page |
| 4. One new view per teammate | Section 4: six distinct new destinations |
| 5a. Complete feature inventory with explicit sprint origin | Sections 1 and 5a |
| 5b / individual 8. BQ, original wording, type, owner and rationale | Section 5b |
| 5c / individual 9d. Eventual connectivity for every functionality | Section 5c and the all-feature matrix |
| 5d / individual 9b. Local storage | Section 5d |
| 5e / individual 9a. Multithreading/concurrency | Section 5e |
| 5f / individual 9c. Caching | Section 5f |
| Individual 9. New feature per contributor | Sections 4–5; code, owner reports and evidence links |
| Final release and submission follow-through | Section 6 and S4-14 release checklist |

## 1. Inherited Sprint 2 and Sprint 3 functionality

| Feature / BQ | Origin | Owner / attribution | Sprint 4 treatment and evidence |
|---|---|---|---|
| Authentication/session/profile | S2, extended S3 | Juan Pablo | Preserved Keystore/session generations and account profile; student/analyst sign-in in Natalia §9.2; transient refresh/expiry combinations not re-established in latest walkthrough |
| Inventory / BQ2 | S2, extended S3 | Juan Pablo | S4-01 adds deduplicated INVENTORY usage event. Scope §3.3: eight scenarios, offline/restart/account change, six server rows across two accounts. Natalia §9.2 shows inventory |
| Recipe evaluation / BQ3 | S3 | Juan Pablo | S4-05 ingredient indexing; 2 equivalence tests, offline catalog strategy; latest Natalia recipe query returned zero matches |
| Restaurant search/detail / BQ4 | S2, extended S3 | Natalia | S4-08 removes duplicate Room fetch; PR #65 merged. Natalia §9.2 valid empty nighttime search; A09–A10 positive alternative-to-detail on Juan Pablo's device |
| Restaurant cache supporting BQ4 | S3 | Natalia | Existing 5/30-minute search/detail policies; S4-08 changes fetch mechanism only, not new view/BQ |
| Cook / Walk / Order / BQ5 | S2, extended S3 | Daniel | Natalia §9.2 comparison and saved Cook plan; Daniel §5 emulator previous/offline comparison telemetry; latest physical previous-comparison retrieval not independently repeated |
| Explanation/selection / BQ8 | S2 | **Carlos, original BQ author; Daniel, Android integration** | Existing impression/selection outbox retained. Not a new S4 BQ |
| Analytics outbox and adoption / BQ6 | S3 | Daniel | S4 extends dispatcher/retention; scope §3.3 and Daniel §5/5.1; Natalia §9.2 BQ6 month navigation |
| Zone demand / BQ9 | S3 | Natalia | Reused for BQ10; Natalia §9.2 BQ9 range/zone and suppression; existing exact report cache |


The inherited application continues to provide authentication, inventory, recipes, restaurant discovery, meal comparison and analytics. S4-01 adds a deduplicated INVENTORY usage event, closing the known BQ6 instrumentation gap. Existing restaurant usage emitters were already present; the old note describing them as pending is superseded by the current scope and source.

The evidence includes eight inventory-event scenarios across two accounts, offline/restart/account switching, recipe output-equivalence checks, restaurant-cache regression checks and inherited-feature smoke walkthroughs. These support the specifically cited flows. A full same-signed-APK regression, transient refresh/expiry combinations and an interrupted inventory mutation have not all been re-established in the latest walkthrough.

Sources: [frozen scope and inherited gap register](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_SCOPE.md), [Sprint 3 delivery](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT3_DELIVERY.md), [Natalia's supplemental checks, section 9](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_NATALIA.md#9-supplemental-validation--november-26-2026).

## 2. Value proposition against implemented behavior and collected data


Source: [S4-12 value proposition](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_VALUE_PROPOSITION.md), [accepted reviewer reproduction](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/42#issuecomment-7206744381), [owner acceptance](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/42#issuecomment-7207641095). #42 is closed.

| Initial promise / need | Implemented support | What can be concluded / limit |
|---|---|---|
| Faster meal decisions | Cook/Walk/Order, BQ1 rendered-load outcomes, BQ3 evaluation | Technical comparison/evaluation evidence, not a measured reduction in student decision time |
| Time/budget/diet fit | Context-aware restaurants, alternatives | Constraint checks and matching test responses; route/time estimates, not guarantees of purchase or availability |
| Use expiring ingredients | Manual inventory, expiry warning, recipe matching | Functionality demonstrated; scanning and push reminders not delivered; no measured waste reduction |
| Confidence in restaurants | Structured reviews, separate catalog rating, menu-revision history/BQ13 | Self-reported reviews; no causal link or real menu-freshness correlation established |
| Partner opportunities | BQ9 aggregate demand, BQ10 gaps, BQ13 partner health | Privacy-protected interest and catalog snapshots; not purchases, market demand or validated paid analytics |

Free core student experience is the proposed freemium foundation. Restaurant subscriptions, labeled sponsored promotions, aggregated analytics and university partnerships are proposed commercial mechanisms, not deployed billing or validated willingness to pay. Payments must not override dietary, budget, time or expiry constraints. No external partner self-service, revenue or real student pilot is established. Developer runs and synthetic fixtures are functional evidence, not adoption evidence.

Representative snapshots: BQ13 real-only report had 37 published reviews and five UNKNOWN menu statuses, with insufficient association data; BQ10 real demand was `NO_OBSERVATIONS`; synthetic Centro Nov 17 had 25 categorized searches (BOWLS 15, SOUPS 5, SUSHI 5; five distinct searchers in each category). Supply is evaluated at `asOf`, and changes independently of the historical demand window. BQ1 small sample labels and injected-session exclusions must remain visible. BQ6 partial November and synthetic labels are not full-month production adoption. See the dated snapshots and reviewer comment rather than treating these as live totals.

### Data provenance and original-versus-final comparison

| Evidence label | Meaning | Interpretation |
|---|---|---|
| REAL-TEAM | Actual app/API requests from team, demo and verification accounts | Functional integration evidence; does not establish student adoption or preference |
| SEED | Deterministic synthetic rows explicitly identified by the dataset/report | Calculation and presentation correctness |
| STRESS | Generated profiling fixtures | Performance for the stated dataset and device |
| PILOT | Consenting student observations | No student pilot was collected |

A real-only query is a database filter, not a guarantee of real student activity: 30 public demo reviews were created through the normal API with synthetic=false, and verification accounts also contributed reviews. The 37-review snapshot therefore measures team/demo content. Likewise, a verification-device crash and injected events must be interpreted with their stated provenance.

| Initial promise | Final implemented behavior | Remaining scope |
|---|---|---|
| Manual and scanned food registration | Manual inventory, local drafts and reconciliation | Receipt, barcode and photo recognition not implemented |
| Expiration reminders | Home/inventory warnings and expiry-aware recipes | Push reminders not implemented |
| Quick meals using available ingredients | BQ3 catalogue matching by inventory, diet and maximum preparation time | Production catalogue has six recipes |
| Compare Cook / Walk / Order | Backend ranks estimated alternatives; Android displays explanations and history | No purchase, order or payment is completed; delivery values come from the catalogue |
| Restaurant confidence and feedback | Structured review form, separate observed/seed ratings and BQ13 menu history | Reviews are self-reported and do not change the recommendation ranking |
| Partner analytics | Internal ANALYST reports BQ9/BQ10/BQ13, with authorization and sample protections | Partner portal, subscriptions, sponsored campaigns and billing not implemented |

The implementation supports the proposed free student core and a technical basis for potential B2B analytics. No revenue, willingness to pay, measured food-waste reduction or faster human decision-making is claimed. The full claim → feature → BQ → data → result → limitation matrix, dated API snapshots and reviewer reproduction are in [SPRINT4_VALUE_PROPOSITION.md](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_VALUE_PROPOSITION.md).

## 3. Micro-optimizations and measured impact

All three experiments use a functional baseline and an isolated code change. Durations are instrumented elapsed section/burst times. They are not direct CPU-time, energy or full-screen latency measurements.

| Owner / strategy | Measured workload | Before → after median | Supported conclusion |
|---|---|---|---|
| Juan Pablo: BQ3 ingredient-name index | 300 recipes / 500 inventory rows, physical SM-S948U1, 5 runs/variant | 28.412 → 17.669 ms | 37.8% lower elapsed evaluation time; run ranges do not overlap |
| Juan Pablo: same change on representative data | 6 recipes / 50 rows, 10 runs/variant | 2.043 → 2.014 ms | Overlapping ranges; no demonstrated timing difference |
| Natalia: reuse one fetched Room entity | Controlled large search, 100 lookups/burst, physical SM-A336M, 10 runs/variant | 273.396 → 203.524 ms | 25.56% lower whole-burst elapsed time; disjoint ranges; one DAO fetch per fresh lookup |
| Daniel: thread-local UTC formatter | Representative 20-event workload, same API 37 emulator, 10 runs/variant | 0.136 → 0.022 ms per timestamp | About 84% lower formatter-section duration; disjoint ranges |
| Daniel: whole event admission | Same representative burst | 227.3 → 430.5 ms | Wide overlapping ranges; no overall admission improvement established |

The [micro-optimizations page](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Micro-optimizations) contains the before/after code, original source/diff links, raw CSV/log evidence, ranges, device/build conditions, correctness checks and limitations. Same-region profiler screenshots are not available for every pair; the published profiling logs support the reported calculations. Daniel's pair was measured on an emulator because he has no Android phone.

## 4. New views and individual feature ownership

| Owner | New feature family | Distinct new destination | Access and entry |
|---|---|---|---|
| Juan Pablo | Structured reviews, durable submission and partner health | `ReviewMealScreen` | Signed-in account, restaurant detail → Write a review |
| Juan Pablo | Same | `PartnerHealthScreen` | ANALYST, Profile → Analytics → BQ13 |
| Natalia | Context-compatible substitutes and supply-gap analytics | `AlternativeMealsScreen` | Signed-in account, Meal options → Find alternatives |
| Natalia | Same | `SupplyGapReportScreen` | ANALYST, Profile → Analytics → BQ10 |
| Daniel | Synchronization center and durable performance telemetry | `SynchronizationCenterScreen` | Signed-in account, Profile → Synchronization |
| Daniel | Same | `PerformanceHealthScreen` | ANALYST, Profile → Analytics → BQ1 |


Each member's new feature is implemented through a distinct user action and data path. The six destinations have independent navigation entries; earlier inventory/search/detail/BQ6/BQ9 screens are inherited work.

| Member | New functionality and user value | Implementation and evidence |
|---|---|---|
| Juan Pablo | Structured restaurant reviews with offline draft/submission, plus BQ13 partner health | [Owner report](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_JUAN_PABLO.md), Android PR #54 and backend PR #24; phone/emulator checks and stable-ID replay |
| Natalia | Find compatible meal substitutes while preserving budget, time and diet; inspect aggregate supply gaps | [Owner report](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_NATALIA.md), Android PRs #61/#62/#66 and backend PRs #28/#29 |
| Daniel | See pending/failed work, retry eligible events safely and inspect performance health | [Owner report](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_DANIEL.md), Android PRs #55/#64/#69 and backend PRs #26/#27; assisted phone tests credited to Juan Pablo |

Screenshots, device provenance and limits are provided on the [evidence page](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Evidence).

## 5. Features and design details

### 5a. Complete feature inventory by sprint

| Sprint | Delivered functionality |
|---|---|
| Sprint 2 | Authentication/session/profile; manual expiring inventory/BQ2; context form and restaurant search/detail/BQ4; Cook/Walk/Order smart comparison/BQ5; BQ8 impression/selection integration |
| Sprint 3 | Complete persisted inventory and drafts; recipes/BQ3; context-keyed restaurant caches; account isolation and session-generation checks; durable analytics outbox; comparison history/follow-up; BQ6 feature adoption; BQ9 zone demand |
| Sprint 4 | Structured reviews and BQ13; alternative meals and BQ10; synchronization center, session/crash/rendered-load telemetry and BQ1; inventory usage instrumentation; bounded visible queue expiry; three measured micro-optimizations; synchronization list-key fix; corrected fresh-cache offline banner |

### 5b. Business questions: original wording, type, owner and rationale

| BQ / origin | Type | Owner / attribution | Original question | Rationale |
|---|---|---|---|---|
| BQ2 / S2 | 2 | Juan Pablo | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Prioritize food before expiry |
| BQ4 / S2 | 2 | Natalia | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Filter realistic nearby meals |
| BQ5 / S2 | 2 | Daniel | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Support one contextual meal decision |
| BQ8 / S2 | 3 | Carlos: original BQ author; Daniel: Android integration | Which recommendation explanation—lower cost, shorter time, reduced food waste, or better preference match—produces the highest selection rate? | Compare explanation-associated selections; observational |
| BQ3 / S3 | 2 | Juan Pablo | Given the current user's available ingredients, dietary preferences, and maximum preparation time, which recipes satisfy all three conditions? | Answer a personal cooking constraint query |
| BQ6 / S3 | 3 | Daniel | Which core CampusMeal features are used fewer than two times per month by at least 80% of monthly active users? | Identify low-use features, including zero-use users |
| BQ9 / S3 | 4 | Natalia | Which anonymized meal categories, price ranges, and hours show the highest demand in each campus zone, and how could these aggregated trends support restaurant partners' menu and promotion decisions? | Describe aggregate interest patterns |
| BQ13 / S4 | 4 | Juan Pablo | Which restaurant partners keep menus and prices updated within a seven-day window, and does that update frequency correlate with higher student selection rates and review scores? | Analyze confirmed maintenance and self-reported feedback |
| BQ10 / S4 | 5 | Natalia | Which restaurant categories have high anonymized demand but low current availability in each campus zone, so CampusMeal can recommend suitable alternatives to users while providing aggregated opportunity reports to restaurant partners? | Combine user substitutes with potential partner opportunities |
| BQ1 / S4 | 1 | Daniel | Which device model, operating-system version, and application version combinations have a crash rate above 1% or a 95th-percentile loading time above two seconds on the meal-comparison screen? | Identify monitored reliability and latency issues by device/version |

The new questions come from the existing Sprint 1 catalogue and preserve their original types. BQ7 (registration-method funnel), BQ11 (push reliability), BQ12 and BQ14 are not claimed as implemented. [Original Sprint 1 catalogue](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/SPRINT-1#6-business-questions).

#### New BQ calculations and interpretation

| BQ | Data and computation | Important output rules |
|---|---|---|
| BQ13 | Append-only meaningful menu revisions; deduplicated displayed recommendation exposures and matching selections; structured reviews; Spearman with average ranks for ties | FRESH/STALE/UNKNOWN are distinct. Same restaurant as WALK and ORDER counts once/run. Protected behavioral/review cells require five users; pooled cohorts exclude suppressed cells. Association needs at least five visible restaurants and nonconstant data. |
| BQ10 | Deduplicated explicit categorized restaurant-search intents by zone/window/dataset; current mapped/open catalogue supply | High demand requires ≥5 searchers and ≥20% share; low supply ≤1 restaurant when known. Zero mapped restaurants yields UNKNOWN_SUPPLY, not a proven zero. Real and synthetic datasets are separate. |
| BQ1 | Distinct monitored crashed sessions / started sessions; nearest-rank p95 over successful rendered FRESH_NETWORK loads; separate failure outcomes | Strict thresholds >1% and >2000 ms. Confidence needs 100 sessions / 20 fresh loads. JVM fatal exceptions only; native crashes/ANRs/system kills excluded. Injected-session and incomplete-coverage labels remain visible. |

BQ10 alternatives are an explicit user discovery action; they do not require a detected gap and do not automatically trigger from the report. The backend enforces analyst-only report access. BQ1 technical combinations use sample-confidence labels rather than applying the five-user behavioral-cell suppression rule.

Sources: [BQ13 backend contract](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/1910b13522dbe2b16d8b6adbcd5954c57fc3892b/docs/SPRINT4_BQ13_REVIEWS.md), [BQ10 backend contract](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/1910b13522dbe2b16d8b6adbcd5954c57fc3892b/docs/SPRINT4_BQ10.md), [BQ1 backend contract](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/1910b13522dbe2b16d8b6adbcd5954c57fc3892b/docs/SPRINT4_BQ1.md).

### 5c. Eventual connectivity: where and why

Review drafts and explicitly admitted submissions survive offline use and process death. Stable clientReviewId and backend idempotency permit effective single creation after reconnection or lost acknowledgement. Pending reviews remain separate from confirmed aggregates.

Alternative meals and BQ10/BQ13/BQ1 reports show only the matching account/query snapshot with its time and historical state when offline. No saved copy produces an explicit unavailable state. New availability is revalidated online. A failed refresh preserves useful local data.

The synchronization center reads local state without a connection. One unique WorkManager chain per account drains admitted events with current owner credentials. Pending inventory edits with unknown outcomes lead back to reconciliation; a new comparison POST is not automatically replayed.

The [all-feature matrix](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Evidence#all-feature-connectivity-and-failure-matrix) covers every inherited and new functionality, distinguishes demonstrated/partial/source-only behavior, and records missing failure-path evidence.

### 5d. Local storage: where and why

| Area | Persistent mechanism | Purpose |
|---|---|---|
| Reviews / BQ13 | Room v10: review_drafts, review_submissions, review_summary_cache, partner_health_reports; DataStore report filters | Restore unsent work after restart, atomically admit submissions and reopen the matching report |
| Sync / BQ1 | Room v11: attempt/close timestamps and performance_reports; bounded local crash-marker files; DataStore filters | Retain diagnostic/retry state and import crashes after reopening without database/network work in the fatal handler |
| Alternatives / BQ10 | Room v12 bq10_snapshots; account-scoped nonprecise filters in DataStore | Restore matching data and filters without persisting precise device coordinates |
| Inherited flows | Keystore-backed tokens, Room inventory/catalogue/history/outbox/profile and DataStore context/filters | Session protection, offline reads, durable work and configuration restoration |

Migrations 9→10→11→12 are additive. The controlled v11→v12 test preserved inventory, restaurant-cache timestamp, review draft and pending outbox data. It does not establish the pending installed, release-signed 0.4.0 upgrade.

### 5e. Multithreading and concurrency: where and why

| Area | Implementation | Problem addressed |
|---|---|---|
| Review admission | Draft/submission Mutex; transactional Room admission under current session; duplicate taps guarded | Prevent late draft resurrection and duplicate submissions |
| Reports / alternatives | viewModelScope jobs, cancellation, query revision and account-generation checks; serialized scoped writes | Discard superseded requests and prevent prior-account results from becoming current |
| Telemetry / crash import | Application-scope admission on Dispatchers.Default; file import on Dispatchers.IO; minimal durable fatal-handler marker | Keep screen interaction responsive while preserving work beyond a screen's lifetime |
| Event delivery | Existing per-account unique WorkManager chain | Durable scheduling and serialized account delivery |
| Recipes | Existing Dispatchers.Default evaluation, cooperative cancellation and input-key memo | Evaluate CPU work away from UI and cancel obsolete inputs; inherited S3 strategy |
| Sync-center snapshot | One bounded Room UNION ALL snapshot, split by status | Avoid combining inconsistent open/sent emissions that could give a LazyColumn duplicate key |

Suspend functions alone are not used as evidence that all work is off the UI thread; the report identifies the actual scopes, dispatchers, Room operations and lifecycle guards.

### 5f. Caching: where and why

| Cached data | Key / bound / TTL | Rationale and invalidation |
|---|---|---|
| Review summary | Account + restaurant; 50 entries/account; 15 min | Reuse public summary; invalidate when own submission is confirmed |
| BQ13 report | Account + from/to + synthetic choice + contract version; 20 entries/account; 15 min | Reopen exact report; delete on 403/logout/account change |
| Alternative meals | Full safe coarse context + category + contract version; 20/account/kind; 5 min | Avoid repeated matching queries; historical offline result; no canonical-campus reuse for arbitrary precise coordinates |
| BQ10 report | Account + zone/date/dataset + version; 20/account/kind; 15 min | Preserve exact analytical context; delete report rows on 403 |
| BQ1 report | Account + dates/demo choice + version; 20/account; 15 min | Reopen same technical report; invalidate on 403/session cleanup |
| Existing restaurant search/detail | Full eligible search context or restaurant ID; 5 min / 30 min | Current S3 policies retained by S4-08; fetched entity now reused once |
| Existing recipe catalogue / evaluation | 24 h catalogue policy; five-result input-key memo | Offline catalogue access and avoid identical evaluation; memo includes revision/date/filter/session inputs |
| Existing inventory, BQ6/BQ9 and comparison history | Account-scoped policy and historical labels documented in Sprint 3 | Retain inherited semantics; a previous comparison is not a current selectable recommendation |

The outbox is durable pending work rather than a disposable read cache. Pending records become visibly EXPIRED at 80 days (reviews 30 days); failed/expired records remain 30 days after closing, sent records one day after confirmed delivery. Read-cache eviction does not silently remove pending work.

## 6. Individual traceability, review workflow and final release


| Owner / feature | Actual storage and cache | Actual concurrency and eventual connectivity | Executed evidence |
|---|---|---|---|
| Juan Pablo / reviews | Room v10 `review_drafts`, `review_submissions`, `review_summary_cache` (15 min, LRU 50/account/restaurant entries), `partner_health_reports` (15 min, 20/account); per-account drafts and durable REVIEW outbox | Transactional submit + stable id; invalidation after delivery; account-aware replay; report job replacement; exact historical fallback | S4-04 E1–E15 emulator; §5 phone draft restore, offline submit/reconnect, account switch, windows A/B and offline reopen; no UI 403 test claimed |
| Natalia / BQ10 | Room v12 `bq10_snapshots`, exact key and contract version, max 20/account/kind, 5 min alternatives/15 min report; DataStore nonprecise filters | `viewModelScope`, cancellation, request revision and account generation guards, coordinator-serialized writes; no replay queue; explicit historical results and retry on reconnect | S4-07 A01–A10, B01–B10, C01–C02, D01–D03; PR #66 42 controlled assertions, 13 selected frames; precise HTTP completion ordering not observed |
| Daniel / sync + BQ1 | Room v11 outbox attempt/close fields and `performance_reports`, 15 min/20/account, DataStore filters; local bounded crash marker | Durable enqueue, stable ids, unique WorkManager chain, application-scope telemetry, IO marker import; report cancellation; no non-idempotent mutation replay | S4-10 §5 emulator, §5.1 assisted phone crash, lost ack, double retry, account switching and BQ1 fixtures; installed release upgrade blocked |

Source navigation: [Juan Pablo source descriptions](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_JUAN_PABLO.md#2-s4-04--what-was-built); [Natalia repository and DAO](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/f7ace38/android/app/src/main/java/com/campusmeal/android/feature/bq10/Bq10Data.kt), [Natalia ViewModels and screens](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/f7ace38/android/app/src/main/java/com/campusmeal/android/feature/bq10/Bq10Screens.kt); [Daniel implementation and lifecycle](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_DANIEL.md#4-local-storage-cache-threading-and-connectivity). Migrations v9→10, 10→11, 11→12 are additive; [migration source](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/288ad2fbcf33612b696facf0112a65695df4f6a2/android/app/src/main/java/com/campusmeal/android/core/database/DatabaseMigrations.kt). The v11→12 controlled test preserved synthetic inventory, cache timestamp, review draft and pending outbox, and Room validated v12; it does not replace release upgrade.

### Current workflow and release handoff

At publication the Android issue list contains only S4-14 / #51 open. The merged PR list includes #65 (cache experiment), #66 (BQ10 supplemental validation), #67 (delivery index), #68 (fresh-cache banner fix), #69 (profiling baseline/review replay evidence) and #70 (0.5.0 release draft). Their previously open states in November 26 owner reports are historical. Closed issues and merged PRs establish workflow state; they do not turn an explicitly unexecuted test into a pass.

Review ownership remains Natalia → Juan Pablo, Daniel → Natalia and Juan Pablo → Daniel. Natalia's S4-12 reproduction and assisted screen observations are attributed in the value-proposition report. Physical S4-10 rows executed by Juan Pablo are credited to him, while Daniel owns the implementation and emulator work.

The [release document](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_RELEASE.md) prepares 0.5.0/code 5/schema 12. Natalia holds the signing key of the distributed 0.4.0; final acceptance requires matching signing-certificate fingerprints, exact source/APK hashes, the in-place upgrade preserving pending work, same-version physical checks and confirmed distribution. These remain pending, with accountable work in [#51](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/51).

iOS parity or an authorized course exception, the ethics video, peer evaluation, course-platform submission and Firebase/Teams notification are separate team obligations. No message, invitation or distribution is asserted by this wiki update.

### Supporting repository documents

- [Frozen scope and contracts](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_SCOPE.md)
- [Consolidated repository delivery index](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_DELIVERY.md)
- [Value proposition and dated source data](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_VALUE_PROPOSITION.md)
- [Profiling protocol](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/a816687ad9c87284bed8f5b67a0d3037038f5c14/android/docs/SPRINT4_PROFILING_PROTOCOL.md)
- [Micro-optimizations wiki](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Micro-optimizations)
- [Evidence and connectivity wiki](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-4-Evidence)
