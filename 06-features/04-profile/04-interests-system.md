# Interests System

## The Role of Interests in Social Platforms

Interests are the bridge between what a user cares about and the content they see. Every social platform faces a fundamental challenge: how do you show users content they will enjoy without knowing anything about them? Interests solve this by giving users a way to explicitly declare their preferences.

The interests system serves three purposes:

1. **Personalization**: Posts tagged with matching interests surface higher in the user's feed
2. **Discovery**: Users find others who share similar interests, creating communities
3. **Onboarding efficiency**: Selecting interests is faster and more engaging than building a following from zero

```mermaid
flowchart LR
    subgraph USER["User Side"]
        A[User selects Interests] --> B[Interest Profile Created]
    end

    subgraph SYSTEM["System Side"]
        C[Posts tagged with Interests] --> D[Interest-Post Matching]
        D --> E[Personalized Feed Ranking]
    end

    subgraph OUTCOME["Outcome"]
        F[Higher engagement]
        G[Content discovery]
        H[Community building]
    end

    B --> D
    E --> F
    E --> G
    E --> H
```

## The Personalization Pipeline

When a user selects interests, the data flows through a multi-step pipeline that transforms raw preference data into a personalized experience.

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Server
    participant Feed Algorithm

    User->>App: Signs up / Edits interests
    App->>Server: GET /interests (fetch available categories)
    Server-->>App: Interest categories organized by type

    User->>App: Toggles interests on/off
    App->>User: Visual feedback (selected state)
    App->>Server: POST /profile/interests { selected_ids }

    Server->>Server: Store interest mapping
    Server->>Feed Algorithm: Update personalization weights

    Note over User,Feed Algorithm: On every feed request:

    User->>App: Opens feed
    App->>Server: GET /posts
    Server->>Feed Algorithm: Fetch posts + user interests
    Feed Algorithm->>Feed Algorithm: Rank: matching interests = higher score
    Server-->>App: Posts ordered by relevance
    App->>User: See posts matching interests first
```

## Why Interest Selection Matters for User Experience

The interest selection screen during onboarding is one of the most important moments in the user journey. It is where the user teaches the platform what they care about. A well-designed interest selector:

- **Reduces cold-start problem**: New users see relevant content immediately instead of an empty feed
- **Creates psychological investment**: The act of selecting interests makes the user feel the platform is theirs
- **Builds the foundation for recommendations**: Every future recommendation algorithm starts with these explicit preferences

```mermaid
flowchart TD
    NO_INTERESTS[No interests selected] --> COLD_START[Cold feed experience]
    COLD_START --> BROWSE[User must browse randomly]
    BROWSE --> LOW_ENGAGEMENT[Low early engagement]
    LOW_ENGAGEMENT --> CHURN[High churn risk]

    HAS_INTERESTS[Interests selected] --> WARM_START[Warm feed experience]
    WARM_START --> RELEVANT[User sees relevant content]
    RELEVANT --> HIGH_ENGAGEMENT[High early engagement]
    HIGH_ENGAGEMENT --> RETENTION[Higher retention]
```

## The Architecture Behind Interest Selection

The interest system is built around three core components that work together:

### 1. Interest Categories (Data Layer)

Interest categories are fetched from the server and cached for one hour. They are organized hierarchically (category -> sub-category -> tag) to make browsing natural. Categories are fetched once per session because they change infrequently.

### 2. Selection State (Client Layer)

The user's selected interests are tracked in local state during the selection process. Changes are visually instant (optimistic) while being persisted to the server. This makes the UI feel responsive even on slow networks.

### 3. Persistence (Server Layer)

When the user saves their interests, the server stores the mapping and uses it to:
- Boost posts with matching tags in the feed ranking algorithm
- Suggest relevant users to follow (people with similar interests)
- Surface trending topics in the user's interest areas

## Learning from User Behavior

Over time, the system learns from user behavior beyond explicit interest selection. If a user consistently engages with posts about a topic they did not explicitly select, the system can infer that interest. This implicit signal combined with explicit preferences creates a robust personalization system.

However, the application starts with explicit selection because it is the most direct and privacy-respecting way to understand user preferences. Implicit tracking is additive, not primary.

## Related Documents

- For the onboarding flow: [Registration and Onboarding Flow](../../05-authentication/05-registration-onboarding-flow.md)
- For profile editing: [Edit Profile](./03-edit-profile.md)
- For feed personalization: [Feed Data Flow](../01-feed/02-feed-data-flow.md)
