# Skeleton Loading

## The Psychology of Waiting

Every application makes users wait for data to load. The difference between a good experience and a bad one is not how long the wait is -- it is how the wait feels. Research in human-computer interaction has shown that users perceive waits as shorter when:

1. Something is happening on screen (progress indicators)
2. The layout is stable (no sudden content shifts)
3. They understand what is happening (contextual feedback)

Skeleton loading addresses all three of these principles. Instead of showing a blank screen or a spinning loader while data loads, skeleton screens show a gray placeholder version of the actual content layout.

```mermaid
flowchart LR
    subgraph OLD["Traditional Approach"]
        BLANK[Show blank screen]
        SPINNER[Show loading spinner]
        JUMP[Content suddenly appears - layout jumps]
        User feels: SLOW
    end

    subgraph NEW["Skeleton Approach"]
        SKEL[Show skeleton placeholder]
        SHIMMER[Shimmer animation indicates loading]
        FADE[Content fades in - no layout jump]
        User feels: FAST
    end
```

## Why Skeletons Feel Faster Than Spinners

When a user sees a spinner, their brain registers: "I am waiting for something unknown." This creates anxiety and makes time feel slower. When a user sees a skeleton screen that matches the layout of the actual content, their brain registers: "I can see what is coming." This reduces anxiety and makes the wait feel shorter.

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Network

    User->>Screen: Opens feed

    Screen->>Screen: Show PostSkeleton
    Screen->>User: User sees: placeholder post layout with shimmer

    Note over User,Screen: Brain registers: "I can see where the post will be"

    Screen->>Network: Fetch posts
    Network-->>Screen: Posts received

    Screen->>Screen: Replace skeleton with actual content
    Screen->>User: Content appears in the same position

    Note over User,Screen: No layout shift - seamless transition
```

The key insight is that skeleton screens communicate **progress and structure** simultaneously. The user knows:
- Content is loading (visible shimmer animation)
- Where the content will appear (skeleton matches the final layout)
- How much content to expect (multiple skeleton items for a list)

## The Shimmer Animation

The shimmer animation is a moving gradient that sweeps across the skeleton placeholders. It creates the illusion of activity and progress. Without the shimmer, static gray boxes would look like the app is frozen or broken.

The animation works by:
1. Creating a linear gradient from light gray to slightly lighter gray
2. Animating the gradient's position to sweep across the placeholder
3. Looping the animation continuously until data arrives

This is intentionally subtle. The shimmer should communicate "loading is happening" without being distracting enough to draw attention away from the content that has already loaded.

## The 300ms Rule: When to Show a Skeleton

One of the most important decisions in skeleton loading is **when** to show the skeleton in the first place. If data loads in under 200 milliseconds, showing a skeleton and then replacing it with content creates a distracting flash. The user sees a gray box, then content, in rapid succession -- a visual flicker that feels more broken than a blank screen.

The industry standard is the **300ms threshold**:

- **Data loads in < 300ms**: Do not show a skeleton at all. The data arrives before the user registers a wait. Render content directly.
- **Data loads in 300ms -- 1000ms**: Show the skeleton immediately. The skeleton fills the waiting period and transitions smoothly to content.
- **Data loads in > 1000ms**: Show the skeleton for the first second, then switch to a progress indicator. If something takes more than a second, the user needs to know the application is still working.

This threshold is rooted in human perception research. The brain registers a delay at about 100ms, starts feeling impatient at about 300ms, and starts questioning whether the application is broken at about 1000ms. Skeleton loading is designed to fill the window between 300ms and 1000ms -- the period where the user knows they are waiting but is not yet frustrated.

## Skeletons on Slow Networks

On very slow networks (2G, congested 3G), every request takes multiple seconds. The skeleton appears immediately and stays visible for the entire duration. In this scenario, the skeleton serves a different purpose: it communicates **progress**.

With a static spinner, the user has no idea how much content to expect. Is the server processing? Is the app loading one item or fifty? The skeleton answers these questions implicitly by showing the shape and quantity of content that is coming.

A user on a slow network seeing five skeleton post cards knows: "The app is working, and five posts will appear here." This certainty reduces anxiety and makes the wait feel purposeful rather than frustrating.

## Skeleton Design Principles

Every screen in the application has a custom skeleton that matches its specific layout. This is more work than a generic skeleton, but the payoff in user experience is substantial.

| Screen | Skeleton | Matches |
|--------|----------|---------|
| Feed | PostSkeleton | Post card with avatar, username, text lines, image placeholder |
| Profile | ProfileSkeleton | Header area with avatar shape, stats row, tab bar |
| Chat | ChatRoomSkeleton | Message bubbles on alternating sides |
| Comments | CommentSkeleton | Comment rows with avatar and text lines |
| Search | SearchPeopleSkeleton | User card rows |
| Inbox | InboxSkeleton | Conversation list rows |

## The Complete Loading Pattern

```mermaid
flowchart TD
    ACTION[User navigates to screen] --> SKELETON[Show skeleton immediately]
    SKELETON --> FETCH[Data starts fetching]

    FETCH --> ARRIVE{Data arrives?}
    ARRIVE -->|Yes| REPLACE[Replace skeleton with content]
    ARRIVE -->|No - Error| ERROR[Show error state with retry]
    ARRIVE -->|No - Empty| EMPTY[Show empty state]

    REPLACE --> DONE[User sees content]
    ERROR --> RETRY[User taps retry]
    RETRY --> FETCH
```

## Related Documents

- For all skeleton components: [Component Library](./02-component-library.md)
- For shimmer component: [UI Feedback Components](./02-component-library.md)
- For loading states: [Reusable Patterns](./05-reusable-patterns.md)
