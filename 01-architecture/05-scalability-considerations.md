# Scalability Considerations

## Cache Flow and Data Synchronization

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant TanStack as TanStack Query
    participant Cache as AsyncStorage Cache
    participant API

    User->>Screen: Opens feed
    Screen->>TanStack: useInfiniteQuery(['feed', 'home'])
    TanStack->>Cache: Check persisted cache
    alt Cache hit (fresh)
        Cache-->>TanStack: Return cached data
        TanStack-->>Screen: Render immediately
        Screen->>User: Show feed (instant)
    else Cache hit (stale) or no cache
        TanStack->>API: GET /posts?page=1
        API-->>TanStack: Return posts
        TanStack->>Cache: Update persisted cache
        TanStack-->>Screen: Render with new data
        Screen->>User: Show feed
    end

    User->>Screen: Scrolls to bottom
    Screen->>TanStack: fetchNextPage()
    TanStack->>API: GET /posts?page=2
    API-->>TanStack: Return next page
    TanStack->>TanStack: Append to pages array
    TanStack-->>Screen: Re-render with more items

    User->>Screen: Pulls to refresh
    Screen->>TanStack: refetch()
    TanStack->>API: GET /posts?page=1
    API-->>TanStack: Return fresh data
    TanStack->>Cache: Update persisted cache
    TanStack->>TanStack: Reset pages array
    TanStack-->>Screen: Re-render with fresh data

    User->>Screen: Likes a post
    Screen->>TanStack: onMutate (optimistic update)
    TanStack->>Cache: Update post in cache (instant)
    TanStack-->>Screen: Show liked state (immediately)
    TanStack->>API: POST /posts/like
    API-->>TanStack: 200 OK
    TanStack->>TanStack: Invalidate related queries

    Note over TanStack,API: On API failure: rollback cache to previous state
```

## Architecture Scalability

### 1. Horizontal Scaling: Feature Modules

Each feature is independently developed, tested, and can be code-split at the module level:

```typescript
// Lazy loading example for large features
const CreatePostScreen = React.lazy(() => import('../features/posts/screens/CreatePostScreen'));
const ChatRoomScreen = React.lazy(() => import('../features/chat/screens/ChatRoomScreen'));
const UserProfileScreen = React.lazy(() => import('../features/profile/screens/UserProfileDetailScreen'));
```

While the app currently imports features statically, the feature-first organization makes future code-splitting straightforward. Each feature's barrel file creates a natural boundary for dynamic imports.

### 2. TanStack Query Cache Scaling

The query client is configured with smart defaults for scale:

```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5,       // 5 min -- reduces refetch pressure
      gcTime: 1000 * 60 * 10,          // 10 min -- keeps cache available after unmount
      retry: 2,                          // Max retries for transient errors
      refetchOnWindowFocus: false,       // Not applicable for mobile
      networkMode: 'offlineFirst',       // Show cached data when offline
    },
  },
});
```

**Why these values?**

- **5-minute stale time**: Social media data changes frequently but not every second. A 5-minute window balances freshness with network efficiency. The home feed might have new posts, but showing slightly stale data is acceptable while the user reads what is already loaded.

- **10-minute garbage collection**: If a user navigates away from a screen and returns within 10 minutes, the cached data is shown instantly. This covers the typical browse-and-return pattern.

- **2 retries**: Mobile networks are unreliable. A single retry handles brief dropouts. A second retry handles slightly longer interruptions. Beyond that, failing fast and showing an error state is better than hanging.

### 3. Cache Persistence

The TanStack Query cache persists across app restarts through careful configuration. While the current implementation does not use `@tanstack/react-query-persist-client`, the recommended approach for production would be:

```typescript
// Ideal pattern: persist query cache to AsyncStorage
import { persistQueryClient } from '@tanstack/react-query-persist-client';
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister';

const persister = createAsyncStoragePersister({
  storage: AsyncStorage,
  key: 'SOCIAL_APP_QUERY_CACHE',
});

