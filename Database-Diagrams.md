# 🗄️ Database Diagrams

ER diagrams, schema definitions, and data design decisions. Updated as the database evolves.

---

## Current Schema Version:



### ER Diagram

```mermaid
erDiagram
    users {
        uuid id PK
        text email
        text password_hash
        text first_name
        text last_name
        text role
        bool is_active
        timestamptz created_at
    }
    addresses {
        uuid id PK
        uuid user_id FK
        text line1
        text city
        text postcode
        bool is_default
        timestamptz created_at
    }
    categories {
        uuid id PK
        text name
        text slug
        uuid parent_id FK
        int sort_order
        timestamptz created_at
    }
    products {
        uuid id PK
        text name
        text description
        uuid category_id FK
        numeric base_price
        text sku
        text image_url
        bool is_active
        timestamptz created_at
    }
    warehouses {
        uuid id PK
        text name
        text address
        text postcode
        bool is_active
        timestamptz created_at
    }
    warehouse_stock {
        uuid id PK
        uuid warehouse_id FK
        uuid product_id FK
        int quantity_available
        int quantity_reserved
        int low_stock_threshold
        timestamptz updated_at
    }
    stock_movements {
        uuid id PK
        uuid warehouse_id FK
        uuid product_id FK
        int quantity_delta
        text movement_type
        uuid performed_by FK
        timestamptz created_at
    }
    stock_reservations {
        uuid id PK
        uuid order_id FK
        uuid warehouse_stock_id FK
        int quantity_reserved
        timestamptz reserved_at
        timestamptz expires_at
        timestamptz released_at
    }
    orders {
        uuid id PK
        uuid user_id FK
        uuid address_id FK
        uuid warehouse_id FK
        text status
        numeric subtotal
        numeric delivery_fee
        numeric total_amount
        text stripe_payment_id
        timestamptz placed_at
        timestamptz delivered_at
    }
    order_items {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        uuid substituted_by FK
        int quantity
        numeric unit_price
        text status
        timestamptz created_at
    }
    order_adjustments {
        uuid id PK
        uuid order_id FK
        uuid order_item_id FK
        text reason
        numeric amount
        text stripe_refund_id
        timestamptz created_at
    }
    picking_lists {
        uuid id PK
        uuid order_id FK
        uuid picker_id FK
        text status
        timestamptz assigned_at
        timestamptz completed_at
    }
    picking_list_items {
        uuid id PK
        uuid picking_list_id FK
        uuid order_item_id FK
        text pick_status
        uuid substitute_product_id FK
        int quantity_picked
        text picker_note
    }
    daily_sales_summary {
        uuid id PK
        date sale_date
        uuid product_id FK
        uuid category_id FK
        int units_sold
        numeric revenue
        numeric avg_7day_units
        timestamptz updated_at
    }

    users ||--o{ addresses : "has"
    users ||--o{ orders : "places"
    addresses ||--o{ orders : "delivers to"
    categories ||--o{ products : "contains"
    categories ||--o{ categories : "parent of"
    products ||--o{ order_items : "included in"
    products ||--o{ warehouse_stock : "stored as"
    products ||--o{ stock_movements : "tracked by"
    products ||--o{ daily_sales_summary : "summarised in"
    warehouses ||--o{ warehouse_stock : "holds"
    warehouses ||--o{ orders : "fulfils"
    warehouse_stock ||--o{ stock_reservations : "reserved from"
    orders ||--o{ order_items : "contains"
    orders ||--o{ order_adjustments : "adjusted by"
    orders ||--o{ stock_reservations : "reserves"
    orders ||--|| picking_lists : "generates"
    order_items ||--o| order_items : "substituted by"
    picking_lists ||--o{ picking_list_items : "has"
    order_items ||--|| picking_list_items : "picked as"
    categories ||--o{ daily_sales_summary : "summarised in"
```

---

## 🗒️ Design Notes

