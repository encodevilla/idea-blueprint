# Database Schema

**Last Updated:** [Date]
**Database Type:** [PostgreSQL / MySQL / MongoDB / etc.]

---

## Overview

**Purpose:** [Brief description of what this database stores and manages]

**Key Entities:**
- [Entity 1]
- [Entity 2]
- [Entity 3]

---

## Tables

### Table: users

**Purpose:** Stores user account information

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PRIMARY KEY | Unique user identifier |
| email | varchar(255) | UNIQUE, NOT NULL | User's email address |
| password_hash | varchar(255) | NOT NULL | Hashed password (bcrypt) |
| first_name | varchar(100) | NOT NULL | User's first name |
| last_name | varchar(100) | NOT NULL | User's last name |
| role | enum | NOT NULL, DEFAULT 'user' | user, admin, etc. |
| email_verified | boolean | NOT NULL, DEFAULT false | Email verification status |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Account creation time |
| updated_at | timestamp | NOT NULL, DEFAULT NOW() | Last update time |
| last_login_at | timestamp | NULL | Last successful login |

**Indexes:**
- PRIMARY KEY on `id`
- UNIQUE INDEX on `email`
- INDEX on `created_at` for sorting

**Notes:**
- Passwords must be hashed using bcrypt before storage
- Email verification sends token to verify email ownership

---

### Table: [table_name_2]

**Purpose:** [What this table stores]

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PRIMARY KEY | Unique identifier |
| user_id | uuid | FOREIGN KEY (users.id), NOT NULL | Owner of this record |
| [column_name] | [type] | [constraints] | [description] |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Creation time |
| updated_at | timestamp | NOT NULL, DEFAULT NOW() | Last update time |

**Indexes:**
- PRIMARY KEY on `id`
- FOREIGN KEY on `user_id` references `users(id)` ON DELETE CASCADE
- INDEX on `user_id` for lookups

**Notes:**
- [Any important notes about this table]

---

### Table: [table_name_3]

**Purpose:** [What this table stores]

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | uuid | PRIMARY KEY | Unique identifier |
| [column_name] | [type] | [constraints] | [description] |
| created_at | timestamp | NOT NULL, DEFAULT NOW() | Creation time |
| updated_at | timestamp | NOT NULL, DEFAULT NOW() | Last update time |

**Indexes:**
- PRIMARY KEY on `id`

---

## Relationships

### User → [Related Entity]
- **Type:** One-to-Many
- **Description:** Each user can have multiple [entities]
- **Foreign Key:** `[table_name].user_id` → `users.id`
- **On Delete:** CASCADE (deleting user deletes all their [entities])

### [Entity A] → [Entity B]
- **Type:** Many-to-Many
- **Description:** [Explain the relationship]
- **Join Table:** `[join_table_name]`
- **Foreign Keys:**
  - `[entity_a]_id` → `[table_a].id`
  - `[entity_b]_id` → `[table_b].id`

---

## Entity Relationship Diagram (Text)

```
users (1) ──────< (many) [entity_name]
  |
  └──────< (many) [another_entity]

[entity_a] >────< [entity_b]  (many-to-many via join table)
```

---

## Enums / Custom Types

### user_role
- `user` - Regular user
- `admin` - Administrator
- `moderator` - Content moderator

### [enum_name]
- `[value_1]` - [Description]
- `[value_2]` - [Description]

---

## Data Validation Rules

### Users Table
- Email must be valid email format
- Password minimum 8 characters, must include uppercase, lowercase, number
- Names cannot be empty strings

### [Table Name]
- [Validation rule 1]
- [Validation rule 2]

---

## Data Lifecycle

### User Account
1. User signs up → `users` record created with `email_verified = false`
2. Verification email sent → User clicks link → `email_verified = true`
3. User deletes account → All related records CASCADE deleted

### [Entity Lifecycle]
- [Describe the lifecycle of this entity]

---

## Indexes & Performance

### Critical Indexes
- `users.email` - Used for login lookups (UNIQUE)
- `users.created_at` - Used for sorting user lists
- `[table].[column]` - Used for [purpose]

### Query Optimization Notes
- [Note any complex queries that might need optimization]
- [Mention any denormalization decisions]

---

## Data Archival / Soft Deletes

### Soft Delete Strategy
**Tables using soft deletes:**
- `[table_name]` - Adds `deleted_at` timestamp column
  - When `deleted_at IS NULL` → active record
  - When `deleted_at IS NOT NULL` → soft deleted

**Hard Deletes:**
- `[table_name]` - Permanently deleted (CASCADE from user deletion)

---

## Backup & Recovery

**Backup Frequency:** [Daily / Hourly / etc.]

**Retention Policy:** [How long backups are kept]

**Recovery Point:** [Point-in-time recovery capabilities]

---

## Security Considerations

### Sensitive Data
- **Passwords:** Never stored in plain text, always bcrypt hashed
- **Personal Info:** [Email, names, etc.] - encrypt at rest if required by regulations
- **Payment Info:** Never stored - use Stripe/payment gateway tokens only

### Access Control
- Application-level access control via `user.role`
- Database users have principle of least privilege
- Read-only replicas for analytics queries

---

## Migration Strategy

### Version 1.0 (Initial Schema)
- Create all tables
- Set up indexes
- Add sample seed data

### Future Migrations
- [Planned schema changes]
- [New tables or columns to add later]

---

## Sample Queries

### Get user with their related data
```sql
SELECT u.*,
       COUNT([related_table].id) as [related_count]
FROM users u
LEFT JOIN [related_table] ON [related_table].user_id = u.id
WHERE u.id = :user_id
GROUP BY u.id;
```

### [Query Name]
```sql
[SQL query example]
```

---

## Notes & Decisions

**Decision Log:**
1. **Using UUIDs instead of auto-increment IDs**
   - Rationale: Better for distributed systems, no sequential ID enumeration attacks
   - Trade-off: Slightly larger storage, but negligible for modern databases

2. **[Decision 2]**
   - Rationale: [Why this decision was made]
   - Trade-off: [What we're giving up]

---

## Future Considerations

### Potential Schema Additions
- [ ] Add `[table_name]` for [feature]
- [ ] Add caching layer for [frequently accessed data]
- [ ] Add full-text search indexes for [searchable content]

### Scalability Plans
- [Sharding strategy if needed]
- [Read replicas for scaling reads]
- [Caching strategy]
