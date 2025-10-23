# Notification System

## The In-App Notification Challenge

Push notifications are the delivery mechanism. The in-app notification system is the permanent record. Every like, comment, follow, echo, and message creates a notification entry that lives in the user's notification list. This list grows indefinitely and must be paginated, cached, and updated in real-time.

```mermaid
flowchart TD
    subgraph EVENTS["Trigger Events"]
        LK[Like on user's post]
        CM[Comment on user's post]
        FW[New follower]
        EC[Echo on user's post]
        MS[New message]
    end

    subgraph BACKEND["Backend Processing"]
        SAVE[Save notification to DB]
        BATCH[Batch similar notifications]
        PUSH[Send push notification via FCM]
    end

    subgraph APP["App Display"]
        INBOX[Notification inbox]
        TAB_ALL["Tab: All Notifications"]
        TAB_NEW["Tab: New (Unread)"]
        LIST[Paginated notification list]
    end

    subgraph ACTIONS["User Actions"]
        TAP[Tap to view source]
        MARK_READ[Mark as read]
        CLEAR_ALL[Clear all notifications]
    end

    LK --> SAVE
    CM --> SAVE
    FW --> SAVE
    EC --> SAVE
    MS --> SAVE

    SAVE --> BATCH
    BATCH --> PUSH

    PUSH -.->|App in foreground| INBOX
    PUSH -.->|App in background| TAB_ALL

    INBOX --> TAB_ALL
    INBOX --> TAB_NEW

    TAB_ALL --> LIST
    TAB_NEW --> LIST

    LIST --> TAP
    LIST --> MARK_READ
    LIST --> CLEAR_ALL
```

## The Unread Count Problem

Every tab bar has a badge showing the number of unread notifications. This badge must be accurate at all times. Getting it wrong erodes user trust.

```mermaid
sequenceDiagram
    participant User
    participant NotificationScreen
    participant Cache
    participant Server

    User->>NotificationScreen: Opens notification screen

    NotificationScreen->>Server: GET /notifications?page=1
    Server-->>NotificationScreen: { data: [...], pagination: { unread_notification_count: 12 } }

    NotificationScreen->>Cache: Store notification count = 12
    NotificationScreen->>User: Show badge: 12

    User->>NotificationScreen: Reads notification #1
    NotificationScreen->>Server: PATCH /notifications/{id} (mark as read)
    Server-->>NotificationScreen: 200 OK

    NotificationScreen->>Cache: Decrement unread count to 11
    NotificationScreen->>Cache: Also: update notifications query cache

    User->>NotificationScreen: Reads all 12 notifications

    User->>NotificationScreen: Checks badge again

    alt Badge from notification count query
        NotificationScreen->>Cache: unreadNotificationCount = 0
        NotificationScreen->>User: Show no badge
    else Badge from separate endpoint
        NotificationScreen->>Server: GET /notifications/count
        Server-->>NotificationScreen: { unread: 0 }
    end
```

### Edge Case: Stale Unread Count

**Scenario**: User opens the notification screen, sees 12 unread. Reads 3 notifications. Closes the screen. Another user sends them a like. The badge still shows 9 (not 10).

**Impact**: The badge is one short. The user may miss the new notification.

**Solution**: The unread count is refetched whenever:
1. The app comes to the foreground
2. A push notification is received
3. The notification screen is opened
4. A polling interval (every 30 seconds)

This ensures the badge is never more than 30 seconds stale.

## Infinite Scroll with Notifications

The notification list uses infinite scroll (load more as user scrolls down). This creates a cache invalidation challenge: when a new notification arrives, it should appear at the top of the list without disrupting the user's scroll position.

```mermaid
flowchart TD
    INIT[Screen opens] --> FETCH[Fetch page 1]
    FETCH --> RENDER[Render page 1]
    RENDER --> SCROLL{User scrolls down?}

    SCROLL -->|Yes| FETCH_NEXT[Fetch page 2]
    FETCH_NEXT --> APPEND[Append page 2 data to page 1]
    APPEND --> RENDER

    SCROLL -->|No| NEW_NOTIF{New notification arrives?}

    NEW_NOTIF -->|Push notification| PREFETCH[Prefetch new data]
    NEW_NOTIF -->|App foreground| REFETCH[Refetch page 1]

    PREFETCH --> INSERT[Insert new notification at top]
    INSERT --> RECALC[Recalculate unread count]
    RECALC --> RENDER

    REFETCH --> RECONCILE[Reconcile with existing pages]
    RECONCILE --> RENDER
```

### Edge Case: New Notification While Scrolled Down

**Scenario**: User has scrolled deep into their notification history (page 5 of 10). A new notification arrives.

