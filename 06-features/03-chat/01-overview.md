# Chat System Overview

## The Challenge of Real-Time Chat at Scale

Building a chat system inside a social media application is fundamentally different from building a standalone messaging app like WhatsApp or Telegram. A social media chat must coexist with feeds, notifications, posts, and profiles -- all competing for network bandwidth, battery, and memory on the same device.

The application handles **two types of conversations**:

| Type | Description | Visibility |
|------|-------------|------------|
| **Public** | Anyone from the platform can message the user | Visible in "Public" tab |
| **Friends** | Only accepted connections can message | Visible in "Friends" tab |

This distinction adds complexity. The inbox must filter conversations by relationship type while still providing a unified chat experience.

## Why a Hybrid Architecture? The REST + Firebase Decision

Most chat applications choose one storage backend. This application uses two: **REST API for persistence and Firebase Realtime Database for real-time sync**. This is not accidental complexity -- it is a deliberate architectural choice driven by three constraints:

### Constraint 1: Messages Must Be Reliably Delivered

Firebase Realtime Database is not designed for guaranteed message delivery. If a write to Firebase fails (network issue, security rule violation, quota exceeded), the message is lost. The application needs a persistence layer that confirms delivery.

**Solution**: Messages are sent via the REST API first. The API confirms receipt and stores the message in the server database. Only after confirmation is the message written to Firebase for real-time broadcast.

### Constraint 2: Messages Must Be Paginated

Firebase Realtime Database loads all data at a reference path simultaneously. A conversation with 10,000 messages would require loading all 10,000 into memory to display the most recent 20. This is prohibitively expensive.

**Solution**: The REST API provides cursor-based pagination (`GET /messages?before=<messageId>&limit=20`). The Firebase listener only handles new messages arriving after the screen is opened.

### Constraint 3: Real-Time Updates Must Be Instant

REST API polling (checking for new messages every 2 seconds) would work but creates a poor user experience. Messages arrive up to 2 seconds late. The chat feels sluggish and unresponsive.

**Solution**: Firebase Realtime Database provides push-based delivery. When a message is written, all connected clients receive it within 100-200ms.

```mermaid
flowchart TD
    subgraph PROBLEM["The Three Constraints"]
        C1["1. Reliable Delivery<br/>Messages must not be lost"]
        C2["2. Efficient Pagination<br/>10k messages must load instantly"]
        C3["3. Real-Time Updates<br/>Messages must arrive in <200ms"]
    end

    subgraph SOLUTIONS["Hybrid Architecture"]
        S1["REST API → Confirmed persistence<br/>POST /messages returns 201"]
        S2["REST API → Cursor pagination<br/>?before={cursor}&limit=20"]
        S3["Firebase → Push delivery<br/>onChildAdded fires instantly"]
    end

    C1 --> S1
    C2 --> S2
    C3 --> S3
```

## Firebase Realtime Database vs Cloud Firestore for Chat

A common question is: why Realtime Database and not Firestore? Firestore is Firebase's newer, more scalable database. But for this chat use case, Realtime Database has advantages:

| Aspect | Realtime Database | Cloud Firestore | Winner |
|--------|-------------------|-----------------|--------|
| Latency | <100ms (same region) | <200ms | Realtime DB |
| Pricing | Bandwidth + storage + simultaneous connections | Read/write/delete operations + storage | Depends on usage |
| Listener model | Entire path is loaded | Document/subcollection queries | Firestore (more granular) |
| Data structure | Single JSON tree | Collections/documents/subcollections | Firestore |
| Offline support | Built-in, all platforms | Built-in, all platforms | Tie |
| Scaling limit | 200,000 simultaneous connections, 1GB DB | Unlimited (auto-sharded) | Firestore |
| Query capability | Limited (orderBy, limit) | Full query support (where, orderBy, limit, compound) | Firestore |

**The decision**: The application uses **Realtime Database** because:
1. The chat data model is simple (one path per room, flat message list)
2. Latency is the #1 priority for chat
3. The application is within Realtime DB scaling limits (<100k simultaneous connections)
4. Realtime DB pricing is more predictable for high-frequency chat messages

If the application were to scale beyond 200k simultaneous connections, migrating to Firestore or a dedicated chat solution (Stream, Sendbird) would be necessary.

## The Full Data Flow

```mermaid
sequenceDiagram
    participant User
    participant ChatRoom
    participant ChatService
    participant REST_API
    participant Firebase

    User->>ChatRoom: Opens inbox
    ChatRoom->>ChatService: GET /conversations?page=1
    ChatService->>REST_API: HTTP request
    REST_API-->>ChatService: Conversations list
    ChatService-->>ChatRoom: Display inbox

    User->>ChatRoom: Opens conversation with User B
    ChatRoom->>ChatService: GET /messages?userId=B&page=1&limit=20
    ChatService->>REST_API: HTTP request
    REST_API-->>ChatService: Last 20 messages
    ChatService-->>ChatRoom: Display message history

    ChatRoom->>Firebase: Attach listener to /chats/{roomId}
    Note over ChatRoom,Firebase: Now listening for new messages

    User->>ChatRoom: Types and sends message
    ChatRoom->>ChatService: POST /messages { text, receiver_id }
    ChatService->>REST_API: HTTP request (guaranteed delivery)
    REST_API-->>ChatService: 201 Created with message data
    ChatService-->>ChatRoom: Add to local list

    ChatRoom->>Firebase: Write to /chats/{roomId}/{msgId}
    Firebase-->>User B: onChildAdded fires (real-time delivery)

    User->>ChatRoom: Navigates away
    ChatRoom->>Firebase: Detach listener
    Note over ChatRoom,Firebase: Listener cleanup - no memory leak
```