persistQueryClient({
  queryClient,
  persister,
  maxAge: 24 * 60 * 60 * 1000,  // 24 hour persistence
  dehydrateOptions: {
    shouldDehydrateQuery: (query) => {
      const primary = query.queryKey[0];
      return ['feed', 'posts', 'user', 'notifications', 'chat'].includes(primary);
    },
  },
});
```

**Cache purge mechanism**: The app automatically clears all caches every 48 hours to prevent stale data accumulation:

```typescript
const CACHE_BUST_KEY = 'CACHE_PURGE_TIMESTAMP';
const PURGE_INTERVAL = 1000 * 60 * 60 * 48; // 48 hours

useEffect(() => {
  AsyncStorage.getItem(CACHE_BUST_KEY).then(lastPurge => {
    const now = Date.now();
    if (!lastPurge || (now - parseInt(lastPurge)) > PURGE_INTERVAL) {
      queryClient.clear();
      AsyncStorage.setItem(CACHE_BUST_KEY, now.toString());
    }
  });
}, []);
```

## Data Scalability

### FlashList for Large Datasets

`@shopify/flash-list` replaces FlatList for all scrollable content. FlashList is significantly faster because it recycles views instead of creating new ones, uses memoization to avoid unnecessary re-renders, and draws only what is visible plus a configurable overscan area.

```typescript
<FlashList
  data={posts}
  renderItem={renderPost}
  estimatedItemSize={400}         // Helps FlashList calculate scroll metrics
  drawDistance={3000}             // Items to pre-render outside viewport (in pixels)
  keyExtractor={(item) => String(item.id)}
  onEndReached={fetchMore}
  onEndReachedThreshold={0.5}     // Trigger when 50% from the end
  removeClippedSubviews={true}    // Remove off-screen views from native hierarchy
  overrideItemLayout={(layout, item) => {
    // Dynamic item sizing if needed
    layout.size = item.has_image ? 500 : 350;
  }}