**Impact**: If the notification list refreshes and resets to page 1, the user is thrown back to the top. This is jarring and frustrating.

**Solution**: New notifications are inserted at the top of the first page without resetting the scroll position. The existing pages remain in the cache. Only page 1 is updated. The user can finish scrolling through history and then scroll up to see the new notification.

## Batch Operations: Mark All as Read

When a user has 100+ unread notifications, marking them one by one is impractical. The application provides a "Mark All as Read" action.

```mermaid
sequenceDiagram
    participant User
    participant NotificationScreen
    participant Cache
    participant Server

    User->>NotificationScreen: Taps "Clear All"
    NotificationScreen->>User: Show confirmation modal

    User->>NotificationScreen: Confirms

    NotificationScreen->>Cache: Snapshot current state (for rollback)
    NotificationScreen->>Cache: Optimistic: mark ALL notifications as read

    NotificationScreen->>NotificationScreen: Update UI immediately
    Note over NotificationScreen: All notifications now show as read<br/>Badge disappears

    NotificationScreen->>Server: DELETE /notifications

    alt Success
        Server-->>NotificationScreen: 200 OK
        NotificationScreen->>Cache: Confirm optimistic update
    else Failure
        Server-->>NotificationScreen: 500 Error
        NotificationScreen->>Cache: Rollback to snapshot
        NotificationScreen->>User: Show error toast
    end
```

### The Snapshot-Rollback Pattern

The critical insight is that before making any optimistic update, the application takes a **snapshot** of the current cache state. If the server request fails, the snapshot is used to restore the exact previous state.

This pattern is used consistently across the application (notifications, post interactions, chat). It is the foundation of the optimistic update strategy.

## Notification Types and Their Display

Each notification type has a unique display format, icon, and navigation target:

| Type | Display Text | Icon | Action on Tap | Deep Link |
|------|-------------|------|---------------|-----------|
| `like` | "{username} liked your post" | Heart | Navigate to post | PostDetail({ postId }) |
| `comment` | "{username} commented: {text}" | Comment | Navigate to post | PostDetail({ postId }) |
| `follow` | "{username} started following you" | UserPlus | Navigate to profile | ProfileDetail({ userId }) |
| `echo` | "{username} echoed your post" | Repost | Navigate to post | PostDetail({ postId }) |
| `message` | "{username} sent you a message" | Message | Navigate to chat | ChatRoom({ userId }) |

### Edge Case: Notification for Deleted Content

**Scenario**: A user receives a notification that "User X liked your post." They tap the notification. But the post was deleted 10 minutes ago by the author.

**Impact**: Navigating to the deleted post shows an error screen or empty content. The user is confused.

**Solution**: When the notification is tapped, the target screen makes a query to fetch the content. If the content returns 404 (deleted), the screen shows a friendly message: "This post is no longer available." The notification itself is still visible in the list (it is a record of what happened) but tapping it shows the deletion message.

## Cache Invalidation Strategy

The notification system caches at multiple levels:

| Cache Level | What is Cached | TTL | Invalidated When |
|-------------|---------------|-----|-------------------|
| TanStack Query | Notification pages | 5 minutes | New notification arrives, app foreground |
| Zustand Store | Unread notification count | Session | Every mark-as-read, new notification |
| AsynStorage | Last read notification ID | Persistent | Every read action |

## Edge Cases

### Rapid Consecutive Notifications

**Scenario**: User posts a popular photo. 50 users like it within 30 seconds.

**Impact**: 50 notification entries in 30 seconds. The notification list grows rapidly. The user's device processes 50 push notifications.

**Solution**: The backend batches identical notification types from the same post. Instead of 50 individual "liked your post" notifications, the user sees: "User A, User B, and 48 others liked your post." This is done server-side before saving to the database.

### Notification for Own Action

**Scenario**: User likes their own post. Should they receive a notification?

**Solution**: No. The backend filters out notifications where the trigger user is the same as the recipient user. This prevents self-notifications.

### Notification for Blocked User

**Scenario**: User A has blocked User B. User B likes User A's post.

**Solution**: The backend checks the block relationship before creating a notification. If User A has blocked User B, no notification is created. This also prevents User B from knowing they were blocked (the like still appears to succeed on User B's side).

## Related Documents

- For push notifications: [Push Notifications](./01-push-notifications.md)
- For TanStack Query cache: [TanStack Query Cache Strategy](../../03-state-management/01-react-query-cache-strategy.md)
- For optimistic updates: [Zustand Stores](../../03-state-management/02-zustand-stores.md)
- For infinite scroll: [Data Fetching Hooks](../../08-hooks-and-patterns/02-data-fetching-hooks.md)
