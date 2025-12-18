# Sample Data

**Last Updated:** [Date]

---

## Purpose

This file contains realistic sample data for each table in the database. Use this data for:
- Development and testing
- Understanding data relationships
- Seeding local development databases
- Demonstrating features

---

## users

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "email": "john.doe@example.com",
    "password_hash": "$2b$10$abcdefghijklmnopqrstuvwxyz123456",
    "first_name": "John",
    "last_name": "Doe",
    "role": "user",
    "email_verified": true,
    "created_at": "2025-01-15T10:30:00Z",
    "updated_at": "2025-01-15T10:30:00Z",
    "last_login_at": "2025-01-20T14:22:00Z"
  },
  {
    "id": "550e8400-e29b-41d4-a716-446655440002",
    "email": "jane.smith@example.com",
    "password_hash": "$2b$10$zyxwvutsrqponmlkjihgfedcba654321",
    "first_name": "Jane",
    "last_name": "Smith",
    "role": "admin",
    "email_verified": true,
    "created_at": "2025-01-10T08:15:00Z",
    "updated_at": "2025-01-18T16:45:00Z",
    "last_login_at": "2025-01-21T09:10:00Z"
  },
  {
    "id": "550e8400-e29b-41d4-a716-446655440003",
    "email": "bob.wilson@example.com",
    "password_hash": "$2b$10$anotherhashedpasswordexample789",
    "first_name": "Bob",
    "last_name": "Wilson",
    "role": "user",
    "email_verified": false,
    "created_at": "2025-01-22T12:00:00Z",
    "updated_at": "2025-01-22T12:00:00Z",
    "last_login_at": null
  }
]
```

**Notes:**
- Password hashes shown are examples - real bcrypt hashes
- User 1 (John) is a verified regular user
- User 2 (Jane) is an admin
- User 3 (Bob) is a new user who hasn't verified email yet

---

## [table_name_2]

```json
[
  {
    "id": "660e8400-e29b-41d4-a716-446655440101",
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "title": "Sample Title 1",
    "content": "This is sample content for the first item.",
    "status": "published",
    "created_at": "2025-01-16T11:00:00Z",
    "updated_at": "2025-01-16T11:00:00Z"
  },
  {
    "id": "660e8400-e29b-41d4-a716-446655440102",
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "title": "Sample Title 2",
    "content": "This is sample content for the second item.",
    "status": "draft",
    "created_at": "2025-01-17T14:30:00Z",
    "updated_at": "2025-01-19T09:15:00Z"
  },
  {
    "id": "660e8400-e29b-41d4-a716-446655440103",
    "user_id": "550e8400-e29b-41d4-a716-446655440002",
    "title": "Admin's Item",
    "content": "Content created by the admin user.",
    "status": "published",
    "created_at": "2025-01-18T10:00:00Z",
    "updated_at": "2025-01-18T10:00:00Z"
  }
]
```

**Notes:**
- Items 1 and 2 belong to John (user_id: ...0001)
- Item 3 belongs to Jane (admin, user_id: ...0002)
- Item 1 is published, Item 2 is still a draft

---

## [table_name_3]

```json
[
  {
    "id": "770e8400-e29b-41d4-a716-446655440201",
    "related_id": "660e8400-e29b-41d4-a716-446655440101",
    "user_id": "550e8400-e29b-41d4-a716-446655440002",
    "content": "Great article! Very helpful.",
    "created_at": "2025-01-16T15:22:00Z",
    "updated_at": "2025-01-16T15:22:00Z"
  },
  {
    "id": "770e8400-e29b-41d4-a716-446655440202",
    "related_id": "660e8400-e29b-41d4-a716-446655440101",
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "content": "Thanks for the feedback!",
    "created_at": "2025-01-16T16:05:00Z",
    "updated_at": "2025-01-16T16:05:00Z"
  }
]
```

**Notes:**
- Two related items for the first main item
- Shows conversation between Jane and John

---

## Data Relationships Visualized

### Example: User "John Doe" (ID: ...0001)
```
John Doe (user)
├── Item 1 (published)
│   ├── Comment 1 (from Jane)
│   └── Comment 2 (from John himself)
└── Item 2 (draft)
```

### Example: User "Jane Smith" (ID: ...0002)
```
Jane Smith (admin)
├── Item 3 (published)
└── Comment 1 (on John's Item 1)
```

---

## Edge Cases Demonstrated

### New Unverified User
- Bob Wilson (`email_verified: false`, `last_login_at: null`)
- Shows what a brand new signup looks like
- No associated data yet

### Soft Delete Example (if applicable)
```json
{
  "id": "660e8400-e29b-41d4-a716-446655440199",
  "user_id": "550e8400-e29b-41d4-a716-446655440001",
  "title": "Deleted Item",
  "content": "This item was soft deleted",
  "status": "deleted",
  "deleted_at": "2025-01-20T10:00:00Z",
  "created_at": "2025-01-15T10:00:00Z",
  "updated_at": "2025-01-20T10:00:00Z"
}
```

---

## SQL Seed Script

### For PostgreSQL

```sql
-- Insert users
INSERT INTO users (id, email, password_hash, first_name, last_name, role, email_verified, created_at, updated_at, last_login_at)
VALUES
  ('550e8400-e29b-41d4-a716-446655440001', 'john.doe@example.com', '$2b$10$abcdefghijklmnopqrstuvwxyz123456', 'John', 'Doe', 'user', true, '2025-01-15 10:30:00', '2025-01-15 10:30:00', '2025-01-20 14:22:00'),
  ('550e8400-e29b-41d4-a716-446655440002', 'jane.smith@example.com', '$2b$10$zyxwvutsrqponmlkjihgfedcba654321', 'Jane', 'Smith', 'admin', true, '2025-01-10 08:15:00', '2025-01-18 16:45:00', '2025-01-21 09:10:00'),
  ('550e8400-e29b-41d4-a716-446655440003', 'bob.wilson@example.com', '$2b$10$anotherhashedpasswordexample789', 'Bob', 'Wilson', 'user', false, '2025-01-22 12:00:00', '2025-01-22 12:00:00', NULL);

-- Insert [table_2_name]
-- [Add your INSERT statements here]

-- Insert [table_3_name]
-- [Add your INSERT statements here]
```

---

## Testing Scenarios

### Scenario 1: User Registration Flow
1. Create user with `email_verified: false` (like Bob)
2. Send verification email
3. Update `email_verified: true` on verification

### Scenario 2: Content Creation Flow
1. User creates item (status: draft)
2. User edits item (update `updated_at`)
3. User publishes (status: published, set `published_at`)

### Scenario 3: Cascade Delete
1. Delete John's account (id: ...0001)
2. All Items created by John should be deleted
3. All Comments by John should be deleted

---

## Data Validation Examples

### Valid Data
- ✅ Email format: `user@example.com`
- ✅ Password hash length: 60 characters (bcrypt)
- ✅ UUID format: Standard UUID v4

### Invalid Data (Should Fail)
- ❌ Duplicate email (violates UNIQUE constraint)
- ❌ NULL in required field (violates NOT NULL)
- ❌ Invalid foreign key (user_id doesn't exist)

---

## Notes

- Use this data to seed your development database
- Update with realistic data relevant to your specific use case
- Add more records as needed to test pagination, search, etc.
- Consider data privacy when using real-looking data
