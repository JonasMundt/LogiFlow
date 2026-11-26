
# Inventory Service – Data Model

## Overview

The Inventory Service is responsible for managing products,
warehouse locations, inventory levels and stock movements.

It owns its database and provides access to its data through
REST APIs and asynchronous messaging.

## Entities

### Product

Represents a product independently of its storage location.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| sku | VARCHAR | Unique, Not Null |
| name | VARCHAR | Not Null |
| description | TEXT | Optional |
| active | BOOLEAN | Not Null |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

### Warehouse

Represents a physical warehouse location.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| name | VARCHAR | Not Null |
| location | VARCHAR | Not Null |
| active | BOOLEAN | Not Null |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

### Inventory

Represents the stock of a specific product at a specific warehouse.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| product_id | UUID | Foreign Key, Not Null |
| warehouse_id | UUID | Foreign Key, Not Null |
| quantity | INTEGER | Non-negative |
| reserved_quantity | INTEGER | Non-negative |
| minimum_stock | INTEGER | Non-negative |
| updated_at | TIMESTAMPTZ | Not Null |

The combination of product_id and warehouse_id must be unique.
All inventory quantities must be non-null.

### StockMovement

Represents a historical movement of stock.

| Field | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| product_id | UUID | Foreign Key, Not Null |
| source_warehouse_id | UUID | Foreign Key, Nullable |
| target_warehouse_id | UUID | Foreign Key, Nullable |
| movement_type | VARCHAR | Not Null |
| quantity | INTEGER | Greater than zero, Not Null |
| created_at | TIMESTAMPTZ | Not Null |

Supported movement types:

- INBOUND
- OUTBOUND
- TRANSFER

## Entity Relationships

- Product to Inventory: One-to-Many
- Warehouse to Inventory: One-to-Many
- Product to StockMovement: One-to-Many
- Warehouse to StockMovement: One-to-Many (source)
- Warehouse to StockMovement: One-to-Many (target)

## Business Rules

1. Product SKUs must be unique.
2. Physical stock cannot be negative.
3. Reserved stock cannot exceed physical stock.
4. Available stock is calculated as quantity minus reserved_quantity.
5. Every physical stock change must be recorded.
6. Stock transfers must be atomic.
7. Products and warehouses are deactivated instead of deleted.
8. Stock movement records must be immutable.
9. All timestamps are handled in UTC.
10. Inbound movements require a target warehouse only.
11. Outbound movements require a source warehouse only.
12. Transfers require two different warehouses.
13. Unreserved outbound movements must not exceed available stock.

## Architecture Decisions

- PostgreSQL as the relational database.
- UUIDs as primary keys.
- Database per service.
- Flyway for database migrations.
- Spring Data JPA for persistence.
- Transactional stock operations.

## Future Extensions

- Reservation lifecycle management
- Transactional Outbox Pattern
- RabbitMQ event publishing
- Idempotent message processing
- Optimistic locking


## Entity Relationship Diagram

```mermaid
erDiagram
    PRODUCT ||--o{ INVENTORY : has
    WAREHOUSE ||--o{ INVENTORY : stores
    PRODUCT ||--o{ STOCK_MOVEMENT : tracks
    WAREHOUSE o|--o{ STOCK_MOVEMENT : source
    WAREHOUSE o|--o{ STOCK_MOVEMENT : target

    PRODUCT {
        uuid id PK
        string sku UK
        string name
        string description
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    WAREHOUSE {
        uuid id PK
        string name
        string location
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    INVENTORY {
        uuid id PK
        uuid product_id FK
        uuid warehouse_id FK
        int quantity
        int reserved_quantity
        int minimum_stock
        timestamp updated_at
    }

    STOCK_MOVEMENT {
        uuid id PK
        uuid product_id FK
        uuid source_warehouse_id FK
        uuid target_warehouse_id FK
        string movement_type
        int quantity
        timestamp created_at
    }
```
