# Session Restore Flow

## Cold Start Session Restore

When the user opens the app, the session must be restored from persisted storage before any screens can be shown. This flow determines whether the user sees the login screen or the main app.

```mermaid
sequenceDiagram
    participant App
    participant Splash
    participant AuthStore
    participant SecureStore
    participant AsyncStorage
    participant API

    App->>Splash: Show splash screen
    App->>AuthStore: hydrate()

    AuthStore->>SecureStore: getItemAsync('auth_token')
    AuthStore->>AsyncStorage: getItem('cached_user')

    alt Token found
        SecureStore-->>AuthStore: Token
        AsyncStorage-->>AuthStore: User data (or null)

        AuthStore->>AuthStore: Warm in-memory cache
        AuthStore->>AuthStore: Set token + user state
        AuthStore->>AuthStore: Set isLoading = false

        App->>App: Render Main screen (with cached data)

        par Background validation
            AuthStore->>API: GET /user?basic_info=1
            API-->>AuthStore: Fresh user data
            AuthStore->>AuthStore: Update user state
        and
            App->>Firebase: Initialize Firebase
            App->>FCM: Register push notifications
        end

    else No token
        SecureStore-->>AuthStore: null
        AuthStore->>AuthStore: Set isLoading = false
        App->>App: Render Login screen
    end

    Splash-->>App: Hide splash screen
```

## Hydration Timeline

```mermaid
gantt
    title Session Restore Timeline
    dateFormat X
    axisFormat %s

    section Storage Reads
    SecureStore Read           : 0, 5
    AsyncStorage Read          : 0, 5

    section Rendering
    Set Auth State             : 5, 10
    Render Navigation          : 10, 15

    section Background
    Background API Validation  : 15, 35
    Firebase Init              : 15, 40
    Push Notification Reg      : 15, 40
```

**Target metrics:**
- Time to interactive: < 200ms (SecureStore + AsyncStorage read)
- Time to fresh data: < 2000ms (API validation + Firebase init)
- Splash screen minimum: 2 seconds (branding)

## Stub Profile Pattern

Between the time the app renders and the time the API validation completes, the app shows cached user data. This "stub profile" pattern ensures the UI renders immediately.

```typescript
const hydrate = async () => {
  try {
    const [savedToken, savedUser] = await Promise.all([
      SecureStore.getItemAsync('auth_token'),
      AsyncStorage.getItem('cached_user'),
    ]);

    if (savedToken) {
      // 1. Warm in-memory cache for API requests
      setTokenCache(savedToken);
      setTokenState(savedToken);

      // 2. Restore user data from cache for instant UI
      if (savedUser) {
        setUserState(JSON.parse(savedUser));
      }

      // 3. Validate token with background API call
      //    Updates user data when complete
      refreshProfile().catch(() => null);
    }
  } finally {
    setIsLoading(false);
  }
};
```

**Why this matters:** Without the stub profile, the screen would show a loader while the API validates the token. On a slow network, this could take 5+ seconds. With the stub profile, the user sees their profile immediately and the data refreshes in the background.

## Inactivity Detection

The app tracks user activity (navigation events, API calls) to extend the session. If the app is inactive for an extended period, the token is re-validated on next use.

The navigation state is persisted with debounced writes:

```typescript
const handleStateChange = (state) => {
  if (!state) return;

  // Debounce persistence to avoid excessive writes
  if (persistTimerRef.current) clearTimeout(persistTimerRef.current);

  persistTimerRef.current = setTimeout(() => {
    // Redact sensitive params before storing
    const minimalState = {
      ...state,
      routes: state.routes.map(r => ({
        name: r.name,
        params: undefined,
      })),
    };
    AsyncStorage.setItem(NAVIGATION_STATE_KEY, JSON.stringify(minimalState));
  }, 1000);
};
```

## Profile Refresh on Token Validation

The `refreshProfile` function validates the token by fetching the current user profile:

```typescript
const refreshProfile = async () => {
  try {
    const res = await apiClient.get('user?basic_info=1');

    if (res.data?.status && res.data?.data) {
      const userData = res.data.data;
      setUserState(userData);
      await AsyncStorage.setItem('cached_user', JSON.stringify(userData));
      return userData;
    }
  } catch (err) {
    // Token expired or invalid
    if (err.response?.status === 401) {
      await logout();
    }
    throw err;
  }
};
```

This function is called:
1. On app start (after hydrate)
2. After login (to get fresh profile data)
3. When the auth state is explicitly refreshed

## Related Documents

- For auth context: [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md)
- For token management: [Token Management](../04-api-services/02-token-management.md)
- For storage strategy: [Storage Strategy](../04-api-services/03-storage-strategy.md)
- For logout: [Logout and Cleanup](./06-logout-cleanup.md)
