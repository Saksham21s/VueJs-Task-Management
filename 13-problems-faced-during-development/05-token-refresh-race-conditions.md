# Problem: Token Refresh Race Conditions

## The Problem

Authentication tokens expire after a set period (typically 1 hour). When a token expires, the app must refresh it using a refresh token before making any API call. The challenge arises when **multiple API calls are in flight simultaneously** and all of them detect an expired token at the same time.

Consider this scenario:

1. User opens the app. The feed screen fires 3 API calls simultaneously: `GET /feed`, `GET /notifications`, `GET /profile`
2. All 3 requests hit the API interceptor at the same time
3. All 3 detect an expired access token
4. All 3 attempt to refresh the token simultaneously

```
Time 0ms:   GET /feed       → Interceptor: "Token expired! Refresh!"
Time 0ms:   GET /notifications → Interceptor: "Token expired! Refresh!"
Time 0ms:   GET /profile      → Interceptor: "Token expired! Refresh!"
Time 100ms: 3x POST /auth/refresh fired simultaneously!
Time 200ms: Only one refresh succeeds (others fail with 409/429)
Time 300ms: 2 failed refreshes → user is logged out!
```

**Three simultaneous refresh requests** were fired. The server processes the first one successfully (new tokens issued). The second one detects that the refresh token is already used (or rate-limited) and returns an error. The third one also fails. The error handlers for the failed refreshes log the user out — even though a valid refresh already happened.

## The Solution: Refresh Queue with Lock

The solution is to ensure that **only one refresh request is in flight at any time**. All other requests that need a refresh should wait for the in-flight refresh to complete, then use the new token.

```typescript
// src/services/apiClient.ts
let isRefreshing = false;
let failedQueue: Array<{
  resolve: (token: string) => void;
  reject: (error: any) => void;
}> = [];

function processQueue(error: any, token: string | null) {
  failedQueue.forEach(({ resolve, reject }) => {
    if (error) {
      reject(error);
    } else {
      resolve(token!);
    }
  });
  failedQueue = [];
}

// Axios interceptor
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    // Only attempt refresh on 401 errors (and not on the refresh endpoint itself)
    if (error.response?.status === 401 && !originalRequest._retry) {
      if (isRefreshing) {
        // Another refresh is in flight — queue this request
        return new Promise((resolve, reject) => {
          failedQueue.push({
            resolve: (token: string) => {
              originalRequest.headers.Authorization = `Bearer ${token}`;
              resolve(apiClient(originalRequest));
            },
            reject,
          });
        });
      }

      // This is the first request to detect the expired token
      originalRequest._retry = true;
      isRefreshing = true;

      try {
        const newToken = await authService.refreshToken();
        // Update the failed request with the new token
        originalRequest.headers.Authorization = `Bearer ${newToken}`;
        // Process all queued requests with the new token
        processQueue(null, newToken);
        return apiClient(originalRequest);
      } catch (refreshError) {
        // Refresh failed — reject all queued requests
        processQueue(refreshError, null);
        // Trigger logout
        await authService.logout();
        return Promise.reject(refreshError);
      } finally {
        isRefreshing = false;
      }
    }

    return Promise.reject(error);
  }
);
```

```mermaid
sequenceDiagram
    participant Feed as GET /feed
    participant Notif as GET /notifications
    participant Profile as GET /profile
    participant Interceptor as Auth Interceptor
    participant Refresh as /auth/refresh

    Feed->>Interceptor: Request with expired token
    Notif->>Interceptor: Request with expired token
    Profile->>Interceptor: Request with expired token

    Interceptor->>Interceptor: Feed: 401 detected
    Interceptor->>Interceptor: isRefreshing = false → I will refresh

    Note over Interceptor: isRefreshing = true

    Interceptor->>Refresh: POST /auth/refresh (Feed initiated)

    Interceptor->>Interceptor: Notifications: 401 detected
    Interceptor->>Interceptor: isRefreshing = true → Queue this request

    Interceptor->>Interceptor: Profile: 401 detected
    Interceptor->>Interceptor: isRefreshing = true → Queue this request

    Refresh-->>Interceptor: New token issued

    Interceptor->>Interceptor: processQueue(null, newToken)
    Interceptor->>Interceptor: Feed: retry with new token
    Interceptor->>Intercetor: Notifications: retry with new token
    Interceptor->>Intercetor: Profile: retry with new token

    Feed-->>Feed: 200 OK
    Notif-->>Notif: 200 OK
    Profile-->>Profile: 200 OK
```

## Edge Cases Covered

### Edge Case: Refresh Token Also Expired

If the refresh token itself has expired (e.g., user has not used the app for 7+ days), the refresh endpoint returns a 401. In this case:

1. The refresh request fails
2. All queued requests are rejected
3. The user is logged out (tokens cleared, navigated to login screen)
4. The user must re-authenticate

### Edge Case: Network Error During Refresh

If the refresh request fails due to a network error (not a 401):

1. The refresh is retried once (a single retry in the catch block)
2. If the retry fails, all queued requests are rejected
3. The user is NOT logged out (network errors are transient)
4. The failed requests show an error state, and the user can retry

### Edge Case: Refresh Token Rotation

The server implements refresh token rotation — each refresh invalidates the previous refresh token and issues a new one. This means:

1. Two simultaneous refresh requests would cause one to succeed and one to fail (because the refresh token is already rotated)
2. With the queue mechanism, only one refresh ever fires, so rotation works correctly
3. In-flight requests use the original (now-invalidated) refresh token — but they go through the queue and never attempt their own refresh

## Key Lessons

1. **Never let two refresh requests happen simultaneously**. Use a lock (`isRefreshing`) and a queue.
2. **Process the queue atomically**. When the refresh completes, resolve all queued requests at once with the new token.
3. **Handle refresh token expiration separately** from network errors. Expired refresh token = logout. Network error = retry.
4. **Mark retried requests**. Use `_retry: true` on the request config to prevent infinite retry loops.
5. **Test with 10+ simultaneous requests**. A batch of requests fired on app cold start is the most common trigger.

## Why This Matters for Senior Engineering Interviews

At FAANG-level interviews, token refresh race conditions are a classic systems design problem. It tests your understanding of:
- **Distributed systems**: How to prevent two concurrent processes from duplicating work (the lock mechanism)
- **Failure handling**: Distinguishing between recoverable errors (network timeout) and unrecoverable errors (expired refresh token)
- **Queue management**: Processing a batch of pending operations atomically when a dependency resolves

Describing this pattern — with the lock, queue, atomic processing, and distinct error handling — demonstrates the kind of systems thinking expected at Staff+ level.

## Related

- [Token Management](../04-api-services/02-token-management.md)
- [API Client Architecture](../04-api-services/01-api-client-architecture.md)
- [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md)
