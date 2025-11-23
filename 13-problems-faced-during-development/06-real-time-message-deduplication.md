# Problem: Real-Time Message Deduplication

## The Problem

The chat system has two sources of messages: the REST API and Firebase Realtime Database. Every message written to Firebase is also persisted via the REST API. When a user opens a chat room:

1. `useMessagesQuery` fetches the last 20 messages from the REST API
2. `useRealtimeMessages` attaches a Firebase listener that delivers new messages
3. Both sources include messages that the user just sent (which are already in the local list)

Without deduplication, every message appears **twice** in the chat UI. The first and second occurrences look identical, creating a confusing experience where the user sees double messages.

```
Chat UI without deduplication:
┌──────────────────────────────────────────┐
│  User A: Hey, are you free today?        │ ← From REST API
│  User A: Hey, are you free today?        │ ← From Firebase (DUPLICATE!)
│  You: Yes, let's meet at 5.              │ ← From REST API
│  You: Yes, let's meet at 5.              │ ← From Firebase (DUPLICATE!)
│  User A: Perfect! See you then.          │ ← From REST API
│  User A: Perfect! See you then.          │ ← From Firebase (DUPLICATE!)
└──────────────────────────────────────────┘
```

## Why Simple Approaches Fail

### Approach 1: Rely on source field

Mark REST API messages as `source: 'api'` and Firebase messages as `source: 'realtime'`, then pick one source.

**Problem**: The sender's message appears from the REST API first (optimistic update), and the receiver's message appears from Firebase first. A simple "pick one source" rule cannot handle both cases.

### Approach 2: Deduplicate by timestamp

If two messages have the same `created_at` timestamp, one is a duplicate.

**Problem**: Two messages can legitimately have the same timestamp (sent within the same millisecond). Also, timestamps from different timezones may differ slightly (server vs client timestamp).

### Approach 3: Deduplicate by message content

If two messages have the same text and sender, one is a duplicate.

**Problem**: A user can legitimately send "Yes" twice in a row to two different questions. Content-based deduplication would incorrectly remove the second message.

## The Solution: UUID-Based Deduplication

The solution is to assign a Universally Unique Identifier (UUID) to every message at the moment it is composed, before any network call is made.

```typescript
// Each message gets a UUID before it is sent
const sendMessage = async (text: string, receiverId: string) => {
  const uuid = generateUUID(); // e.g., "a1b2c3d4-e5f6-7890-abcd-ef1234567890"

  const message = {
    uuid,
    text,
    sender_id: currentUserId,
    receiver_id: receiverId,
    created_at: new Date().toISOString(),
  };

  // Track this UUID as "seen" immediately
  seenUUIDs.current.add(uuid);

  // Add to local list optimistically
  setMessages(prev => [message, ...prev]);

  // Send via REST API (guaranteed delivery)
  const response = await chatService.sendMessage(message);
  // Response includes the same UUID

  // Write to Firebase (real-time broadcast)
  await writeToFirebase(message);
};
```

The merging engine then uses a `Set` to track seen UUIDs:

```typescript
const mergedMessages = useMemo(() => {
  const seen = new Set<string>();
  const combined: Message[] = [];

  // Process Firebase messages first (they arrive first for receivers)
  (realtimeMessages || []).forEach(msg => {
    if (msg?.uuid && !seen.has(msg.uuid)) {
      seen.add(msg.uuid);
      combined.push({ ...msg, source: 'realtime' });
    }
  });

  // Process REST API messages second (fill in gaps)
  (apiMessages || []).forEach(msg => {
    const msgUuid = msg.uuid || `${msg.id}-${msg.sender_id}`;
    if (!seen.has(msgUuid)) {
      seen.add(msgUuid);
      combined.push({
        ...msg,
        uuid: msgUuid,
        source: 'api',
        text: msg.text || msg.message,
      });
    }
  });

  // Sort by timestamp (newest first)
  return combined.sort((a, b) =>
    (b.timeStamp || b.created_at) - (a.timeStamp || a.created_at)
  );
}, [apiMessages, realtimeMessages]);
```

```mermaid
flowchart TD
    NEW[New message arrives] --> CHECK{Has UUID?}

    CHECK -->|No| FALLBACK[Generate fallback UUID<br/>msg.id + msg.sender_id]
    FALLBACK --> CHECK_SEEN

    CHECK -->|Yes| CHECK_SEEN{Is UUID in seen Set?}

    CHECK_SEEN -->|No| ADD[Add to combined list]
    ADD --> MARK[Mark UUID in seen Set]
    MARK --> NEXT[Process next message]

    CHECK_SEEN -->|Yes| SKIP[Skip - duplicate detected]

    ADD --> COMPARE{Message from Firebase?}
    COMPARE -->|Yes| PRIORITY[Firebase may have status update<br/>Check if metadata is newer]
    COMPARE -->|No| NEXT

    PRIORITY --> UPDATE[Update status fields<br/>Keep existing content]
    UPDATE --> NEXT
```

## The Fallback UUID

Some messages (especially older ones from before the UUID system was implemented) may not have a UUID. These messages use a fallback UUID generated from the message `id` and `sender_id`:

```typescript
const fallbackUuid = `${msg.id}-${msg.sender_id}`;
```

This is not as collision-resistant as a true UUID, but for historical messages, the combination of `id` (unique per message) and `sender_id` (unique per user) is sufficient.

## Edge Cases Covered

### Edge Case: Same Message Arrives Twice from Same Source

If the REST API returns duplicate messages (e.g., pagination bug), the second occurrence has the same UUID/fallback UUID. The seen `Set` catches it.

### Edge Case: Two Different Messages with Same Content

Two different "Yes" messages have different UUIDs. Both pass the deduplication check.

### Edge Case: Message Order Across Sources

Firebase messages arrive in real-time (potentially out of order). REST API messages arrive as a paginated batch (in order). The final sort by timestamp ensures correct order regardless of arrival order.

### Edge Case: Memory Growth of the Seen Set

Over a long chat session, the seen `Set` grows with every unique message. For a conversation with 10,000 messages, the Set holds 10,000 UUIDs (~500KB of memory). This is acceptable. But if memory is a concern, the Set can be cleared when the user navigates away (and re-built from the REST API response on re-entry).

## Key Lessons

1. **UUIDs must be generated client-side before any network call**. Server-generated IDs arrive too late for deduplication.
2. **Process Firebase messages before REST API messages**. Firebase delivers to receivers first; REST API delivers to senders first.
3. **Always have a fallback UUID for legacy data**. Not all messages will have a properly formatted UUID.
4. **Sort after deduplication**. The final list must be sorted by timestamp regardless of arrival order.
5. **Test with rapid message sending**. Sending 10 messages in 2 seconds reveals UUID generation and deduplication bugs.

## Related

- [Message Sync](../06-features/03-chat/04-message-sync.md)
- [Real-time Messaging](../06-features/03-chat/02-real-time-messaging.md)
- [Chat Hooks](../06-features/03-chat/03-chat-hooks.md)
