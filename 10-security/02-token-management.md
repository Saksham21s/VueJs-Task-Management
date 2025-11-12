# Token Management

## Token Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Issued: Login/Register
    Issued --> InMemory: Cached for fast API auth
    Issued --> SecureStore: Persisted for cold start
    InMemory --> Active: Used in Authorization header
    Active --> Expired: JWT TTL exceeded
    Active --> Revoked: Server invalidation
    Expired --> Cleared: 401 response
    Revoked --> Cleared: 401 response
    Cleared --> [*]: Require re-authentication
```

## Token Storage Layers

| Layer | Access Time | Persistence | Security |
|-------|-------------|-------------|----------|
| In-Memory | < 1 microsecond | App session only | Process-scoped |
| SecureStore | 1-5 milliseconds | Until deleted | AES-256 encrypted |

## 401 Handling

```typescript
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      cachedToken = null; // Immediate cache clear
    }
    return Promise.reject(error);
  }
);
```

## Related Documents

- For data security: [Data Security](./01-data-security.md)
- For API client: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
- For auth: [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md)
