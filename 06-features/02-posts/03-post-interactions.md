# Post Interactions

## The Interaction Design Challenge

Every social media post is a surface for user interaction. Users can like, comment, save, share, echo (repost), report, hide, and delete. Each interaction must feel instant -- the user should see the result of their action immediately, not after a network round trip.

The fundamental challenge is that every interaction must:
1. Update the UI instantly (the user sees the result)
2. Persist to the server (the action is saved)
3. Handle failure gracefully (if the server rejects, revert the UI)

```mermaid
flowchart TD
    USER[User taps Like] --> TWO_PATHS{Split into two paths}

    TWO_PATHS --> INSTANT[Path 1: UI Update<br/>Happens immediately]
    TWO_PATHS --> SERVER[Path 2: Server Sync<br/>Happens in background]

    INSTANT --> UI[Heart fills red<br/>Count increments]
    UI --> USER_SEES[User sees result in 0ms]

    SERVER --> API[POST /posts/like]
    API --> SUCCESS{Server response}

    SUCCESS -->|200 OK| DONE[Action confirmed - no UI change needed]
    SUCCESS -->|Error| REVERT[Revert heart to empty<br/>Restore previous count]

    REVERT --> SHOW_TOAST[Show "Failed to like" toast]
```

## The Psychology of Instant Feedback

When a user taps a button, there is an expectation window of about 100 milliseconds. If the UI updates within 100ms, the interaction feels immediate and natural. If it takes longer, the user perceives lag and the application feels unresponsive.

A social media app making a network request to a server typically takes 200ms to 2000ms. If the application waited for the server response before updating the UI, every interaction would feel sluggish. **Optimistic updates solve this by assuming success and updating the UI immediately, then correcting if the assumption was wrong.**

## The Eight Interaction Types

Each interaction type has different characteristics in how it affects the cache:

| Interaction | UI Effect | Rollback Strategy | Feedback |
|------------|-----------|-------------------|----------|
| Like | Toggle heart fill, adjust count | Revert toggle, restore count | Visual only |
| Save | Toggle bookmark fill | Revert toggle | Toast on success |
| Comment | Navigate to post detail | N/A | Inline text update |
| Echo (Repost) | Show in activity feed | Remove echoed post | Toast |
| Share | Open native share sheet | N/A | System share UI |
| Report | Toast confirmation | N/A | Toast only |
| Hide User | Remove user's posts from feed | Restore removed posts | Toast |
| Delete | Remove post from all caches | Restore post | Toast |

## The Cache Synchronization Challenge

The most complex part of post interactions is not the API call -- it is updating every cache that might contain the post. A single post appears in:

1. The home feed cache
2. The regional feed cache
3. The trending feed cache
4. The hashtag feed cache
5. The profile posts cache
6. The post detail cache

When a user likes a post, **all six caches must be updated**. The application handles this with a single `updatePostInAllCaches` function that searches through every query cache and applies the update wherever it finds the post.

## What Happens When the Server Fails

Optimistic updates are a psychological bargain with the user. The application promises: "I will pretend this action succeeded so you can see the result immediately. If it turns out I was wrong, I will admit my mistake and fix it."

**The scenario:** A user taps the like button on a post. The heart fills red instantly and the count jumps from 42 to 43. The user feels good. Then, the server returns a 500 error -- perhaps the user's authentication token expired, or the server is temporarily overloaded.

**The recovery:**
1. The heart reverts from filled red to empty gray
2. The count drops back from 43 to 42
3. A toast message appears at the top: "Failed to like post"
4. The post remains visible and scrollable -- nothing else breaks

The critical design principle is that **the user should never be stuck in a broken state**. The rollback restores the exact previous state across all six caches simultaneously. If the user taps like again, the process starts fresh.

This recovery happens in the background without blocking the user. They can continue scrolling, tap other buttons, or navigate away while the rollback executes. The application never shows an error dialog that demands acknowledgment -- that would punish the user for the server's failure.

```mermaid
flowchart TD
    LIKE[User likes post] --> CACHE_UPDATE[updatePostInAllCaches]

    CACHE_UPDATE --> HOME[Home Feed Cache]
    CACHE_UPDATE --> REGIONAL[Regional Feed Cache]
    CACHE_UPDATE --> TRENDING[Trending Feed Cache]
    CACHE_UPDATE --> HASHTAG[Hashtag Feed Cache]
    CACHE_UPDATE --> PROFILE[Profile Posts Cache]
    CACHE_UPDATE --> DETAIL[Post Detail Cache]

    HOME --> SAME[All six: same update logic]
    REGIONAL --> SAME
    TRENDING --> SAME
    HASHTAG --> SAME
    PROFILE --> SAME
    DETAIL --> SAME

    SAME --> API[Single API call]
    API --> ROLLBACK[On error: revert all six]
```

The critical insight is that the application tracks the previous state of all caches before making changes. If the API call fails, every cache is reverted to its previous state in a single operation. This ensures consistency across the entire application.

## The Echo (Repost) System

Echo is the application's repost feature. Unlike a share (which sends a link outside the application), an echo republishes the content within the application so the user's followers see it in their feed.

The distinction between echo and share is important:

- **Echo**: Internal redistribution. The post appears in the echoer's followers' feeds. Like a retweet on Twitter.
- **Share**: External distribution. A link is generated that can be sent outside the application via the system share sheet.

## Related Documents

- For the cache update implementation: [TanStack Query Cache Strategy](../../03-state-management/01-react-query-cache-strategy.md)
- For the comments system: [Comments System](./04-comments-system.md)
- For post creation: [Post Creation](./02-post-creation.md)
