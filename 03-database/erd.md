# Entity Relationship Diagram

**Last Updated:** [Date]

---

## ERD Visualization

```mermaid
erDiagram
    users ||--o{ posts : creates
    users ||--o{ comments : writes
    posts ||--o{ comments : has
    users ||--o{ user_sessions : has

    users {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        enum role
        boolean email_verified
        timestamp created_at
        timestamp updated_at
    }

    posts {
        uuid id PK
        uuid user_id FK
        string title
        text content
        enum status
        timestamp published_at
        timestamp created_at
        timestamp updated_at
    }

    comments {
        uuid id PK
        uuid user_id FK
        uuid post_id FK
        text content
        timestamp created_at
        timestamp updated_at
    }

    user_sessions {
        uuid id PK
        uuid user_id FK
        string token
        timestamp expires_at
        timestamp created_at
    }
```

---

## Relationship Details

### users → posts (One-to-Many)
- One user can create many posts
- Each post belongs to exactly one user
- Foreign Key: `posts.user_id` → `users.id`
- On Delete: CASCADE (deleting user deletes all their posts)

### users → comments (One-to-Many)
- One user can write many comments
- Each comment belongs to exactly one user
- Foreign Key: `comments.user_id` → `users.id`
- On Delete: CASCADE

### posts → comments (One-to-Many)
- One post can have many comments
- Each comment belongs to exactly one post
- Foreign Key: `comments.post_id` → `posts.id`
- On Delete: CASCADE

### users → user_sessions (One-to-Many)
- One user can have multiple active sessions
- Each session belongs to exactly one user
- Foreign Key: `user_sessions.user_id` → `users.id`
- On Delete: CASCADE

---

## Alternative Visualization (Text-Based)

```
┌─────────────┐
│   users     │
├─────────────┤
│ id (PK)     │
│ email (UK)  │
│ password    │
│ ...         │
└──────┬──────┘
       │
       │ 1:N
       │
       ├─────────────────┐
       │                 │
       ▼                 ▼
┌─────────────┐   ┌─────────────┐
│   posts     │   │  comments   │
├─────────────┤   ├─────────────┤
│ id (PK)     │   │ id (PK)     │
│ user_id(FK) │   │ user_id(FK) │
│ title       │   │ post_id(FK) │
│ content     │   │ content     │
└──────┬──────┘   └─────────────┘
       │
       │ 1:N
       │
       ▼
┌─────────────┐
│  comments   │
├─────────────┤
│ id (PK)     │
│ post_id(FK) │
│ ...         │
└─────────────┘
```

---

## Many-to-Many Relationship Example

If you have a many-to-many relationship (e.g., users can belong to many teams, teams can have many users):

```mermaid
erDiagram
    users ||--o{ user_teams : "member of"
    teams ||--o{ user_teams : "has members"

    users {
        uuid id PK
        string email
    }

    teams {
        uuid id PK
        string name
    }

    user_teams {
        uuid id PK
        uuid user_id FK
        uuid team_id FK
        enum role
        timestamp joined_at
    }
```

**Join Table: `user_teams`**
- Links users and teams
- Can store additional attributes about the relationship (like role, join date)
- Composite unique constraint on `(user_id, team_id)` prevents duplicates

---

## Cardinality Legend

- `||--o{` : One-to-Many (one on left, many on right)
- `}o--o{` : Many-to-Many
- `||--||` : One-to-One
- `}o--||` : Many-to-One

**Keys:**
- `PK` = Primary Key
- `FK` = Foreign Key
- `UK` = Unique Key

---

## How to Update This Diagram

1. **Using Mermaid:**
   - Edit the mermaid code block above
   - View rendered diagram at: https://mermaid.live
   - Or use a markdown preview tool that supports Mermaid

2. **Adding a New Entity:**
   ```mermaid
   entity_name {
       type column_name constraints
   }
   ```

3. **Adding a Relationship:**
   ```mermaid
   entity1 ||--o{ entity2 : relationship_name
   ```

---

## Database Normalization Level

**Current Normalization:** [1NF / 2NF / 3NF / BCNF]

**Rationale:** [Why this level was chosen]

**Denormalization Decisions:**
- [Any intentional denormalization for performance]

---

## Notes

- This ERD represents the MVP schema
- See `schema.md` for detailed column specifications
- See `sample-data.md` for example data for each table
