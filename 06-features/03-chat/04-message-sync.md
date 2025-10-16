# Message Synchronization

## The Dual-Source Problem

The chat system has two sources of messages: the REST API and Firebase Realtime Database. Every message exists in two places, arrives through two different channels, and must be merged into one unified list. This is the central engineering challenge of the chat architecture.

```mermaid
flowchart TD
    subgraph SENDER["Sender's Device"]
        SEND[User sends message]
        GEN_UUID[Generate UUID]
        SEND --> GEN_UUID
    end

    subgraph WRITE["Write Path"]
        WR_REST["Write to REST API<br/>POST /messages"]
        WR_FB["Write to Firebase<br/>chats/{roomId}/{msgId}"]
        GEN_UUID --> WR_REST
        GEN_UUID --> WR_FB
    end

    subgraph RECEIVER["Receiver's Device"]
        PATH_API["Path A: REST API response<br/>useMessagesQuery"]
        PATH_FB["Path B: Firebase event<br/>useRealtimeMessages"]

        WR_REST -.-> PATH_API
        WR_FB -.-> PATH_FB

        PATH_API --> MERGE[Message Merging Engine]
        PATH_FB --> MERGE
    end

    subgraph MERGE_LOGIC["Merging Logic"]
        COLLECT[Collect from both sources]
        DEDUP[Deduplicate by UUID<br/>First seen wins]
        SORT[Sort by timestamp<br/>Newest first]
        RENDER[Render in FlatList/FlashList]
    end

    MERGE --> COLLECT
    COLLECT --> DEDUP
    DEDUP --> SORT
    SORT --> RENDER
```

## Why Deduplication Is Necessary

Every message flows through two paths:

1. **Path A (REST API)**: `POST /messages` returns the confirmed message data in the response. This data is added to the local message list.

2. **Path B (Firebase)**: `onChildAdded` fires for the same message, providing the same data through a real-time channel.

Without deduplication, every message appears **twice** in the chat UI. The first occurrence (whichever path arrives first) looks correct. The second occurrence creates a duplicate that breaks the conversation flow.

## The UUID-Based Deduplication Strategy

The solution is to assign a **Universally Unique Identifier (UUID)** to every message at the moment it is composed, before any network request is made.

```mermaid
sequenceDiagram
    participant User
    participant ChatRoom
    participant DedupEngine
    participant REST
    participant Firebase

    User->>ChatRoom: Composes message
    ChatRoom->>ChatRoom: Generate UUID: a1b2c3d4-e5f6-7890-abcd-ef1234567890
    Note over ChatRoom: UUID exists before any network call

    ChatRoom->>DedupEngine: Track UUID: a1b2c3d4
    DedupEngine->>DedupEngine: Add to seen Set

    ChatRoom->>REST: POST /messages with UUID
    REST-->>ChatRoom: 201 Created (same UUID)

    ChatRoom->>ChatRoom: Add to local list (source: api)

    ChatRoom->>Firebase: Write to /chats/{roomId}/{msgId}
    Firebase-->>DedupEngine: onChildAdded: UUID = a1b2c3d4

    DedupEngine->>DedupEngine: Check seen Set
    Note over DedupEngine: UUID already seen from REST path

    DedupEngine->>DedupEngine: SKIP - duplicate detected
```

## The Exact Merging Algorithm

```mermaid
flowchart TD
    START[Start merging] --> INPUT[Input: API messages + Firebase messages]

    INPUT --> INIT[Initialize empty seen Set]
    INIT --> PROCESS_FB[Process Firebase messages first]

    PROCESS_FB --> CHECK_FB{UUID in seen Set?}
    CHECK_FB -->|No| ADD_FB[Add message to combined list]
    ADD_FB --> MARK_FB[Mark UUID as seen]
    MARK_FB --> NEXT_FB[Next Firebase message]

    CHECK_FB -->|Yes| NEXT_FB

    PROCESS_FB --> PROCESS_API[Process REST API messages]

    PROCESS_API --> CHECK_API{UUID in seen Set?}
    CHECK_API -->|No| ADD_API[Add message to combined list]
    ADD_API --> MARK_API[Mark UUID as seen]
    MARK_API --> NEXT_API[Next API message]

    CHECK_API -->|Yes, but has different data?| MERGE_META[Merge metadata<br/>Keep Firebase timestamp<br/>Use API for read receipts]
    MERGE_META --> NEXT_API

    CHECK_API -->|Yes, identical| NEXT_API

    PROCESS_API --> SORT[Sort combined list by timestamp]
    SORT --> OUTPUT[Output: deduplicated, sorted message list]
```

