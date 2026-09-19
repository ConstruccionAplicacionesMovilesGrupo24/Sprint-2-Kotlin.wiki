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
| Android / Kotlin | Evidence not yet provided on this page |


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
| Android / Kotlin | Evidence not yet provided on this page | To be documented by the Kotlin team |


## 4. Native screen evidence

| Figma reference | What to demonstrate | Android / Kotlin evidence | iOS / Swift evidence | Owner / issue |
|---|---|---|---|---|
| 05 Home | Context summary, expiring ingredients and entry to Comparison / Restaurants; bottom tabs are not implemented | Not yet documented | [Native screenshot](https://github.com/user-attachments/assets/49686a6d-a308-48a4-9439-6711bd60b34a) · [Swift code](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Feature/Home/HomeView.swift) | Carlos Poveda · [f5689dd](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/f5689dd) |
| 08 Configurar contexto / Set context | Form controls, budget/time inputs, selection states and primary action | Not yet documented | Not implemented in the reviewed Swift version | Owner / scope to confirm |
| 09 Restaurantes / Restaurants | Restaurant cards, cost/time information and navigation to detail | Not yet documented | <img width="180" alt="RestaurantsView" src="https://github.com/user-attachments/assets/23e0da30-cfd9-4534-a55f-69807dfdabf9" /> | Swift -> Daniel, commit [`e9cb802`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/e9cb802) |
| 11 Comparación / Comparison | Cook / Walk / Order alternatives, scores, cost/time and recommendation rationale | Not yet documented | [Native screenshot](https://github.com/user-attachments/assets/40303187-a672-482e-b298-9d8fb0816fa6) · [Swift code](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/blob/main/iOS/Feature/Decision/ComparisonView.swift) | Carlos Poveda · [486cf44](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/486cf44) |
| 01 Login | Institutional email/password auth form, brand colours, typography | N/A | <img width="180" alt="LoginView" src="https://github.com/user-attachments/assets/c57bc4ad-12b1-4752-84f3-ef138f3266d7" /> | Swift -> Daniel, commit [`e9cb802`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/e9cb802) |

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
- **Differences / remaining work:** The bottom tab bar from the design is absent. The greeting uses a larger text style than the reference. Editable context, inventory navigation and non-success states remain to be implemented; exact visual parity is not claimed.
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
- **Navigation:** back chevron (not yet wired), "View details" button (not yet wired — pending restaurant detail screen / BQ work in Sprint 2)
- **States demonstrated:** open now / opens at [time] status states with mock data; no empty/loading/error states yet
- **Differences from Figma and rationale:** SF Symbols instead of Material Symbols icons (see section 3.3)
- **Issue / PR / commit:** `e9cb802` — "Update desing with fonts and typography"

## 5. Navigation fidelity

Reference: [MS6 navigational patterns](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/MS6#navigational-patterns).

| Pattern in the reference | Verification in the native prototype |
|---|---|
| Home / Inventory / Decide / Profile as peer tab destinations | Not implemented in the reviewed Swift version: Home / Inventory / Decide / Profile tabs are absent. |
| Forward navigation and back within a flow | Implemented in Swift code: Login → Home → Comparison or Restaurants; Comparison includes a back action. Static screenshots do not verify all interactions. |
| Context → location permission → restaurants → detail → comparison | Partial Swift flow: Home links to Restaurants and Comparison. Context editing, location permission flow, restaurant details and recipe/selection destinations are not implemented. |
| Loading, no results, denied location, offline and session-expired states | Not demonstrated by the supplied evidence; the current Swift views present sample-data states. |

## 6. Related architecture and repository work

- [Existing Sprint 2 architecture documentation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-2)
- [Kotlin issues](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues)
- Swift repository: [`Sprint-2-Swift`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift) [Swift issues](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues)
- Components, deployment and class diagrams with rationale: **PENDING verification / links**
- Architectural pattern: **Still requires documentation and code mapping for each platform.** The reviewed Swift code uses SwiftUI views, a RootView for navigation/state, shared design tokens and a local comparison heuristic. This alone does not establish a completed MVC or MVVM implementation.
- GitHub Projects, milestones, deadlines and peer-reviewed PRs: **PENDING links**

## 7. Completion checklist

**Evidence update:** Four iOS screens are documented: Home and Comparison (Carlos), Login and Restaurants (Daniel). The reviewed team Swift project compiled successfully for the iOS Simulator on September 18, 2026. The supplied screenshots provide visual evidence; they do not establish that all interactions work. Android evidence, the final screen count and architecture/collaboration requirements still need team verification.

- [x] Smart-feature and CAS value explanations distinguish implemented demo behaviour from planned integrations.
- [ ] The screen count and platform scope are confirmed.
- [ ] Native screens apply the Figma colours, Inter typography, icons, imagery and navigation.
- [ ] Every included screen has real native evidence and a responsible member.
- [x] Known Swift differences and unfinished actions are documented for Home and Comparison.
- [ ] Code, architecture and collaboration links are available.
- [ ] All PENDING fields are resolved or replaced with an explicit, accurate limitation.
- [ ] The wiki link is submitted in Bloque Neón before the deadline.