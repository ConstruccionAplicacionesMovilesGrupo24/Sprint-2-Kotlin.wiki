## Value Proposition

**CampusMeal helps university students choose the most convenient meal option according to their current situation.** The application compares cooking with available ingredients, walking to a nearby restaurant, and ordering food by considering factors such as total cost, estimated time, distance, restaurant information, and ingredients close to expiration.

### Value Delivered

- Reduces the time and effort required to decide what and where to eat.
- Helps students control their food expenses.
- Encourages the use of ingredients before they expire.
- Provides recommendations adapted to the user's location, available time, budget, and food preferences.
- Brings information about home ingredients and nearby food options into one decision-making process.

### What Makes CampusMeal Different?

Existing solutions usually address only one part of the problem. Restaurant and delivery applications focus on ordering food, map applications show nearby places, and pantry applications track ingredients at home. Users must consult several applications and compare the information themselves.

CampusMeal integrates these alternatives into a single comparison and recommends the option that best fits the student's current context. Its main differentiating element is the ability to evaluate **cooking, walking to a restaurant, and ordering food at the same time**, using a combination of personal, contextual, and food-related information.

### Value Proposition Statement

> For university students who need to make quick and affordable meal decisions, CampusMeal is a context-aware mobile application that compares cooking, walking to a nearby restaurant, and ordering food based on total cost, estimated time, location, preferences, and ingredients close to expiration. It provides a unified and personalized recommendation that existing restaurant, delivery, map, and pantry applications do not offer independently.


##  UI/UX design

The UI/UX design of CampusMeal aims to support fast and low-effort meal decisions while maintaining a visual identity closely related to food, freshness, comfort, and everyday university life.

The interface should remain simple and readable because CampusMeal is expected to be used in contexts where students may have limited time and attention, such as between classes, while walking around campus, or while deciding what to eat at home.

### Colour palette

<img width="360" height="360" alt="image" src="https://github.com/user-attachments/assets/d0adc678-cd44-4fa8-9b5b-b8b93e0e7796" />

The CampusMeal colour palette was selected to create a visual identity associated with **food, warmth, freshness, comfort, and simplicity**.

Because food is at the core of the application, warm and earthy tones were prioritized. These colours are commonly used in food-related visual communication because they can evoke familiar ingredients, home-style meals, freshness, and energy.

The palette is also intended to help differentiate important interface elements such as calls to action, recommendations, warnings, cards, and background surfaces.

---

### Warm Accent Colours

<img width="176" height="103" alt="image" src="https://github.com/user-attachments/assets/d18b63be-1966-4d60-9581-60cab66bc815" />

**Orange (e.g., bright orange):** Orange is used as one of the main accent colours in CampusMeal.

It communicates a friendly, energetic, and approachable visual tone and is commonly associated with foods such as pumpkins, sweet potatoes, oranges, and cheese.

Within the application, orange can be used for:

- Primary calls to action.
- Selected options.
- Important recommendation elements.
- Buttons related to meal decisions.
- Highlights that require the user's attention without representing an error.

**Yellow (e.g., lemon yellow):** Yellow introduces brightness and freshness into the interface.

It can visually evoke ingredients such as lemons, bananas, corn, or mangoes and helps create a more energetic and positive appearance.

Within CampusMeal, yellow can be used for:

- Secondary highlights.
- Expiration-related warnings that are not yet critical.
- Recommendation indicators.
- Informational labels.
- Visual emphasis on important but non-dangerous information.

Because strong yellow tones may reduce text readability, they should generally be used as backgrounds, accents, or indicators rather than for large amounts of text.

---

### Earthy and Neutral Colours

Earthy tones bring a sense of warmth, comfort, and tradition, often evoking memories of home-cooked meals.

<img width="266" height="98" alt="image" src="https://github.com/user-attachments/assets/1407c17c-a630-4e2a-b85c-bfd80c81784d" />

**Brown (e.g., saddle brown):** Brown creates a warmer and more grounded appearance. It can be associated with foods such as bread, coffee, chocolate, grains, and roasted ingredients.

Within the application, brown can be used for:

- Secondary interface elements.
- Icons.
- Section labels.
- Decorative elements related to food inventory or recipes.

**Beige (e.g., wheat):** Beige provides a neutral and comfortable base that complements the stronger orange and yellow accents.

It is suitable for:

- Card backgrounds.
- Secondary surfaces.
- Containers.
- Areas where visual contrast is needed without introducing another strong colour.

Using beige also reduces the visual intensity of the interface and helps the food-related accent colours remain noticeable.


**White:** White is used to maintain simplicity, cleanliness, and visual separation between interface elements.

Within CampusMeal, white is useful for:

- Main content backgrounds.
- Cards.
- Text areas.
- Modal windows.
- Creating sufficient visual contrast around coloured elements.

---

### Intended Use of the Palette

