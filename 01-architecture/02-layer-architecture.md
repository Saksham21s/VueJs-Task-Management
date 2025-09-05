# Layer Architecture -- Separation of Concerns

## Why Three Layers?

In a typical React Native app, there is a natural tendency for screens to import services directly, call APIs in components, and spread business logic across files. This creates:

- **Tight coupling** -- Changing an API endpoint means finding all files that call it
- **Untestable code** -- Components that call APIs cannot be unit tested without network
- **Duplicate logic** -- The same data transformation appears in multiple screens
- **Unclear ownership** -- No one knows where a particular piece of logic belongs

The three-layer architecture solves these problems with strict dependency rules.

## Dependency Rules

```mermaid
flowchart LR
    subgraph UI["Presentation Layer"]
        direction TB
        S[Screens]
        C[Components]
        N[Navigators]
    end
    subgraph Logic["Business Logic Layer"]
        direction TB
        H[Hooks]
        ST[Zustand Stores]
        CT[Contexts]
        U[Utils]
    end
    subgraph SVC["Service Layer"]
        direction TB
        API[apiClient]
        FB[Firebase Services]
        STR[Storage]
        MED[Media Service]
    end
    subgraph EXT["External"]
        REST["REST API\nLaravel Backend"]
        FS["Firestore\nReal-time Chat"]
        FCM["FCM\nPush Notifications"]
        GOOG["Google OAuth"]
    end

    UI -->|"calls"| Logic
    Logic -->|"calls"| SVC
    SVC -->|"communicates with"| EXT
```

**The Golden Rule**: A layer can only communicate with the layer directly below it. Screens never call services. Services never import hooks. Utils never import from any layer.

## Layer 1: Presentation Layer

### What Belongs Here

- JSX rendering and layout
- User gesture handling (onPress, onChangeText)
- Component-local state (useState for UI state like text input values)
- Navigation state and screen parameters
- Style definitions
- Skeleton loading states

### What Does NOT Belong Here

- API calls of any kind
- Data transformation logic
- Business rules or validation beyond basic form validation
- Direct storage access
- Firebase listener setup
- Business logic of any kind

### Concrete Example: HomeScreen

```typescript
// GOOD: Screen only calls hooks, which handle everything else
const HomeScreen: React.FC = () => {
  // Hook handles all data fetching, caching, and pagination
  const {
    posts,
    isLoading,
    isRefreshing,
    onEndReached,
    onRefresh,
  } = useFeedScreen();

  // Hook handles scroll behavior (header/footer hide)
  const { handleScroll, isHeaderVisible } = useScrollBehavior();

  if (isLoading) return <TabContentSkeleton />;

  return (
    <BaseFeedLayout
      onScroll={handleScroll}
      onEndReached={onEndReached}
      onRefresh={onRefresh}
      refreshing={isRefreshing}
    >
      <FlashList
        data={posts}
        renderItem={renderPost}
        estimatedItemSize={400}
      />
    </BaseFeedLayout>
  );
};

// BAD: Screen directly calling services
const HomeScreen: React.FC = () => {
  const [posts, setPosts] = useState<Post[]>([]);
  const [page, setPage] = useState(1);

  useEffect(() => {
    // NEVER call services directly in a component
    apiClient.get('/posts', { params: { page } })
      .then(res => setPosts(res.data.data));
  }, [page]);

  // This logic lives in every screen that needs it
  const handleLike = (postId: string) => {
    apiClient.post('/posts/like', { post_id: postId });
  };
  // ...
};
```

### What Makes a Good Screen Component

A well-written screen should:
1. Import hooks (not services) to get data and actions
2. Render different states: loading (skeleton), error (retry), empty, and data
3. Pass callbacks down to child components, not implement logic inline
4. Handle navigation parameters and pass them to hooks
5. Be testable by mocking the hooks it consumes

## Layer 2: Business Logic Layer (Hooks)

This is where the real application logic lives. Hooks orchestrate:

1. **Data fetching** -- Setting up TanStack Query with correct keys, stale times, and selectors
2. **Data transformation** -- Mapping API responses to UI-friendly shapes
3. **Side effects** -- Navigation, toasts, analytics events
4. **State coordination** -- Optimistic updates, rollbacks, cache synchronization
5. **Form state management** -- Validation, submission, error handling

### Hook Categories

| Category | Location | Example | Purpose |
|----------|----------|---------|---------|
| Feature Orchestrators | `src/features/*/hooks/` | `useChatRoom` | Compose multiple sub-hooks into a single return value for the screen |
| Feature Sub-hooks | `src/features/*/hooks/` | `useMessagesQuery`, `useRealtimeMessages` | Focused sub-responsibility (query, mutation, data transformation) |
| Shared Business Hooks | `src/hooks/` | `useAuth`, `usePushNotifications` | Reusable across features |
| Utility Hooks | `src/hooks/` | `useScrollStore` | Platform-specific or behavior-specific functionality |

### Orchestrator Hook Pattern