The order matters: **Firebase messages are processed first**. This is because Firebase messages arrive in real-time and may contain status updates (delivered, read) that need to be reflected in the UI.

## Edge Cases in Message Synchronization

### Edge Case 1: REST API Response Arrives Before Firebase Write

**Scenario**: The REST API responds in 150ms, but the Firebase write (triggered after API success) takes 300ms to propagate.

**Impact**: The message appears in the local list from the REST API response. Then 150ms later, Firebase fires `onChildAdded` for the same message.

**Solution**: The UUID is already in the `seen` Set (from when the message was composed). The Firebase event is skipped. The message appears exactly once.

### Edge Case 2: Firebase Event Arrives Before REST API Response

**Scenario**: The Firebase write (triggered optimistically) propagates in 100ms, but the REST API takes 500ms to respond.

**Impact**: The message appears via Firebase first. Then the REST API response returns the same message.

**Solution**: The UUID was generated before any network call. The Firebase event adds it to the `seen` Set. The REST API message is skipped. The message appears exactly once.

### Edge Case 3: UUID Collision (Extremely Rare)

**Scenario**: Two users generate the same UUID simultaneously. Probability: approximately 1 in 2^122 (astronomically small).

**Impact**: One message would replace the other in the chat UI.

**Solution**: The probability is so low that it is not worth addressing. UUID v4 generates 122 random bits. The chance of collision across 1 billion messages is less than 50%. For practical purposes, this never happens.

### Edge Case 4: Firebase Delivers a Message Before REST API Confirms It

**Scenario**: The Firebase write is done optimistically (before waiting for REST API confirmation). The Firebase event fires and the other user sees the message. But the REST API returns a 500 error.

**Impact**: The sender sees: message sent → error → message removed. The receiver sees: new message appears → then disappears.

**Solution**: The current architecture writes to Firebase ONLY after the REST API confirms (201 response). This ensures that Firebase only delivers messages that have been persisted. If the REST API fails, Firebase never receives the write.

This choice trades slightly higher latency (message arrives 100-200ms later on the receiver's side) for consistency (messages never appear and then disappear).

### Edge Case 5: Message Editing

**Scenario**: A user edits a message. The REST API updates the message content. Firebase fires `onChildChanged`.

**Impact**: The local message list needs to update the existing message's content without creating a duplicate.

**Solution**: The `onChildChanged` event carries the updated message with the same UUID. The merging engine finds the existing message by UUID and updates its content. The `seen` Set does not need to change because the UUID is already tracked.

### Edge Case 6: Message Deletion

**Scenario**: A user deletes a message. The REST API removes it. Firebase fires `onChildRemoved`.

**Impact**: The message needs to be removed from the local list.

**Solution**: The `onChildRemoved` event carries the deleted message's Firebase key. The local list is filtered to remove the message with that key. The `seen` Set is also updated to remove the UUID (so if the message reappears for any reason, it is treated as new).

## Fallback: When the Dual-Source Merging Fails

No system is perfect. If the deduplication fails and a duplicate message appears:

1. The duplicate is visible in the chat UI (two identical messages stacked)
2. The next time the user navigates away and back, the REST API re-fetches the message list
3. The re-fetched list has only one copy (the server normalizes before returning)
4. The merging engine processes the fresh list and the duplicate disappears

This is an **eventually consistent** approach. The duplicate is temporary and self-healing.

## Related Documents

- For chat overview: [Chat Overview](./01-overview.md)
- For real-time messaging: [Real-time Messaging](./02-real-time-messaging.md)
- For chat hooks: [Chat Hooks](./03-chat-hooks.md)
- For Firebase setup: [Firebase Integration](../../04-api-services/04-firebase-integration.md)
