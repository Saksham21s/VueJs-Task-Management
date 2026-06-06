# Auth Context Deep Dive

## Auth State Architecture

Authentication state is the most critical state in the application. It determines whether the user sees auth screens or the main app. The auth system must handle:

- Cold start: Restoring the session from encrypted storage
- Login: Obtaining a JWT and storing it securely
- Logout: Clearing all state without leaks
- Token refresh: Updating the user profile in the background
- Session invalidation: Detecting when the server invalidates the token

```mermaid
flowchart TD
    START[App Cold Start] --> HYDRATE[hydrateAuthState]
    HYDRATE --> CHECK{Token exists?}

    CHECK -->|Yes - SecureStore| RESTORE[Restore token to in-memory cache]
    RESTORE --> API[GET /user?basic_info=1]
    API --> VALID{Response status?}

    VALID -->|200| SET[Set user data + authenticated]
    VALID -->|401| LOGOUT[Clear token + redirect to login]

    CHECK -->|No| UNAUTH[Set unauthenticated]

    UNAUTH --> LOGIN_SCREEN[Show Login screen]
    SET --> MAIN[Show Main app]
```

## Token Storage Strategy

The application uses a three-tier token storage approach:

```mermaid
flowchart LR
    subgraph TIER1["Tier 1: In-Memory"]
        A[cachedToken variable]
        B[Fastest access - no async overhead]
    end

    subgraph TIER2["Tier 2: SecureStore"]
        C[auth_token key]
        D[Encrypted at rest - hardware backed]
    end

    subgraph TIER3["Tier 3: AsyncStorage (User only)"]
        E[cached_user key]
        F[Non-sensitive profile data]
    end

    API_REQUEST[API Request] -->|Check first| A
    A -->|"On miss"| C
    C -->|"On success"| A
```

### Tier 1: In-Memory Cache

The in-memory token cache is the fastest path. It is a simple variable in the `apiClient.js` module:

```typescript
let cachedToken: string | null = null;

export const clearTokenCache = () => { cachedToken = null; };
export const setTokenCache = (t: string) => { cachedToken = t; };
export const getTokenCache = () => cachedToken;
```

Every API request checks the in-memory cache first. If a token is present, it is injected into the `Authorization` header without any async storage operation. This reduces request latency by avoiding SecureStore reads on every call.

### Tier 2: SecureStore

SecureStore stores the JWT token with hardware-backed encryption. On Android, it uses the Android Keystore system. On iOS, it uses the Keychain Services API.

```typescript
// Saving token on login
await SecureStore.setItemAsync('auth_token', token);

// Reading token on cold start
const savedToken = await SecureStore.getItemAsync('auth_token');

// Deleting token on logout
await SecureStore.deleteItemAsync('auth_token');
```

### Why Not AsyncStorage for Tokens?

AsyncStorage stores data as plain text. A JWT token stored in AsyncStorage would be exposed if an attacker gains access to the device's file system. SecureStore encrypts the data at rest, providing protection against this class of attack.

## Session Restore Flow

On cold start, the auth state must be restored before the app can render the correct navigation stack.

```typescript
const hydrate = async () => {
  setIsLoading(true);

  try {
    // 1. Read token from SecureStore (parallelized with user data)
    const [savedToken, savedUser] = await Promise.all([
      SecureStore.getItemAsync('auth_token'),
      AsyncStorage.getItem('cached_user'),
    ]);

    if (savedToken) {
      // 2. Warm the in-memory cache immediately
      setTokenCache(savedToken);
      setTokenState(savedToken);

      // 3. Restore user data from cache for instant display
      if (savedUser) {
        setUserState(JSON.parse(savedUser));
      }

      // 4. Validate token with background API call
      refreshProfile().catch(() => {
        // If validation fails, token is invalid -- logout will trigger
      });
    }
  } catch (error) {
    console.error('[AUTH] Hydrate error:', error);
  } finally {
    setIsLoading(false);
  }
};
```

### Why Validate with an API Call?

Restoring the token from SecureStore tells the app that the user *was* authenticated. It does not tell the app that the token is *still* valid. The token could have expired while the app was closed, or the server could have revoked it.

The background API call (`GET /user?basic_info=1`) validates the token. If it returns 401, the logout sequence is triggered immediately, preventing the user from seeing stale data from a dead session.

### Stub Profile Pattern

There is a delay between showing the main screen (after hydrate) and the profile validation completing. During this time, the app shows cached user data. This "stub profile" ensures the UI renders immediately with the data it has, then updates when the API call completes.

