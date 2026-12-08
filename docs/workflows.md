# Workflows · Inventory & Warehouse Management

## Primary flow

1. Approve a source-to-destination transfer.
2. Dispatch to in-transit balance.
3. Receive and reconcile a partial shipment.
4. Close or record a discrepancy.

### Business process

```mermaid
flowchart TD
    S0["Approve a source-to-destination transfer"] --> S1
    S1["Dispatch to in-transit balance"] --> S2
    S2["Receive and reconcile a partial shipment"] --> S3
    S3["Close or record a discrepancy"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Receiver
    participant A as Movement posting service
    participant S as Stock movement ledger
    U->>A: POST /v1/transfer-receipts
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return PARTIAL
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Dispatched
    Dispatched --> PartiallyReceived
    PartiallyReceived --> Received
    Dispatched --> Received
    PartiallyReceived --> DiscrepancyReview
```

Keep the in-transit balance open until quantities are received or an authorized reconciliation records the discrepancy.
