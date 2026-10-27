### Epic: Payment Processing

**US-PAY-01 \[Delivery 1\]:** As the System, I want to process ticket payments through a payment provider so that the purchase flow can be finalized.

* **Acceptance Criteria:**

  * System receives payment details (e.g., credit card token, amount) and a reservation ID from the Ticketing microservice.

  * System communicates with the external payment gateway (mocked for Delivery 1) to authorize the transaction.

  * System returns a synchronous response (APPROVED or REJECTED) to the Ticketing microservice.

  * The transaction details and status are logged in the database.

**US-PAY-02 \[Delivery 1\]:** As the System, I want to trigger a compensation mechanism to the Ticketing microservice if a payment fails, so that reserved seats are immediately released.

* **Acceptance Criteria:**

  * If the payment gateway returns a REJECTED status, the Payment microservice notifies the Ticketing microservice to release the lock on the seats.

  * If the connection to the external gateway times out, it is treated as a failure, and the compensation is triggered.

### Epic: Refunds

**US-PAY-03 \[Delivery 1\]:** As the System, I want to process monetary refunds with the payment gateway when a cancellation or user refund is approved by Management.

* **Acceptance Criteria:**

  * System accepts a refund request containing the original transaction ID from the Management microservice.

  * System communicates with the payment gateway (mocked) to reverse the charge.

  * System updates the internal transaction status to `REFUNDED`.

### Epic: Resilience

**US-PAY-04 \[Delivery 2\]:** As the System, I want to handle external payment gateway failures gracefully using retries and circuit breakers to ensure system stability.

* **Acceptance Criteria:**

  * If the external payment gateway responds with a transient error (e.g., 503 Service Unavailable), the system automatically retries the request up to a configured maximum number of times.

  * If the external gateway fails continuously, a Circuit Breaker opens to prevent system overload, and a fallback response is returned to the user immediately.

  * When the Circuit Breaker is open, pending transactions are safely aborted and compensations are sent to Ticketing.