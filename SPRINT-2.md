# Sprint 2

# 1. Implemented Business Questions

The selected questions prioritize the core CampusMeal experience: reducing food waste, finding contextually suitable restaurants, comparing meal alternatives, and evaluating the effectiveness of recommendation explanations. This scope also connects the user-facing Type 2 questions with the analytics pipeline used to support product decisions.

| ID | Business Question | Type | Responsible Member | Brief Rationale |
|---|---|---|---|---|
| BQ2 | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Type 2 | **[MEMBER 1 FULL NAME]** | This question directly supports the student by identifying food that should be consumed soon. It was selected because expiration tracking is one of the main CampusMeal functionalities and responds to the food-waste problem identified during Sprint 1. The backend filters active inventory items, calculates their remaining days, and returns them ordered by urgency for presentation in the mobile application. |
| BQ4 | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Type 2 | **Juan Pablo Bedoya Cruz** | This question implements the context-aware functionality selected for Sprint 2. It combines the user's approximate location, current time, available lunch time, budget, dietary preferences, restaurant opening hours, menus, prices, and estimated walking time. The result is presented as a ranked restaurant list in both mobile applications. |
| BQ5 | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Type 2 | **[MEMBER 3 FULL NAME]** | This question represents the main smart feature of CampusMeal. It integrates inventory, expiration risk, preparation time, restaurant information, travel time, delivery estimates, and cost. The backend evaluates and ranks the three alternatives and returns the recommended option together with an explanation of the factors that influenced the result. |
| BQ8 | Which recommendation explanation—lower cost, shorter time, reduced food waste, or better preference match—produces the highest selection rate? | Type 3 | **[MEMBER 4 FULL NAME]** | This question provides evidence that the analytics pipeline supports product decisions. The system records recommendation impressions, the explanation associated with each recommendation, and the option selected by the user. These events are aggregated to determine which explanation produces the highest selection rate and should receive greater emphasis in the interface. |

## 1.1 Business Question Traceability

| Business Question | Main Data Sources | Processing | Result |
|---|---|---|---|
| BQ2 | User inventory, expiration dates, quantities, and consumption status | Calculate remaining days, filter items expiring within three days, and sort by urgency | Prioritized expiration list in the mobile application |
| BQ4 | User context, restaurant catalog, menus, prices, opening hours, dietary categories, and routing information | Filter open restaurants, calculate estimated walking time, apply budget and dietary restrictions, and rank valid alternatives | Context-aware restaurant list |
| BQ5 | Inventory, recipes, preparation time, restaurant options, delivery estimates, costs, and expiration risk | Calculate normalized scores for cooking, walking, and ordering; rank the alternatives and generate explanations | Cook / Walk / Order comparison screen |
| BQ8 | Recommendation impressions, explanation types, selections, timestamps, and user context | Calculate the selection rate for each explanation type and compare the results | Recommendation-effectiveness chart |

## 1.2 Relationship With the Analytics Pipeline

The mobile applications and backend generate the data required to answer these Business Questions:

1. Inventory changes are recorded when users add, update, consume, or remove food items.
2. Contextual restaurant searches record the filters and context used in each request.
3. Meal comparisons record the alternatives generated, their scores, and their explanations.
4. User selections are recorded as analytics events.
5. The analytics processor aggregates the collected events and produces the results required by each question.

The Type 2 questions provide immediate personalized answers to the user, while BQ8 analyzes accumulated interaction events to support improvements to the recommendation experience.

## 1.3 Individual Responsibilities

Each responsible member must contribute to all the elements required to implement their assigned Business Question:

- Definition of the required data.
- Backend processing or aggregation logic.
- API endpoint or analytics query.
- Connection with the corresponding mobile view or dashboard.
- Automated tests.
- Documentation of the implemented solution.
- Repository evidence through issues, commits, pull requests, and code reviews.

## CampusMeal Analytics Pipeline

