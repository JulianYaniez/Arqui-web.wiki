### Epic: Venue Management

**US-CAT-01 \[Delivery 1\]:** As an Organizer, I want to register venues by defining their sectors so that I can host events in them.

* **Acceptance Criteria:**

  * Given valid venue details (name, address, coordinates), the system saves the venue.

  * The organizer can create numbered sectors (requiring row and seat identifiers).

  * The organizer can create unnumbered sectors (requiring a maximum capacity limit).

### Epic: Event Lifecycle

**US-CAT-02 \[Delivery 1\]:** As an Organizer, I want to create an event in draft status and configure sector prices, so that I can publish it when ready.

* **Acceptance Criteria:**

  * Event is created with status `DRAFT`.

  * Organizer can assign prices to previously created venue sectors.

  * Organizer can change status to `PUBLISHED` only if all mandatory fields and at least one sector price are configured.

### Epic: Discovery

**US-CAT-03 \[Delivery 1\]:** As a Client, I want to search for events filtering by multiple criteria and sort them, so that I can find events I want to attend.

* **Acceptance Criteria:**

  * System allows filtering by event type, participant (artist/team), city, and date range.

  * System allows sorting results by date, price (lowest/highest), or relevance.

  * Only `PUBLISHED` events are returned in the search results.

**US-CAT-04 \[Delivery 2\]:** As the System, I want to record client preferences and suggest events based on their purchase history, so that clients discover relevant content.

* **Acceptance Criteria:**

  * System stores user preferences (event types, favorite artists, city).

  * System provides a "Recommended for you" endpoint based on past purchases (e.g., "users who bought this also bought...").