/>
```

**FlashList vs FlatList comparison:**

| Feature | FlatList | FlashList |
|---------|----------|-----------|
| View recycling | Partial | Full (recycles by type) |
| Memory usage | Higher (keeps all items in memory) | Lower (recycles aggressively) |
| Scroll performance | Drops frames at 100+ items | Smooth at 10,000+ items |
| Initial render | Renders all visible items | Estimates then measures |
| Setup complexity | Minimal | Requires estimatedItemSize |

### Pagination Strategy

The app uses page-based pagination for most lists. TanStack Query's `useInfiniteQuery` manages the pagination state automatically:

```typescript
const useUnifiedFeed = (type: string = 'home', params: any = {}) => {
  const queryKey = useMemo(() => {
    const base = ['feed', type];
    if (type === 'regional') return [...base, params.regionId, params.isState];
    if (type === 'hashtag') return [...base, params.tagName];
    return base;
  }, [type, params]);

  const query = useInfiniteQuery({
    queryKey,
    queryFn: ({ pageParam = 1, signal }) => {
      // Route to the correct service based on feed type
      switch (type) {
        case 'trending': return feedService.getPopularPosts(pageParam, signal);
        case 'saved': return feedService.getSavedPosts(pageParam, signal);
        case 'regional': return regionalService.getRegionalFeed(
          params.regionId, params.isState, pageParam, signal
        );
        case 'hashtag': return hashtagService.getHashtagPosts(
          params.tagName, pageParam, signal
        );
        default: return feedService.getHomePosts(pageParam, signal);
      }
    },
    initialPageParam: 1,
    getNextPageParam: (lastPage) => {
      // Handle multiple API response formats
      const nextParam = lastPage?.next_page
        ?? lastPage?.data?.next_page
        ?? lastPage?.posts?.next_page;

      if (nextParam && !isNaN(Number(nextParam))) {
        return Number(nextParam);
      }

      // Try URL-based pagination
      const nextUrl = lastPage?.next_page_url
        || lastPage?.data?.next_page_url
        || lastPage?.posts?.next_page_url;

      if (!nextUrl) return undefined;

      try {
        const url = new URL(nextUrl, 'https://placeholder.internal');
        return url.searchParams.get('page');
      } catch {
        return undefined;
      }
    },
    staleTime: 1000 * 60 * 3,     // 3 minutes for feed data
    gcTime: 1000 * 60 * 30,       // 30 minutes cache retention
  });

  // Normalize paginated data into a flat array
  const items = useMemo(() => {
    return query.data?.pages?.flatMap(page => {
      if (Array.isArray(page.data)) return page.data;
      if (page.data && Array.isArray(page.data.data)) return page.data.data;
      if (Array.isArray(page.posts)) return page.posts;
      if (page.data && Array.isArray(page.data.posts)) return page.data.posts;
      return [];
    }) || [];
  }, [query.data, type]);

  return {
    items,
    isLoading: query.isLoading,
    isRefreshing: query.isRefetching,
    isFetchingMore: query.isFetchingNextPage,
    hasNextPage: query.hasNextPage,
    fetchMore: query.fetchNextPage,
    refresh: query.refetch,
  };
};
```

**Important note about pagination**: The API response format varies between endpoints. Some return `{ data: [...] }`, others `{ posts: [...] }`, and others `{ data: { posts: [...] } }`. The pagination handler normalizes these differences so the rest of the app does not need to worry about them.

## Network Scalability

### Request Deduplication

TanStack Query deduplicates identical in-flight requests automatically. If two components both mount and request the same query, only one network request is made. Both components receive the same data when the request completes.

This is critical in the feed system where multiple feed types may need to fetch data simultaneously.

### Retry with Backoff

The API client uses a dual retry strategy:

1. **TanStack Query retry** (hook level): Retries failed queries up to 2 times
2. **Axios timeout** (service level): 60-second timeout for general requests, 15-second timeout for feed queries

```typescript
// Feed queries have a shorter timeout for faster failure
const getPosts = (tab: string, page: number, signal?: AbortSignal) => {
  return apiClient.get(endpoint, {
    params: { page },
    signal,
    timeout: 15000,  // 15 seconds for feed
  });
};
```

### AbortController for Cancellation

Queries pass an AbortController signal to cancel in-flight requests when the component unmounts or the query key changes:

```typescript
queryFn: ({ pageParam = 1, signal }) => {
  return feedService.getHomePosts(pageParam, signal);
  // signal is passed to axios, which cancels the request if the component unmounts
};
```

### Offline-First Mode

Uses `networkMode: 'offlineFirst'` which:
- Returns cached data when offline
- Re-fetches when connection restores
- Does not trigger a refetch on window focus (not needed for mobile)

## Firebase Scalability (Chat)

### Firestore Sub-Collection Pattern

The chat system uses Firebase Cloud Firestore with a sub-collection pattern for optimal scalability:

```
chats/{chatId}                  -- Document: room metadata
  /messages/{messageId}          -- Sub-collection: individual messages
```

This structure provides:
- **Efficient queries**: Loading a chat room only reads messages from that specific sub-collection
- **Automatic pagination**: Messages can be loaded in pages using `limit()` and `orderBy()`
- **Horizontal scaling**: Firestore automatically partitions data as it grows
- **Real-time updates**: `onSnapshot` listeners provide instant updates

### Firestore vs Realtime Database for Chat

| Feature | Cloud Firestore | Realtime Database |
|---------|---------------|-------------------|
| Data model | Collections and documents | Single JSON tree |
| Querying | Rich queries (orderBy, where, limit, compound) | Limited (sortable by one field) |
| Scaling | Automatic horizontal scaling | Limited to ~200k concurrent connections |
| Sub-collections | Yes (for paginated messages) | No (everything in one tree) |
| Offline support | Excellent | Excellent |
| Security rules | More granular | Simpler |

For a social media chat system expected to handle millions of messages, Firestore is the better choice.

### Message Data Structure

```typescript
interface Message {
  id: string;
  senderId: string;
  text: string;
  createdAt: Timestamp;
  readBy: string[];        // Array of user IDs who have read the message
  type: 'text' | 'image' | 'post';
  sharePost?: Post;         // For shared post messages
  replyTo?: string;         // ID of message being replied to
}
```

## Bundle Size

### Font Loading Strategy

Fonts are loaded at app startup using `expo-font` with `useFonts`. The app does not render until all fonts are loaded. This ensures no layout shift when fonts become available:

```javascript
const [fontsLoaded] = useFonts({
  'Primary-Regular': require('./assets/fonts/primary-regular.ttf'),
  // ... additional font files for different weights and styles
});

