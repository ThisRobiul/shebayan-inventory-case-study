# Interview walkthrough

Open with the user handoff: dispatcher → receiver → controller. Explain the consequence of failure using this scenario: Transfers disappear from view between dispatch and receipt, and partial receiving can inflate availability.

Describe how the service and datastore protect the primary write. Track physical on hand, reserved and available separately. Dispatch moves units out of source on-hand and into transit. Receipt moves only verified units into destination stock. Idempotency is scoped to the receipt and scanner event. Adjustments carry reason codes.

Explain the trade-off. Ledger-first design allows reconciliation and immutable history. Indexed per-location projections make available quantities fast to read and can be rebuilt.

Close with the acceptance criteria and the evidence boundary. A controller can trace 12 dispatched units to 8 received and 4 in transit without counting the same units twice. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
