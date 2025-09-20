# Firebase Integration

## Firebase Services Used

Firebase provides two critical services for the application:

1. **Cloud Firestore**: Scalable real-time chat infrastructure
2. **Firebase Cloud Messaging (FCM)**: Push notification delivery
3. **Firebase Realtime Database**: Connection state monitoring and basic real-time features

## Firebase Initialization

```typescript
import { initializeApp, getApps, getApp } from 'firebase/app';
import { getDatabase } from 'firebase/database';

const firebaseConfig = {
  apiKey: process.env.EXPO_PUBLIC_FIREBASE_API_KEY,
  authDomain: process.env.EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN,
  databaseURL: process.env.EXPO_PUBLIC_FIREBASE_DATABASE_URL,
  projectId: process.env.EXPO_PUBLIC_FIREBASE_PROJECT_ID,
  storageBucket: process.env.EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: process.env.EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID,
  appId: process.env.EXPO_PUBLIC_FIREBASE_APP_ID,
  measurementId: process.env.EXPO_PUBLIC_FIREBASE_MEASUREMENT_ID,
};

// Initialize Firebase only once
const app = getApps().length === 0 ? initializeApp(firebaseConfig) : getApp();
const database = getDatabase(app);
```

**Why check `getApps().length`?** In development with hot reloading, `initializeApp` could be called multiple times. The check prevents the "Firebase App named '[DEFAULT]' already exists" error.

All Firebase configuration values come from environment variables prefixed with `EXPO_PUBLIC_`. This is the Expo convention for environment variables that are exposed to the client.

## Cloud Firestore for Chat (Scalable Approach)

Firestore is the recommended database for chat functionality. Its sub-collection pattern allows for efficient, scalable message storage.

```mermaid
flowchart TD
    subgraph FIRESTORE["Cloud Firestore Structure"]
        A["chats/ (collection)"]
        B["users/ (collection)"]

        A --> C["{chatId} (document)"]
        C --> D["Metadata:<br/>participants, lastMessage,<br/>unreadCount, createdAt"]
        C --> E["messages/ (sub-collection)"]
        E --> F["{messageId} (document)"]
        F --> G["senderId, text, createdAt,<br/>readBy[], type, sharePost"]
    end
```

### Firestore Data Model

```
chats/{chatId}                  -- Room metadata document
  participants: string[]        -- User IDs in the conversation
  lastMessage: {                -- Snippet for inbox preview
    text: string,
    senderId: string,
    createdAt: timestamp
  }
  unreadCount: Record<string, number>  -- Per-user unread counts
  createdAt: timestamp

chats/{chatId}/messages/{msgId}  -- Individual message document
  senderId: string
  text: string
  createdAt: timestamp
  readBy: string[]               -- Array of user IDs who read it
  type: 'text' | 'image' | 'post'
  sharePost?: object             -- Shared post data (for post sharing in chat)
  replyTo?: string               -- ID of message being replied to
```

### Why Firestore Over Realtime Database

| Feature | Cloud Firestore | Realtime Database |
|---------|---------------|-------------------|
| Data model | Collections and documents | Single JSON tree |
| Querying | Rich queries (orderBy, where, limit, compound indexes) | Limited (shallow queries, one sort field) |
| Scaling | Automatic horizontal partitioning | Manual sharding required at scale |
| Sub-collections | Yes (messages under each chat) | No (everything in one tree) |
| Pricing | Reads, writes, deletes | Bandwidth-based |
| Offline support | Excellent | Excellent |

### Real-Time Listener Pattern

```typescript
import { collection, query, orderBy, limit, onSnapshot, addDoc, serverTimestamp, doc, updateDoc } from 'firebase/firestore';

// Listen to messages in a chat room with pagination
export function useFirestoreMessages(chatId: string, pageSize = 50) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    if (!chatId) return;

    const messagesRef = collection(db, 'chats', chatId, 'messages');
    const q = query(messagesRef, orderBy('createdAt', 'desc'), limit(pageSize));

    const unsubscribe = onSnapshot(
      q,
      (snapshot) => {
        const newMessages = snapshot.docs.map(doc => ({
          id: doc.id,
          ...doc.data(),
          createdAt: doc.data().createdAt?.toMillis() ?? Date.now(),
        })).reverse();
        setMessages(newMessages);
        setLoading(false);
        setError(null);
      },
      (err) => {
        setError(err);
        setLoading(false);
      }
    );

    return unsubscribe;
  }, [chatId, pageSize]);

  return { messages, loading, error };
}

// Send a message
export async function sendMessage(chatId: string, senderId: string, text: string, type = 'text') {
  const messagesRef = collection(db, 'chats', chatId, 'messages');

  const docRef = await addDoc(messagesRef, {
    senderId,
    text,
    createdAt: serverTimestamp(),
    readBy: [senderId],
    type,
  });

  // Update last message in room metadata
  const roomRef = doc(db, 'chats', chatId);
  await updateDoc(roomRef, {
    lastMessage: { text, senderId, createdAt: serverTimestamp() },
  });

  return docRef.id;
}
```

### Pagination for Historical Messages

