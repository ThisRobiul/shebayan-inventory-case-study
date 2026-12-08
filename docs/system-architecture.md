# System Architecture · Inventory & Warehouse Management

## Component boundary


```mermaid
flowchart LR
    A["Warehouse workspace"] --> B["Movement posting service"]
    B --> C["Stock movement ledger"]
    B --> D["Reconciliation projection"]
```

| Component | Ownership |
| --- | --- |
| Warehouse workspace | Collects role-scoped inputs and presents the result. |
| Movement posting service | Authorizes the operation, validates state and coordinates the write. |
| Stock movement ledger | Owns transactions and canonical records for this case study. |
| Reconciliation projection | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** PostgreSQL ledger and keyed per-location projection with receipt deduplication.

**Write path:** Track physical on hand, reserved and available separately. Dispatch moves units out of source on-hand and into transit. Receipt moves only verified units into destination stock. Idempotency is scoped to the receipt and scanner event. Adjustments carry reason codes.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
