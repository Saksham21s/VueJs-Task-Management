# Problem: Optimistic Update Rollbacks

## The Problem

Optimistic updates make the UI feel instant by showing the result of an action before the server confirms it. But when the server returns an error, every optimistic change must be reverted. The challenge is that a single action can affect multiple caches simultaneously.

For example, when a user likes a post:

1. The `isLiked` flag flips to `true` in the home feed cache
2. The `isLiked` flag flips to `true` in the regional feed cache
3. The `isLiked` flag flips to `true` in the trending feed cache
4. The `isLiked` flag flips to `true` in the hashtag feed cache
5. The `isLiked` flag flips to `true` in the profile posts cache
6. The `likeCount` increments in the post detail cache

If the API call fails, **all six** of these changes must be reverted simultaneously. If only five are reverted, the user sees inconsistent state — the like button looks "unliked" but the count still shows the incremented value.

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Cache
    participant Server

    User->>UI: Taps Like

    UI->>Cache: Snapshot all 6 caches (save for rollback)

    Cache->>Cache: Update all 6 caches optimistically
    UI->>User: Heart fills red, count jumps 42→43

    Cache->>Server: POST /posts/like

    alt Success
        Server-->>Cache: 200 OK
        Cache->>Cache: Discard snapshot (changes are confirmed)
    else Failure
        Server-->>Cache: 500 Error
        Cache->>Cache: Restore all 6 caches from snapshot
        UI->>User: Heart reverts to empty, count drops 43→42
        UI->>User: Show "Failed to like post" toast
    end
```

## Why This Is Hard

The difficulty is not in the logic — it is in the **timing**. Consider this scenario:

1. User taps Like → optimistic update runs → snapshot saved
2. User taps Like again (undo) → optimistic update runs again → **new snapshot overwrites the old one**
3. First API call fails → rollback uses the new snapshot (which has the like undone)
4. Second API call succeeds → changes are confirmed

If the rollback used the wrong snapshot, the state would be corrupted. The solution is to track snapshots per-mutation, not globally.

## The Solution: Per-Mutation Snapshot Tracking

```typescript
// Each mutation tracks its own snapshot
const mutationState = useRef<Map<string, any>>(new Map());

const likeMutation = useMutation({
  mutationFn: (postId: string) => postsService.likePost(postId),
  onMutate: async (postId) => {
    // Cancel any outgoing refetches for this post
    await queryClient.cancelQueries({ queryKey: ['posts'] });

    // Snapshot ALL caches that contain this post
    const snapshot = queryClient.getQueriesData({
      predicate: (query) => {
        const key = query.queryKey[0];
        return ['feed', 'profile-posts', 'post-detail', 'hashtag-feed'].includes(key);
      }
    });

    // Store snapshot keyed by mutation ID
    mutationState.current.set(postId, snapshot);

    // Optimistic update
    updatePostInAllCaches(postId, { isLiked: true, likeCount: increment });
  },
  onError: (err, postId, context) => {
    // Retrieve the correct snapshot for THIS mutation
    const snapshot = mutationState.current.get(postId);
    if (snapshot) {
      snapshot.forEach(([key, data]) => {
        queryClient.setQueryData(key, data);
      });
      mutationState.current.delete(postId);
    }
  },
  onSettled: (data, error, postId) => {
    mutationState.current.delete(postId);
    queryClient.invalidateQueries({ queryKey: ['posts'] });
  },
});
```

## The `updatePostInAllCaches` Function

This function searches every cache in the application and applies the update wherever it finds the target post:

```typescript
function updatePostInAllCaches(postId: string, updates: Partial<Post>) {
  const queryCaches = [
    { queryKey: ['feed', 'home'] },
    { queryKey: ['feed', 'regional'] },
    { queryKey: ['feed', 'trending'] },
    { queryKey: ['feed', 'hashtag'] },
    { queryKey: ['profile-posts'] },
    { queryKey: ['post-detail', postId] },
  ];

  queryCaches.forEach(({ queryKey }) => {
    queryClient.setQueryData(queryKey, (oldData: any) => {
      if (!oldData) return oldData;
      if (oldData.pages) {
        // Infinite query with pages
        return {
          ...oldData,
          pages: oldData.pages.map((page: any) => ({
            ...page,
            data: page.data.map((post: any) =>
              String(post.id) === String(postId)
                ? { ...post, ...updates }
                : post
            ),
          })),
        };
      }
      return oldData;
    });
  });
}
```

## Key Lessons

1. **Always snapshot before mutating**. Never assume the server will succeed.
2. **Snapshot per-mutation, not globally**. Concurrent actions (rapid like/unlike) need separate snapshots.
3. **Rollback must restore every cache**. Partially restored state is worse than no rollback.
4. **Show user feedback on rollback**. A toast message explains what happened — the user knows the action failed rather than being confused by the UI reverting.
5. **Test rapid interactions**. Rapidly tapping like/unlike 10 times reveals snapshot-timing bugs.

## Related

- [Post Interactions](../06-features/02-posts/03-post-interactions.md)
- [TanStack Query Cache Strategy](../03-state-management/01-react-query-cache-strategy.md)