```typescript
// The orchestrator pattern -- each sub-hook does one thing
const useChatRoom = (userId: string, initialUser: User | null) => {
  // 1. Sub-hook for REST API data fetching
  const { messages, chatUser, send, loadMore, hasNextPage, isLoading } =
    useMessagesQuery(userId);

  // 2. Sub-hook for Firebase real-time messages
  const { messages: realtimeMsgs, isOnline, error: firebaseError } =
    useRealtimeMessages(userId, chatUser?.room_id);

  // 3. Merge messages from both sources, deduplicating by UUID
  const mergedMessages = useMemo(() => {
    const seen = new Set<string>();
    const combined: Message[] = [];

    // Real-time messages take priority
    (realtimeMsgs || []).forEach(msg => {
      if (msg?.uuid && !seen.has(msg.uuid)) {
        seen.add(msg.uuid);
        combined.push({ ...msg, source: 'realtime' });
      }
    });

    // API messages fill in gaps
    (messages || []).forEach(msg => {
      const msgUuid = msg.uuid || `${msg.id}-${msg.sender_id}`;
      if (!seen.has(msgUuid)) {
        seen.add(msgUuid);
        combined.push({ ...msg, uuid: msgUuid, source: 'api' });
      }
    });

    return combined.sort((a, b) => (b.timeStamp || 0) - (a.timeStamp || 0));
  }, [messages, realtimeMsgs]);

  // 4. Return a flat, organized object for the screen
  return {
    messages: mergedMessages,
    chatUser: chatUser || initialUser,
    isLoading: (isLoading || !isInitialized) && mergedMessages.length === 0,
    hasNextPage,
    loadMore,
    handleSend,
    isOnline,
    firebaseError,
  };
};
```

### Zustand Store Pattern

Client state is managed through Zustand stores. Each store has a focused responsibility:

```typescript
// Zustand store for UI state -- no boilerplate, no providers
import { create } from 'zustand';

interface UIState {
  isHeaderVisible: boolean;
  isFooterVisible: boolean;
  activePostForEcho: Post | null;
  activePostForShare: Post | null;
  scrollTrigger: { tab: string | null; ts: number };
  setHeaderVisible: (visible: boolean) => void;
  setFooterVisible: (visible: boolean) => void;
  setActivePostForEcho: (post: Post | null) => void;
  setActivePostForShare: (post: Post | null) => void;
}

export const useUIStore = create<UIState>()((set) => ({
  isHeaderVisible: true,
  isFooterVisible: true,
  activePostForEcho: null,
  activePostForShare: null,
  scrollTrigger: { tab: null, ts: 0 },
  setHeaderVisible: (visible) => set({ isHeaderVisible: visible }),
  setFooterVisible: (visible) => set({ isFooterVisible: visible }),
  setActivePostForEcho: (post) => set({ activePostForEcho: post }),
  setActivePostForShare: (post) => set({ activePostForShare: post }),
}));
```

## Layer 3: Service Layer

### Design Principles

1. **Stateless** -- Services are singleton objects with no mutable state
2. **Promise-based** -- All methods return Promises; no callbacks
3. **Error-normalized** -- All errors are caught, normalized, and returned as consistent objects
4. **Thin** -- Services just call APIs; they do not transform data or apply business logic

### Service Example

```typescript
// postsService.ts -- Thin API wrapper, no business logic
const postsService = {
  getPosts: (tab: string, page: number, signal?: AbortSignal) => {
    const endpoint = tab === 'trending' ? ROUTES.POSTS.POPULAR
      : tab === 'saved' ? ROUTES.POSTS.SAVED
      : ROUTES.POSTS.HOME;

    return apiClient.get(endpoint, { params: { page }, signal, timeout: 15000 })
      .then(res => normalizePostResponse(res.data ?? {}))
      .catch(err =>
        err.name === 'AbortError'
          ? { posts: [], current_page: 1, last_page: 1 }
          : Promise.reject(err)
      );
  },

  likePost: (postId: string, isLike: boolean) =>
    apiClient.post(ROUTES.POSTS.LIKE(), { post_id: postId, is_like: isLike }),

  createPost: (data: FormData) =>
    apiClient.post(ROUTES.POSTS.CREATE, data).then(res => res.data),
  // No business logic -- just API calls
};
```

## Data Flow for a User Action

When a user taps "Like" on a post:

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Hook
    participant Service
    participant API

    User->>Screen: Taps Like button
    Screen->>Hook: calls onLike(postId)
    Hook->>Hook: Start optimistic update
    Hook->>TanStack_Query: setQueriesData(['feed'], updater)
    TanStack_Query-->>Hook: Cache updated (like count +1, is_liked=true)
    Hook->>Service: postsService.likePost(postId)
    Service->>API: POST /posts/like
    API-->>Service: 200 OK
    Service-->>Hook: Success response
    Hook->>TanStack_Query: invalidateQueries(['post', postId])
    Hook-->>Screen: Updated state
    Screen->>User: Re-renders with new like state

    Note over Hook,TanStack_Query: On error: rollback to previous state
```

## Error Handling Flow

```typescript
// At the service layer -- errors are normalized
const handleApiError = (err: AxiosError): Promise<never> => {
  if (err.response?.status === 401) {
    // Clear in-memory token -- auth store will redirect
    clearTokenCache();
  }
  return Promise.reject(err);
};

// At the hook layer -- errors are handled with user feedback
const likeMutation = useMutation({
  mutationFn: ({ postId, isLike }) => postsService.likePost(postId, isLike),
  onMutate: async ({ postId }) => {
    // Optimistic update
    queryClient.setQueriesData({ queryKey: ['feed'] }, (old: any) => {
      // Update the specific post in cache
    });
  },
  onError: (err, { postId }) => {
    // Rollback happens automatically via returned context
    showToast('Failed to update like', 'error');
  },
  onSettled: (_, __, { postId }) => {
    queryClient.invalidateQueries({ queryKey: ['post', postId] });
  },
});

// At the presentation layer -- errors are displayed
const { isError, error } = useFeedPosts();
if (isError) return <ErrorState message={error.message} onRetry={refetch} />;
```

## Related Documents

- For the big picture: [System Architecture Overview](./01-overview.md)
- For provider patterns: [Provider Composition](./03-provider-composition.md)
- For hook architecture: [Custom Hooks Overview](../08-hooks-and-patterns/01-custom-hooks-overview.md)
- For service architecture: [API Client Architecture](../04-api-services/01-api-client-architecture.md)
- For Zustand stores: [Zustand Stores](../03-state-management/02-zustand-stores.md)
