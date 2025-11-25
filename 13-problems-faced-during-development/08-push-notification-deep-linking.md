# Problem: Push Notification Deep Linking

## The Problem

When a user taps a push notification, the application must navigate to the correct screen. This sounds simple. But "the correct screen" depends on a complex combination of factors:

1. **App state**: Is the app in the foreground, background, or killed?
2. **Auth state**: Is the user authenticated? (A notification tap while logged out should not crash)
3. **Navigation state**: Is the navigation container mounted and ready?
4. **Deep link target**: Does the target screen exist in the current navigation stack?
5. **Data availability**: Is the data referenced by the notification still available?

In early testing, notification tapping worked in the foreground but failed in the background (navigated to wrong screen) and crashed on cold start (navigation not ready).

```
Notification tap results before fix:
┌──────────────────────────────────────────┐
│  Foreground: ✅ Works correctly           │
│  Background: ❌ Navigates to wrong screen │
│  Killed: ❌ App crashes on launch         │
│  Killed + no auth: ❌ Blank screen        │
└──────────────────────────────────────────┘
```

## Why Cold Start Deep Linking Fails

When the app is killed and the user taps a notification, the following sequence must happen before navigation can occur:

```mermaid
sequenceDiagram
    participant User
    participant OS
    participant App
    participant Auth
    participant Nav

    User->>OS: Taps notification
    OS->>App: Launch app with notification data

    App->>App: Initialize Hermes engine (0-500ms)
    App->>App: Load JS bundle (100-1000ms)

    App->>Auth: AuthProvider checks auth state
    Auth->>Auth: Check SecureStore for tokens (50ms)
    Auth->>Auth: Validate token (network request: 200-500ms)

    App->>Nav: NavigationContainer mounts
    Nav->>Nav: Initialize navigation state (50ms)

    Note over App,Nav: Problem: Navigation happens before auth resolves!

    App->>App: Try to navigate to PostDetail
    App->>App: ❌ Auth not ready → user not authenticated
    App->>App: ❌ Auth navigator shows login screen instead
    Note over App: Notification navigation is lost!
```

The critical issue is **timing**. The notification response fires immediately on launch, but the navigation system is not ready. By the time navigation is ready, the notification response event is already consumed.

## The Solution: Notification Queue with Readiness Checks

The solution is to store the pending notification in a queue and process it only when all dependencies are ready:

```typescript
// Notification deep link handler
let pendingNotification: NotificationData | null = null;

// Called when notification is tapped
function handleNotificationTap(notificationData: NotificationData) {
  pendingNotification = notificationData;
  processPendingNotification();
}

// Called when auth and navigation are ready
function processPendingNotification() {
  if (!pendingNotification) return;
  if (!isAuthReady) return; // Auth not resolved yet
  if (!isNavigationReady) return; // Nav not mounted yet

  const { type, targetId } = pendingNotification.data;

  // Navigation is ready, auth is resolved — navigate!
  switch (type) {
    case 'like':
    case 'comment':
    case 'echo':
      navigationRef.navigate('PostDetail', { postId: targetId });
      break;
    case 'follow':
      navigationRef.navigate('ProfileDetail', { userId: targetId });
      break;
    case 'message':
      navigationRef.navigate('ChatRoom', { userId: targetId });
      break;
  }

  pendingNotification = null; // Clear after processing
}
```

```mermaid
flowchart TD
    NOTIF[Notification tapped] --> STORE[Store in pendingNotification]

    STORE --> CHECK_AUTH{Auth ready?}
    CHECK_AUTH -->|No| WAIT_AUTH[Wait for auth.onReady()]
    WAIT_AUTH --> CHECK_AUTH

    CHECK_AUTH -->|Yes| CHECK_NAV{Navigation ready?}
    CHECK_NAV -->|No| WAIT_NAV[Wait for navigationRef.isReady()]
    WAIT_NAV --> CHECK_NAV

    CHECK_NAV -->|Yes| EXTRACT[Extract type and targetId]

    EXTRACT --> ROUTE{Route by notification type}
    ROUTE -->|like/comment/echo| POST[Navigate to PostDetail]
    ROUTE -->|follow| PROFILE[Navigate to ProfileDetail]
    ROUTE -->|message| CHAT[Navigate to ChatRoom]

    POST --> CLEAR[Clear pendingNotification]
    PROFILE --> CLEAR
    CHAT --> CLEAR
```

## Handling the "Logged Out" Case

If the user taps a notification but is not authenticated (e.g., they logged out on another device), the app should show the login screen. The pending notification should be cleared — navigating to content while logged out is not possible.

```typescript
auth.onAuthStateChanged((user) => {
  isAuthReady = true;

  if (!user) {
    // User is not authenticated — clear the pending notification
    pendingNotification = null;
    return;
  }

  processPendingNotification();
});
```

## Handling the "Deleted Content" Case

If the notification references content that no longer exists (e.g., a deleted post), the target screen will show a "Content not found" state. The navigation should still happen — the screen handles the error gracefully rather than the app crashing.

```typescript
// In PostDetail screen:
const { data: post, isLoading, error } = usePostDetail(postId);

if (error?.status === 404) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Post Not Found</Text>
      <Text style={styles.description}>
        This post may have been deleted by its author.
      </Text>
      <Button title="Go Back" onPress={() => navigation.goBack()} />
    </View>
  );
}
```

## The Complete Handler

```typescript
// App.tsx or RootNavigator.tsx
useEffect(() => {
  // Check for notification that launched the app (cold start)
  Notifications.getLastNotificationResponseAsync()
    .then((response) => {
      if (response?.notification) {
        handleNotificationTap(response.notification.request.content);
      }
    });

  // Listen for notification taps while app is running
  const subscription = Notifications.addNotificationResponseReceivedListener(
    (response) => {
      handleNotificationTap(response.notification.request.content);
    }
  );

  return () => subscription.remove();
}, []);

// This effect watches for auth changes and navigation readiness
useEffect(() => {
  if (authState.isLoaded && navigationRef.current?.isReady()) {
    processPendingNotification();
  }
}, [authState.isLoaded, navigationRef.current?.isReady()]);
```

## Results After Fix

```
Notification tap results after fix:
┌──────────────────────────────────────────┐
│  Foreground: ✅ Works correctly           │
│  Background: ✅ Works correctly           │
│  Killed: ✅ Works correctly               │
│  Killed + no auth: ✅ Shows login screen  │
│  Deleted content: ✅ Shows "not found"    │
└──────────────────────────────────────────┘
```

## Key Lessons

1. **Notification tapping is not a single event — it is a multi-step process**. The notification fires before auth and navigation are ready. Queue it.
2. **Check `getLastNotificationResponseAsync()` for cold start**. The notification listener only fires while the app is running. Cold start requires explicitly checking for the notification that launched the app.
3. **Never assume content still exists**. Always handle 404 errors gracefully.
4. **Clear the pending notification on logout**. A notification meant for User A should not navigate for User B.
5. **Test all four app states**: foreground, background, killed with auth, killed without auth.

## Related

- [Push Notifications](../06-features/05-notifications/01-push-notifications.md)
- [Routing Architecture](../02-navigation/01-routing-architecture.md)
- [Auth Flow Overview](../05-authentication/01-auth-flow-overview.md)
