# MS7 — CampusMeal

## 1. Value proposition extension

Reference: [MS6 value proposition](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/MS6#value-proposition).

| Required explanation | Team response | Supporting screen / evidence |
|---|---|---|
| How do smart features generate value? | CampusMeal helps students choose between cooking, walking to a restaurant and ordering food by showing time, estimated cost and an explained recommendation together. The Swift prototype includes a local rule-based score that rewards budget/time fit and the use of ingredients close to expiration. This can reduce decision effort and food waste. It runs on sample data; it is not a trained AI model or a live recommendation service. | [Home](#evidence--05-home) and [Comparison](#evidence--11-comparison): sample context, expiring ingredients and ranked alternatives. |
| How do context-aware (CAS) features generate value? | The proposed context-aware experience adapts meal alternatives to the student’s location, available time, budget and dietary preferences. For example, a short break should favour feasible nearby options, while expiring ingredients can favour cooking. Home exposes the current context and Comparison makes the constraints visible. In this MS7 Swift prototype, context and restaurant information are sample values; automatic location acquisition, live travel times and editable context are not demonstrated. | <img width="180" alt="RestaurantsView" src="https://github.com/user-attachments/assets/bd70ddee-787f-4e23-b3cd-d83af4ec92f6" /><br>Restaurants illustrates how walking time and total time support a context-aware decision. The current screen uses mock values; the screenshot does not demonstrate live location tracking. |

## 2. Authoritative design references

- [CampusMealUI — Figma design](https://www.figma.com/design/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?node-id=0-1)
- [Interactive prototype — open in Figma](https://www.figma.com/proto/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?node-id=20-96&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=18%3A9&show-proto-sidebar=1)
- [Fundamentos — base palette](https://www.figma.com/design/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?node-id=27-284)
- [MS6 — fonts, icons, images and navigation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/MS6)

Use these references when implementing the native UI. Prototype screenshots must be labelled as Figma references; simulator/device screenshots must be labelled with their platform.

## 3. Applying the MS6 visual system

### 3.1 Colour palette

| Base colour | HEX | Role in Fundamentos | Native verification |
|---|---|---|---|
| CampusMeal Orange | `#E6791C` | Primary action and brand | <img width="260" alt="brand500 verification" src="https://github.com/user-attachments/assets/7bc0e48c-b105-4792-b19b-d7a538b0e5fa" /> |
| Yellow | `#F1C002` | Accents and medium urgency | <img width="260" alt="accent500 verification" src="https://github.com/user-attachments/assets/b0102f7b-cb05-4b89-8339-2c6fd5d2df5d" /> |
| Terracotta | `#984511` | High urgency and emphasis | <img width="260" alt="brand700 verification" src="https://github.com/user-attachments/assets/ba47d84c-01c5-42de-9c04-293ca8e388b4" /> |
| Sand | `#D3BDA6` | Borders and warm surfaces | <img width="260" alt="sand300 verification" src="https://github.com/user-attachments/assets/408e84c6-c936-409f-8219-8e4909a22380" /> |
| Light Gray | `#F3F5F4` | Screen background | <img width="260" alt="neutral50 verification" src="https://github.com/user-attachments/assets/1d974c15-8b1f-4a1f-9ebc-de3ee6a5db4f" /> |

**Implementation check:** compare actual buttons, surfaces, borders, selected states and urgency indicators with the corresponding Figma components. The five base colours do not replace the derived ramps or semantic tokens. Record any deliberate platform adaptation and its rationale.

### 3.2 Typography

Typeface: **Inter**. Preserve the existing hierarchy from MS6; verify line wrapping and enlarged text on each platform.

| Figma style | Size / line height | Weight |
|---|---|---|
| Display/L | 32 / 40 | Bold |
| Heading/XL | 24 / 32 | Bold |
| Heading/L | 20 / 28 | Semibold |
| Heading/M | 17 / 24 | Semibold |
| Body/L | 16 / 24 | Regular |
| Body/M | 15 / 22 | Regular |
| Body/S | 13 / 18 | Regular |
| Label/L | 16 / 20 | Semibold |
| Label/M | 14 / 18 | Medium |
| Label/S | 12 / 16 | Semibold |
| Caption | 11 / 14 | Medium |

These are Figma reference values in pixels.

**Native font integration and scaling:**

| Platform | Evidence |
|---|---|
| iOS / Swift | Inter `.ttf` files registered via `UIAppFonts` in `Info.plist`:<br><img width="300" alt="Info.plist UIAppFonts" src="https://github.com/user-attachments/assets/69c0314b-697b-4bf6-8e64-5324acb2f4f5" /><br>Login screen — normal text size vs. Larger Accessibility text size:<br><img width="160" alt="Login normal text size" src="https://github.com/user-attachments/assets/aef31e50-7626-4c30-bba5-d6577f633719" /> <img width="160" alt="Login enlarged text size" src="https://github.com/user-attachments/assets/e7951b2e-40c3-43c2-8ee3-75867c19cbc2" /> |
| Android / Kotlin | [Type.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/core/designsystem/Type.kt) maps the Inter hierarchy to Material 3; Regular, Medium, Semibold and Bold are bundled. Enlarged-text screenshots still need to be supplied by the Android team. |


### 3.3 Icons, images and components

- Figma reference for Comparison: Material Symbols Rounded, outlined, weight 400, 24 × 24 — `skillet` (Cook), `directions_walk` (Walk), `delivery_dining` (Order), with visible text labels.
- Preserve the shared Home / Inventory / Decide / Profile navigation symbols from the design. Not all existing icons belong to the Material Symbols library.
- Reproduce the appropriate Button, TextField, Chip, UrgencyBadge, StatusPill, AppBar and BottomNav components.
- Preserve the design's illustrative artwork. Any new photographs need an appropriate licence and source; missing photographs should have the specified neutral fallback.
- Keep price, time and distance outside imagery. Explain status through text and symbols as well as colour.

**Native assets, licences and component screenshots:**

| Platform | Typeface / icon set | Licence |
|---|---|---|
| iOS / Swift | Inter + SF Symbols<br>See 3.2. SF Symbols are the native iOS adaptation of the reference icons. | Inter: SIL Open Font License. SF Symbols: Apple System Icon License, restricted to permitted Apple-platform use.<br><img width="200" alt="SF Symbols usage" src="https://github.com/user-attachments/assets/6154fbc9-9e7c-456e-88d5-3fb5d9572f2d" /> |
| Android / Kotlin | Inter; custom Canvas/text marks in the reviewed screens. Imported Material Symbols are not established by this review. | [Bundled Inter SIL Open Font License](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/licenses/Inter-OFL.txt). Native screenshots remain to be supplied. |


## 4. Native screen evidence

**Source baseline:** Swift `develop` at `0f43dd5` (including Daniel’s PR #14); Android `main` at `9fc59468`. Local uncommitted work is not counted as published delivery evidence. The screenshots below document the earlier iOS screen version.

| Figma reference | What to demonstrate | Android / Kotlin evidence | iOS / Swift evidence | Owner / issue |
|---|---|---|---|---|
| 05 Home | Context summary, expiring ingredients and entry to Comparison / Restaurants | Home remains a placeholder in the reviewed Android navigation graph | [Native screenshot](https://github.com/user-attachments/assets/49686a6d-a308-48a4-9439-6711bd60b34a) · [Swift code](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Feature/Home/HomeView.swift) | Carlos Poveda · [f5689dd](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/f5689dd) |
| 08 Configurar contexto / Set context | Form controls, budget/time inputs, selection states and primary action | [SetContextScreen.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/SetContextScreen.kt); screenshot not yet supplied | Not present in the reviewed published Swift revision | Android team; Swift scope to agree |
| 09 Restaurantes / Restaurants | Restaurant cards, cost/time information and navigation to detail | [Prototype results](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/RestaurantResultsPrototypeScreen.kt), with static restaurant data; screenshot not yet supplied | <img width="180" alt="RestaurantsView" src="https://github.com/user-attachments/assets/23e0da30-cfd9-4534-a55f-69807dfdabf9" /> | Swift -> Daniel, commit [`e9cb802`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/e9cb802) |
| 11 Comparación / Comparison | Cook / Walk / Order alternatives, scores, cost/time and recommendation rationale | Decision route remains a placeholder; domain comparison code exists | [Native screenshot](https://github.com/user-attachments/assets/40303187-a672-482e-b298-9d8fb0816fa6) · [Swift code](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Feature/Decision/ComparisonView.swift) | Carlos Poveda · [486cf44](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/486cf44) |
| 01 Login | Institutional email/password auth form, brand colours, typography | [AuthScreens.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/auth/AuthScreens.kt); native screenshot not yet supplied | <img width="180" alt="LoginView" src="https://github.com/user-attachments/assets/c57bc4ad-12b1-4752-84f3-ef138f3266d7" /> | Swift -> Daniel, commit [`e9cb802`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/e9cb802) |

The table includes reference screens and submitted evidence. Set context remains an unimplemented Swift reference screen, not a completed deliverable. Confirm the final screen count against the MS7 activity requirements. This page collects both platform references; Swift implementation links point to the team Swift repository.

### Evidence — 05 Home

<img width="320" alt="CampusMeal Home — native iOS screen with sample context and expiring ingredients" src="https://github.com/user-attachments/assets/49686a6d-a308-48a4-9439-6711bd60b34a" />

[Open Home screenshot at original resolution](https://github.com/user-attachments/assets/49686a6d-a308-48a4-9439-6711bd60b34a)

- **Purpose:** Give students an overview of their current context and ingredients that need attention, with a direct entry to meal comparison.
- **Platform / owner:** iOS / Swift — Carlos Poveda.
- **Design reference:** 05 Home in the linked CampusMealUI Figma file.
- **Applied UI/UX:** Inter hierarchy; light-gray background; white rounded cards; orange primary action and outlined secondary actions; urgency badges with labels and symbols as well as colour.
- **Evidence shown:** Sample campus Uniandes, 45 available minutes and COP 20,000; whole milk due today and tomatoes due in two days. The screen explicitly labels itself as a visual prototype with sample data.
- **Navigation implemented in code:** Login → Home; “Compare my options” → Comparison; “Restaurants” → Restaurants. “Change” and “View inventory” are visual placeholders.
- **Differences / remaining work:** The supplied screenshot predates the bottom tab bar added by Daniel in [PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/14), merged into `develop`. A refreshed screenshot is still needed. The greeting uses a larger text style than the reference. Editable context, inventory navigation and non-success states remain to be implemented; exact visual parity is not claimed.
- **Code:** [HomeView.swift](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Feature/Home/HomeView.swift); [Home implementation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/f5689dd); [Login-to-Home navigation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/2324d71).

### Evidence — 11 Comparison

<img width="320" alt="CampusMeal Comparison — native iOS Cook, Walk and Order alternatives" src="https://github.com/user-attachments/assets/40303187-a672-482e-b298-9d8fb0816fa6" />

[Open Comparison screenshot at original resolution](https://github.com/user-attachments/assets/40303187-a672-482e-b298-9d8fb0816fa6)

- **Purpose:** Compare meal alternatives using a consistent presentation of cost, time and recommendation rationale.
- **Platform / owner:** iOS / Swift — Carlos Poveda.
- **Design reference:** 11 Comparación in the linked CampusMealUI Figma file.
- **Applied UI/UX:** Inter text styles, orange emphasis for the recommended option, warm card surfaces, rounded metric chips, SF Symbols and visible Cook / Walk / Order labels.
- **Evidence shown:** A 45-minute / COP 20,000 / Vegetarian sample context. “Cook at home” is recommended with a score of 88, a 15-minute preparation time and COP 4,500 estimated cost. The explanation mentions two expiring ingredients and a 30-minute buffer. Walk and Order are also represented; the supplied capture shows only part of the Order card.
- **Recommendation behaviour:** A local heuristic scores sample candidates using budget fit, time fit and expiring-ingredient bonuses. “Confidence” is a score-based label, not a statistically calibrated probability. Live provider data and automatic context collection are not connected.
- **Navigation implemented in code:** Enter from Home and use the back action to return. “View recipe” and “Choose” are displayed but their actions are not implemented.
- **Differences / remaining work:** SF Symbols replace the reference Material icons as an iOS adaptation. Finish action destinations, verify the complete scrolling content and add relevant empty/error states. Exact visual parity is not claimed.
- **Code:** [ComparisonView.swift](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Feature/Decision/ComparisonView.swift); [Comparison implementation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/486cf44).

### Evidence block — 01 Login

- **Screen name / Figma frame:** 01 Login
- **Purpose:** Institutional authentication entry point
- **Platform and responsible member:** iOS / Swift — Daniel Vargas
- **Figma reference:** 01 Login in the CampusMealUI design linked in section 2.
- **Native screenshot:** [Login — native iOS](https://github.com/user-attachments/assets/c57bc4ad-12b1-4752-84f3-ef138f3266d7), also displayed in the table above.
- **Applied UI/UX:** `CampusMealColors.brand500` (button), `.neutral50` (background), `CampusMealTypography.headingXL/bodyM/labelM`, Inter font
- **Navigation:** Entry point of the app. “Log in” switches local state to show Home through [RootView.swift](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Navigation/RootView.swift). This is demo navigation, not real authentication.
- **States demonstrated:** static form with mock placeholder text; no validation/error states implemented yet
- **Issue / PR / commit:** `e9cb802` — "Update desing with fonts and typography"

### Evidence block — 09 Restaurantes

- **Screen name / Figma frame:** 09 Restaurantes / Nearby restaurants
- **Purpose:** Present nearby restaurant alternatives with cost/time and status information. The current list uses mock data; live discovery and ranking are not demonstrated.
- **Platform and responsible member:** iOS / Swift — Daniel Vargas
- **Figma reference:** 09 Restaurantes in the CampusMealUI design linked in section 2.
- **Native screenshot:** [Restaurants — native iOS](https://github.com/user-attachments/assets/23e0da30-cfd9-4534-a55f-69807dfdabf9), also displayed in the table above.
- **Applied UI/UX:** filter summary bar (`brand100`), status pills (`positive100`/`neutral100`), stat chips (`sand100`), recommendation box (`accent50`), Inter typography throughout
- **Navigation:** [PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/14) wires the back action and sends “View details” directly to Comparison. This is a prototype shortcut; a dedicated restaurant-detail screen is not present in that published revision.
- **States demonstrated:** open now / opens at [time] status states with mock data; no empty/loading/error states yet
- **Differences from Figma and rationale:** SF Symbols instead of Material Symbols icons (see section 3.3)
- **Issue / PR / commit:** `e9cb802` — "Update desing with fonts and typography"

## 5. Navigation fidelity

Reference: [MS6 navigational patterns](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/MS6#navigational-patterns).

| Pattern in the reference | Verification in the native prototype |
|---|---|
| Home / Inventory / Decide / Profile as peer tab destinations | Implemented by Daniel in [MainTabView.swift](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/0f43dd5494bc2a424725e58cf034dfc1cbf554e7/iOS/Navigation/MainTabView.swift), merged in PR #14. Inventory and Profile are placeholders in that published revision. Supplied screenshots predate this change. |
| Forward navigation and back within a flow | Implemented in Swift code: Login → Home → Comparison or Restaurants; Comparison includes a back action. Static screenshots do not verify all interactions. |
| Context → location permission → restaurants → detail → comparison | Partial Swift flow: Home links to Restaurants and Comparison. Context editing, location permission flow, restaurant details and recipe/selection destinations are not implemented. |
| Loading, no results, denied location, offline and session-expired states | Not demonstrated by the supplied evidence; the current Swift views present sample-data states. |

## 6. Architecture and repository evidence

### 6.1 Pattern and source mapping

**Android — implemented MVVM with repositories.** Compose screens forward actions to ViewModels, which expose StateFlow and depend on repositories. AppContainer supplies dependencies. The detailed source mapping is in section 8.

**iOS — current published prototype and target pattern.** RootView owns demo login state, MainTabView owns tab composition, feature views display local sample data, and ComparisonView includes its local Recommender. This revision is a SwiftUI prototype with local state; a complete ViewModel layer is not yet present. **MVVM is the target architecture**, with shared context/inventory state and recommendation calculation separated from the views. The local refactor must be validated and published before it is counted as implemented.

### 6.2 Component diagram — published iOS prototype

```mermaid
flowchart TD
  Root[RootView: demo login state] --> Login[LoginView]
  Root --> Tabs[MainTabView]
  Tabs --> Home[HomeView]
  Tabs --> Inventory[Inventory placeholder]
  Tabs --> Compare[ComparisonView]
  Tabs --> Profile[Profile placeholder]
  Home --> Restaurants[RestaurantsView]
  Home --> Compare
  Restaurants --> Compare
  Compare --> Scoring[Local Recommender]
  Scoring --> Samples[Mock options and inventory]
  Home --> Tokens[Shared colors and Inter typography]
  Restaurants --> Tokens
  Compare --> Tokens
```

**Rationale:** this diagram separates navigation, screens, styling and local calculation without inventing a backend connection. It also exposes the remaining coupling: comparison state and scoring definitions are still colocated with the feature view.

### 6.3 Class diagram — published comparison model

```mermaid
classDiagram
  class MealOption {
    id
    title
    mode
    price
    minutes
    ingredientTags
  }
  class InventoryItem {
    id
    name
    daysUntilExpiration
  }
  class MealMode {
    cook
    walk
    order
  }
  class Recommender {
    score(option, budget, availableMinutes, inventory)
  }
  class ComparisonView
  ComparisonView ..> MealOption : presents
  ComparisonView ..> Recommender : ranks
  Recommender ..> InventoryItem : expiration bonus
  Recommender ..> MealOption : scores
  MealOption --> MealMode
```

**Rationale:** options retain cost, duration and cooking ingredients; inventory items supply expiration information to the heuristic. These are local demo types, not database tables. A future ViewModel should own the shared context and derived presentation data.

### 6.4 Deployment diagram — current demo versus planned system

```mermaid
flowchart LR
  subgraph IOS[Current iPhone or iOS Simulator]
    App[CampusMeal SwiftUI app]
    Memory[In-memory demo session]
    Data[Bundled sample data]
    App --> Memory
    App --> Data
  end
  subgraph Planned[Planned shared server deployment]
    API[NestJS REST API]
    DB[(PostgreSQL)]
    Providers[Restaurant and routing providers]
    API --> DB
    API --> Providers
  end
  App -. Planned HTTPS integration .-> API
```

**Rationale:** the iOS demo currently runs locally. The shared API/database/provider design is the Sprint 2 target; no deployed hostname, working iOS backend integration or production authentication is asserted. Android includes API and Room repository code, but a successful server deployment was not verified in this review.

### 6.5 Collaboration links and responsibilities

| Work | Evidence | Status / next owner |
|---|---|---|
| Home / Comparison — Carlos | [Issue #8](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/8), [Issue #9](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/9), [PR #12](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/12) | Original screens have code and screenshots on this page |
| Login / Restaurants / tabs — Daniel | [Issue #3](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/3), [Issue #4](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/4), [Issue #13](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/13), [PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/14) | Tabs merged to develop; refresh native evidence |
| Wiki work | [Issue #7](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/7), [Issue #10](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/10) | Documentation updated; partner checks final evidence |
| Swift milestone | [MS7 milestone](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/milestone/1) | GitHub due date: September 19, 2026. This does not replace the course submission cutoff |
| Swift project board | [Repository Projects](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/projects) | No specific populated board verified; Carlos and Daniel should link the board used by the team |
| Android backlog | [Kotlin issues](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues), [Kotlin Projects](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/projects) | JP / Natalia maintain Android evidence and task ownership |
| Shared system design | [Sprint 2 architecture](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-2) | Design reference; distinguish proposed services from implemented code |
| Peer review | [PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/14) | Merged, but no submitted review appeared in the reviews endpoint when checked. Do not treat merge status as proof of peer review |

The suggested final review is Carlos checking Daniel’s screens/navigation and Daniel checking Carlos’s screens and documentation. This is a proposed review split, not a claim that either review has happened.

## 7. Delivery status and remaining actions

Four iOS screen captures are documented: Home and Comparison (Carlos), Login and Restaurants (Daniel). Daniel’s newer tab-navigation code is also linked. The earlier iOS baseline compiled for the simulator; the new local refactor is not included in that verification claim. Android has source evidence for its implemented screens, but native screenshots are still needed.

- [x] Smart-feature and CAS value explanations distinguish sample behaviour from planned integrations.
- [x] Four supplied iOS screenshots are linked with responsibility and code references.
- [x] Android implementation, colors, typography and architecture have verified source links.
- [x] Component, class and deployment diagrams include rationale and implementation boundaries.
- [x] Known differences and unfinished navigation/actions are explicitly documented.
- [x] Repository, issue, milestone and pull-request links are supplied.
- [ ] Android team: supply native screenshots for its selected completed screens; Home/Comparison placeholders do not count as finished Figma views.
- [ ] Carlos / Daniel: capture the updated tab navigation and finish or explicitly delimit the remaining iOS action destinations.
- [ ] Team: confirm the required 2 × X screen count and platform allocation against the original MS7 activity description. Four iOS screenshots alone do not prove the overall requirement is met.
- [ ] Team: complete and record peer review; link the populated project board.
- [ ] Design owners: verify final Figma fidelity, enlarged text and end-to-end navigation on devices/simulators.
- [ ] Submission owner: send the final wiki URL in Bloque Neón and retain the submission receipt. Submission has not been performed through this wiki edit.

## 8. Android implementation evidence — MS7

Source review: commit `9fc59468e57b10740d58acbc7993d1f5106eae1f`. These links establish implementation scope; they do not replace native-device screenshots or a successful runtime test.

| Feature | Verified source implementation | Remaining evidence or limitation |
|---|---|---|
| Login and registration | [AuthScreens.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/auth/AuthScreens.kt) observes [AuthViewModel.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/auth/AuthViewModel.kt) state. Includes field validation, loading, invalid credentials, registration errors and connection-error messages. | Backend authentication success and native screenshots have not been verified in this review. |
| Inventory | [InventoryScreen.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/inventory/presentation/InventoryScreen.kt) renders content, loading, empty, offline-cache, error and unauthorized states. [InventoryViewModel.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/inventory/presentation/InventoryViewModel.kt) delegates data access to the inventory repository. | Add, Edit and Consume callbacks currently default to empty actions and are not supplied by the navigation graph. Runtime screenshots remain necessary. |
| Set context | [SetContextScreen.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/SetContextScreen.kt) supports time, budget, dietary preferences and delivery preference. [ContextViewModel.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/ContextViewModel.kt) validates and builds a restaurant-search request with location and request time. | Capture the completed form and an invalid-input state on Android. |
| Location permission and fallback | [LocationContextScreen.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/LocationContextScreen.kt) requests Android permission and presents allowed, denied, unavailable and manual-campus states. [LocationContextViewModel.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/LocationContextViewModel.kt) uses [FusedLocationProvider.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/core/location/FusedLocationProvider.kt) and offers manual campus selection. | Device permission behavior has source evidence but was not exercised in this review. |
| Restaurant results | [RestaurantResultsPrototypeScreen.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/context/RestaurantResultsPrototypeScreen.kt) filters four static restaurant entries by time, budget, dietary preferences and delivery. It includes an empty-results state. | This screen does not query the restaurant repository. Walking times are fixed sample values, not live distances computed from device location. |
| Home, Comparison and Profile | [CampusMealNavHost.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/navigation/CampusMealNavHost.kt) connects the implemented routes. | Home is explicitly `HomePlaceholder`; Decision/Comparison and Profile use `RoutePlaceholder`. These are not completed Figma screens. |

### Android architecture: MVVM with repositories

The implemented Android presentation pattern is **Model–View–ViewModel (MVVM)**. Compose screens render observable state and forward user actions to ViewModels. ViewModels expose `StateFlow` and delegate data operations to repository interfaces. Data implementations handle remote APIs or local storage. [AppContainer.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/app/AppContainer.kt) supplies these dependencies through constructors and ViewModel factories.

Concrete example: `InventoryScreen → InventoryViewModel → InventoryRepository → OfflineFirstInventoryRepository`. The screen observes state; the ViewModel decides which loading/content/error state to expose; the repository manages API and cache access. This separation keeps rendering independent of transport and storage details.

```mermaid
flowchart LR
  View["Compose screen"] -->|"User action"| VM["ViewModel"]
  VM -->|"StateFlow UI state"| View
  VM --> Repo["Repository interface"]
  Repo --> API["Retrofit API implementation"]
  Repo --> Cache["Room cache where applicable"]
  Container["AppContainer"] -.-> VM
  Container -.-> Repo
```

This is an evidence-based pattern diagram, not a claim that every planned feature is complete. In particular, [CompareMealOptionsUseCase.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/feature/decision/domain/CompareMealOptionsUseCase.kt) and its repository exist, but the comparison route still renders a placeholder. The default analytics tracker is a no-op and session storage is in memory.

### Android visual implementation

- **Colors:** [Color.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/core/designsystem/Color.kt) defines orange `#E6791C`, yellow `#F1C002`, terracotta `#984511`, sand `#D3BDA6` and light gray `#F3F5F4`, with semantic surface, text and status tokens.
- **Typography:** [Type.kt](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/app/src/main/java/com/campusmeal/android/core/designsystem/Type.kt) maps the Inter type scale to Material 3 typography with `sp` sizes. Regular, Medium, SemiBold and Bold font files are bundled in `res/font`; the [Inter license](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/blob/9fc59468e57b10740d58acbc7993d1f5106eae1f/android/licenses/Inter-OFL.txt) is included.
- **Icons and illustrations:** reviewed authentication, inventory and location screens contain text/Canvas-drawn marks. Do not label these as imported Material Symbols assets without additional source evidence.
- **Verification still required:** native screenshots for the submitted Android views, side-by-side Figma comparison, enlarged-font checks and actual navigation/permission demonstrations. Source definitions alone do not prove visual fidelity.

### Context-aware value demonstrated in source

The context form accepts a user’s available time, spending limit, diet and delivery preference, and the prototype restaurant list changes accordingly. Location can come from the Android provider or a manually selected campus. This supports the intended CampusMeal benefit of reducing unsuitable meal options. The current prototype restaurant filter does not yet use location to recalculate travel times; that part of the value proposition remains planned.
