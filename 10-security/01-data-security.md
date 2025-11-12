# Data Security

## Data Classification

The application classifies data into four tiers based on sensitivity. Each tier has different storage and handling requirements.

| Tier | Classification | Examples | Storage | Encryption |
|------|---------------|----------|---------|------------|
| 1 | Critical | JWT token, FCM token | SecureStore | AES-256 hardware-backed |
| 2 | Sensitive | User profile, email | AsyncStorage | Application-layer only |
| 3 | Operational | Navigation state, preferences | AsyncStorage | None |
| 4 | Public | Post content, comments | TanStack Query cache | None |

## Token Storage

JWT tokens are stored with three layers of protection:

```mermaid
flowchart LR
    TOKEN[JWT Token] --> CACHE[In-Memory Cache<br/>Process-scoped]
    TOKEN --> SECURE[SecureStore<br/>Encrypted at rest]

    CACHE -->|"Cleared on"| LOGOUT[Logout]
    CACHE -->|"Cleared on"| 401[401 Response]
    SECURE -->|"Deleted on"| LOGOUT
```

## Secure Coding Practices

| Practice | Implementation |
|----------|---------------|
| No hardcoded secrets | All keys in env variables (EXPO_PUBLIC_*) |
| Token in-memory cache | Prevents repeated SecureStore reads |
| 401 clears cache | Prevents stale token usage |
| Logout clears all state | AsyncStorage + SecureStore + QueryCache |
| HTTPS only | All API communication encrypted |

## Related Documents

- For token management: [Token Management](./02-token-management.md)
- For storage strategy: [Storage Strategy](../04-api-services/03-storage-strategy.md)
- For auth cleanup: [Logout and Cleanup](../05-authentication/06-logout-cleanup.md)