- App start -> hydrate -> show Main -> render with cached user -> API call -> update with fresh user
- Total time to interactive: ~200ms (SecureStore read + AsyncStorage read)
- Total time to fresh data: ~1000ms (plus API round trip)

## Login Flow

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Hook
    participant API
    participant SecureStore
    participant Cache

    User->>Screen: Enters email + password
    Screen->>Hook: handleLoginPress()
    Hook->>Hook: Validate form locally
    Hook->>Hook: Execute reCAPTCHA
    Hook->>API: POST /auth/login
    API-->>Hook: { token, user }

    Hook->>SecureStore: Save token
    Hook->>Cache: Cache user data
    Hook->>Cache: Warm in-memory token

    Hook-->>Screen: Set isLoggedIn = true
    Screen->>User: Show success animation

    Note over Screen,User: 1 second delay for user to see success
    Hook->>Hook: Navigate to Main app
```

The login flow has a deliberate 1-second delay between showing the success message and navigating to the main app. This gives the user visual confirmation that login succeeded before the screen changes.

## Logout Flow

Logout is a destructive operation that must clean up state across multiple systems:

```typescript
const logout = useCallback(async () => {
  try {
    // 1. Immediately clear in-memory token
    //    Prevents any in-flight requests from using the old token
    clearTokenCache();

    // 2. Clear all AsyncStorage
    //    This removes: user data, query cache, navigation state, preferences
    const allKeys = await AsyncStorage.getAllKeys();
    if (allKeys?.length) {
      await AsyncStorage.multiRemove(allKeys);
    }

    // 3. Wipe secure token
    //    Ensures next cold start does not restore a dead session
    await SecureStore.deleteItemAsync('auth_token');

    // 4. Clear all TanStack Query caches
    //    Prevents stale data from appearing if another user logs in
    queryClient.clear();

    // 5. Reset React state last
    //    Setting user/token to null triggers the navigation switch
    setUserState(null);
    setTokenState(null);
  } catch (e) {
    console.error('[AUTH] Logout failed', e);
  }
}, [queryClient]);
```

### Logout Cleanup Checklist

| Order | Action | Why This Order |
|-------|--------|----------------|
| 1 | Clear in-memory token | Immediate stop to any outgoing requests with old credentials |
| 2 | Clear AsyncStorage | Removes user data, navigation state, and cached queries |
| 3 | Delete SecureStore token | Ensures fresh login is required on next app start |
| 4 | Clear TanStack Query cache | No stale data visible after re-login |
| 5 | Reset React state | Triggers navigation switch to auth stack |

## Dual Context Pattern

The auth implementation uses a **single context with all values**. The UI store uses a **dual context pattern** -- separate contexts for state and actions.

```typescript
// Auth: Single context with everything
<AuthContext.Provider value={{
  user, token, isAuthenticated, isLoading,
  setUser, setToken, logout, refreshProfile
}}>
  {children}
</AuthContext.Provider>

// UI: Dual contexts for performance
<UIStateContext.Provider value={state}>
  <UIActionsContext.Provider value={actions}>
    {children}
  </UIActionsContext.Provider>
</UIStateContext.Provider>
```

The dual context pattern prevents unnecessary re-renders:
- Components that only consume actions (like `handleScroll`) do not re-render when state changes
- Components that only consume state (like header visibility) do not re-render when action identities change

## Token Lifecycle Summary

```mermaid
stateDiagram-v2
    [*] --> Hydrating: App starts
    Hydrating --> Authenticated: Token found + validated
    Hydrating --> Unauthenticated: No token found
    Hydrating --> Unauthenticated: Token expired/revoked

    Authenticated --> Authenticated: API calls with Bearer token
    Authenticated --> Unauthenticated: 401 response from server
    Authenticated --> Unauthenticated: User logs out

    Unauthenticated --> Authenticated: User logs in
    Unauthenticated --> Authenticated: User registers
    Unauthenticated --> [*]: App closes
    Authenticated --> [*]: App closes (token persisted)
```

## Related Documents

- For Zustand store pattern: [Zustand Stores](./02-zustand-stores.md)
- For API client interceptors: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
- For TanStack Query cache: [TanStack Query Cache Strategy](./01-react-query-cache-strategy.md)
- For logout cleanup: [Logout and Cleanup](../05-authentication/06-logout-cleanup.md)
- For secure storage: [Storage Strategy](../04-api-services/03-storage-strategy.md)
