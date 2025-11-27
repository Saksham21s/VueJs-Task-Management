# Problem: WebSocket Reconnection Handling

## The Problem

Mobile networks are unreliable. Users walk into elevators (signal drops), pass through tunnels (complete loss), switch between WiFi and cellular (network change), and open the app on a subway (congested network). Each of these events causes the Firebase Realtime Database WebSocket connection to drop.

When the WebSocket drops, the following sequence occurs:

1. The Firebase listener stops receiving events
2. Messages sent by other users are not delivered
3. The user thinks the chat is empty (no new messages)
4. When the user types a message, it goes through REST API (works) but Firebase sync fails
5. The user sees their own messages but not replies from others

The naive approach — showing a "Reconnecting..." banner — does not provide a good user experience because it does not tell the user what to expect.

```mermaid
flowchart TD
    CONNECTED[Normal Operation] --> DROP{Network drops?}

    DROP -->|Yes| DISCONNECTED[Disconnected]

    DISCONNECTED --> IMMEDIATE[Attempt reconnect immediately]
    IMMEDIATE --> SUCCESS{Reconnected?}

    SUCCESS -->|Yes| RECONNECTED[Reconnected - Normal]

    SUCCESS -->|No| WAIT_1[Wait 1 second]
    WAIT_1 --> RETRY_1[Attempt reconnect]
    RETRY_1 --> SUCCESS_2{Reconnected?}
    SUCCESS_2 -->|No| WAIT_2[Wait 2 seconds]
    WAIT_2 --> RETRY_2[Attempt reconnect]
    RETRY_2 --> SUCCESS_3{Reconnected?}

    FAILURE[Max retries exceeded<br/>Show manual retry button]
    SUCCESS_3 -->|No| WAIT_4[Wait 4 seconds]
    WAIT_4 --> RETRY_3[Attempt reconnect]
    RETRY_3 -->|No after 5 retries| FAILURE
```

## Why Exponential Backoff Is Necessary

If the application tries to reconnect every 100ms, it will:
1. Flood the network with connection requests
2. Drain the battery (every attempt wakes the radio)
3. Fail repeatedly (if the server is unreachable, none of the rapid attempts will succeed)

Exponential backoff solves this by increasing the wait time between each retry:

```
Retry 1: Wait 1 second
Retry 2: Wait 2 seconds (2^1)
Retry 3: Wait 4 seconds (2^2)
Retry 4: Wait 8 seconds (2^3)
Retry 5: Wait 16 seconds (2^4)
...and so on
```

After 5 retries, the wait time is 16 seconds. This gives the network time to recover without hammering the server or draining the battery.

## The Solution: Connection State Monitoring

Firebase provides a special path `.info/connected` that reports the WebSocket connection state:

```typescript
import { ref, onValue } from 'firebase/database';

function useConnectionState() {
  const [state, setState] = useState<'connected' | 'connecting' | 'disconnected'>('connecting');

  useEffect(() => {
    const connRef = ref(database, '.info/connected');

    const unsubscribe = onValue(connRef, (snapshot) => {
      const isConnected = snapshot.val() === true;
      setState(isConnected ? 'connected' : 'disconnected');
    });

    return () => unsubscribe();
  }, []);

  return state;
}
```

## The User Experience During Reconnection

The application shows different UI states based on the connection status:

```mermaid
stateDiagram-v2
    [*] --> CONNECTING: App launches

    CONNECTING --> CONNECTED: WebSocket established
    CONNECTING --> DISCONNECTED: Initial connection fails

    CONNECTED --> DISCONNECTED: Network drops
    DISCONNECTED --> RECONNECTING: Auto-retry (exponential backoff)
    RECONNECTING --> CONNECTED: WebSocket re-established
    RECONNECTING --> DISCONNECTED: Retry failed again

    CONNECTED --> [*]: User navigates away
    DISCONNECTED --> [*]: User navigates away
    RECONNECTING --> [*]: User navigates away

    state CONNECTING {
      [*] --> SHOW_SPINNER: "Connecting..."
    }

    state DISCONNECTED {
      [*] --> SHOW_BANNER: "Connection lost"
      SHOW_BANNER --> SHOW_MANUAL_RETRY: After 5 auto-retries
    }

    state RECONNECTING {
      [*] --> SHOW_RETRYING: "Reconnecting... (attempt 3/5)"
    }
```

### UI States

| Connection State | User Sees | Duration |
|-----------------|-----------|----------|
| `connecting` | Brief spinner at top | 0-3 seconds (initial connect) |
| `connected` | Normal chat UI | Stable |
| `disconnected` | Yellow banner: "Connection lost. Retrying..." | Variable (1-31 seconds) |
| `reconnecting` | Yellow banner: "Retrying... (attempt 3/5)" | 1-16 seconds per attempt |
| `disconnected` (max retries) | Orange banner: "Could not connect. Tap to retry." | Until user taps retry |

## Handling the "Zombie Connection" Problem

A zombie connection is a WebSocket that appears open but is not receiving data. This happens when:

1. The connection is idle for a long period
2. A NAT (Network Address Translation) router drops the mapping
3. A firewall silently kills the connection

The application is unaware of the zombie connection because:
- `onDisconnect` handlers do not fire (the TCP connection appears open)
- `.info/connected` still reports `true` (Firebase SDK is unaware of the zombie state)

**Solution**: Implement a heartbeat mechanism. The application sends a periodic ping to Firebase (every 30 seconds) and expects a pong. If no pong is received within 5 seconds, the connection is considered dead and reconnection is triggered.

## Related

- [Real-time Messaging](../06-features/03-chat/02-real-time-messaging.md)
- [Message Sync](../06-features/03-chat/04-message-sync.md)
- [Firebase Integration](../04-api-services/04-firebase-integration.md)
