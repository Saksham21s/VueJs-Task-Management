# Reusable Patterns

## When to Create a Reusable Pattern

A common question from developers is: "When should I extract a reusable pattern?" The answer is not after the first use, and not after every use. The rule of thumb is the **third repetition**. 

- **First occurrence**: Write inline code. It is fast and the pattern is not yet clear.
- **Second occurrence**: You see the repetition, but the shape may still change. Wait.
- **Third occurrence**: The pattern is established. Now extract it into a reusable component or hook.

Extracting too early creates abstractions that do not fit future use cases. Extracting too late creates code duplication that is hard to maintain. The third repetition is the sweet spot where the pattern has proven itself.

For non-technical readers, this is like a chef creating a signature sauce. The first time they make it, they experiment. The second time, they refine. The third time, they write down the recipe. Until then, the recipe would be wrong half the time.

---

## Pattern 1: The Toast Notification System

Toast notifications provide non-blocking feedback to the user. Unlike alert dialogs that demand immediate attention, toasts appear briefly and disappear automatically. They are designed for confirmations ("Post saved!") and errors ("Failed to load feed") that do not require user action.

```mermaid
flowchart TD
    subgraph TRIGGER["Trigger Sources"]
        MUTATION[Mutation success]
        ERROR[API error handler]
        ACTION[User action confirmation]
    end

    subgraph TOAST["Toast Lifecycle"]
        SHOW[Toast appears at top of screen]
        TIMER[3-second auto-dismiss timer]
        HIDE[Toast slides up and fades out]
    end

    subgraph USER["User Experience"]
        NOTICE[User notices toast while interacting]
        CONTINUE[User continues current task]
        AWARE[User is informed without interruption]
    end

    TRIGGER --> SHOW
    SHOW --> TIMER
    TIMER --> HIDE
    SHOW --> NOTICE
    NOTICE --> CONTINUE
    CONTINUE --> AWARE
```

The key design decision is that toasts never block interaction. The user can tap buttons, scroll, or do anything else while the toast is visible. This is what makes them different from modal dialogs.

## Pattern 2: Header/Footer Hide on Scroll

Social media users spend most of their time scrolling through content. The header and footer take up valuable vertical space. Hiding them when scrolling down and showing them when scrolling up is a pattern pioneered by mobile Safari and now standard in social applications.

```mermaid
sequenceDiagram
    participant User
    participant Screen
    participant Header
    participant Footer
    participant Content

    User->>Screen: Opens screen
    Screen->>Header: Show header
    Screen->>Footer: Show footer
    Screen->>Content: Fill middle area

    User->>Screen: Scrolls down
    Screen->>Header: Hide (slide up)
    Screen->>Footer: Hide (slide down)
    Screen->>Content: Now uses FULL screen height

    Note over Content: User reads more content without distractions

    User->>Screen: Scrolls up
    Screen->>Header: Show again
    Screen->>Footer: Show again

    User->>Screen: Scrolled to top
    Screen->>Header: Always visible at top
    Screen->>Footer: Always visible at top
```

**Why this matters for user experience:**
- On a typical phone, the header and footer take up about 120px combined (~15% of screen height)
- Hiding them gives the user 15% more content per scroll
- Showing them on scroll up makes navigation always accessible within one upward gesture

## Pattern 3: ScreenWrapper Layout

Every screen in the application follows the same layout structure:

```
SafeAreaView -> ScreenWrapper -> [Header] -> [Content] -> [Footer]
```

This consistency means:
- Every screen handles safe areas the same way
- Every screen has access to the header and footer
- Adding a new screen requires no layout decisions

## Pattern 4: Error Boundaries and Empty States

Every data-fetching screen handles three states consistently:

| State | What User Sees | Behavior |
|-------|---------------|----------|
| Loading | Skeleton matching the content layout | Shimmer animation |
| Error | Error message with retry button | One tap to retry |
| Empty | Friendly message explaining no content | Suggests how to get content |

This pattern ensures the user is never left staring at a blank or broken screen. Every state is intentional and communicates what happened and what to do next.

For non-technical readers, the philosophy is simple: the application should never confuse or frustrate the user. When something goes wrong, tell them what happened and give them one clear action to fix it. When there is no content, tell them why and how to get some.

## Related Documents

- For scroll behavior implementation: [Scroll Management](../08-hooks-and-patterns/03-scroll-management.md)
- For skeleton components: [Skeleton Loading](./04-skeleton-loading.md)
- For Toast component: [Component Library](./02-component-library.md)
