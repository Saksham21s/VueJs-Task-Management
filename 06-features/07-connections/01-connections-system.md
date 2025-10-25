# Connections System

## The Social Graph: Why Connections Matter

Every social platform is built on a graph of connections between users. This social graph is the foundation of the feed algorithm, notification system, and content discovery. The quality of a social platform is determined by how well it helps users build and maintain meaningful connections.

```mermaid
flowchart TD
    subgraph USER["User's Network"]
        A[User] --> B[People I Follow]
        A --> C[My Followers]
        A --> D[Mutual Connections]
    end

    subgraph FEED["How It Powers Feed"]
        B --> E[Posts from followed users appear in Home Feed]
        E --> F[Engagement signals from network]
        F --> G[Content discovery through echoes and shares]
    end

    subgraph GROWTH["Network Effects"]
        H[More connections = more content]
        I[More connections = more notifications]
        J[More connections = stronger retention]
    end

    D --> H
    B --> I
    C --> J
```

## Follow vs. Connection

The application uses a directional follow model: User A follows User B. User B does not automatically follow User A back. This is the same model used by Twitter and Instagram -- it is simpler than a bidirectional friend model and allows for asymmetric relationships.

**Why directional following works better for content discovery:**
- Users can follow interests (celebrities, experts, brands) without requiring reciprocity
- The feed is always full of content from followed accounts
- Users control their own feed without worrying about offending others by unfollowing

```mermaid
sequenceDiagram
    participant UserA
    participant App
    participant Server
    participant UserB

    UserA->>App: Taps "Follow" on UserB's profile
    App->>App: Optimistic UI update (instant)
    App->>Server: POST /follow-user { following_id: userB }
    Server->>Server: Create follow relationship

    alt Success
        Server-->>App: Follow confirmed
        App->>UserA: Show "Following" state
    else Error
        Server-->>App: Failed
        App->>App: Rollback to unfollowed state
        App->>UserA: Show error message
    end

    Note over UserB: Later...
    Server->>UserB: Notification: UserA started following you
    UserB->>App: Opens notification
    App->>UserB: Navigate to UserA's profile
```

## How Following Affects What You See

When User A follows User B, several things happen:

1. **Feed population**: User B's posts appear in User A's home feed
2. **Notification generation**: User B receives a notification about the new follower
3. **Engagement signals**: If User A engages with User B's posts, those signals feed into the recommendation system
4. **Network discovery**: User A may see "People also follow" suggestions based on other followers of User B

This cascading effect is what creates network effects -- the value of the platform increases as more people join and connect.

## The Psychology of Following

The follow action carries social weight. It is a signal of interest, approval, or desire to stay connected. The design of the follow experience matters:

- **Low friction**: Following should be a single tap with instant feedback (optimistic UI)
- **Reversible**: Unfollowing should be equally easy and private
- **Contextual**: Follow buttons should appear wherever a user is discovered (search, profile, post header)
- **Meaningful**: The user should understand what following means (their feed changes, not a personal endorsement)

```mermaid
flowchart LR
    DISCOVER[User discovered] --> INTEREST[User wants to see more]
    INTEREST --> DECISION{Follow?}
    DECISION -->|Yes| TAP[Single tap to follow]
    DECISION -->|No| SCROLL[Scroll past]
    TAP --> INSTANT[Instant UI feedback]
    INSTANT --> REALTIME[Posts appear in feed]
    REALTIME --> ENGAGEMENT[Higher engagement]
```

## Trust and Safety in Connections

The connections system also handles negative signals: blocking and reporting. These are critical safety features that give users control over their experience.

| Action | Effect | Visibility |
|--------|--------|------------|
| Follow | See user's posts in feed | Public |
| Unfollow | Stop seeing posts | Private |
| Block | Prevent all interaction | Private to blocked user |
| Report | Flag for moderation | Anonymous |

Block is the nuclear option. It removes the blocked user's content entirely and prevents any future interaction. This is necessary for user safety but should be designed with care -- it is a permanent action that should require confirmation.

## Related Documents

- For user profiles: [User Profile](../04-profile/02-user-profile.md)
- For the feed algorithm: [Feed Data Flow](../01-feed/02-feed-data-flow.md)
- For notifications about follows: [Push Notifications](../05-notifications/01-push-notifications.md)
