# Database Design · Inventory & Warehouse Management

## Reference relational model


```mermaid
erDiagram
    WAREHOUSE_TRANSFER ||--o{ TRANSFER_LINE : relates_to
    WAREHOUSE_TRANSFER ||--o{ MOVEMENT_ENTRY : relates_to
    WAREHOUSE_TRANSFER ||--o{ RECEIPT_EVENT : relates_to
    WAREHOUSE_TRANSFER {
        uuid id PK
        string tenant_id
        string source_id
        string destination_id
        string status
    }
    TRANSFER_LINE {
        uuid id PK
        string transfer_id
        string sku
        int dispatched
        int received
    }
    MOVEMENT_ENTRY {
        uuid id PK
        string transfer_id
        string location_id
        string sku
        int delta
    }
    RECEIPT_EVENT {
        uuid id PK
        string transfer_id
        string receiver_id
        string scan_id
        int received_at
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `warehouse_transfer` | `id` | tenant_id, source_id, destination_id, status |
| `transfer_line` | `id` | transfer_id, sku, dispatched, received |
| `movement_entry` | `id` | transfer_id, location_id, sku, delta |
| `receipt_event` | `id` | transfer_id, receiver_id, scan_id, received_at |

**Constraints and indexes:** unique receiver and scanner event; received ≤ dispatched; location/SKU/time index; quantity positive at entry. Location-level movements apply atomically. Available equals on-hand less reservations under this proposed policy. In-transit is neither source nor destination on-hand. Use a reconciled read model and test repeat scanner events.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
