# Real-Time Messaging

## The Essence of Real-Time Chat

Real-time messaging is the most technically demanding feature in a social media application. Unlike posts or profiles (which are fetched on demand and cached), chat requires a persistent connection that delivers data the instant it becomes available. The difference between "feels instant" and "feels slow" in chat is measured in milliseconds.

```mermaid
flowchart LR
    subgraph DELAYS["User Perception of Delays"]
        D0["< 100ms<br/>Feels instant"]
        D1["100-300ms<br/>Feels fast"]
        D2["300-1000ms<br/>Noticeable delay"]
        D3["> 1000ms<br/>Feels broken"]
    end

    subgraph METHODS["Delivery Methods"]
        P2P["P2P WebSocket<br/>~50ms latency"]
        FB["Firebase Realtime DB<br/>~100ms latency"]
        FS["Firestore listener<br/>~200ms latency"]
        POLL["REST Polling (2s)<br/>2000ms latency"]
    end

    POLL -.-> D3
    FS -.-> D2
    FB -.-> D1
    FB -.-> D0
    P2P -.-> D0
```

Firebase Realtime Database sits in the "feels instant" to "feels fast" range. This is acceptable for a social media chat feature. If the application were building a real-time trading platform or multiplayer game, a dedicated WebSocket server would be necessary.

## Firebase Realtime Database: How It Works

Firebase Realtime Database is a cloud-hosted NoSQL database that stores data as a JSON tree. Unlike a traditional database where you query for data, Realtime Database uses **listeners** -- persistent connections that receive updates whenever data at the referenced path changes.

```mermaid
sequenceDiagram
    participant App
    participant Firebase_SDK
    participant Firebase_Server

    Note over App,Firebase_Server: Establishing the connection

    App->>Firebase_SDK: ref(database, 'chats/{roomId}')
    Firebase_SDK->>Firebase_Server: WebSocket connection request
    Firebase_Server-->>Firebase_SDK: Connection established

    App->>Firebase_SDK: onChildAdded(roomRef, callback)
    Firebase_SDK->>Firebase_Server: Subscribe to /chats/{roomId}
    Firebase_Server-->>Firebase_SDK: Acknowledged

    Note over App,Firebase_Server: Listening for messages...

    Firebase_Server-->>Firebase_SDK: New child added: { text, sender_id, timestamp }
    Firebase_SDK-->>App: Callback fires with new data

    App->>App: Process message, update UI

    Note over App,Firebase_Server: Later: user navigates away

    App->>Firebase_SDK: Unsubscribe (cleanup)
    Firebase_SDK->>Firebase_Server: Close WebSocket
    Firebase_Server-->>Firebase_SDK: Connection closed
```

### The Three Types of Listeners

Firebase Realtime Database provides three listener types for chat:

| Listener | Fires When | Use Case | Performance |
|----------|-----------|----------|-------------|
| `onChildAdded` | Each existing child + every new child | Loading initial messages + real-time new messages | Best for chat |
| `onChildChanged` | A child's data is modified | Message editing, read receipts | Useful for status updates |
| `onChildRemoved` | A child is deleted | Message deletion | Cleanup |

The application uses `onChildAdded` as the primary listener because:
1. It fires once for each existing message (loading initial state)
2. It fires for each new message (real-time updates)
3. It naturally handles the gap between "what existed before" and "what arrives now"

## The Listener Lifecycle: A Detailed Examination

Every listener has a cost. Understanding this cost is critical for building a scalable chat system.

```mermaid
stateDiagram-v2
    [*] --> DETACHED: Initial state

    DETACHED --> ATTACHING: User opens chat room
    ATTACHING --> LISTENING: WebSocket established
    LISTENING --> RECEIVING: New message arrives
    RECEIVING --> LISTENING: Message processed

    LISTENING --> RETRYING: Connection lost
    RETRYING --> LISTENING: Reconnected
    RETRYING --> DETACHED: Max retries exceeded

    LISTENING --> DETACHING: User navigates away
    DETACHING --> DETACHED: Cleanup complete
```

### Cost of Each Listener

When a listener is attached, the Firebase SDK:

1. **Opens a WebSocket connection** to Google's servers. This is a full TCP connection that stays open.
2. **Downloads the entire data at the reference path**. If `chats/{roomId}` contains 500 messages, all 500 are downloaded (or cached locally).
3. **Maintains the connection** with periodic heartbeat packets (every 15-30 seconds).
4. **Keeps the device radio active**. On cellular connections, this prevents the radio from entering low-power state.

The total cost per listener:
- **Network**: ~2KB/hour (heartbeats) + bandwidth for actual messages
- **Memory**: ~10KB per 100 messages cached in-memory
- **Battery**: Radio must stay active, draining ~5-10% per hour on cellular

### Why One Listener at a Time

The application limits listeners to exactly **one active listener** -- the currently visible chat room. Here is what happens with multiple listeners:

| Listeners | WebSocket Connections | Memory | Battery Drain | UX Impact |
|-----------|----------------------|--------|---------------|-----------|
| 1 | 1 | ~50KB | 5-10%/hr | Normal |
| 10 | 10 | ~500KB | 15-25%/hr | Noticeable |
| 50 | 50 | ~2.5MB | 50-70%/hr | Significant |
| 100 | 100 | ~5MB | 80-100%/hr | App may crash |