```mermaid
flowchart TD
    A["Mobile clients<br/>Android — Kotlin<br/>iOS — Swift"]
    B["External services<br/>Restaurants and routes"]
    C["NestJS REST API<br/>Data validation and ingestion"]
    D["PostgreSQL<br/>Operational data and analytics events"]

    A -->|"User data, context and interactions"| C
    B -->|"Restaurant and route data"| C
    C -->|"Validated records"| D

    D --> E["Operational analytics<br/>BQ2, BQ4 and BQ5"]
    D --> F["Historical analytics<br/>BQ8"]

    E --> G["Expiring-product alerts<br/>Context-aware restaurants<br/>Cook–walk–order comparison"]
    F --> H["Recommendation explanation<br/>selection metrics"]

    G --> I["API results"]
    H --> I

    I --> A
    A -->|"Recommendation viewed or selected"| C
```

### Pipeline description

1. The Android and iOS applications collect user preferences, inventory
   information, context data, and recommendation interactions.

2. The NestJS REST API receives and validates the data. It also obtains
   restaurant and route information from external services.

3. PostgreSQL stores operational records and analytics events in a
   centralized database.

4. The operational analytics process uses the stored data to answer:

   - **BQ2:** Which inventory products are close to expiration?
   - **BQ4:** Which restaurants are appropriate for the user's current
     context?
   - **BQ5:** Which option is more convenient among cooking, walking to a
     restaurant, or ordering food?

5. The historical analytics process uses recommendation interaction events
   to answer:

   - **BQ8:** Which recommendation explanations achieve the highest user
     selection rate?

6. The backend returns the calculated results through the REST API so that
   both mobile applications can display the same recommendations.

7. When users view or select a recommendation, the application sends a new
   analytics event to the backend. This interaction completes the feedback
   loop used by BQ8.

# Complete Application Architecture Design

## 1. Architectural Overview

CampusMeal follows a **client-server architecture** supported by a single
NestJS backend. The Android application developed in Kotlin and the iOS
application developed in Swift consume the same versioned REST API.

The backend centralizes authentication, inventory management, contextual
recommendations, smart decision logic, external-service integration, and
analytics processing. PostgreSQL stores the operational and analytical data.

## Diagram 1 — System Architecture

```mermaid
flowchart TD
    subgraph CLIENTS["Mobile clients"]
        ANDROID["Android application — Kotlin"]
        IOS["iOS application — Swift"]
    end

    subgraph BACKEND["CampusMeal backend — NestJS"]
        API["REST API — /api/v1"]
        AUTH["Authentication module"]
        CORE["Users and inventory module"]
        RECOMMEND["Context and recommendation module"]
        ANALYTICS["Analytics module"]
    end

    DATABASE[("PostgreSQL database")]
    EXTERNAL["External restaurant and route services"]

    ANDROID -->|"HTTPS and JSON"| API
    IOS -->|"HTTPS and JSON"| API

    API --> AUTH
    API --> CORE
    API --> RECOMMEND
    API --> ANALYTICS

    AUTH --> DATABASE
    CORE --> DATABASE
    RECOMMEND --> DATABASE
    ANALYTICS --> DATABASE

    RECOMMEND -->|"Provider adapters"| EXTERNAL
```

### Diagram 1 justification

This structure provides one source of business rules and data for both mobile
platforms. The clients focus on presentation, user interaction, permissions,
and local state. The backend performs validation, authentication, contextual
processing, recommendation scoring, external-service communication, and
analytics calculations.

A modular NestJS backend was selected because the project requires several
related functionalities while maintaining a scope suitable for a two-person
team. PostgreSQL provides persistent storage for users, preferences,
ingredients, recommendations, and analytics events.

### Main component responsibilities

| Component | Main responsibilities |
|---|---|
| Android application | Kotlin user interface, context collection, authentication screens, recommendation presentation, local state and analytics-event generation |
| iOS application | Swift implementation of the same user journeys using the shared API contract |
| REST API | Common communication interface, request validation, API versioning and standardized responses |
| Authentication module | Registration, login, password protection, JWT generation and authorization |
| Users and inventory module | User profile, dietary preferences, budget, ingredients and expiration dates |
| Context and recommendation module | Context processing, restaurant discovery, route estimation and smart comparison |
| Analytics module | Interaction-event ingestion, BQ calculations and aggregated results |
| PostgreSQL | Centralized operational and analytical data storage |
| External services | Nearby restaurant information, coordinates, distances and travel-time estimates |

