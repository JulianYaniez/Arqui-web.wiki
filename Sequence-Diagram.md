```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Gateway as API Gateway
    participant Ticketing as Ticketing Service
    participant Payment as Payment Service
    participant PaymentProvider as External Payment Gateway
    participant Notif as Notifications (Async)

    Client->>Gateway: POST /reservations (eventId, sectorId, seats)
    Gateway->>Ticketing: Routes request with X-User-Id
    
    rect rgba(240, 248, 255, 0.1)
        Note over Ticketing: Concurrency Control (Optimistic Locking)
        Ticketing->>Ticketing: Verifies availability and version
        Ticketing->>Ticketing: UPDATE status = LOCKED_TEMPORARY (TTL 10 min)
    end
    
    Ticketing-->>Gateway: 201 Created (reservationId, status: PENDING)
    Gateway-->>Client: Returns reservation ID and timer

    Client->>Gateway: POST /payments (reservationId, card details)
    Gateway->>Payment: Routes payment request
    Payment->>Payment: Saves transaction as PENDING
    Payment->>PaymentProvider: Requests charge (Synchronous)
    
    alt Payment Approved
        PaymentProvider-->>Payment: 200 OK (APPROVED)
        Payment->>Payment: UPDATE status = APPROVED
        Payment->>Ticketing: POST /reservations/{id}/confirm (Synchronous)
        Ticketing->>Ticketing: Issues Tickets (Generates unique QRs)
        Ticketing->>Ticketing: UPDATE status = SOLD
        Ticketing-->>Payment: 200 OK (Tickets issued)
        Payment-->>Gateway: 200 OK (Payment successful)
        Gateway-->>Client: Displays tickets and QRs
        Ticketing-)Notif: Async event (Fire-and-forget): Send Email
        
    else Payment Rejected or Timeout
        PaymentProvider-->>Payment: 400 Bad Request (REJECTED)
        Payment->>Payment: UPDATE status = REJECTED
        Note over Payment, Ticketing: Saga Pattern - Compensation
        Payment->>Ticketing: POST /reservations/{id}/cancel (Synchronous)
        Ticketing->>Ticketing: Releases seats (Rollback)
        Ticketing-->>Payment: 200 OK (Seats released)
        Payment-->>Gateway: 402 Payment Required
        Gateway-->>Client: Notifies rejection and loss of reservation
    end
```