| Colour | Main Purpose | Possible UI Elements |
|---|---|---|
| **Orange** | Primary action and emphasis | Main buttons, selected alternatives, recommendation highlights |
| **Yellow** | Secondary emphasis and warnings | Expiration notices, tags, informational indicators |
| **Brown** | Warm supporting colour | Icons, labels, recipe or inventory elements |
| **Beige** | Neutral supporting surface | Cards, containers, secondary backgrounds |
| **White** | Clarity and visual balance | Main backgrounds, cards, content areas |

The palette should not be used only for decorative purposes. Colours must have a consistent meaning throughout the application so users can quickly recognize actions, warnings, recommendations, and informational content.

Important states should also **not depend exclusively on colour**. For example, an expiration warning should combine colour with an icon, text label, or remaining-day indicator. This improves accessibility and makes the interface easier to understand for users with colour-vision limitations.

---

### Design Rationale

The final combination of warm accent colours, earthy tones, and neutral backgrounds supports the main goals of CampusMeal's interface: helping students make meal decisions quickly while maintaining a visual identity connected to food and everyday eating experiences.

Orange and yellow provide energy and emphasis for the most important actions, while brown and beige introduce warmth and familiarity. White and neutral surfaces preserve readability and prevent the application from becoming visually overwhelming.

Overall, the palette is intended to create a **friendly, food-oriented, and easy-to-navigate interface** while still supporting usability and accessibility. Since CampusMeal may be used under time pressure, outdoors, or while the user is moving around campus, visual hierarchy and readability remain more important than decorative colour use. For this reason, the selected colours will be applied consistently to guide attention, communicate interface states, and help users identify the most relevant information when deciding what or where to eat.

***

### Fonts

**Primary typeface: Inter.** CampusMeal uses the typography scale already defined in the Figma **Fundamentos** frame. The same family is used for headings, body text and labels so that the meal alternatives share a consistent visual hierarchy.

#### Typography scale

Sizes and line heights below are Figma values in pixels.

| Existing text style | Size / line height | Weight | Intended role |
|---|---|---|---|
| Display/L | 32 / 40 | Bold | Main display heading |
| Heading/XL | 24 / 32 | Bold | Large screen heading |
| Heading/L | 20 / 28 | Semibold | Main heading |
| Heading/M | 17 / 24 | Semibold | Section heading |
| Body/L | 16 / 24 | Regular | Main body content |
| Body/M | 15 / 22 | Regular | Supporting body content |
| Body/S | 13 / 18 | Regular | Compact descriptions |
| Label/L | 16 / 20 | Semibold | Prominent action label |
| Label/M | 14 / 18 | Medium | Standard label |
| Label/S | 12 / 16 | Semibold | Compact label |
| Caption | 11 / 14 | Medium | Supplementary caption |

#### Rationale and use

Larger and heavier headings establish the reading order, while regular body text keeps descriptions easy to scan. Consistent labels help users recognize actions across screens. Cost, time and expiration information should remain prominent enough to compare; small captions are reserved for supplementary information. Long text and enlarged text should be checked for clipping in the native implementations.

