# 🧩 Class Diagrams

UML class diagrams, system architecture, and object design. Updated as the codebase grows.

---

## Current Version: v[X] — DD/MM/YYYY

> Paste a class diagram image here, or use the Mermaid template below.

### Class Diagram

```mermaid
classDiagram
    class User {
        +int id
        +String name
        +String email
        -String passwordHash
        +login() bool
        +logout() void
        +updateProfile() void
    }

    class ExampleClass {
        +int id
        +int userId
        +String fieldOne
        +create() void
        +update() void
        +delete() void
    }

    class ExampleService {
        +getAll() List
        +getById(id) ExampleClass
        +save(obj) void
    }

    User "1" --> "0..*" ExampleClass : owns
    ExampleService ..> ExampleClass : manages
```

> 💡 GitHub Wiki renders Mermaid diagrams natively. Replace this with your actual classes.

---

## 📋 Class Descriptions

### `User`

| Member | Type | Access | Description |
|---|---|---|---|
| `id` | int | public | Unique identifier |
| `name` | String | public | Display name |
| `email` | String | public | Login email |
| `passwordHash` | String | private | Never exposed |
| `login()` | bool | public | Authenticates user |
| `logout()` | void | public | Ends session |

---

### `[ClassName]`

| Member | Type | Access | Description |
|---|---|---|---|
| | | | |
| | | | |

---

### `[ClassName]`

| Member | Type | Access | Description |
|---|---|---|---|
| | | | |
| | | | |

---

## 🔗 Relationships Summary

| Class A | Relationship | Class B | Notes |
|---|---|---|---|
| User | 1 → many | [Class] | |
| [Class] | depends on | [Class] | |
| [Class] | inherits | [Class] | |

### Relationship Key

| Symbol | Meaning |
|---|---|
| `-->` | Association |
| `--|>` | Inheritance |
| `..>` | Dependency |
| `*--` | Composition |
| `o--` | Aggregation |

---

## 📦 Package / Module Structure

```
src/
├── models/          # Data models / entities
│   ├── User.java
│   └── ...
├── services/        # Business logic
│   └── ...
├── controllers/     # Request handling
│   └── ...
├── repositories/    # Data access layer
│   └── ...
└── utils/           # Helpers & utilities
    └── ...
```

> Update this to match your actual project structure.

---

## 📜 Design Change Log

| Version | Date | Change | Reason |
|---|---|---|---|
| v1 | DD/MM | Initial design | |
| v2 | DD/MM | | |

---

## 🗒️ Design Notes & Decisions

> OOP decisions, patterns used (MVC, Repository, Singleton, etc.), refactoring notes

- 
- 
