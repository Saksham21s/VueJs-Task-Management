# Storage Strategy

## Two-Tier Storage Architecture

The application uses two storage systems, each designed for different types of data:

| Storage | Encryption | Capacity | Use Case |
|---------|-----------|----------|----------|
| expo-secure-store | AES-256 hardware-backed | Small values (< 4KB) | Tokens, secrets |
| AsyncStorage | None (plain text) | Unlimited | Caches, preferences, navigation state |

```mermaid
flowchart TD
    subgraph APP["Application"]
        A[Auth Store]
        B[TanStack Query Cache]
        C[Navigation State]
        D[UI Preferences]
        E[User Profile Cache]
    end

    subgraph STORAGE["Storage Layer"]
        F[SecureStore<br/>Encrypted]
        G[AsyncStorage<br/>Plain Text]
    end

    A -->|token| F
    A -->|user data| G
    B -->|query cache| G
    C -->|nav state| G
    D -->|preferences| G
    E -->|profile cache| G
```

## Data Classification

Data is classified into four tiers based on sensitivity:

### Tier 1: Critical Secrets

| Data | Storage | Reason |
|------|---------|--------|
| JWT auth token | SecureStore | Encrypted at rest; compromised token = full account access |
| Push notification token | SecureStore | Used to identify device for push notifications |

### Tier 2: Sensitive User Data

| Data | Storage | Reason |
|------|---------|--------|
| Cached user profile | AsyncStorage | Contains name, email, avatar URL. Non-sensitive but private |
| Cached posts | AsyncStorage (via TanStack Query) | Public content, but user-specific feed state |

### Tier 3: Application State

| Data | Storage | Reason |
|------|---------|--------|
| Navigation state | AsyncStorage | Last screen for cold start restore. Params are redacted |
| Query cache | AsyncStorage | Speeds up app start with cached server data |
| UI preferences | AsyncStorage | Theme, dismissed warnings, date ranges |

### Tier 4: Ephemeral

| Data | Storage | Reason |
|------|---------|--------|
| Component-local state | None (React state) | Discarded on component unmount |
| In-memory token cache | JavaScript variable | Process-scoped, discarded on app close |

## SecureStore Service Wrapper

The storage service provides a thin wrapper around SecureStore:

```typescript
import * as SecureStore from 'expo-secure-store';

export const storageService = {
  saveToken: async (token: string): Promise<void> => {
    return await SecureStore.setItemAsync('auth_token', token);
  },

  getToken: async (): Promise<string | null> => {
    return await SecureStore.getItemAsync('auth_token');
  },

  removeToken: async (): Promise<void> => {
    return await SecureStore.deleteItemAsync('auth_token');
  },
};
```

The wrapper exists for three reasons:
1. If the SecureStore API changes, only the wrapper needs to be updated
2. Testing can mock this service instead of SecureStore directly
3. Future encryption or migration logic can be added in one place

## AsyncStorage Key Convention

AsyncStorage keys follow a consistent naming convention:

| Key Pattern | Purpose |
|-------------|---------|
| `cached_user` | Cached user profile |
| `user_*` | Auth-related data |
| `NAVIGATION_STATE_V1` | Persisted navigation state (versioned) |
| `CACHE_*` | Cache management keys |
| `chat_warning_dismissed_{userId}` | Per-user dismissed warnings |
| `*` (TanStack Query keys) | Query cache persisted by TanStack Query |

## Cache Cleanup on Logout

When the user logs out, all AsyncStorage data is cleared:

```typescript
const logout = async () => {
  // Clear all AsyncStorage
  const allKeys = await AsyncStorage.getAllKeys();
  if (allKeys?.length) {
    await AsyncStorage.multiRemove(allKeys);
  }

  // Clear SecureStore
  await SecureStore.deleteItemAsync('auth_token');

  // Clear TanStack Query cache
  queryClient.clear();
};
```

This ensures that:
- No user data is accessible after logout
- Navigation state does not reveal the previous user's last screen
- Query caches do not mix between different user sessions

## Related Documents

- For token management: [Token Management](./02-token-management.md)
- For API client architecture: [API Client Architecture](./01-api-client-architecture.md)
- For security: [Data Security](../10-security/01-data-security.md)
- For auth cleanup: [Logout and Cleanup](../05-authentication/06-logout-cleanup.md)
