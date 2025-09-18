# Token Management

## Token Architecture

The application uses JWT (JSON Web Token) for authentication. The token lifecycle spans multiple storage layers and is critical for both security and user experience.

```mermaid
flowchart LR
    subgraph STORAGE["Token Storage Layers"]
        A[In-Memory Variable<br/>cachedToken]
        B[SecureStore<br/>auth_token key]
    end

    subgraph LIFECYCLE["Token Lifecycle"]
        C[Issued on login]
        D[Cached in memory]
        E[Persisted in SecureStore]
        F[Sent with every request]
        G[Cleared on logout]
        H[Invalidated on 401]
    end

    C --> D
    C --> E
    D --> F
    E --> D
    G --> D
    G --> E
    H --> D
```

## Token Flow on App Start

```mermaid
sequenceDiagram
    participant App
    participant AuthStore
    participant SecureStore
    participant InMemory
    participant API

    App->>AuthStore: hydrate()
    AuthStore->>SecureStore: getItemAsync('auth_token')
    SecureStore-->>AuthStore: Token (or null)

    alt Token exists
        AuthStore->>InMemory: setTokenCache(token)
        AuthStore->>AuthStore: Set isAuthenticated = true
        AuthStore->>API: GET /user?basic_info=1
        API-->>AuthStore: 200 - User data
        API-->>AuthStore: 401 - Token invalid
        AuthStore->>AuthStore: On 401: trigger logout
    else No token
        AuthStore->>AuthStore: Set isAuthenticated = false
    end
```

## Token on Every API Request

```typescript
// Request interceptor in apiClient.js
apiClient.interceptors.request.use(async (config) => {
  // 1. Check in-memory cache (microseconds, no async)
  if (cachedToken) {
    config.headers.Authorization = `Bearer ${cachedToken}`;
    return config;
  }

  // 2. Fall back to SecureStore (milliseconds, async)
  try {
    const token = await SecureStore.getItemAsync('auth_token');
    if (token) {
      cachedToken = token; // Warm cache for next request
      config.headers.Authorization = `Bearer ${token}`;
    }
  } catch {
    // SecureStore read failed -- send request without auth
  }

  return config;
});
```

### Performance Comparison

| Storage Layer | Access Time | Async? | Security |
|-------------|-------------|--------|----------|
| In-memory variable | < 1 microsecond | No | Cleared on app close |
| SecureStore | 1-5 milliseconds | Yes | Encrypted at rest |
| AsyncStorage | < 1 millisecond | Yes | Plain text (not for tokens) |

The in-memory cache is used for hot paths (every API request). SecureStore is used on cold start and as a fallback when the in-memory cache is empty.

## Token on 401 Response

When the server returns 401, the response interceptor clears the in-memory cache immediately:

```typescript
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Clear in-memory token so no further requests use it
      cachedToken = null;

      // The auth store's refreshProfile will detect this
      // and trigger the full logout flow
    }
    return Promise.reject(error);
  }
);
```

This is a critical security measure. If the token is invalidated on the server side (password change, admin action, token expiry), the next API request returns 401. The in-memory cache is cleared immediately, preventing any further requests from using the invalid token.

The auth store's `refreshProfile` function makes a `GET /user?basic_info=1` request on app start and periodically. If this call returns 401, it triggers the full logout flow:

```typescript
const refreshProfile = async () => {
  try {
    const res = await apiClient.get('user?basic_info=1');
    // Success -- update user data
  } catch (err) {
    if (err.response?.status === 401) {
      await logout(); // Trigger full logout
    }
    throw err;
  }
};
```

## Token Lifecycle Summary

```mermaid
stateDiagram-v2
    [*] --> Issued: User logs in / registers
    Issued --> InMemory: Cached for fast access
    Issued --> SecureStore: Persisted for cold start
    InMemory --> Active: Used in Authorization header
    Active --> Expired: Token TTL exceeded
    Active --> Revoked: Server invalidates token
    Expired --> Cleared: 401 response
    Revoked --> Cleared: 401 response
    Cleared --> [*]: User must re-authenticate
    SecureStore --> Cleared: User logs out
```

## Security Considerations

| Concern | Mitigation |
|---------|------------|
| Token theft from memory | In-memory cache is process-scoped; other apps cannot read it |
| Token theft from storage | SecureStore encrypts at rest with hardware-backed keystore |
| Token replay | HTTPS for all API communication |
| Token expiry | Server validates expiry on every request |
| Token revocation | Server can invalidate tokens; client detects via 401 |
| Cross-tab/session sync | Not applicable for mobile; single session per device |

## Related Documents

- For API client setup: [API Client Architecture](./01-api-client-architecture.md)
- For storage strategy: [Storage Strategy](./03-storage-strategy.md)
- For auth flow: [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md)
- For logout cleanup: [Logout and Cleanup](../05-authentication/06-logout-cleanup.md)