```typescript
// Load older messages (pagination)
export async function loadOlderMessages(chatId: string, oldestTimestamp: number, pageSize = 50) {
  const messagesRef = collection(db, 'chats', chatId, 'messages');
  const q = query(
    messagesRef,
    orderBy('createdAt', 'desc'),
    limit(pageSize + 1), // Fetch one extra to check if more exist
    startAfter(oldestTimestamp)
  );

  const snapshot = await getDocs(q);
  const hasMore = snapshot.docs.length > pageSize;
  const messages = snapshot.docs.slice(0, pageSize).map(doc => ({
    id: doc.id,
    ...doc.data(),
  }));

  return { messages, hasMore };
}
```

## Firebase Cloud Messaging for Push Notifications

FCM delivers push notifications to devices. The app uses `expo-notifications` as the client-side library, which abstracts the FCM and APNs integration.

```mermaid
sequenceDiagram
    participant Device
    participant Expo
    participant FCM
    participant Backend

    Device->>Expo: Request notification permission
    Expo-->>Device: Permission granted

    Device->>Expo: getExpoPushTokenAsync()
    Expo-->>Device: Expo push token

    Device->>Backend: POST /users/push-token { token }
    Backend-->>Device: 200 OK

    Note over Device,Backend: Token registered for push

    Backend->>FCM: Send push notification payload
    FCM-->>Device: Deliver notification

    alt App in foreground
        Device->>Device: Show in-app banner
    else App in background
        Device->>Device: OS shows notification
    end
```

### Push Notification Registration

```typescript
import * as Notifications from 'expo-notifications';
import { Platform } from 'react-native';

// Configure how notifications are handled when app is in foreground
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,     // Show banner in foreground
    shouldPlaySound: true,     // Play sound
    shouldSetBadge: true,      // Update badge count
  }),
});

async function registerForPushNotifications(): Promise<string | undefined> {
  // Step 1: Request permission
  const { status: existingStatus } = await Notifications.getPermissionsAsync();
  let finalStatus = existingStatus;

  if (existingStatus !== 'granted') {
    const { status } = await Notifications.requestPermissionsAsync();
    finalStatus = status;
  }

  if (finalStatus !== 'granted') {
    return undefined; // Permission denied
  }

  // Step 2: Get Expo push token
  const tokenData = await Notifications.getExpoPushTokenAsync({
    projectId: process.env.EXPO_PUBLIC_FIREBASE_PROJECT_ID,
  });

  // Step 3: Send token to backend
  await profileService.updatePushToken(tokenData.data);

  return tokenData.data;
}
```

### Notification Deep Linking

When the user taps a notification, the app navigates to the relevant screen:

```typescript
useEffect(() => {
  // Handle notification tap while app is in background
  const responseListener = Notifications.addNotificationResponseReceivedListener(
    (response) => {
      const { type, targetId } = response.notification.request.content.data;

      switch (type) {
        case 'like':
        case 'comment':
          navigation.navigate('PostDetail', { postId: targetId });
          break;
        case 'follow':
          navigation.navigate('ProfileDetail', { userId: targetId });
          break;
        case 'message':
          navigation.navigate('ChatRoom', { userId: targetId });
          break;
        default:
          // Navigate to notifications screen
          navigation.navigate('Notifications');
      }
    }
  );

  return () => responseListener.remove();
}, []);
```

### Notification Types

| Type | Triggered By | Target Screen | Data Payload |
|------|-------------|---------------|--------------|
| `like` | Another user likes user's post | PostDetail | `{ postId }` |
| `comment` | Another user comments on user's post | PostDetail | `{ postId }` |
| `follow` | Another user follows the user | ProfileDetail | `{ userId }` |
| `message` | Another user sends a message | ChatRoom | `{ userId }` |
| `echo` | Another user echoes user's post | PostDetail | `{ postId }` |

## Firebase Realtime Database Usage

The current implementation uses Firebase Realtime Database for chat functionality. It provides real-time message synchronization with `onChildAdded` listeners:

```typescript
import { ref, onChildAdded, get, onValue } from 'firebase/database';
import { database } from '../services/firebaseConfig';

// Listen for new messages in a chat room
const roomRef = ref(database, `chats/${roomId}`);

onChildAdded(roomRef, (snapshot) => {
  const message = snapshot.val();
  // Process new message
});

// Monitor connection state
const connRef = ref(database, '.info/connected');
onValue(connRef, (snap) => {
  const isOnline = snap.val() === true;
  setIsOnline(isOnline);
});
```

## Environment Variables

All Firebase configuration is loaded from environment variables:

| Variable | Description |
|----------|-------------|
| `EXPO_PUBLIC_FIREBASE_API_KEY` | Firebase project API key |
| `EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN` | Auth domain (project.firebaseapp.com) |
| `EXPO_PUBLIC_FIREBASE_DATABASE_URL` | Realtime Database URL |
| `EXPO_PUBLIC_FIREBASE_PROJECT_ID` | Firebase project ID |
| `EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET` | Storage bucket URL |
| `EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | FCM sender ID |
| `EXPO_PUBLIC_FIREBASE_APP_ID` | Firebase app ID |

## Related Documents

- For chat architecture: [Chat Overview](../06-features/03-chat/01-overview.md)
- For real-time messaging: [Real-time Messaging](../06-features/03-chat/02-real-time-messaging.md)
- For push notifications: [Push Notifications](../06-features/05-notifications/01-push-notifications.md)
- For API client: [API Client Architecture](./01-api-client-architecture.md)
