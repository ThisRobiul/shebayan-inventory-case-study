# Architecture presentation

1. Introduce warehouse receivers, pickers and inventory controllers and the workflow issue. Transfers disappear from view between dispatch and receipt, and partial receiving can inflate availability.
2. Show the workflow: Approve a source-to-destination transfer → Dispatch to in-transit balance → Receive and reconcile a partial shipment → Close or record a discrepancy.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Ledger-first design allows reconciliation and immutable history. Indexed per-location projections make available quantities fast to read and can be rebuilt.
5. Demonstrate a failure scenario: Scanner sends same partial receipt again.
6. Close with the current status and [roadmap](../docs/roadmap.md).