---

## 2. Architectural Design and Component Communication

The mobile clients communicate with the backend using HTTPS requests and JSON
responses. Every protected operation includes a JWT access token.

For contextual recommendations, the mobile application sends the available
context, such as location, available time, budget and current date. The
backend combines this information with the user's preferences, inventory and
external restaurant or route data.

## Diagram 2 — Contextual Recommendation Flow

```mermaid
sequenceDiagram
    participant Mobile as Mobile client
    participant API as NestJS API
    participant BQ as Recommendation service
    participant DB as PostgreSQL
    participant External as External services

    Mobile->>API: Request recommendation with JWT and context
    API->>API: Validate token and request data
    API->>BQ: Send authenticated user and context
    BQ->>DB: Read profile, preferences and inventory
    DB-->>BQ: Return relevant user data
    BQ->>External: Request nearby places and route estimates
    External-->>BQ: Return restaurant and travel data
    BQ->>BQ: Filter, score and explain alternatives
    BQ->>DB: Store generated recommendation
    BQ-->>API: Return ranked alternatives
    API-->>Mobile: Return JSON result and explanation
    Mobile->>API: Report viewed or selected option
    API->>DB: Store analytics event
```

### Diagram 2 justification

This interaction supports the context-aware and smart features through a
single backend operation. The recommendation service receives the necessary
information from three sources:

1. The current context supplied by the mobile client.
2. The user profile and inventory stored in PostgreSQL.
3. Restaurant and route information obtained from external services.

The backend performs the final calculation so Android and iOS receive
consistent scores and explanations. Recording the final interaction creates
the historical information required by BQ8.

### Main API communication contracts

| Module | Example endpoint | Purpose |
|---|---|---|
| Authentication | `POST /api/v1/auth/register` | Create a user account |
| Authentication | `POST /api/v1/auth/login` | Authenticate the user and return tokens |
| Profile | `GET /api/v1/users/me` | Retrieve the authenticated user's profile |
| Preferences | `PUT /api/v1/users/me/preferences` | Update budget and dietary preferences |
| Inventory | `GET /api/v1/inventory` | Retrieve stored ingredients |
| Inventory | `POST /api/v1/inventory` | Add an ingredient and expiration date |
| BQ2 | `GET /api/v1/analytics/expiring-items` | Find products close to expiration |
| BQ4 | `POST /api/v1/recommendations/restaurants` | Obtain context-aware restaurants |
| BQ5 | `POST /api/v1/recommendations/meal-decision` | Compare cooking, walking and ordering |
| BQ8 | `GET /api/v1/analytics/explanation-selection` | Obtain explanation-selection metrics |
| Analytics | `POST /api/v1/analytics/events` | Register recommendation interactions |

### Standard API response

```json
{
  "success": true,
  "data": {},
  "error": null,
  "meta": {
    "timestamp": "2026-09-14T15:30:00Z"
  }
}
```

