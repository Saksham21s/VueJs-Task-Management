# Push Notifications

## The Complexity of Mobile Push Notifications

Push notifications appear simple to the user: a banner slides down, they tap it, and they land on the relevant screen. Behind this simple interaction lies one of the most complex systems in mobile development. A push notification must navigate through five layers:

```mermaid
flowchart TD
    subgraph LAYER1["Layer 1: Trigger"]
        T1[User A likes User B's post]
        T2[User A sends message to User B]
        T3[User A follows User B]
    end

    subgraph LAYER2["Layer 2: Backend Delivery"]
        B1[Backend receives event]
        B2[Backend queries User B's push token]
        B3[Backend sends to FCM / APNs]
    end

    subgraph LAYER3["Layer 3: OS Routing"]
        O1[FCM routes to Android device]
        O2[APNs routes to iOS device]
        O3[OS decides: show banner / silent update]
    end

    subgraph LAYER4["Layer 4: App State"]
        A1[App is in foreground]
        A2[App is in background]
        A3[App is killed / not running]
    end

    subgraph LAYER5["Layer 5: User Action"]
        U1[User taps notification]
        U2[User swipes to dismiss]
        U3[User opens app from icon]
    end

    T1 --> B1
    T2 --> B1
    T3 --> B1

    B1 --> B2
    B2 --> B3

    B3 --> O1
    B3 --> O2

    O1 --> O3
    O2 --> O3

    O3 --> A1
    O3 --> A2
    O3 --> A3

    A1 --> U1
    A2 --> U1
    A3 --> U1
    A1 --> U2
    A2 --> U2
    A3 --> U3
```

Each layer introduces failure points. A notification can fail at any layer, and the application must handle every failure gracefully.

## The Architecture

The application uses **Firebase Cloud Messaging (FCM)** through the **Expo Notifications** library. Expo Notifications abstracts the platform differences between iOS (APNs) and Android (FCM) into a unified JavaScript API.

```mermaid
sequenceDiagram
    participant User
    participant App
    participant FCM
    participant Backend
    participant TriggerUser

    Note over User,TriggerUser: Registration Phase

    App->>App: App launches
    App->>App: Configure notification handler
    App->>User: Request notification permission

    alt Permission granted
        User-->>App: Permission: granted
        App->>FCM: getExpoPushTokenAsync()
        FCM-->>App: Expo push token: ExponentPushToken[xxxxx]
        App->>Backend: POST /users/push-token { token }
        Backend-->>App: 200 OK (token saved)

    else Permission denied
        User-->>App: Permission: denied
        App->>App: Use app without push notifications
    end

    Note over User,TriggerUser: Notification Delivery Phase

    TriggerUser->>Backend: Likes post, sends message, etc.
    Backend->>Backend: Look up User's push token
    Backend->>FCM: Send push request to FCM API
    FCM-->>App: Deliver notification to device

    alt App in foreground
        App->>App: setNotificationHandler fires
        App->>User: Show in-app banner (non-blocking)
    else App in background
        App->>App: OS shows system notification
        User->>App: Taps notification
        App->>App: Extract data from notification
        App->>App: Deep link to target screen
    end
```

## The Four App States Every Notification Must Handle

A push notification can arrive in four different app states. Each state requires different handling:

### State 1: App in Foreground

When the app is active and visible, the system notification banner is suppressed. Instead, the app has full control over how to display the notification.

**Expected behavior**: Show a non-blocking in-app banner at the top of the screen. The user can tap it to navigate or ignore it to continue their current task.

**Edge case**: What if an in-app banner appears while the user is typing a chat message? The banner must not dismiss the keyboard or shift focus. Solution: The banner overlays the content without intercepting touch events on the underlying UI.

### State 2: App in Background (Suspended)

The app is in memory but not currently active. The OS shows a system notification banner.

**Expected behavior**: The notification appears as a system banner. Tapping it brings the app to the foreground and navigates to the relevant screen.

**Edge case**: The user receives 5 notifications while the app is in the background. They tap one. The `addNotificationResponseReceivedListener` fires once with the notification data of the tapped notification. The other 4 remain in the notification tray.

### State 3: App Killed (Not Running)

The app process has been terminated by the OS (due to memory pressure) or by the user (swiping up on the app switcher).

**Expected behavior**: This is the hardest state to handle. When the user taps a notification with the app killed, the app must cold-start, initialize all providers, restore navigation state, and navigate to the correct screen -- all without the user seeing a flash of the home screen.

**Edge case**: The `addNotificationResponseReceivedListener` may not fire immediately on cold start. The initial notification data is available via `Notifications.getLastNotificationResponseAsync()`. The app must check both sources.

### State 4: App in Background with Active Chat

The user is actively chatting with User A. User B sends a message in a different conversation.

**Expected behavior**: The in-app banner should show User B's message without disrupting the active chat. Tapping the banner navigates to User B's conversation.

