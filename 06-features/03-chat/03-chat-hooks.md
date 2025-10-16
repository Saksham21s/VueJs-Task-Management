# Chat Hooks

## The Orchestrator Pattern in Chat

The chat system uses the same orchestrator-subhook pattern found throughout the application. Each hook has a single, focused responsibility, and orchestrator hooks compose them for screen consumption.

```mermaid
flowchart TD
    subgraph DATA_SOURCES["Data Sources"]
        REST_API[REST API - Persistent Storage]
        FIREBASE[Firebase Realtime DB - Real-time Sync]
    end

    subgraph SUBHOOKS["Sub-hooks (Single Responsibility)"]
        IQ[useInboxQuery<br/>Fetches inbox from REST]
        MQ[useMessagesQuery<br/>Fetches messages from REST]
        RM[useRealtimeMessages<br/>Listens to Firebase]
        NMS[useNewMessageSelection<br/>Searches users]
    end

    subgraph ORCHESTRATORS["Orchestrators (Composition)"]
        CI[useChatInbox<br/>Combines: InboxQuery + NewMessageSelection]
        CR[useChatRoom<br/>Combines: MessagesQuery + RealtimeMessages]
    end

    subgraph SCREENS["Screens"]
        INBOX[InboxScreen]
        ROOM[ChatRoomScreen]
    end

    REST_API --> IQ
    REST_API --> MQ
    FIREBASE --> RM

    IQ --> CI
    NMS --> CI
    MQ --> CR
    RM --> CR

    CI --> INBOX
    CR --> ROOM
```

## The Message Merging Strategy

One of the most interesting architectural decisions in the chat system is the dual-source message architecture. Messages come from two sources:

1. **REST API** (via `useMessagesQuery`): Provides the complete message history with pagination. This is the source of truth for past messages.

2. **Firebase Realtime Database** (via `useRealtimeMessages`): Provides real-time updates as messages arrive. This is the source of truth for new messages.

These two sources must be merged into a single, sorted, deduplicated list. The merging logic is the core intellectual work of the chat hooks.

```mermaid
sequenceDiagram
    participant User
    participant ChatRoom
    participant REST
    participant Firebase

    Note over User,ChatRoom: Setting up the conversation

    ChatRoom->>REST: useMessagesQuery(userId)
    REST-->>ChatRoom: Paginated message history

    ChatRoom->>Firebase: useRealtimeMessages(roomId)
    Firebase-->>ChatRoom: Real-time listener fires

    Note over ChatRoom: Both streams arrive independently

    User->>ChatRoom: Sends a message
    ChatRoom->>REST: POST /messages (guaranteed delivery)
    ChatRoom->>Firebase: Write to /chats/{roomId} (real-time sync)

    REST-->>ChatRoom: Message confirmed
    Firebase-->>ChatRoom: onChildAdded fires

    ChatRoom->>ChatRoom: Merge & deduplicate by UUID
    ChatRoom->>User: Display message in chat UI
```

## Why UUID-Based Deduplication Is Necessary

When a user sends a message, it is written to both the REST API and Firebase. The REST API response and the Firebase event both carry the same message data. Without deduplication, the message would appear twice in the chat UI.

The solution is to generate a UUID (Universally Unique Identifier) for each message when it is composed, before it is sent. Both the REST API and Firebase store this UUID. When the merging logic processes incoming messages, it tracks seen UUIDs in a Set and only adds messages with new UUIDs.

```mermaid
flowchart LR
    SEND[Message composed -> UUID generated] --> API_PATH[Path 1: REST API response]
    SEND --> FB_PATH[Path 2: Firebase event]

    API_PATH --> MERGE[Merge into unified list]
    FB_PATH --> MERGE

    MERGE --> CHECK{Has this UUID been seen?}
    CHECK -->|No| ADD[Add to list]
    CHECK -->|Yes| SKIP[Skip duplicate]

    ADD --> SORT[Sort by timestamp]
    SORT --> RENDER[Render in order]
```

## The Cost of Real-Time Listeners

Every Firebase Realtime Database listener creates a persistent WebSocket connection to Google's servers. Each connection consumes:

- **Network bandwidth**: A heartbeat packet is sent every 15-30 seconds to keep the connection alive
- **Battery**: The radio must stay active to receive incoming messages
- **Memory**: The Firebase SDK maintains an in-memory cache of the data at the listened path

With one listener (the user's active chat room), these costs are negligible. But if the application created a listener for **every** conversation in the user's inbox, the costs would multiply:

| Active Listeners | Bandwidth/Hour | Memory | Battery Impact |
|-----------------|----------------|--------|----------------|
| 1 (current room) | ~2 KB heartbeats | ~10 MB cached data | Minimal |
| 10 | ~20 KB heartbeats | ~100 MB cached data | Noticeable drain |
| 50 | ~100 KB heartbeats | ~500 MB cached data | Significant drain |
| 100 | ~200 KB heartbeats | ~1 GB cached data (app crash) | Rapid battery drain |

This is why the application limits listeners to exactly **one active listener at a time** -- the Firebase listener for the currently opened chat room. When the user navigates away from a chat room, the listener is detached. When they open a different room, a new listener is attached.

This seems obvious in retrospect, but many chat applications fall into the trap of attaching listeners to all conversations simultaneously, causing performance degradation as the inbox grows.

## The Responsibilities of Each Hook

Each sub-hook in the chat system has a clearly defined responsibility:

| Hook | Responsibility | Data Source | Output |
|------|---------------|-------------|--------|
| useInboxQuery | Fetch and paginate the conversation list | REST API | Conversations with last message preview |
| useMessagesQuery | Fetch and paginate messages for one conversation | REST API | Message list with pagination cursor |
| useRealtimeMessages | Listen for new messages in real-time | Firebase | New messages as they arrive |
| useNewMessageSelection | Search users to start a new conversation | REST API | Filtered user list |

| Hook | Responsibility | Composition |
|------|---------------|-------------|
| useChatInbox | Orchestrate inbox: tab state, search, archive | useInboxQuery + useNewMessageSelection |
| useChatRoom | Orchestrate chat room: merge messages, send, load more | useMessagesQuery + useRealtimeMessages |

## The Archive Pattern

The inbox supports archiving conversations. Archiving is an optimistic operation:

1. The UI immediately hides the conversation (optimistic)
2. The API call is made to persist the archive state
3. If the call fails, the conversation reappears (rollback)

This pattern should look familiar -- it is the same optimistic update pattern used throughout the post interactions system. The application applies the same pattern consistently across all features.

## Related Documents

- For chat overview: [Chat Overview](./01-overview.md)
- For real-time messaging: [Real-time Messaging](./02-real-time-messaging.md)
- For message sync: [Message Sync](./04-message-sync.md)
- For the hook architecture pattern: [Custom Hooks Overview](../../08-hooks-and-patterns/01-custom-hooks-overview.md)
