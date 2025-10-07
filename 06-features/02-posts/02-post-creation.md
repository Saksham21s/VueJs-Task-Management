# Post Creation

## The Creation Flow

Creating a post is the most important user action in a social media application. It is the moment when a consumer becomes a creator. The creation flow must be intuitive enough that any user can publish their first post in seconds, yet powerful enough that experienced creators can add media, hashtags, mentions, and regional targeting.

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Server

    User->>App: Taps create button (FAB)
    App->>App: Opens CreatePost in full-screen modal

    User->>App: Types post text
    App->>User: Character count updates in real-time

    User->>App: Taps media picker
    App->>User: Shows image/video gallery
    User->>App: Selects media
    App->>App: Starts uploading in background
    App->>User: Shows upload progress bar

    User->>App: Types # and characters
    App->>Server: GET /hashtags/list?search=eco
    Server-->>App: Matching hashtag suggestions
    App->>User: Shows autocomplete dropdown

    User->>App: Taps region selector
    App->>User: Shows region list
    User->>App: Selects region

    User->>App: Taps "Post"
    App->>App: Validates: text + media required
    App->>Server: POST /posts (multipart form data)
    Server-->>App: Post published

    App->>App: Invalidate feed cache
    App->>User: Navigate back, show new post in feed
```

## The Full-Screen Modal Design

The CreatePost screen uses a full-screen modal that slides up from the bottom. This design choice is intentional:

- **Full focus**: The modal covers the entire screen, removing distractions. The user can focus entirely on creating.
- **Slide-up animation**: The upward motion feels like pulling up a piece of paper to write on. It is a natural, intuitive gesture.
- **No accidental navigation**: Unlike a stack screen where the back gesture might accidentally discard the post, a modal requires explicit dismissal.

## Progressive Content Enhancement

The creation flow is designed to let users start with the minimum (just text) and progressively add more. This reduces the barrier to posting:

1. **Just text**: Type and post. Fastest path to publishing.
2. **Add media**: Attach images or videos for richer content.
3. **Add hashtags**: Categorize the post for discoverability.
4. **Add mentions**: Tag other users in the post.
5. **Add region**: Geo-target the post to a specific region.

Each enhancement is optional. The user can post with just text, or spend time crafting a media-rich, hashtagged, geo-targeted post. The flow adapts to the user's intent.

## The Upload Experience

When the user adds media, the upload starts immediately (optimistic). They do not need to wait for the upload to finish before continuing to type or add hashtags. The upload progress is shown as a visual indicator on the media thumbnail.

This parallelization is critical for user experience. If the user had to wait for uploads to complete before interacting with the rest of the form, they would spend more time watching progress bars and less time creating content.

## Offline Draft Preservation

One of the most anxiety-inducing experiences in any application is losing work. A user types a thoughtful 500-word post, adds three photos, carefully selects hashtags, and then... the network drops. Without offline draft preservation, that post is lost forever.

The application handles this by preserving the post draft in local storage before the user submits. Here is how it works:

1. **Auto-save on every change**: As the user types, selects media, or adds hashtags, the current state is saved to AsyncStorage as a draft
2. **Recovery on app reopen**: When the application launches, it checks for a saved draft. If one exists, the user sees a "Continue where you left off?" prompt
3. **Clearing on successful post**: Once the post is successfully published, the draft is deleted
4. **Graceful network failure**: If the user taps "Post" and the network is unavailable, the draft persists. The user can retry when connectivity returns

This approach respects the user's time and effort. They can spend as long as they want composing a post, close the application, come back hours later, and continue exactly where they left off.

For the non-technical reader: imagine writing a long email in a web browser, accidentally closing the tab, and finding that your work is gone. Draft preservation is the safety net that prevents this frustration.

## Hashtag and Mention Integration

Hashtags and mentions are detected in real-time as the user types:

- Typing `#` triggers hashtag autocomplete from the server
- Typing `@` triggers user mention autocomplete
- Both show a dropdown with matching suggestions
- Selecting a suggestion inserts the complete tag or username

The autocomplete is debounced (300ms delay) to avoid excessive API calls while the user is actively typing. This is the same debounce pattern used in the search system.

## Related Documents

- For the post data model: [Posts Overview](./01-overview.md)
- For interactions on posts: [Post Interactions](./03-post-interactions.md)
- For the media upload pipeline: [Media Handling](./05-media-handling.md)
- For the create post button: [Main Navigator](../../02-navigation/03-main-navigator.md)
