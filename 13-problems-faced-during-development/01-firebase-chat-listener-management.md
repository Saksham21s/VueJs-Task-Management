# Problem: Firebase Chat Listener Management

## The Problem

Every chat conversation in the application uses a Firebase Realtime Database listener (`onChildAdded`) to receive real-time message updates. Each listener opens a persistent WebSocket connection to Google's servers. In early testing, the application attached a new listener every time the user opened a chat room — but never detached the previous one.

The result: after opening 10 chat rooms in a single session, there were 10 active WebSocket connections. The app's memory usage grew by ~50MB, the device battery drained 3x faster than normal, and on some Android devices, the app crashed after 30-40 connections.

```
Before fix: Each chat room opens a listener that stays active forever
┌─────────────────────────────────────────┐
│ Chat Room History                       │
│                                         │
│ Opened Room A → Listener #1 (still open)│
│ Opened Room B → Listener #2 (still open)│
│ Opened Room C → Listener #3 (still open)│
│ ...                                     │
│ Opened Room J → Listener #10 (still open)│
│                                         │
│ Total: 10 active WebSocket connections  │
│ Memory: ~50MB consumed                 │
└─────────────────────────────────────────┘
```

## Why This Happened

The `useEffect` hook that attaches the Firebase listener was not returning a cleanup function. In React, a `useEffect` can return a function that runs when the component unmounts or when the dependency changes. Without this cleanup, the listener persists forever.

```typescript
// ❌ BAD: No cleanup function
useEffect(() => {
  const roomRef = ref(database, `chats/${roomId}`);
  const unsub = onChildAdded(roomRef, (snapshot) => {
    // Process new message
  });
  // Whoops! No return statement to call unsub()
}, [roomId]);
```

The fix is simple but the impact is severe:

```typescript
// ✅ GOOD: Cleanup function detaches listener
useEffect(() => {
  const roomRef = ref(database, `chats/${roomId}`);
  const unsub = onChildAdded(roomRef, (snapshot) => {
    // Process new message
  });

  // Return cleanup function
  return () => {
    unsub(); // This closes the WebSocket connection
  };
}, [roomId]);
```

## The Solution: One Active Listener

The application now enforces a strict rule: **exactly one active Firebase listener at a time**. When the user navigates to a chat room:

1. The previous listener (if any) is detached via the cleanup function
2. A new listener is attached for the current room
3. When the user navigates away, the listener is detached

```mermaid
stateDiagram-v2
    [*] --> NO_LISTENER: Initial state

    NO_LISTENER --> ROOM_A: Open Room A
    ROOM_A --> ROOM_A_LISTENING: Listener attached for /chats/roomA
    ROOM_A_LISTENING --> ROOM_B: Navigate to Room B

    ROOM_B --> CLEANUP_A: Cleanup: detach Room A listener
    CLEANUP_A --> ROOM_B_LISTENING: Attach listener for /chats/roomB

    ROOM_B_LISTENING --> NO_LISTENER: Navigate away from chat
    NO_LISTENER --> ROOM_A
    NO_LISTENER --> ROOM_B
```

## Key Lessons

1. **Every `useEffect` with a subscription must return a cleanup function**. This is not optional — it is a memory leak prevention requirement.
2. **Test with the React Navigation profiler**. Opening and closing screens rapidly reveals listener leaks.
3. **Monitor Firebase connection count**. The Firebase console shows active connections. A growing count during testing is a red flag.
4. **Use `useIsFocused()` from React Navigation**. Only attach listeners when the screen is actually visible. If the screen is in the background (another screen on top), detach the listener.

## Related

- [Real-time Messaging](../06-features/03-chat/02-real-time-messaging.md)
- [Chat Hooks](../06-features/03-chat/03-chat-hooks.md)
