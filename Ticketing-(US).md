### Epic: Purchasing Flow

**US-TCK-01 \[Delivery 1\]:** As a Client, I want to select an event, a sector, and specific seats to initiate the purchase.

* **Acceptance Criteria:**

  * Client can view available capacity for unnumbered sectors.

  * Client can view and select specific available seats for numbered sectors.

  * System enforces a maximum number of tickets per client for the event.

**US-TCK-02 \[Delivery 1\]:** As the System, I want to temporarily reserve the selected places (e.g., for 10 minutes) so that they aren't sold to another user during checkout.

* **Acceptance Criteria:**

  * Selected seats/capacity are locked immediately upon selection.

  * Other users querying availability will see these seats as "reserved/unavailable".

  * The lock has a strict Time-To-Live (TTL) of 10 minutes.

**US-TCK-03 \[Delivery 1\]:** As the System, I want to immediately release the reserved seats if the payment is rejected or the reservation timeframe expires.

* **Acceptance Criteria:**

  * If 10 minutes pass without payment confirmation, seats are freed automatically.

  * If the Payment Gateway returns a rejection, seats are freed immediately.

**US-TCK-04 \[Delivery 1\]:** As the System, I want to issue tickets with a unique QR code after a successful payment, guaranteeing no double-selling under high concurrency.

* **Acceptance Criteria:**

  * If multiple users attempt to reserve the last available seat simultaneously, only one succeeds; others receive a specific error.

  * Upon successful payment, a unique QR code is generated per ticket.

  * Purchase details and payment method are recorded.

### Epic: Crowd Control & Access

**US-TCK-05 \[Delivery 2\]:** As the System, I want to place clients in a virtual queue during the opening of high-demand events.

* **Acceptance Criteria:**

  * Events marked as "high demand" redirect users to a queue upon sales opening.

  * Users receive their current position in the queue.

  * Users are admitted to the purchasing flow in batches.

**US-TCK-06 \[Delivery 2\]:** As Access Staff, I want to scan the QR code at the entrance to validate the ticket and mark it as used.

* **Acceptance Criteria:**

  * System validates the QR code exists and corresponds to the specific event.

  * If valid and unused, system grants access and updates status to `USED`.

  * If already `USED`, system alerts staff (prevents double entry).
