### Epic: Security

**US-IDN-01 \[Delivery 2\]:** As the System, I want to authenticate and authorize users using JWT, enforcing role-based access control.

* **Acceptance Criteria:**

  * Users can log in and receive a valid JWT.

  * `CLIENT` role can only access search, purchase, and own tickets.

  * `ORGANIZER` role can manage their own venues/events and view reports.

  * `ADMIN` role can access backoffice endpoints (refunds, cancellations).

  * `ACCESS_STAFF` role can only access the QR scanning endpoint.

### Epic: Communications

**US-IDN-02 \[Delivery 2\]:** As the System, I want to send notifications (email or push) for key events.

* **Acceptance Criteria:**

  * System sends confirmation email with QR codes when a purchase is successful.

  * System sends alert email when an event is cancelled or modified.

  * System sends notification when a user's favorite artist publishes a new event in their city.