### Standard API error

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "CONTEXT_LOCATION_REQUIRED",
    "message": "Location is required to calculate nearby alternatives."
  },
  "meta": {
    "timestamp": "2026-09-14T15:30:00Z"
  }
}
```

### Communication rules

- All protected endpoints require a valid JWT.
- Request and response bodies use JSON.
- Coordinates are sent only when a context-aware request requires them.
- The API validates every DTO before invoking business logic.
- External-service credentials remain in the backend.
- Both clients use the same endpoint definitions and response models.
- Errors use stable codes so each client can display an appropriate UI state.
- Analytics events include a recommendation identifier, event type and
  timestamp.

---

## 3. Architectural Patterns and Design Patterns

The mobile application and backend use separate internal patterns suited to
their responsibilities. The Android application uses MVVM and a Repository
layer. The NestJS backend uses a modular layered architecture with Strategy
and Adapter implementations.

## Diagram 3 — Internal Patterns and Responsibilities

```mermaid
flowchart TD
    subgraph MOBILE["Mobile architecture — Juan Pablo"]
        UI["Compose or SwiftUI view"]
        VM["ViewModel — MVVM"]
        REPOSITORY["Repository pattern"]
        REMOTE["Remote data source"]
        UI --> VM
        VM --> REPOSITORY
        REPOSITORY --> REMOTE
    end

    subgraph SERVER["Backend architecture — Natalia"]
        CONTROLLER["Controller layer"]
        SERVICE["Application service layer"]
        STRATEGY["Recommendation strategy"]
        PORTS["Repository and provider ports"]
        CONTROLLER --> SERVICE
        SERVICE --> STRATEGY
        SERVICE --> PORTS
    end

    DBADAPTER["PostgreSQL adapter"]
    APIADAPTER["External-service adapter"]

    REMOTE -->|"REST request"| CONTROLLER
    PORTS --> DBADAPTER
    PORTS --> APIADAPTER
