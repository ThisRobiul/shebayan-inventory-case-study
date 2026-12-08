# Testing · Inventory & Warehouse Management

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A controller can trace 12 dispatched units to 8 received and 4 in transit without counting the same units twice. |
| Integration | Scanner sends same partial receipt again | Denied. No protected state changes. |
| API | unique receiver and scanner event; received ≤ dispatched; location/SKU/time index; quantity positive at entry | Receiver reads unauthorized warehouse |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Approve a source-to-destination transfer → Dispatch to in-transit balance → Receive and reconcile a partial shipment → Close or record a discrepancy | One destination movement for the scan |
| Concurrency | Replay a scanner event | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Receive a partial transfer.
- Replay a scanner event.
- Reject receipt above outstanding units.
- Reconcile projection from movement history.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