## Edge Cases and Their Solutions

### Edge Case 1: Message Sent But Firebase Write Fails

**Scenario**: The REST API confirms the message (201 response), but writing to Firebase fails due to a security rule or quota issue.

**Impact**: The sender sees the message, but the receiver never receives a real-time update. The receiver will only see the message when they reload the conversation (next REST API call).

**Solution**: The application accepts this trade-off. The message is persisted via REST API. The Firebase write is a "best effort" optimization for real-time delivery. If it fails, the message is still delivered when the receiver polls the REST API on reload.

### Edge Case 2: Both Users Send Messages Simultaneously

**Scenario**: User A and User B are in the same conversation. Both send messages at exactly the same time.

**Impact**: Firebase processes writes concurrently. Both messages are stored at different Firebase keys. Both users see both messages. No data loss.

**Solution**: This is naturally handled by Firebase's atomic write model. Each message has a unique Firebase key (push ID). Concurrent writes create separate keys.

### Edge Case 3: User Opens 50 Conversations in One Session

**Scenario**: A user opens 50 different chat rooms in a single session, each creating a Firebase listener.

**Impact**: 50 persistent WebSocket connections. 50 in-memory caches. Significant battery drain and potential memory pressure.

**Solution**: The application attaches exactly **one listener at a time** -- the currently visible chat room. Navigating away detaches the listener. This limits listener count to 1 regardless of how many conversations the user opens.

### Edge Case 4: Very Large Messages

**Scenario**: A user pastes a 10,000 character message with media.

**Impact**: Firebase has a 256MB limit per write, so the message text itself is not a problem. But Very Large messages affect UI rendering performance, especially on low-end devices.

**Solution**: The chat UI uses `FlashList` for virtualization, which only renders visible messages. Using `maxToRenderPerBatch` and `windowSize` controls prevent rendering all messages at once.

### Edge Case 5: Message Deletion

**Scenario**: A user deletes a message. The REST API deletes it from the server. But the Firebase listener has already delivered the message to other participants.

**Impact**: The deleted message persists in the receiver's chat UI until they reload.

**Solution**: When a message is deleted, the REST API returns the updated message list. The cache is invalidated. The Firebase listener picks up the deletion as a `onChildRemoved` event. If the user was in the room when deletion happened, the message disappears in real-time.

## Cost Analysis at Scale

| Scale | Conversations | Messages/Day | Firebase Reads | Firebase Storage | Est. Monthly Cost |
|-------|---------------|--------------|----------------|------------------|-------------------|
| 10k MAU | 50k | 500k | 15M | 5GB | ~$50 |
| 100k MAU | 500k | 5M | 150M | 50GB | ~$500 |
| 1M MAU | 5M | 50M | 1.5B | 500GB | ~$5000+ |

### Cost Optimization Strategies

| Strategy | Savings | Implementation Complexity |
|----------|---------|--------------------------|
| Reduce Firebase reads with local caching | 40-60% | Low — cache last 100 messages in AsyncStorage |
| Batch Firebase writes (write every 500ms, not per-message) | 60-80% write reduction | Medium — batch timer logic |
| Switch to Cloud Firestore (pay-per-operation, not bandwidth) | Varies | High — different data modeling, but better pricing at scale |
| Use a dedicated chat provider (Stream, Sendbird) at 1M MAU | Usually lower than Firebase | Medium — migration effort |
| Direct WebSocket server (custom Go/Node.js) | Lowest cost at extreme scale | Very high — build and maintain infrastructure |

At 1M MAU, the Firebase costs become significant. At this scale, migrating to a dedicated chat infrastructure (Stream Chat, Sendbird) or building a custom WebSocket server is recommended.

### Senior Engineering Perspective

A Staff-level engineer evaluating this architecture would ask:
1. "What is the per-user cost of chat?" (10k MAU = $0.005/user, 1M MAU = $0.005/user — linear scaling)
2. "What is the P99 latency for message delivery?" (Currently ~200ms, target <100ms at scale)
3. "What is the durability guarantee?" (REST API ensures no message loss even if Firebase fails)
4. "What is the failover strategy if Firebase goes down?" (Messages queue in AsyncStorage, sync when Firebase recovers)

## Related Documents

- For real-time messaging: [Real-time Messaging](./02-real-time-messaging.md)
- For chat hooks: [Chat Hooks](./03-chat-hooks.md)
- For message synchronization: [Message Sync](./04-message-sync.md)
- For Firebase setup: [Firebase Integration](../../04-api-services/04-firebase-integration.md)
