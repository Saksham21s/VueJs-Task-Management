# API Design

## REST API Architecture

The backend follows RESTful conventions with versioned endpoints. All responses follow a consistent format.

## Endpoint Categories

| Category | Base Path | Description |
|----------|-----------|-------------|
| Auth | `/auth`, `/v3/auth/` | Authentication and registration |
| Posts | `/posts` | Post CRUD and interactions |
| Users | `/user`, `/users` | User profiles and social graph |
| Chat | `/messages` | Messaging and inbox |
| Notifications | `/notifications` | Push and in-app notifications |
| Regions | `/regions` | Geographic region management |

## Response Format

```typescript
// Success response
{
  "status": true,
  "data": { ... },
  "message": "Operation successful"
}

// Error response
{
  "status": false,
  "message": "Error description",
  "errors": { "field": ["Error message"] }
}

// Paginated response
{
  "data": [ ... ],
  "current_page": 1,
  "next_page": 2,
  "last_page": 10,
  "total": 200
}
```

## Authentication

All endpoints except auth endpoints require a Bearer token in the Authorization header:

```typescript
Authorization: Bearer <jwt_token>
```

## Related Documents

- For database design: [Database Schema](./02-database-schema.md)
- For API client: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