> Normalisation
Designed to Third Normal Form (3NF), every column depends only on the primary key of its table.
- Separate tables for products and categories  product stores category_id not the category name, so renaming a category updates everywhere automatically
- Separate table for addresses, users can have multiple saved addresses without duplicating user data
- unit_price on order_items is intentional denormalisation, price is copied at order time so historical totals stay correct when product prices change later
- daily_sales_summary is a pre-aggregated reporting table, avoids expensive GROUP BY queries on order_items every time the analytics page loads, standard data warehousing pattern

Indexing

- Primary keys, automatically indexed by PostgreSQL on every id column
- All foreign keys are indexed user_id, product_id, order_id etc speeds up joins
- Unique indexes on users.email, products.sku, categories.slug, warehouse_stock(warehouse_id, product_id), picking_lists.order_id
- Partial unique index on addresses(user_id) WHERE is_default = TRUE, enforces one default address per user at database level
- Trigram index on products.name using pg_trgm, supports partial search (e.g. "app" matches "Fresh Apples"), a standard B-tree index can't do this
- Status and date indexes on orders.status, orders.placed_at, stock_movements.created_at, daily_sales_summary.sale_date, these columns are filtered, constantly in queries


DATA TYPES:

- Use case | Type | Why
- Primary keys | UUID | Non-guessable, no coordination needed
- Money/prices | NUMERIC(10,2) | Exact decimals — never use FLOAT for money
- Timestamps | TIMESTAMPTZ | Includes timezone info
- Text | TEXT | No length limit, simpler than VARCHAR
- Quantities | INT | Stock is always whole numbers
- Flags | BOOLEAN | Cleaner than INT 0/1
- Daily analytics | DATE | No time component needed

Constraints

NOT NULL — on every column that must always have a value
CHECK — base_price >= 0, quantity > 0
UNIQUE — emails, SKUs, category slugs
FOREIGN KEY — prevents orphaned records
ON DELETE CASCADE — deleting a user deletes their addresses
ON DELETE RESTRICT — blocks deleting a product that has order history
ON DELETE SET NULL — deleting a picker's account nulls their picking list assignment, list stays intact

Why did I choose Why Neon PostgreSQL?

- Local PostgreSQL install failed on Windows 
- pgAdmin wouldn't launch
- Switched to Neon as a cloud-hosted PostgreSQL alternative
- No local setup needed, SQL Editor built into the browser
- Connection via JDBC using sslmode=require and channel_binding=require

Seed Data Required
The database schema alone isn't enough to run the app, seed data must be inserted manually via the Neon SQL Editor in this order:

- 1: categories — must exist before products
- 2: warehouses — must exist before warehouse_stock
- 3: products — requires category_id from step 1
- 4: warehouse_stock — requires both warehouse and product IDs
- 5: users — test accounts for customer, picker, admin roles

Order matters because of foreign key constraints, inserting products before categories will fail.


Products

- Connected products page to Neon: replaced hardcoded sampleProducts list
- ProductRepository: fetches live products with stock status calculated from warehouse_stock
- addProduct(): admin can add new products via a form, saves to Neon with stock automatically created
- Added image URL support: products can display images from a URL

Users & Auth

- Connected login to Neon: replaced in-memory userStore
- UserRepository: finds users, hashes passwords, creates users
- Register page: new customers can sign up, saves to Neon
- Seeded 3 test users: (customer, employee, admin) directly into the database

Orders & Cart

- Connected checkout to Neon: orders and order items save permanently
- OrderRepository: creates orders and order items in the database
- Auto-creates a default delivery address if user has none (fixes foreign key constraint)
- Order history now stays across server restarts

Stock Management

- StockRepository: updates quantity_available in Neon when inventory page is updated
- Stock status (In stock / Low stock / Out of stock) calculated live from actual quantity in database

Analytics

- AnalyticsRepository: best sellers, sales by category, low stock alerts, sales over time
- Three Chart.js charts on the analytics page: bar chart, pie chart, line chart
- Separate /analytics route accessible to admin only