**Edge case**: When the user returns to User A's conversation, the messages from both conversations must be up-to-date. The Firebase listener for User A's conversation should have been active throughout.

```
┌────────────────────────────────────┐
│  Active Chat: User A               │
│  ┌──────────────────────────────┐  │
│  │ User A: Hey, are you free?   │  │
│  │ You: Yes, let's meet at 5    │  │
│  │ User A: Perfect!             │  │
│  │                              │  │
│  ├──────────────────────────────┤  │
│  │ 📩 User B sent a message     │  │ ← In-app banner overlay
│  │                              │  │
│  └──────────────────────────────┘  │
│                                    │
│  [Type a message...]          [➤] │
└────────────────────────────────────┘
```

## The Complete Notification Flow

```mermaid
flowchart TD
    NOTIFICATION[Push notification arrives]

    NOTIFICATION --> STATE{App State?}

    STATE -->|Foreground| HANDLER[setNotificationHandler fires]
    HANDLER --> SHOW_BANNER{shouldShowAlert?}
    SHOW_BANNER -->|true| IN_APP[Show in-app banner at top]
    SHOW_BANNER -->|false| SILENT[Silent update only]

    STATE -->|Background| SYSTEM[OS shows system banner]
    SYSTEM --> TAP{User taps?}
    TAP -->|Yes| RESPONSE[Notification response listener fires]
    TAP -->|No| DISMISS[Notification remains in tray]

    STATE -->|Killed| COLD_START[App cold starts]
    COLD_START --> INIT[Initialize providers]
    INIT --> CHECK_LAST_RESPONSE[Check getLastNotificationResponseAsync]

    CHECK_LAST_RESPONSE --> HAS_DATA{Has response data?}
    HAS_DATA -->|Yes| DEEP_LINK[Extract type + targetId]
    HAS_DATA -->|No| NORMAL_FLOW[Normal app launch flow]

    RESPONSE --> DEEP_LINK
    IN_APP --> DEEP_LINK

    DEEP_LINK --> ROUTE{Route by type}
    ROUTE -->|like / comment / echo| POST[Navigate to PostDetail]
    ROUTE -->|follow| PROFILE[Navigate to ProfileDetail]
    ROUTE -->|message| CHAT[Navigate to ChatRoom]
```

## Deep Linking Reliability on Cold Start

The most fragile path in the notification system is handling a notification tap when the app is killed. Here is every step that can fail:

| Step | Failure | Impact | Mitigation |
|------|---------|--------|------------|
| System delivers notification | OS delays delivery | Notification arrives late | None (OS controlled) |
| User taps notification | OS starts app with launchOptions | launchOptions may not include notification | Check both launchOptions and getLastNotificationResponseAsync |
| App initializes providers | Auth provider not ready | Navigation fails (user not authenticated) | Wait for auth state before navigating |
| Navigation ready | Navigation container not mounted | navigate() called before navigation is ready | Use ref-based navigation with ready state check |
| Screen loads | Data not in cache | Screen shows loading state | Prefetch data from notification targetId |
| User sees screen | Screen not in navigation stack | Navigation error (screen not found) | Use conditional navigation (reset stack if needed) |

The application handles these failures by:
1. Storing the pending notification in a Zustand store during init
2. Waiting for `authState` to be resolved (user is logged in)
3. Waiting for `navigationRef` to be ready
4. Then navigating

This ensures that even on the first launch after install, notification tapping works correctly.

## Push Token Lifecycle

Push tokens are not permanent. They can change when:

1. **App is reinstalled**: New installation = new token
2. **OS update**: iOS may generate a new push token after an OS update
3. **Token expiration**: Expo push tokens may expire after several months
4. **Permission change**: User revokes and re-grants permission

The application handles token changes by:
1. Requesting a fresh token on every cold start
2. Comparing with the previously stored token
3. Sending the new token to the backend only if it changed
4. The backend replaces the old token with the new one

## Notification Priority and Delivery

Push notifications on Android can be assigned different priority levels, which affect how urgently the device delivers them:

| Priority | System Behavior | Use Case |
|----------|----------------|----------|
| HIGH | Wake device, show heads-up notification, wake lock | Direct messages, time-sensitive alerts |
| DEFAULT | Show notification, may be delayed on Doze mode | Likes, comments, follows |
| LOW | Delayed delivery, no sound, no vibration | Content suggestions, reminders |

The application uses the **DEFAULT** priority for most notifications. Direct messages use **HIGH** priority. This ensures that chat messages always wake the device, while social interactions (likes, follows) can wait a few seconds.

## Related Documents

- For notification system: [Notification System](./02-notification-system.md)
- For Firebase setup: [Firebase Integration](../../04-api-services/04-firebase-integration.md)
- For deep linking: [Routing Architecture](../../02-navigation/01-routing-architecture.md)
- For app initialization: [Provider Composition](../../01-architecture/03-provider-composition.md)
