### Epic: Refunds & Cancellations

**US-MGT-01 \[Delivery 1\]:** As a Client, I want to request a ticket refund up to 72 hours before the event starts.

* **Acceptance Criteria:**

  * System accepts request only if current time is > 72 hours before event start.

  * Ticket status changes to `REFUND_REQUESTED`.

**US-MGT-02 \[Delivery 1\]:** As an Administrator, I want to approve/reject refund requests and suspend/cancel events.

* **Acceptance Criteria:**

  * Admin can view a list of pending refund requests.

  * Admin can change event status to `CANCELLED` or `SUSPENDED`.

  * If event is cancelled, all sold tickets automatically transition to a refund state.

**US-MGT-03 \[Delivery 1\]:** As the System, I want to process approved refunds by releasing seats and requesting money back.

* **Acceptance Criteria:**

  * When a refund is approved (or event cancelled), the associated seat/capacity is released back to the Catalog/Ticketing pool.

  * An async request is sent to the Payment Gateway to reimburse the money.

### Epic: Analytics

**US-MGT-04 \[Delivery 2\]:** As an Organizer, I want to consult reports for my events detailing sales and occupancy.

* **Acceptance Criteria:**

  * Organizer can view total tickets sold and refunded per sector.

  * Organizer can view overall occupancy percentage.

  * Organizer can view total revenue generated.
