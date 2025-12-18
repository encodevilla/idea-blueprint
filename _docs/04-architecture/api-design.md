# API Design

**Last Updated:** [Date]
**API Version:** v1
**Base URL:** `https://api.yourdomain.com/v1` or `/api/v1`

---

## Overview

This document defines the REST API endpoints for the MVP.

**Design Principles:**
- RESTful conventions
- Consistent response formats
- Proper HTTP status codes
- Clear error messages
- Versioned API (v1, v2, etc.)

---

## Authentication

### Method
**Bearer Token (JWT)**

**Headers:**
```
Authorization: Bearer <token>
```

### Token Lifetime
- Access Token: 15 minutes
- Refresh Token: 7 days

---

## Standard Response Format

### Success Response
```json
{
  "success": true,
  "data": {
    // Response data here
  },
  "meta": {
    "timestamp": "2025-01-20T10:30:00Z"
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "details": {
      "field": "email",
      "value": "notanemail"
    }
  },
  "meta": {
    "timestamp": "2025-01-20T10:30:00Z"
  }
}
```

### Paginated Response
```json
{
  "success": true,
  "data": [
    // Array of items
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 157,
    "totalPages": 8
  }
}
```

---

## HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST (resource created) |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid request data |
| 401 | Unauthorized | Missing or invalid auth token |
| 403 | Forbidden | Valid token, but insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 422 | Unprocessable Entity | Validation failed |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |

---

## Endpoints

### Authentication Endpoints

#### POST /auth/register
**Description:** Create a new user account

**Authentication:** None

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "email_verified": false,
      "created_at": "2025-01-20T10:30:00Z"
    },
    "message": "Verification email sent to user@example.com"
  }
}
```

**Error Responses:**
- 400: Invalid data format
- 422: Validation failed (weak password, invalid email)
- 409: Email already exists

---

#### POST /auth/login
**Description:** Authenticate user and receive tokens

**Authentication:** None

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer",
    "expires_in": 900,
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe"
    }
  }
}
```

**Error Responses:**
- 401: Invalid credentials
- 403: Email not verified

---

#### POST /auth/refresh
**Description:** Get new access token using refresh token

**Authentication:** None

**Request Body:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "Bearer",
    "expires_in": 900
  }
}
```

---

#### POST /auth/logout
**Description:** Invalidate current session

**Authentication:** Required

**Request Body:** None

**Success Response (204):** No content

---

### User Endpoints

#### GET /users/me
**Description:** Get current user profile

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "role": "user",
    "email_verified": true,
    "created_at": "2025-01-20T10:30:00Z",
    "updated_at": "2025-01-20T10:30:00Z"
  }
}
```

---

#### PATCH /users/me
**Description:** Update current user profile

**Authentication:** Required

**Request Body:**
```json
{
  "first_name": "Johnny",
  "last_name": "Doe"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "email": "user@example.com",
    "first_name": "Johnny",
    "last_name": "Doe",
    "updated_at": "2025-01-20T11:00:00Z"
  }
}
```

---

#### DELETE /users/me
**Description:** Delete current user account

**Authentication:** Required

**Request Body:**
```json
{
  "password": "SecurePass123!",
  "confirmation": "DELETE"
}
```

**Success Response (204):** No content

---

### [Resource] Endpoints

#### GET /[resources]
**Description:** Get list of resources (paginated)

**Authentication:** Required

**Query Parameters:**
- `page` (optional, default: 1) - Page number
- `limit` (optional, default: 20, max: 100) - Items per page
- `sort` (optional, default: created_at) - Sort field
- `order` (optional, default: desc) - Sort order (asc/desc)
- `filter` (optional) - Filter criteria

**Example Request:**
```
GET /[resources]?page=1&limit=20&sort=created_at&order=desc
```

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "id": "660e8400-e29b-41d4-a716-446655440101",
      "title": "Resource Title",
      "content": "Resource content...",
      "created_at": "2025-01-20T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 157,
    "totalPages": 8
  }
}
```

---

#### GET /[resources]/:id
**Description:** Get single resource by ID

**Authentication:** Required

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440101",
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "title": "Resource Title",
    "content": "Full resource content...",
    "status": "published",
    "created_at": "2025-01-20T10:30:00Z",
    "updated_at": "2025-01-20T10:30:00Z"
  }
}
```

