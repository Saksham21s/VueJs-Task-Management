# Search System

## The Challenge of Search in Social Applications

Search is one of the most technically challenging features in a social application. Unlike searching a structured database where you know exactly what you are looking for, social search must handle:

- **Ambiguous queries**: A search for "jordan" could mean a person, a place, a brand, or a hashtag
- **Incomplete input**: Users expect results while they are still typing
- **Real-time relevance**: Results should change as the user refines their query
- **Scale**: Searches must return results in milliseconds regardless of data size

The search system addresses these challenges through a combination of intelligent input handling, debounced API calls, and clearly separated search types.

```mermaid
flowchart TD
    USER[User opens Search] --> INPUT[Search Input gains focus]
    INPUT --> TYPE[User types query]

    TYPE --> DEBOUNCE[Wait 300ms for user to pause]
    DEBOUNCE --> CLASSIFY{What is user searching for?}

    CLASSIFY -->|Users| USER_SEARCH[Search users by name]
    CLASSIFY -->|Hashtags| TAG_SEARCH[Search hashtags by tag]

    USER_SEARCH --> USER_RESULTS[Display user cards]
    TAG_SEARCH --> TAG_RESULTS[Display hashtag results]

    USER_RESULTS --> FOLLOW[User can tap Follow]
    TAG_RESULTS --> TAP[User taps to view hashtag feed]

    TYPE --> RESET[User clears input]
    RESET --> EMPTY[Return to initial state]
```

## Why Debounce Matters

Every keystroke in a search input triggers a potential API call. Without debouncing, a user typing "jordan" (6 characters) at a normal typing speed of 200ms per character would generate 6 API calls in about 1 second. With debouncing, only 1 API call is made -- after the user pauses typing.

```mermaid
sequenceDiagram
    participant User
    participant Input
    participant Timer
    participant API

    User->>Input: Types "j"
    Input->>Timer: Start 300ms timer
    Timer->>Timer: Reset (user types "o")
    Timer->>Timer: Reset (user types "r")
    Timer->>Timer: Reset (user types "d")
    Timer->>Timer: Reset (user types "a")
    Timer->>Timer: Reset (user types "n")
    Note over Timer: No typing for 300ms

    Timer->>API: GET /users?search=jordan
    API-->>Input: User results

    Note over User,API: 1 API call instead of 6 = 83% fewer requests

    User->>Input: Types more "jordan john"
    Input->>Timer: Start 300ms timer
    Timer->>API: GET /users?search=jordan%20john
    API-->>Input: Refined results
```

The 300ms debounce delay is a carefully chosen balance:
- **Too short (50ms)**: API calls still happen on every keystroke -- no benefit
- **Too long (1000ms)**: Results feel laggy and unresponsive
- **300ms**: Matches the average pause between typed words, catching the natural rhythm of typing

## Two Search Types: Users and Hashtags

The search system deliberately separates user search from hashtag search. This decision is based on the fundamentally different nature of the two result types.

### User Search

User search returns profile cards with avatars, names, and follow buttons. The search is performed against the user's full name and username fields on the server.

**What makes user search work well:**
- Results are displayed as rich cards, not just text
- Follow action is available directly from search results
- The user can tap a result to view the full profile

### Hashtag Search

Hashtag search returns tags with their post count and a preview of trending posts under that tag. Unlike users, hashtags do not have a "follow" action -- users tap to view the hashtag feed.

**What makes hashtag search different:**
- Results include post count for context
- Tapping navigates to a dedicated feed of posts with that tag
- Trending information can be layered on top

## The Search Experience Flow

For non-technical readers, the search experience can be understood as a conversation between the user and the application:

The user says "show me content about X" by typing in the search box. The application responds by thinking about what was typed (debounce), figuring out if it sounds more like a person or a topic (classification), and then showing the most relevant results. As the user types more specifically, the results refine. It is an interactive dialogue, not a one-shot query.

## Related Documents

- For hashtag feeds: [Trending and Hashtags](../01-feed/04-trending-hashtags.md)
- For user profiles: [User Profile](../04-profile/02-user-profile.md)
- For search results: [Search UI Components](../../07-ui-design-system/02-component-library.md)
