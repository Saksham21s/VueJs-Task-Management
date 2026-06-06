# Logout and Cleanup

## The Importance of Clean Logout

Logout is a destructive operation that must clean up state across multiple systems. A poorly implemented logout leaves:

- Stale tokens in SecureStore that could be reused
- Cached user data in AsyncStorage visible after re-login
- TanStack Query caches with stale server data
- Navigation state pointing to the previous user's last screen

The application implements a multi-step cleanup sequence that ensures no data leaks between sessions.

## Logout Sequence

```mermaid
sequenceDiagram
    participant User
    participant App
    participant AuthStore
    participant InMemory
    participant SecureStore
    participant AsyncStorage
    participant QueryCache

    User->>App: Taps "Logout"
    App->>AuthStore: logout()

    AuthStore->>InMemory: clearTokenCache()
    Note over AuthStore,InMemory: Step 1: Stop all requests from using old token

    AuthStore->>AsyncStorage: getAllKeys()
    AsyncStorage-->>AuthStore: [key1, key2, ...]
    AuthStore->>AsyncStorage: multiRemove(allKeys)
    Note over AuthStore,AsyncStorage: Step 2: Remove all cached data

    AuthStore->>SecureStore: deleteItemAsync('auth_token')
    Note over AuthStore,SecureStore: Step 3: Remove encrypted token

    AuthStore->>QueryCache: queryClient.clear()
    Note over AuthStore,QueryCache: Step 4: Clear all server data caches

    AuthStore->>AuthStore: setUser(null), setToken(null)
    Note over AuthStore: Step 5: Trigger navigation switch

    App-->>User: Show Login screen
```

## Cleanup Implementation

```typescript
const logout = useCallback(async () => {
  try {
    // ----------------------------------------------------------------
    // Step 1: Clear in-memory token cache
    // ----------------------------------------------------------------
    // This is the fastest path. Any API request that fires after this
    // point will NOT have an Authorization header, preventing accidental
    // use of the old token during the cleanup process.
    clearTokenCache();

    // ----------------------------------------------------------------
    // Step 2: Clear all AsyncStorage
    // ----------------------------------------------------------------
    // This removes:
    //   - Cached user profile (cached_user)
    //   - All TanStack Query persisted cache
    //   - Navigation state (prevents restoring old nav)
    //   - UI preferences (warnings dismissed, etc.)
    //   - Any other data stored by features
    const allKeys = await AsyncStorage.getAllKeys();
    if (allKeys?.length) {
      await AsyncStorage.multiRemove(allKeys);
    }

    // ----------------------------------------------------------------
    // Step 3: Wipe secure token
    // ----------------------------------------------------------------
    // Removes the encrypted JWT from SecureStore. Without this step,
    // the next user who opens the app would be automatically logged
    // in as the previous user.
    await SecureStore.deleteItemAsync('auth_token').catch(() => null);

    // ----------------------------------------------------------------
    // Step 4: Clear ALL TanStack Query caches
    // ----------------------------------------------------------------
    // Ensures that if another user logs in, they don't see cached data
    // from the previous session (e.g., another user's posts, notifications).
    queryClient.clear();

    // ----------------------------------------------------------------
    // Step 5: Reset React state (triggers navigation switch)
    // ----------------------------------------------------------------
    // Setting user and token to null causes the navigation stack to
    // switch from auth-stack to guest-stack (see RootNavigator key prop).
    setUserState(null);
    setTokenState(null);
  } catch (e) {
    console.error('[AUTH] Logout failed', e);
  }
}, [queryClient]);
```

## Cleanup Checklist

| Order | Action | Storage Layer | What Gets Removed | Why This Order |
|-------|--------|---------------|-------------------|----------------|
| 1 | `clearTokenCache()` | In-memory | Token variable | Immediate stop to outgoing requests |
| 2 | `multiRemove(allKeys)` | AsyncStorage | User data, caches, nav state | Largest cleanup first |
| 3 | `deleteItemAsync()` | SecureStore | Encrypted JWT | Prevents auto-login on next start |
| 4 | `queryClient.clear()` | TanStack Query | All server data caches | No stale data for next session |
| 5 | `setUser(null)` | React state | User + token state | Triggers navigation switch |

## Security Implications

| If This Step Is Skipped | Consequence |
|------------------------|-------------|
| Step 1 (in-memory) | In-flight requests may use invalid token longer |
| Step 2 (AsyncStorage) | Previous user's nav state restored on next launch |
| Step 3 (SecureStore) | Next user auto-logged in as previous user |
| Step 4 (query cache) | Previous user's posts/notifications visible to next user |
| Step 5 (state reset) | Navigation stack does not switch, stuck on auth stack |

## Edge Cases

**Logout during an in-flight API request:**
The in-memory cache is cleared first, so the request's interceptor will not add a token. If the request was already sent, the server's response will return with the old token -- this response is ignored when the state resets.

**Logout when already logged out:**
All operations are idempotent. `deleteItemAsync` on a non-existent key does not throw. `multiRemove` on an empty array is a no-op.

**Logout during onboarding:**
The user has no token yet (registration only produces a user object, not a token). The logout still clears user data and returns to the login screen.

## Related Documents

- For auth context: [Auth Context Deep Dive](../03-state-management/03-auth-context-deep-dive.md)
- For token management: [Token Management](../04-api-services/02-token-management.md)
- For storage strategy: [Storage Strategy](../04-api-services/03-storage-strategy.md)
- For session management: [Session Restore Flow](./04-session-restore-flow.md)