The reference follows the existing design system rather than introducing a second set of text styles. [View Fonts, Icons and Images in Figma](https://www.figma.com/design/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?node-id=79-487).

Typeface source and licence: [Inter — SIL Open Font License](https://rsms.me/inter/).

***

### Icons and images

#### Comparison icons

The **11 Comparación** screen uses three **Material Symbols Rounded** icons to distinguish the main meal alternatives. Each icon is a 24 × 24 vector with an outlined appearance and weight 400. The rounded shapes and warm brown colour complement the existing CampusMeal palette.

| Alternative | Symbol | Meaning |
|---|---|---|
| Cook at home | skillet | Prepare food using available ingredients |
| Walk | directions_walk | Walk to a nearby restaurant |
| Order | delivery_dining | Order food for delivery |

The icons accompany the existing text labels; they do not replace the explanations, estimated costs or times. [View the updated comparison screen](https://www.figma.com/design/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?node-id=24-288).

#### Existing navigation and status indicators

The shared navigation components retain their Home, Inventory, Decide and Profile symbols with visible labels. Expiration indicators combine shapes, colour and text such as **Due today** or **Due in 2 days**. These existing symbols are distinct from the three added Material Symbols; this section does not claim that all prototype icons come from that library.

For implementation, icon-only controls need accessible names. Decorative icons next to equivalent text should avoid duplicate screen-reader announcements. Important states should continue to be understandable without colour alone.

#### Images

The current restaurant artwork is illustrative and is not a photograph of an actual dish. When food photographs are introduced, they should be owned by the team or used under an appropriate licence, with their source recorded. Generic imagery should not be presented as a photograph of a specific restaurant's food.

Use a consistent crop for comparable cards. Keep cost, time and distance outside imagery so that they remain readable. When a photograph is unavailable, use a neutral placeholder with **Photo unavailable**. Meaningful images need accessible descriptions; decorative artwork should not distract from the meal decision.

[View the visual reference and image guidelines](https://www.figma.com/design/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?node-id=79-487). Icon source and licence: [Google Material Symbols — Apache License 2.0](https://developers.google.com/fonts/docs/material_symbols).

***

### UI prototype

CampusMeal's UI/UX design is delivered as a high-fidelity, interactive Figma prototype — not static mockups. It has 20 connected screens, all built from the shared component library (Button, TextField, Chip, UrgencyBadge, StatusPill, AppBar, BottomNav) and the colour/typography tokens defined in the **Fundamentos** page, so every screen shares one consistent visual system.

[View the interactive prototype](https://www.figma.com/proto/n5XwiFX9JwaGvr9pkhoO0L/CampusMealUI?page-id=0%3A1&node-id=18-9&p=f&viewport=111%2C-128%2C0.27&t=k0wz2rOL6PgZfBjn-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=18%3A9&show-proto-sidebar=1)


The 20 screens cover the full journey, not just the happy path:

<img width="1472" height="2596" alt="00-all-screens-overview" src="https://github.com/user-attachments/assets/6881d183-1ea8-43f2-b789-156997c8ca93" />

| Group | Screens |
|---|---|
| Onboarding & auth | 01 Login · 02 Register · 03 Preferences · 04 Location permission |
| Core loop | 05 Home · 06 Inventory · 07 Add item · 08 Set context · 09 Restaurants · 10 Restaurant detail · 11 Comparison |
| Account | 12 Profile |
| Location edge states | 13 Location granted · 14 Location denied |
| Data/availability edge states | 15 Empty inventory · 16 No results · 17 Loading recommendation · 18 Routes unavailable |
| Connectivity/session edge states | 19 Offline with cache · 20 Session expired |

The edge-case screens exist because Sprint 2's business questions (BQ2, BQ4, BQ5, BQ8) all depend on live data — location, routing, and the backend's recommendation scoring — that can be slow, unavailable, or fail. The prototype documents what the interface does in each of those failure modes, not only when everything works.

<img width="390" height="844" alt="01-login" src="https://github.com/user-attachments/assets/0ff3d837-ccef-421a-a7f6-30020e517e5c" />

<img width="390" height="844" alt="05-home-tabbar" src="https://github.com/user-attachments/assets/21aaf865-5c87-4424-a67a-ecaf4ade411a" />
***

### Navigational patterns

The prototype's screen-to-screen connections were inspected directly in Figma (via each button's actual configured interaction), so the patterns below describe what is really wired, not an idealized version.

**1. Stack push, with native back**
The primary flow — Login → Register → Preferences → Home, and inside Home: Home → Set context → Location permission → Restaurants → Restaurant detail → Comparison — uses push transitions. Every pushed screen's back chevron is wired as a native "back" action, returning one level up the stack rather than to a hardcoded screen, matching standard iOS/Android back behaviour.

<img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/f49c626a-eccd-4bb0-a0a4-a4e9e46e784f" />

**2. Tab bar — peer navigation, not a stack**
Home / Inventory / Decide / Profile in the bottom tab bar use a dissolve transition rather than push. This is deliberate: switching tabs moves between sibling destinations at the same level of the app, with no back-stack between them — exactly how native tab bars behave.

**3. Auto-navigation on async completion**
The "17 Loading recommendation" screen advances to "11 Comparison" automatically after a timeout, with no user action required. This models the real wait for the backend's cook/walk/order scoring (BQ5) to finish calculating.

<img width="390" height="844" alt="17-loading" src="https://github.com/user-attachments/assets/6dca0e3f-de2f-4820-b753-1ae36f8b96f6" />

<img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/c0624993-45a8-45f9-b8a6-0d6167fb14f8" />

**4. Full-screen state takeovers**
"20 Session expired" and "19 Offline with cache" replace Home via dissolve instead of push. Both represent the *same screen slot* in a different state — an interstitial or system-level condition — rather than a new place in the app's information architecture. Session expired offers two exits: "Log in" (back to Login) or "Continue offline" (into the offline-with-cache state).

<img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/00b28f24-d17d-4995-9119-8279d178a196" />

<img width="390" height="844" alt="image" src="https://github.com/user-attachments/assets/2dafd018-8871-48b0-be44-0321439edd86" />

**5. Recovery loops from edge states**
Each edge-case screen provides a path back into the normal flow once its blocking condition is resolved: "16 No results" can widen the filters, change filters, or fall back to what can be cooked at home; "18 Routes unavailable" can retry the route calculation or continue with partial data; "14 Location denied" can retry location or fall through to "16 No results."

<img width="390" height="844" alt="16-no-results" src="https://github.com/user-attachments/assets/28e9616e-5ae8-435c-9f71-a23a0d08689e" />

**Summary table**

| From | Trigger | Destination | Transition |
|---|---|---|---|
| 01 Login | Log in | 05 Home | Push |
| 01 Login | Create account | 02 Register | Push |
| Any tab item | Tap | 05 Home / 06 Inventory / 08 Set context / 12 Profile | Dissolve |
| Any pushed screen | Back chevron | Previous screen | Back |
| 17 Loading recommendation | Timeout | 11 Comparison | Dissolve (auto) |
| 12 Profile | Log out | 01 Login | Dissolve |
| 20 Session expired | Log in / Continue offline | 01 Login / 19 Offline with cache | Dissolve |