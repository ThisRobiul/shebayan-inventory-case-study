# Technical Decisions · Inventory & Warehouse Management

## Decision record

**Workflow:** Track in-transit and received stock separately.

Track physical on hand, reserved and available separately. Dispatch moves units out of source on-hand and into transit. Receipt moves only verified units into destination stock. Idempotency is scoped to the receipt and scanner event. Adjustments carry reason codes.

**Trade-off:** Ledger-first design allows reconciliation and immutable history. Indexed per-location projections make available quantities fast to read and can be rebuilt.

**Technology:** PostgreSQL ledger and keyed per-location projection with receipt deduplication.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot source, destination and transit balances reconcile as stock moves, or when measured throughput or regulatory requirements justify a different model.
