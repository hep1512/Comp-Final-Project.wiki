# 🗄️ Database Diagrams

ER diagrams, schema definitions, and data design decisions. Updated as the database evolves.

---

## Current Schema Version: v[X] — DD/MM/YYYY

> Paste your ER diagram image here (drag into the GitHub Wiki editor), or use a Mermaid diagram

### ER Diagram

```mermaid
erDiagram
    USER {
        int id PK
        string name
        string email
        string password_hash
        datetime created_at
    }

    EXAMPLE_TABLE {
        int id PK
        int user_id FK
        string field_one
        string field_two
        datetime created_at
    }

    USER ||--o{ EXAMPLE_TABLE : "has many"
```

> 💡 GitHub Wiki renders Mermaid diagrams natively. Replace the above with your actual tables.

---

## 📋 Table Definitions

### `users`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | Unique user ID |
| `name` | VARCHAR(100) | NOT NULL | Display name |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE | Login email |
| `password_hash` | VARCHAR(255) | NOT NULL | Hashed password |
| `created_at` | DATETIME | DEFAULT NOW() | Account creation timestamp |

---

### `[table_name]`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| `user_id` | INT | FK → users.id | |
| | | | |

---

### `[table_name]`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | |
| | | | |

---

## 🔗 Relationships Summary

| Relationship | Type | Notes |
|---|---|---|
| users → [table] | One-to-Many | |
| [table] → [table] | Many-to-Many | Junction table: `[table_name]` |

---

## 📜 Schema Change Log

| Version | Date | Change | Reason |
|---|---|---|---|
| v1 | DD/MM | Initial schema | |
| v2 | DD/MM | | |

---

## 🗒️ Design Notes

> Decisions about normalisation, indexing, naming conventions, etc.

- 
- 