**Error Responses:**
- 404: Resource not found
- 403: No permission to view this resource

---

#### POST /[resources]
**Description:** Create new resource

**Authentication:** Required

**Request Body:**
```json
{
  "title": "New Resource",
  "content": "Resource content here...",
  "status": "draft"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440199",
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "title": "New Resource",
    "content": "Resource content here...",
    "status": "draft",
    "created_at": "2025-01-20T11:00:00Z",
    "updated_at": "2025-01-20T11:00:00Z"
  }
}
```

**Error Responses:**
- 400: Invalid data format
- 422: Validation failed

---

#### PATCH /[resources]/:id
**Description:** Update existing resource

**Authentication:** Required

**Request Body:**
```json
{
  "title": "Updated Title",
  "status": "published"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "id": "660e8400-e29b-41d4-a716-446655440101",
    "title": "Updated Title",
    "status": "published",
    "updated_at": "2025-01-20T11:30:00Z"
  }
}
```

**Error Responses:**
- 404: Resource not found
- 403: No permission to update this resource

---

#### DELETE /[resources]/:id
**Description:** Delete resource

**Authentication:** Required

**Success Response (204):** No content

**Error Responses:**
- 404: Resource not found
- 403: No permission to delete this resource

---

## Error Codes

| Code | Description |
|------|-------------|
| VALIDATION_ERROR | Request data failed validation |
| UNAUTHORIZED | Authentication required |
| FORBIDDEN | Insufficient permissions |
| NOT_FOUND | Resource not found |
| CONFLICT | Resource already exists (e.g., duplicate email) |
| RATE_LIMIT_EXCEEDED | Too many requests |
| INTERNAL_ERROR | Server error |

---

## Rate Limiting

**Limits:**
- Authenticated requests: 100 requests per minute
- Unauthenticated requests: 20 requests per minute
- Auth endpoints (login/register): 5 requests per minute

**Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642684800
```

**Error Response (429):**
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again in 30 seconds.",
    "retry_after": 30
  }
}
```

---

## Versioning Strategy

**Current Version:** v1

**URL Structure:**
- `/api/v1/users`
- `/api/v1/[resources]`

**When to version:**
- Breaking changes to existing endpoints
- Significant data structure changes
- Removal of endpoints

**Deprecation Notice:**
- 6 months warning before deprecating v1
- Clear migration guide provided

---

## Webhooks (Future)

**Future Enhancement:** Allow clients to subscribe to events

**Example Events:**
- `resource.created`
- `resource.updated`
- `resource.deleted`
- `user.created`

---

## OpenAPI / Swagger Spec

**Location:** `/api/v1/docs`

**Tools:**
- Interactive documentation
- Try out endpoints
- Download OpenAPI spec (JSON/YAML)

---

## Example API Client Usage

### JavaScript (Fetch)
```javascript
const response = await fetch('https://api.yourdomain.com/v1/resources', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${accessToken}`,
    'Content-Type': 'application/json'
  }
});

const data = await response.json();
```

### cURL
```bash
curl -X GET "https://api.yourdomain.com/v1/resources" \
  -H "Authorization: Bearer your-token-here" \
  -H "Content-Type: application/json"
```

---

## Security Considerations

- ✅ All endpoints use HTTPS
- ✅ Sensitive data (passwords) never returned in responses
- ✅ Input validation on all endpoints
- ✅ SQL injection protection (parameterized queries)
- ✅ Rate limiting to prevent abuse
- ✅ CORS configured for allowed origins only

---

## Testing

### Postman Collection
- [Link to Postman collection export]
- Includes all endpoints with example requests

### Example Test Cases
1. Register new user → Verify 201 response
2. Login with valid credentials → Verify token received
3. Access protected endpoint without token → Verify 401
4. Create resource → Get resource → Verify data matches
5. Update resource with invalid data → Verify 422

---

## Notes

- All timestamps in ISO 8601 format (UTC)
- All IDs are UUIDs (v4)
- Passwords must be at least 8 characters with uppercase, lowercase, and number
- Email addresses validated with standard email regex
