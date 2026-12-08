# Inventory & Warehouse Management

**Concept / Architecture Study** · Shebayan technology

Transfers disappear from view between dispatch and receipt, and partial receiving can inflate availability. **Track in-transit and received stock separately.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![Inventory & Warehouse Management cover showing warehouse movement and transfer receipt.](assets/cover.png)

## Product and scope

For warehouse receivers, pickers and inventory controllers. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

গুদাম বদলের সময় পথে থাকা পণ্য, আংশিক রিসিভ ও গরমিল মিলিয়ে দেখার নকশা।



## Engineering decisions

- **Architecture:** Warehouse workspace → Movement posting service → Stock movement ledger. PostgreSQL ledger and keyed per-location projection with receipt deduplication.
- **Consistency:** Location-level movements apply atomically. Available equals on-hand less reservations under this proposed policy. In-transit is neither source nor destination on-hand. Use a reconciled read model and test repeat scanner events.
- **Trade-off:** Ledger-first design allows reconciliation and immutable history. Indexed per-location projections make available quantities fast to read and can be rebuilt.

![Reference architecture for Inventory & Warehouse Management](assets/diagrams/architecture.png)

## Follow the workflow

1. Approve a source-to-destination transfer.
2. Dispatch to in-transit balance.
3. Receive and reconcile a partial shipment.
4. Close or record a discrepancy.

Intended outcome: A controller can trace 12 dispatched units to 8 received and 4 in transit without counting the same units twice.

## Features and operating roles

- Purchase receiving
- Batch/serial
- Stock counting
- Transfer dispatch and receipt
- Discrepancy handling

Dispatcher records source movement. Receiver confirms actual units. Controller authorizes adjustments. Auditor sees movement history.

## Data, API and security

The core model covers `warehouse_transfer` and related records. The reference write route is `POST /v1/transfer-receipts` with a scoped receiver. Track physical on hand, reserved and available separately. Dispatch moves units out of source on-hand and into transit. Receipt moves only verified units into destination stock. Idempotency is scoped to the receipt and scanner event. Adjustments carry reason codes.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
