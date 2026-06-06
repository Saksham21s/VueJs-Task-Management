# Google Authentication

## Google OAuth Flow

Google authentication allows users to sign up or log in using their Google account. The flow uses the `expo-auth-session` library to open a browser-based OAuth flow and obtain an access token.

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Browser
    participant Google
    participant Backend

    User->>App: Taps "Sign in with Google"
    App->>Browser: Open Google OAuth consent screen

    User->>Browser: Select Google account
    User->>Browser: Grant permissions

    Browser->>Google: Authorization code
    Google-->>Browser: Access token

    Browser-->>App: Return access token
    App->>App: Close browser

    App->>Backend: POST /api/auth/google/login { access_token }
    Backend->>Google: Validate access token
    Google-->>Backend: User info
    Backend->>Backend: Create/find user
    Backend-->>App: Return JWT + user data

    App->>App: Save token, set auth state
    App->>User: Navigate to Main app
```

## Implementation Details

### OAuth Client Configuration

The Google OAuth client is configured with client IDs for Android, iOS, and Web:

```typescript
import * as Google from 'expo-auth-session/providers/google';

const [request, response, promptAsync] = Google.useAuthRequest({
  androidClientId: process.env.EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID,
  iosClientId: process.env.EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID,
  webClientId: process.env.EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID,
  scopes: ['profile', 'email', 'openid'],
});
```

Each platform requires its own client ID registered in the Google Cloud Console:

| Platform | Client ID Source | Purpose |
|----------|-----------------|---------|
| Android | Firebase Console -> Android app | Google Sign-In on Android devices |
| iOS | Firebase Console -> iOS app | Google Sign-In on iOS devices |
| Web | Google Cloud Console -> Web credentials | Fallback and development |

### Auth Request Hook

```typescript
const useGoogleAuthRequest = () => {
  const timeoutRef = useRef(null);
  const isLoadingRef = useRef(false);
  const [error, setError] = useState('');

  const [request, response, promptAsync] = Google.useAuthRequest({
    androidClientId: '...',
    iosClientId: '...',
    webClientId: '...',
    scopes: ['profile', 'email', 'openid'],
  });

  const handleGooglePress = useCallback(async (onSuccess, onError) => {
    if (isLoadingRef.current || !promptAsync) return;

    setError('');
    isLoadingRef.current = true;

    // Set timeout to prevent hanging
    timeoutRef.current = setTimeout(() => {
      isLoadingRef.current = false;
      const msg = 'Google authentication timed out.';
      setError(msg);
      onError?.(msg);
    }, 30000);

    try {
      const result = await promptAsync();

      if (timeoutRef.current) clearTimeout(timeoutRef.current);
      isLoadingRef.current = false;

      if (result?.type === 'success' && result?.authentication?.accessToken) {
        onSuccess?.(result.authentication.accessToken);
      } else if (result?.type === 'error') {
        const errorMsg = result?.error?.message || 'Google authentication failed';
        setError(errorMsg);
        onError?.(errorMsg);
      }
    } catch (err) {
      if (timeoutRef.current) clearTimeout(timeoutRef.current);
      isLoadingRef.current = false;
      const msg = err?.message || 'Failed to authenticate with Google';
      setError(msg);
      onError?.(msg);
    }
  }, [promptAsync]);

  return {
    request,
    handleGooglePress,
    isLoading: isLoadingRef.current,
    error,
    isInitialized: !!request,
    clearError: () => setError(''),
    isAvailable: typeof promptAsync === 'function',
  };
};
```

### Token Exchange with Backend

After obtaining the Google access token, it is exchanged with the application's backend for a JWT:

```typescript
const handleGoogleLogin = () => {
  if (!googleAuthRequest.isAvailable) {
    setGeneralError('Google login is not available');
    return;
  }

  googleAuthRequest.handleGooglePress(
    (accessToken) => {
      googleLoginMutation.mutate({
        access_token: accessToken,
        timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
      });
    },
    (error) => {
      setGeneralError(error || 'Google authentication failed');
    }
  );
};
```

The backend validates the Google access token, retrieves the user's profile from Google, either finds an existing user by email or creates a new one, and returns a JWT token.

## Error Handling

| Error Scenario | User-Facing Message | Recovery |
|----------------|--------------------|----------|
| User cancels OAuth | No message (silent) | User can retry |
| Network timeout | "Google authentication timed out" | Retry |
| Invalid token returned | "Google authentication failed" | Retry |
| Backend validation fails | "Google login failed: ..." | Try email login |
| OAuth not available | "Google login is not available" | Use email login |

## Google vs Email Authentication: When to Use Which

| Factor | Google OAuth | Email/Password |
|--------|-------------|----------------|
| Speed | 2-3 taps, no typing | Requires filling form |
| Recovery | Account recovery via Google | Password reset flow |
| Privacy | Shares email with app | Email only |
| Offline availability | Requires network for OAuth | Requires network for login |
| Multi-device | Same Google account works | Same credentials work |

## Related Documents

- For email authentication: [Email/Phone Authentication](./02-email-phone-authentication.md)
- For auth flow overview: [Auth Flow Overview](./01-auth-flow-overview.md)
- For session management: [Session Restore Flow](./04-session-restore-flow.md)