```

### Diagram 3 justification

MVVM keeps the mobile user interface separate from screen state and
application operations. The Repository pattern gives ViewModels one stable
interface for authentication, inventory and recommendation data.

The backend layers separate HTTP handling, application use cases, business
rules and infrastructure access. The Strategy pattern allows the
recommendation calculation to select or combine different scoring rules.
Adapters isolate PostgreSQL and external providers from the business logic.

This separation improves modifiability and testability. A provider or
persistence implementation can change while the central recommendation rules
and mobile screens retain their interfaces.

---

## 4. Architectural Pattern Assignment

| Architectural pattern | Application in CampusMeal | Responsible member | Contribution of the other member |
|---|---|---|---|
| MVVM | Organizes Android screens into UI, ViewModel and observable UI state | **Juan Pablo** | Reviews API state mapping and integration behavior |
| Modular layered architecture | Organizes NestJS into controllers, application services, domain rules and infrastructure adapters | **Natalia** | Reviews contracts according to mobile requirements |
| Client-server | Connects Kotlin and Swift clients to one centralized backend | **Shared** | Both members implement and validate their respective side of each API integration |
| REST architecture | Defines resource-based endpoints, HTTP methods, status codes and JSON contracts | **Shared** | Both members validate the contract through integration tests |

### Architectural-pattern contribution evidence

- **Juan Pablo** contributes to the MVVM implementation by creating
  ViewModels, screen states and data flows for authentication, inventory,
  context and recommendations.
- **Natalia** contributes to the modular layered architecture by
  creating NestJS modules, controllers, services and persistence boundaries.
- Both members contribute to client-server integration through API-contract
  definition, test requests and end-to-end feature validation.

---

## 5. Design Pattern Assignment

| Design pattern | Application | Responsible member | Expected implementation evidence |
|---|---|---|---|
| Repository | Provides a stable interface between ViewModels and remote or local data sources | **Juan Pablo** | Repository interfaces, implementations and repository tests |
| Strategy | Encapsulates the scoring rules used to compare cook, walk and order alternatives | **Natalia** | Strategy interface, scoring implementations and unit tests |
| Adapter | Converts PostgreSQL and external-provider responses into internal domain models | **Natalia**, reviewed by Juan Pablo | Database adapter, restaurant adapter and route adapter |
| Observer through `StateFlow` | Automatically updates Compose screens when UI state changes | **Juan Pablo**, reviewed by Natalia | StateFlow-based ViewModels and observable screen states |
| Dependency Injection | Provides repositories, services, strategies and adapters to their consumers | **Shared** | Hilt modules on Android and NestJS providers on the backend |

### Repository pattern

The mobile ViewModel accesses data through interfaces such as:

```kotlin
interface RecommendationRepository {
    suspend fun getMealDecision(
        context: RecommendationContext
    ): Result<MealDecision>
}
```

This interface hides Retrofit requests and response conversion from the UI.

### Strategy pattern

The backend represents each decision-scoring rule through a common contract:

```typescript
interface RecommendationStrategy {
  calculateScore(input: RecommendationInput): RecommendationScore;
}
```

Possible implementations include:

- `CostStrategy`
- `TimeStrategy`
- `ExpirationPriorityStrategy`
- `ContextCompatibilityStrategy`

The recommendation service combines the strategy results to generate the
final ranking and its explanation.

---

## 6. Architectural Tactics

| Quality attribute | Tactic | Application in CampusMeal | Responsible |
|---|---|---|---|
| Security | Authentication and authorization | JWT access tokens, protected endpoints and user ownership checks | Natalia: backend validation; Juan Pablo: secure client session handling |
| Security | Password protection | Password hashing and exclusion of password hashes from API responses | Natalia |
| Privacy | Data minimization | Location is transmitted only for context-dependent operations | Shared |
| Modifiability | Separation of concerns | UI, business rules, persistence and external integrations use separate components | Shared |
| Modifiability | Stable interfaces | Repositories, strategies and adapters communicate through defined contracts | Shared |
| Interoperability | Versioned REST API | Kotlin and Swift use `/api/v1` and the same JSON schema | Shared |
| Availability | Timeout and controlled retry | External requests have short timeouts and limited retries | Natalia |
| Availability | Graceful degradation | The UI presents retry and unavailable-service states when external data cannot be obtained | Juan Pablo |
| Performance | Database indexing | Indexes on user, expiration date, recommendation and event timestamp | Natalia |
| Performance | Local state preservation | ViewModels retain the current screen state during configuration changes | Juan Pablo |
| Testability | Dependency injection | Mock repositories, strategies and provider adapters can replace production implementations | Shared |
| Observability | Structured events and logs | Requests, errors and recommendation interactions use identifiers and timestamps | Natalia: storage; Juan Pablo: event generation |

---

## 7. Cross-Feature Participation

Pattern ownership defines the member accountable for its correct
implementation. Both members still make a relevant contribution to every
required functionality.

| Required functionality | Juan Pablo contribution | Natalia contribution |
|---|---|---|
| Type 2 Business Question | Implements request states and BQ result visualization | Implements queries, calculations and BQ endpoints |
| Context-aware functionality | Collects location, time, budget and permission state | Validates context and applies it to restaurant filtering |
| Smart feature | Displays scores, explanations and user feedback controls | Implements recommendation strategies and explanation generation |
| Authentication | Implements registration, login and authenticated navigation | Implements credentials, password hashing, JWT and authorization |
| External services | Implements loading, error and unavailable-provider UI states | Implements restaurant and route adapters, timeouts and response mapping |
| Backend-connected feature | Integrates recommendation repositories with the REST API | Implements recommendation endpoints and database persistence |
| Analytics | Generates viewed and selected interaction events | Stores events and calculates BQ8 aggregates |

---

## 8. Main Architectural Decisions

| Decision | Rationale |
|---|---|
| One NestJS backend | Ensures consistent business rules for Android and iOS |
| Modular monolith | Reduces deployment complexity while preserving clear module boundaries |
| PostgreSQL | Supports users, inventory, recommendations and analytics relations in one persistent database |
| REST with JSON | Provides direct interoperability with Retrofit in Kotlin and URLSession in Swift |
| MVVM on mobile | Separates UI rendering from asynchronous operations and state management |
| Backend recommendation processing | Produces the same ranking and explanation on both platforms |
| External-service adapters | Limits provider-specific code to replaceable infrastructure components |
| Analytics events | Provides measurable evidence for recommendation usage and BQ8 |
| Versioned API | Allows future contract changes while protecting existing clients |

## 9. Resulting Architecture

The proposed architecture supports all minimum Sprint 2 functionalities using
a shared backend:

- Authentication is handled through the NestJS authentication module.
- BQ2 identifies ingredients close to expiration.
- BQ4 generates context-aware restaurant recommendations.
- BQ5 provides the smart cook–walk–order comparison.
- BQ8 processes recommendation-interaction events.
- External restaurant and routing services are accessed through backend
  adapters.
- Android and iOS consume the same API contracts and receive consistent
  results.
- Both team members contribute to every required functionality while retaining
