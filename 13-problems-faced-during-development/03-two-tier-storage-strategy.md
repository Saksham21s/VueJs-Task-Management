# Problem: Two-Tier Storage Strategy (SecureStore vs AsyncStorage)

## The Problem

Mobile applications need to store data locally. The naive approach is to store everything in one place — but different types of data have different security requirements.

Early in development, everything was stored in React Native's `AsyncStorage`. This included:

- Authentication tokens (access token, refresh token)
- User profile data
- Draft posts
- Cached feed data
- Notification preferences
- Language selection

**The problem**: AsyncStorage is not encrypted. On a rooted/jailbroken device, any application can read AsyncStorage contents. This means authentication tokens — which grant access to the user's account — were stored in plaintext. A malicious app on the same device could steal the token and impersonate the user.

```
┌──────────────────────────────────────────┐
│  ❌ Original: Everything in AsyncStorage │
├──────────────────────────────────────────┤
│  AsyncStorage (Unencrypted)              │
│  ┌────────────────────────────────────┐  │
│  │ 🔴 auth_token: "eyJhbGciOi..."    │  │ ← CRITICAL: Plaintext token
│  │ 🔴 refresh_token: "dGhpcyBp..."   │  │ ← CRITICAL: Plaintext token
│  │ 🟡 draft_post: "Today I visited..."│  │
│  │ 🟢 cached_posts: [...]             │  │
│  │ 🟢 language: "hi"                  │  │
│  │ 🟢 notification_prefs: [...]       │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

## Why Not Use SecureStore for Everything?

`expo-secure-store` uses the Keychain (iOS) or EncryptedSharedPreferences (Android) — both hardware-backed encrypted storage. It is secure. But it has tradeoffs:

| Aspect | AsyncStorage | SecureStore |
|--------|-------------|-------------|
| Encryption | None | AES-256 (hardware-backed) |
| Storage limit | No practical limit | ~8MB on iOS |
| Read/write speed | ~5ms per operation | ~50ms per operation |
| Survives app reinstall? | No (cleared) | Yes (Keychain persists) |
| Backup included? | Yes (iCloud/Google Drive) | No (Keychain excluded) |
| Use case | Non-sensitive data | Secrets, tokens |

Storing everything in SecureStore would:
1. Slow down every read/write operation by 10x
2. Risk hitting the storage limit (cached feed data can be 50MB+)
3. Increase complexity unnecessarily for non-sensitive data

## The Solution: Two-Tier Storage

The application now uses a two-tier strategy:

```mermaid
flowchart TD
    DATA[Data to store] --> CLASSIFY{Classify sensitivity}

    CLASSIFY -->|CRITICAL| SECURE[SecureStore<br/>Hardware encrypted]
    CLASSIFY -->|NON-SENSITIVE| ASYNC[AsyncStorage<br/>Unencrypted]

    SECURE --> TOKENS[auth_token, refresh_token]
    SECURE --> PUSH_TOKEN[push_token]
    SECURE --> USER_SESSION[session_data]

    ASYNC --> DRAFTS[draft_posts]
    ASYNC --> CACHE[cached_feed_data]
    ASYNC --> PREFS[user_preferences]
    ASYNC --> LANGUAGE[language_selection]
    ASYNC --> ONBOARDING[onboarding_status]
```

### Classification Rules

| Category | Examples | Storage | Reason |
|----------|---------|---------|--------|
| Authentication tokens | access_token, refresh_token | SecureStore | These grant account access. Theft = account compromise. |
| Push tokens | expo_push_token | SecureStore | Can be used to send spam notifications to the user. |
| User session | user_id, session_id | SecureStore | Identifies the user to the app on restart. |
| Draft content | post_drafts, comment_drafts | AsyncStorage | Non-sensitive, user-generated content. Loss is not catastrophic. |
| Cache data | feed_cache, profile_cache | AsyncStorage | Large volume, can be re-fetched. Encryption overhead not justified. |
| User preferences | language, theme, notification_settings | AsyncStorage | Non-sensitive. User would re-set these if data is lost. |
| Onboarding state | onboarding_completed | AsyncStorage | Non-sensitive. User would re-do onboarding if data is lost. |

### The Storage Service

```typescript
// src/services/storageService.ts
import * as SecureStore from 'expo-secure-store';
import AsyncStorage from '@react-native-async-storage/async-storage';

export const storageService = {
  // Critical data → SecureStore
  async setSecure(key: string, value: string): Promise<void> {
    await SecureStore.setItemAsync(key, value);
  },

  async getSecure(key: string): Promise<string | null> {
    return SecureStore.getItemAsync(key);
  },

  async deleteSecure(key: string): Promise<void> {
    await SecureStore.deleteItemAsync(key);
  },

  // Non-sensitive data → AsyncStorage
  async set(key: string, value: any): Promise<void> {
    await AsyncStorage.setItem(key, JSON.stringify(value));
  },

  async get<T>(key: string): Promise<T | null> {
    const val = await AsyncStorage.getItem(key);
    return val ? JSON.parse(val) : null;
  },

  async delete(key: string): Promise<void> {
    await AsyncStorage.removeItem(key);
  },
};
```

### The Critical Rule

On logout, **both** storage tiers must be cleared:

```typescript
async function logout() {
  // Clear secure data
  await storageService.deleteSecure('auth_token');
  await storageService.deleteSecure('refresh_token');
  await storageService.deleteSecure('push_token');

  // Clear non-sensitive data
  await storageService.delete('draft_posts');
  await storageService.delete('cached_feed');
  // NOTE: Do NOT clear language/theme preferences!
  // User wants these to persist even after logout.
}
```

## Key Lessons

1. **Classify data by sensitivity before choosing storage**. Not all data needs encryption.
2. **SecureStore operations are 10x slower than AsyncStorage**. Use AsyncStorage for non-sensitive bulk data.
3. **SecureStore data survives app reinstall**. This is useful for persistent sessions but can be a privacy concern. Handle accordingly.
4. **Clear both tiers on logout**. Forgetting to clear SecureStore tokens means the old session remains valid.
5. **Do not clear user preferences on logout**. Language, theme, and notification settings should survive logout-login cycles.

## Related

- [Storage Strategy](../04-api-services/03-storage-strategy.md)
- [Token Management](../04-api-services/02-token-management.md)
- [Logout Cleanup](../05-authentication/06-logout-cleanup.md)
