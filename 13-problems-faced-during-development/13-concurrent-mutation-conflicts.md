# Problem: Concurrent Mutation Conflicts

## The Problem

Social media applications are inherently multi-user. Multiple users can interact with the same content simultaneously. This creates conflicts:

1. **User A and User B like the same post at the same time**. Both optimistic updates fire. The server processes both. But if one fails, which user's like should be reverted?
2. **User A follows User B. User B blocks User A at the same time**. The follow request succeeds, but the block request overrides it. User A shows as "Following" but cannot see User B's content.
3. **User A edits a post. User B comments on the same post simultaneously**. When User A's edit saves, does it overwrite User B's comment? (No — they are different fields)

These scenarios are rare but embarrassing when they happen. The application must handle them gracefully.

```mermaid
sequenceDiagram
    participant UserA
    participant AppA as User A's App
    participant Server
    participant AppB as User B's App
    participant UserB

    UserA->>AppA: Likes post #42 (optimistic: true)
    UserB->>AppB: Unlikes post #42 (optimistic: false)

    AppA->>Server: POST /posts/42/like
    AppB->>Server: POST /posts/42/unlike

    alt Server processes in order: Like, Unlike
        Server-->>AppA: 200 OK (liked: true)
        Server-->>AppB: 200 OK (liked: false)
        Note over AppA,AppB: Server state: liked=false
        Note over AppA: But User A sees liked=true!
    end
```

## Types of Conflicts

### Conflict Type 1: Toggle Conflicts

Two users toggle the same boolean field simultaneously.

**Example**: Like/unlike. User A likes post 42. User B unlikes post 42. Server processes both. Final state depends on which request was processed last.

**Impact**: User A sees `liked: true` (optimistic), but server state is `liked: false` (User B's request was last). The next time User A fetches the post, the like button reverts to unliked. User A is confused.

**Solution**: The server validates that the action is legal. If User A's request sets `liked: true` and User B's sets `liked: false`, the server processes both and returns the final state. The client should **never trust its optimistic state as final** — it must reconcile with the server response.

### Conflict Type 2: Mutual Exclusion Conflicts

One action makes another action invalid.

**Example**: User A follows User B. Simultaneously, User B blocks User A.

**Impact**: The follow succeeds (User A sees "Following"). But the block means User A cannot see User B's content or interact with them. The follow relationship is meaningless.

**Solution**: The server validates follow requests against the block list. If User B has blocked User A, the follow request returns a 409 Conflict error. User A sees: "Cannot follow this user."

### Conflict Type 3: State Change During Edit

User A opens a post for editing. While they are editing, User B changes the post (e.g., via a shared author feature).

**Impact**: User A saves their edits, overwriting User B's changes.

**Solution**: Optimistic concurrency control. The server sends an `updated_at` timestamp with the post. When User A saves, they include the `updated_at` from when they loaded the post. If the server's `updated_at` has changed (User B edited), the server rejects with a 409 Conflict. User A must reload and re-apply changes.

## The Solution: Optimistic Concurrency with Server Reconciliation

### Step 1: Track `updated_at`

Every mutable resource (post, comment, profile) includes an `updated_at` timestamp:

```typescript
interface Post {
  id: string;
  text: string;
  media: Media[];
  likeCount: number;
  isLiked: boolean;
  updated_at: string; // ISO timestamp — changes on every mutation
}
```

### Step 2: Include `updated_at` in Mutations

```typescript
// When saving a post, include the updated_at from when it was loaded
const saveMutation = useMutation({
  mutationFn: (postData: { id: string; text: string; updated_at: string }) =>
    postsService.updatePost(postData.id, {
      text: postData.text,
      updated_at: postData.updated_at, // Critical for conflict detection
    }),
});
```

### Step 3: Handle 409 Conflict on the Server

```typescript
// Server-side (pseudo-code)
function updatePost(postId, newData, clientUpdatedAt) {
  const currentPost = db.getPost(postId);

  if (currentPost.updated_at !== clientUpdatedAt) {
    // Conflict! Another user modified this post since we loaded it
    return {
      status: 409,
      body: {
        message: 'Post was modified by another user. Please reload and try again.',
        currentPost: currentPost, // Send the current state so the client can update
      },
    };
  }

  // No conflict — proceed with update
  currentPost.text = newData.text;
  currentPost.updated_at = new Date().toISOString();
  db.savePost(currentPost);
  return { status: 200, body: currentPost };
}
```

### Step 4: Client-Side Conflict Resolution

```typescript
onError: (error) => {
  if (error.response?.status === 409) {
    // Conflict detected — update local state with server's version
    const serverPost = error.response.body.currentPost;
    queryClient.setQueryData(['post', postId], serverPost);

    // Show conflict message to user
    showToast({
      message: 'This post was modified by another user. Your changes were not saved.',
      type: 'warning',
      action: { label: 'Reload', onPress: () => refetch() },
    });
  }
}
```

## Edge Cases in Concurrent Mutations

### Edge Case: Rapid Like/Unlike/Like by the Same User

User rapidly taps the like button 3 times: Like → Unlike → Like. Three mutation calls fire in sequence. The first and third succeed (both set `liked: true`). The second fails gracefully (server state is already `liked: true` when the unlike request arrives? No — the first like succeeded, the second unlike succeeded, the third like succeeded).

The key insight: rapid toggling by the same user creates three separate mutations. The optimistic update for each mutation fires independently. If the user taps fast enough, the UI shows: liked → unliked → liked in quick succession. This is correct behavior.

### Edge Case: Optimistic Update vs. Server Refetch Race

User likes a post (optimistic update sets `isLiked: true`). A background refetch for the feed fires simultaneously and returns `isLiked: false` (before the server processed the like). The refetch overwrites the optimistic update.

**Solution**: The `onMutate` in TanStack Query cancels any in-flight refetches before applying optimistic updates:

```typescript
onMutate: async (postId) => {
  // Cancel in-flight refetches — they would overwrite our optimistic update
  await queryClient.cancelQueries({ queryKey: ['posts'] });
  // Now apply optimistic update
  updatePostInAllCaches(postId, { isLiked: true });
}
```

## Key Lessons

1. **Optimistic updates are always temporary**. The server response is the source of truth. The client must reconcile with server state on every mutation.
2. **Cancelling in-flight queries before mutation prevents race conditions**. `cancelQueries` in `onMutate` is essential.
3. **`updated_at` timestamps are the simplest conflict detection mechanism**. They detect any concurrent modification, regardless of which fields changed.
4. **Handle 409 Conflict gracefully**. The user should not lose their work — show a warning and offer to reload.
5. **Toggle conflicts (like/unlike) are harmless**. Both requests succeed, and the final state is deterministic (last writer wins). The user sees the correct state on next refetch.

## Related

- [Optimistic Update Rollbacks](./02-optimistic-update-rollbacks.md)
- [Post Interactions](../06-features/02-posts/03-post-interactions.md)
- [TanStack Query Cache Strategy](../03-state-management/01-react-query-cache-strategy.md)
