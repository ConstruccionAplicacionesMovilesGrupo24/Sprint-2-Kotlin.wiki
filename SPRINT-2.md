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