if (!fontsLoaded) return null;
```

### Dependency Overrides

The `package.json` includes overrides to patch known vulnerabilities in transitive dependencies:

```json
{
  "overrides": {
    "dependency-a": "latest-patched",
    "dependency-b": "latest-patched",
    "dependency-c": "latest-patched",
    "dependency-d": "latest-patched"
  }
}
```

### Optimization Opportunities

1. **Tree shaking**: The Metro bundler automatically tree-shakes unused exports. Ensure imports are specific (import only what is needed) rather than wildcard imports.

2. **SVG transformer**: The app uses `react-native-svg-transformer` to import SVGs as React components. This avoids bundling a full icon library and only includes the icons that are actually used.

3. **Image optimization**: Images from the media picker should be compressed before upload. The `expo-image-manipulator` library can resize and compress images client-side.

4. **FlashList over FlatList**: All list views use FlashList, which provides significant memory and performance improvements over FlatList for large datasets.

## State Synchronization at Scale

### Optimistic Updates

The app uses optimistic updates for all user interactions. When a user taps like, the UI updates immediately while the API call is in flight:

```typescript
const likeMutation = useMutation({
  mutationFn: ({ postId, isLike }) => postsService.likePost(postId, isLike),

  // Optimistic: update cache before API responds
  onMutate: async ({ postId, isLike }) => {
    await queryClient.cancelQueries({ queryKey: ['feed'] });
    const previousFeed = queryClient.getQueriesData({ queryKey: ['feed'] });

    queryClient.setQueriesData({ queryKey: ['feed'] }, (old: any) => {
      if (!old?.pages) return old;
      return {
        ...old,
        pages: old.pages.map((page: any) => ({
          ...page,
          data: page.data.map((post: Post) =>
            String(post.id) === String(postId)
              ? {
                  ...post,
                  is_liked_post: !post.is_liked_post,
                  total_likes: post.is_liked_post
                    ? Math.max(0, Number(post.total_likes) - 1)
                    : Number(post.total_likes) + 1,
                }
              : post
          ),
        })),
      };
    });

    return { previousFeed }; // For rollback
  },

  // On error: rollback to previous state
  onError: (err, { postId }, context) => {
    context?.previousFeed?.forEach(([key, data]) => {
      queryClient.setQueryData(key, data);
    });
  },
});
```

This pattern ensures the app feels responsive even on slow networks. The user sees the result of their action instantly, not after a loading spinner.

### Cross-Screen Cache Synchronization

When a user performs an action (like, follow, comment), the cache must be updated across multiple screens. The app achieves this by updating all relevant query caches:

```typescript
// When a post is liked, update:
// 1. All feed caches (home, regional, trending, hashtag, saved)
// 2. The specific post detail cache
// 3. The user profile posts cache

queryClient.setQueriesData({ queryKey: ['feed'] }, updater);
queryClient.setQueriesData({ queryKey: ['profile-posts'] }, updater);
queryClient.setQueriesData({ queryKey: ['post', postId] }, updater);
```

This means the like count updates on the home feed, the profile page, and the post detail screen simultaneously, without any additional API calls.

## Related Documents

- [Caching Strategy](../09-performance/01-caching-strategy.md)
- [FlashList Optimization](../09-performance/02-flash-list-optimization.md)
- [Network Optimization](../09-performance/04-network-optimization.md)
- [Bundle Optimization](../09-performance/03-bundle-optimization.md)
- [Chat Architecture](../06-features/03-chat/01-overview.md)
