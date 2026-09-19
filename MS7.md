# MS7 — CampusMeal

## 1. Value proposition extension

Reference: [MS6 value proposition](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/MS6#value-proposition).

| Required explanation | Team response | Supporting screen / evidence |
|---|---|---|
| How do smart features generate value? | PENDING: explain how comparing Cook / Walk / Order helps students balance cost, time and ingredients close to expiration. Distinguish planned logic from implemented functionality. | PENDING |
| How do context-aware (CAS) features generate value? | PENDING: explain how location, current time, available time, budget and preferences change the alternatives offered and benefit the user. | <img width="180" alt="RestaurantsView" src="https://github.com/user-attachments/assets/bd70ddee-787f-4e23-b3cd-d83af4ec92f6" /><br>In the Restaurants view, walking time and total time are estimated using the user's current location — a direct example of context changing what's shown to the user. |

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
| Android / Kotlin | PENDING |


### 3.3 Icons, images and components

- Comparison: Material Symbols Rounded, outlined, weight 400, 24 × 24 — `skillet` (Cook), `directions_walk` (Walk), `delivery_dining` (Order), with visible text labels.
- Preserve the shared Home / Inventory / Decide / Profile navigation symbols from the design. Not all existing icons belong to the Material Symbols library.
- Reproduce the appropriate Button, TextField, Chip, UrgencyBadge, StatusPill, AppBar and BottomNav components.
- Preserve the design's illustrative artwork. Any new photographs need an appropriate licence and source; missing photographs should have the specified neutral fallback.
- Keep price, time and distance outside imagery. Explain status through text and symbols as well as colour.

**Native assets, licences and component screenshots:**

| Platform | Typeface / icon set | Licence |
|---|---|---|
| iOS / Swift | Inter + SF Symbols<br>See 3.2 | Apple System Icon License, platform-restricted to Apple devices<br><img width="200" alt="SF Symbols usage" src="https://github.com/user-attachments/assets/6154fbc9-9e7c-456e-88d5-3fb5d9572f2d" /> |
| Android / Kotlin | PENDING | PENDING |


## 4. Native screen evidence

| Figma reference | What to demonstrate | Android / Kotlin evidence | iOS / Swift evidence | Owner / issue |
|---|---|---|---|---|
| 05 Home | Visual hierarchy, overview cards, actions and bottom navigation | PENDING screenshot + code link | PENDING screenshot + code link | PENDING |
| 08 Configurar contexto / Set context | Form controls, budget/time inputs, selection states and primary action | PENDING screenshot + code link | PENDING screenshot + code link | PENDING |
| 09 Restaurantes / Restaurants | Restaurant cards, cost/time information and navigation to detail | PENDING screenshot + code link | <img width="180" alt="RestaurantsView" src="https://github.com/user-attachments/assets/23e0da30-cfd9-4534-a55f-69807dfdabf9" /> | Swift -> Daniel, commit [`e9cb802`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/e9cb802) |
| 11 Comparación / Comparison | Cook / Walk / Order alternatives, icons and comparison hierarchy | PENDING screenshot + code link | PENDING screenshot + code link | PENDING |
| 01 Login | Institutional email/password auth form, brand colours, typography | N/A | <img width="180" alt="LoginView" src="https://github.com/user-attachments/assets/c57bc4ad-12b1-4752-84f3-ef138f3266d7" /> | Swift -> Daniel, commit [`e9cb802`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/e9cb802) |
Add rows for every additional view included in the agreed scope. This wiki belongs to the Kotlin repository; link the corresponding Swift wiki and code when available.

### Evidence block — duplicate for each implemented screen

- **Screen name / Figma frame:** PENDING
- **Purpose:** PENDING
- **Platform and responsible member:** PENDING
- **Figma reference image:** PENDING — attach a labelled design image
- **Native screenshot:** PENDING — attach the actual simulator/device screenshot
- **Applied UI/UX:** PENDING — identify colours, text styles, icons, images and components used
- **Navigation:** PENDING — entry point, actions, destination and back behaviour
- **States demonstrated:** PENDING — distinguish implemented states from mock data or planned states
- **Differences from Figma and rationale:** PENDING
- **Issue / PR / commit:** PENDING

### Evidence block — 01 Login

- **Screen name / Figma frame:** 01 Login
- **Purpose:** Institutional authentication entry point
- **Platform and responsible member:** iOS / Swift — Daniel Vargas
- **Figma reference image:** attach `Figma mockups/01 Login.png`
- **Native screenshot:** PENDING — attach real screenshot
- **Applied UI/UX:** `CampusMealColors.brand500` (button), `.neutral50` (background), `CampusMealTypography.headingXL/bodyM/labelM`, Inter font
- **Navigation:** entry point of the app; "Log in" button currently a mock action (no real navigation yet — pending Sprint 2)
- **States demonstrated:** static form with mock placeholder text; no validation/error states implemented yet
- **Issue / PR / commit:** `e9cb802` — "Update desing with fonts and typography"

### Evidence block — 09 Restaurantes

- **Screen name / Figma frame:** 09 Restaurantes / Nearby restaurants
- **Purpose:** Browse nearby restaurants ranked by fit (time, budget, preferences)
- **Platform and responsible member:** iOS / Swift — Daniel Vargas
- **Figma reference image:** attach `Figma mockups/09 Restaurantes.png`
- **Native screenshot:** PENDING — attach real screenshot
- **Applied UI/UX:** filter summary bar (`brand100`), status pills (`positive100`/`neutral100`), stat chips (`sand100`), recommendation box (`accent50`), Inter typography throughout
- **Navigation:** back chevron (not yet wired), "View details" button (not yet wired — pending restaurant detail screen / BQ work in Sprint 2)
- **States demonstrated:** open now / opens at [time] status states with mock data; no empty/loading/error states yet
- **Differences from Figma and rationale:** SF Symbols instead of Material Symbols icons (see section 3.3)
- **Issue / PR / commit:** `e9cb802` — "Update desing with fonts and typography"

## 5. Navigation fidelity

Reference: [MS6 navigational patterns](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/MS6#navigational-patterns).

| Pattern in the reference | Verification in the native prototype |
|---|---|
| Home / Inventory / Decide / Profile as peer tab destinations | PENDING — verify selected state and tab behaviour |
| Forward navigation and back within a flow | PENDING — check the actual Figma destinations; document omitted screens |
| Context → location permission → restaurants → detail → comparison | PENDING — identify which steps are implemented in the selected scope |
| Loading, no results, denied location, offline and session-expired states | PENDING — show applicable states and recovery actions; do not claim missing ones |

## 6. Related architecture and repository work

- [Existing Sprint 2 architecture documentation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/wiki/SPRINT-2)
- [Kotlin issues](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues)
- Swift repository: [`Sprint-2-Swift`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift) [Swift issues](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues)
- Components, deployment and class diagrams with rationale: **PENDING verification / links**
- Architectural pattern implemented per platform: **PENDING code evidence**
- GitHub Projects, milestones, deadlines and peer-reviewed PRs: **PENDING links**

## 7. Completion checklist

- [ ] The team has completed the smart-feature and CAS value explanations.
- [ ] The screen count and platform scope are confirmed.
- [ ] Native screens apply the Figma colours, Inter typography, icons, imagery and navigation.
- [ ] Every included screen has real native evidence and a responsible member.
- [ ] Differences between design and implementation are documented.
- [ ] Code, architecture and collaboration links are available.
- [ ] All PENDING fields are resolved or replaced with an explicit, accurate limitation.
- [ ] The wiki link is submitted in Bloque Neón before the deadline.