Each additional listener is an open TCP connection. Mobile operating systems limit the number of simultaneous TCP connections. Beyond 50-60 open connections, the OS may terminate the oldest ones or the app itself.

## Connection Resilience: Handling Network Drops

Mobile networks are unreliable. Users walk into elevators, pass through tunnels, and switch between WiFi and cellular. The chat system must handle all of these scenarios gracefully.

```mermaid
flowchart TD
    CONNECTED[Connected - Normal Operation] --> DROPPED{Network drops?}
    DROPPED -->|Yes| DISCONNECTED[Disconnected State]

    DISCONNECTED --> FIREBASE_DISCONNECT[Firebase .info/connected = false]
    FIREBASE_DISCONNECT --> UI["UI shows: 'Connection lost' banner"]

    DISCONNECTED --> WAIT[Wait 1 second]
    WAIT --> RETRY[Attempt reconnect]
    RETRY --> SUCCESS{Reconnected?}
    SUCCESS -->|Yes| RECONNECTED[Reconnected State]

    RECONNECTED --> FIREBASE_CONNECT[Firebase .info/connected = true]
    FIREBASE_CONNECT --> HIDE[Remove warning banner]
    FIREBASE_CONNECT --> CATCHUP[Catch up on missed messages]

    CATCHUP --> CONNECTED

    SUCCESS -->|No, retry 1| WAIT2[Wait 2 seconds]
    WAIT2 --> RETRY
    SUCCESS -->|No, retry 2| WAIT4[Wait 4 seconds]
    WAIT4 --> RETRY
    SUCCESS -->|No, retry 3| WAIT8[Wait 8 seconds]
    WAIT8 --> RETRY
    SUCCESS -->|No, retry 4+| WAIT15[Wait 15 seconds]
    WAIT15 --> RETRY

    RECONNECTED --> DROPPED
```

### The `onDisconnect` Pattern

Firebase Realtime Database provides a useful mechanism called `onDisconnect` that automatically executes a write when the client disconnects. This is commonly used for presence (online/offline) indicators:

```typescript
// When connected, set status to online
set(ref(database, `presence/${userId}`), {
  status: 'online',
  lastSeen: Date.now()
});

// When disconnected, automatically set to offline
onDisconnect(ref(database, `presence/${userId}`)).set({
  status: 'offline',
  lastSeen: Date.now()
});
```

This pattern ensures that presence is always accurate, even if the client crashes or the network drops unexpectedly.

### Recovery on Reconnection

When a user reconnects after a network drop:

1. The Firebase SDK automatically re-establishes the WebSocket connection
2. `onChildAdded` fires for **all children** that arrived during the disconnection period
3. The existing deduplication logic filters out messages already in the local list
4. The UI updates seamlessly -- the user sees the gap filled

The critical detail is that Firebase does NOT replay previously seen messages. It only fires `onChildAdded` for messages that were added after the last time the listener was active. This prevents duplicate processing.

## Edge Cases in Real-Time Delivery

### Edge Case: Rapid Fire Messages

**Scenario**: A user types and sends 20 messages in 10 seconds (a fast typist or pasting content).

**Impact**: Firebase fires `onChildAdded` 20 times in rapid succession. Each callback triggers a state update. React Native batches updates, but 20 updates in 10 seconds may cause frame drops.

**Solution**: The Firebase SDK naturally batches updates. Each `onChildAdded` fires as a separate microtask. React Native's `setState` batching handles multiple updates within the same event loop cycle. For extreme cases, a requestAnimationFrame throttle can be added.

### Edge Case: Very Long Conversations (10,000+ Messages)

**Scenario**: A conversation has been active for 2 years and contains 10,000 messages.

**Impact**: When the listener attaches, Firebase downloads the entire path. 10,000 messages at ~200 bytes each = ~2MB of data. On slow 3G, this takes 5-10 seconds.

**Solution**: The application never loads all 10,000 messages via Firebase. Only the last 20 are fetched from the REST API. The Firebase listener only handles new messages arriving after the screen opens. The historical data is handled by the REST API with pagination.

### Edge Case: Message Ordered by Server Timestamp

**Scenario**: User A on a fast connection sends a message. User B on a slow connection sends a message at the same time. Which message appears first?

**Impact**: If sorted by client timestamp, User B's message might appear before User A's even though A's arrived at the server first.

**Solution**: Messages are sorted by `timeStamp` (server timestamp) not client timestamp. Firebase provides `serverTimestamp` which ensures server-side ordering. In the current implementation, sorting is done by the combined timestamp field.

### Edge Case: Notification During Active Chat

**Scenario**: User A is actively chatting with User B. User C sends User A a message in a different conversation.

**Impact**: User A receives a push notification for User C's message while in the chat room with User B. This is distracting and confusing.

**Solution**: When a user is in a chat screen, push notifications for other conversations are suppressed. Only the current conversation's messages appear in the chat UI. Other conversations trigger silent notifications (badge update only).

## Related Documents

- For chat overview: [Chat Overview](./01-overview.md)
- For chat hooks: [Chat Hooks](./03-chat-hooks.md)
- For message syncing: [Message Sync](./04-message-sync.md)
- For Firebase setup: [Firebase Integration](../../04-api-services/04-firebase-integration.md)
